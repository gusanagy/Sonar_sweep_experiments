# Repository Organization

## Purpose

This workspace groups three closely related components:

1. `SonarSweep_dataset`
   Dataset preparation and preprocessing utilities for synchronized sonar, RGB, depth, and pose data.
2. `sonar_map`
   Sonar mapping and probability update models, including a newer neural network pipeline and an older archived version.
3. `sonar_cam_stereo`
   Sonar-camera stereo experiments, simulation assets, and a DPS/PSNet-based depth estimation pipeline.

## Top-Level Structure

```text
sonar_sweep_erapraser/
├── docs/
├── SonarSweep_dataset/
├── sonar_cam_stereo/
└── sonar_map/
```

## Main Components

### `SonarSweep_dataset`

Relevant files:
- `rosbag2folders.py`: converts recorded ROS bags into per-timestamp sample folders.
- `crop_and_enhance_images.py`: crops camera views to the sonar field of view and enhances images.
- `enhance_images.py`: additional image enhancement utilities.
- `denoise/sonar_denoise.py`: sonar denoising pipeline.
- `denoise/model/scunet_gray_25.pth`: SCUNet grayscale denoising weights.
- `config/hyperparam.py`: sonar intrinsics and topic configuration used by preprocessing.

Produced sample folders are documented in the original README and typically contain:
- `cam_left.png`, `cam_right.png`
- `depth_left.npy`, `depth_right.npy`
- `sonar_rect.png`, `sonar.png`
- denoised sonar variants
- camera and sonar intrinsics
- relative pose/extrinsic files

### `sonar_map`

Relevant files:
- `src/`: classical sonar mapping and simulator code.
- `neural_network/train.py`: training for the probability update network.
- `neural_network/inference.py`: evaluation and visualization on a held-out split.
- `neural_network/model_config.py`: matrix dimensions, model type, and training hyperparameters.
- `neural_network/modules/concat_network.py`: fully connected baseline that concatenates prior and observation.
- `neural_network/modules/attention_network.py`: attention-based update network.
- `neural_network/utils/metrics.py`: probabilistic metrics used in training and inference.

Local data already present in the repo:
- `neural_network/data/raw_data/` contains shard files for `prior_matrices`, `true_matrices`, and `obs_vectors`.
- `neural_network/data/process_data.py` concatenates those shards into the `data/dataset/` files expected by training.

### `sonar_cam_stereo`

Relevant files:
- `launch/` and `worlds/`: ROS/Gazebo setup for the stereo-sonar simulation environment.
- `src/`: scripts for recording, projecting, and sweeping sonar data.
- `DPS_sonar_net/train.py`: depth training pipeline based on `PSNet`.
- `DPS_sonar_net/test.py`: evaluation/export script.
- `DPS_sonar_net/sequence_folders.py`: dataset loader describing the expected per-scene file layout.
- `DPS_sonar_net/loss_functions.py`: depth metrics used during validation and test.
- `DPS_sonar_net/pretrained/`: pretrained checkpoints bundled with the repo.

The DPS loader expects scene folders with files like:
- `cam.txt`
- `sonar.txt`
- `rgb.png`
- `sonar_rect.png`
- `depth.npy`

and text files such as `train.txt`, `val.txt`, or `sub_pier.txt` listing the scenes to load.

## Model Inventory

### 1. Sonar denoising model

Path:
- `SonarSweep_dataset/denoise/`

Role:
- cleans the raw sonar image before later use in mapping or cross-modal learning.

Implementation notes:
- the repository stores a SCUNet grayscale checkpoint as `scunet_gray_25.pth`.

### 2. Probability update models for sonar mapping

Path:
- `sonar_map/neural_network/`

Available architectures:
- `concat`: concatenates the prior matrix and the observation-expanded tensor, then predicts the posterior matrix.
- `attention`: uses an attention mechanism over the prior matrix rows and fuses it with the observation vector before decoding.

Input/output contract:
- input prior matrix: `[batch, M, N]`
- input observation vector: `[batch, M]`
- output posterior matrix: `[batch, M, N]`
- each output column is normalized with softmax so that it sums to 1.

### 3. Sonar-camera stereo depth model

Path:
- `sonar_cam_stereo/DPS_sonar_net/`

Role:
- estimates depth from paired RGB and sonar inputs using a PSNet-style architecture.

Training signal:
- smooth L1 loss over valid depth pixels during training.

Validation/test support:
- the code computes standard depth metrics such as `abs_rel`, `abs_diff`, `sq_rel`, `rmse`, `rmse_log`, `a1`, `a2`, and `a3`.

## Datasets Visible From This Workspace

### A. Generated/local training artifacts

Path:
- `sonar_map/neural_network/data/raw_data/`

Status:
- available inside the repository tree.
- contains matrix shards already sized for the mapping network.

### B. External dataset mount

Recommended access path inside this repo:
- `dataset_sonar -> /mnt/external/dataset_sonar`

Physical source:
- `/mnt/external/dataset_sonar`

Contents found on disk:
- `dave_sonar/`
- `sonar-to-rgb/`
- `Eliat.zip`
- `Sunboat_03-09-2023.zip`
- `uxo.zip`
- `Large Sonar  Stereo Metadata.zip`

### C. `dave_sonar`

Observed structure:
- `scene1/` to `scene4/`
- calibration YAML files per scene
- image folders such as `sonar_view/`

Use case:
- qualitative testing, cross-domain robustness checks, and format-conversion experiments.

### D. `sonar-to-rgb`

Metadata file:
- `data_description.json`

Datasets reported there:
- `basin-dataset-1`: 1427 aligned sonar/camera pairs, Tritech Gemini 720i, 120 deg horizontal aperture.
- `basin-dataset-2`: 3847 aligned pairs, Oculus M1200d, 80 deg horizontal aperture.
- `lake-dataset-1`: 3328 aligned pairs, Oculus M1200d, 130 deg horizontal aperture.
- `lake-dataset-2`: 3208 aligned pairs, Oculus M1200d, 130 deg horizontal aperture.

Use case:
- cross-domain evaluation and paired sonar/RGB experiments closer to real acquisition.

### E. Archived datasets not yet integrated in code

Files:
- `Eliat.zip`
- `Sunboat_03-09-2023.zip`
- `uxo.zip`

Current recommendation:
- keep them as future evaluation sources after defining a conversion script to the layouts expected by `sonar_map` or `DPS_sonar_net`.

## Practical Notes

- Each top-level component currently contains its own Git history.
- This means the workspace behaves more like a bundle of related repositories than a single monorepo.
- Several training scripts use hardcoded absolute paths and should be reviewed before reproducing experiments on a new machine.
- The repository already contains checkpoints and logs, so any future publication step should be deliberate about what is source code versus generated artifact.
