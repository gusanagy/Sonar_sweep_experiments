# Training And Validation

## 1. Recommended Preparation

Before training anything:

1. Make sure the symbolic link `dataset_sonar` exists in the repository root and points to `/mnt/external/dataset_sonar`.
2. Review any hardcoded absolute paths in the scripts before running them on a different machine.
3. Confirm the Python environment has at least:
   - `torch`
   - `numpy`
   - `matplotlib`
   - `tensorboard` or `tensorboardX`
   - `imageio`
   - `path.py`
   - `torchinfo` for `sonar_map/neural_network/train.py`

## 2. Data Preparation Pipelines

### `SonarSweep_dataset`

This module is a preprocessing stage, not a trainable model by itself.

Typical flow:

1. Record synchronized ROS topics into a bag.
2. Configure sonar intrinsics in `SonarSweep_dataset/config/hyperparam.py`.
3. Convert the bag into timestamped folders with:

```bash
cd SonarSweep_dataset
python3 rosbag2folders.py
```

4. Optionally crop and enhance the camera image to the sonar field of view:

```bash
python3 crop_and_enhance_images.py
```

5. If needed, generate a sonar background and run the denoising utilities in `denoise/`.

## 3. Training The `sonar_map` Neural Network

### Expected data

The mapping network expects three files in `sonar_map/neural_network/data/dataset/`:
- `prior_matrices.npy`
- `obs_vectors.npy`
- `true_matrices.npy`

The repository already contains raw shards in `sonar_map/neural_network/data/raw_data/`.

### Build the combined dataset

The helper script concatenates shard files:

```bash
cd sonar_map/neural_network/data
python process_data.py
```

Important:
- `process_data.py` currently uses hardcoded absolute paths.
- Adjust `raw_data_dir` and `dataset_dir` before running it on this machine.

### Configure training

Review `sonar_map/neural_network/model_config.py`:
- `model_type`: `concat` or `attention`
- `M`, `N`: matrix dimensions
- `batch_size`, `epochs`, `learning_rate`, `weight_decay`
- split fractions for train, validation, and test
- `data_dir`, `save_dir`, `log_dir`

### Run training

```bash
cd sonar_map/neural_network
python train.py
```

Training behavior:
- data split is created inside the loader with random shuffling.
- optimizer: Adam
- scheduler: `ReduceLROnPlateau`
- best checkpoint is saved to `checkpoints/<model_type>/best_model.pth`
- final checkpoint is saved to `checkpoints/<model_type>/final_model.pth`
- TensorBoard logs are written to `logs/<model_type>/`

### Validate and inspect results

```bash
cd sonar_map/neural_network
python inference.py
```

What inference does:
- loads `best_model.pth`
- rebuilds the train/val/test split
- evaluates a configurable number of samples from the test split
- computes cross-entropy, KL divergence, and MSE
- saves sample visualizations under `results/`

## 4. Training The `sonar_cam_stereo/DPS_sonar_net` Model

### Expected dataset layout

According to `sequence_folders.py`, each listed scene directory must contain:
- `cam.txt`
- `sonar.txt`
- `rgb.png`
- `sonar_rect.png`
- `depth.npy`

The dataset root must also include split files such as:
- `train.txt`
- `val.txt`
- `sub_pier.txt`

Each line in those text files should point to one scene folder relative to the dataset root.

### Run training

```bash
cd sonar_cam_stereo/DPS_sonar_net
python train.py \
  --data /absolute/path/to/dataset \
  --ttype train.txt \
  --ttype2 val.txt \
  --epochs 100 \
  --batch-size 2
```

Notes:
- the script has hardcoded defaults for dataset and checkpoint paths; overriding them on the command line is safer.
- the model can start from a pretrained checkpoint through `--pretrained-dps`.
- training logs and checkpoints are written under `checkpoints/...`.

### Run validation/test

```bash
cd sonar_cam_stereo/DPS_sonar_net
python test.py \
  --data /absolute/path/to/dataset \
  --ttype val.txt \
  --pretrained-dps /absolute/path/to/checkpoint.pth.tar \
  --output-dir result_eval
```

Test outputs:
- per-sample folders with exported `output_depth.npy` and `gt_depth.npy`
- saved input visualizations
- `errors.csv` with the mean row first, followed by individual-sample errors

## 5. Metrics Used In Code

### `sonar_map`

Implemented in `sonar_map/neural_network/utils/metrics.py`:
- `cross_entropy_loss`
- `kl_divergence`
- `mse_loss`
- `column_sum_error`

Interpretation:
- lower cross-entropy, KL divergence, and MSE are better.
- lower column-sum error means the posterior respects the column-wise probability constraint more closely.

### `DPS_sonar_net`

Implemented in `sonar_cam_stereo/DPS_sonar_net/loss_functions.py`:
- `abs_rel`
- `abs_diff`
- `sq_rel`
- `rmse`
- `rmse_log`
- `a1`, `a2`, `a3`

Important detail:
- validation during training uses thresholds around `1.1`.
- test-time evaluation uses the more standard `1.25`, `1.25^2`, and `1.25^3`.
- if you compare numbers across scripts, keep that threshold difference in mind.

## 6. Reproducibility Recommendations

To make results easier to compare:

1. fix the random seed for every run;
2. save the exact split files used for train/val/test;
3. record whether sonar denoising and image enhancement were enabled;
4. log the sonar configuration used during preprocessing, especially horizontal and vertical field of view;
5. keep separate experiment folders for synthetic, paired real, and cross-domain evaluation.
