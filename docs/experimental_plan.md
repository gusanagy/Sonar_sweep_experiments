# Experimental Plan And Metrics

## Goal

Validate how well the current sonar-based pipelines generalize across:
- synthetic versus real data,
- different sonar apertures,
- different preprocessing choices,
- and different downstream tasks such as probability-map refinement and depth prediction.

## Datasets Available For Validation

### 1. Synthetic or generated data already coupled to the codebase

- `SonarSweep_dataset`: preprocessing pipeline for generating synchronized sonar/RGB/depth samples from simulation.
- `sonar_map/neural_network/data/raw_data`: local matrix shards used by the probability update models.

Best use:
- controlled ablations,
- train/validation curves,
- architecture comparisons,
- FOV and preprocessing studies.

### 2. Real paired sonar-camera data

From `dataset_sonar/sonar-to-rgb/data_description.json`:
- `basin-dataset-1`: 1427 pairs
- `basin-dataset-2`: 3847 pairs
- `lake-dataset-1`: 3328 pairs
- `lake-dataset-2`: 3208 pairs

Best use:
- cross-domain validation,
- real-data fine-tuning,
- train-in-basin / test-in-lake transfer,
- aperture mismatch analysis.

### 3. Additional real sonar scenes

- `dataset_sonar/dave_sonar/scene1` to `scene4`

Best use:
- zero-shot qualitative evaluation,
- robustness checks,
- conversion-pipeline prototyping.

### 4. Archived datasets reserved for future conversion

- `dataset_sonar/Eliat.zip`
- `dataset_sonar/Sunboat_03-09-2023.zip`
- `dataset_sonar/uxo.zip`

Best use:
- held-out external benchmarks after a format adapter is implemented.

## Recommended Experiment Blocks

## A. Probability Update Model Baseline

Target:
- `sonar_map/neural_network`

Compare:
- `concat`
- `attention`

Protocol:
- keep `M`, `N`, split ratios, and optimizer settings fixed;
- train each model with at least 3 random seeds;
- report mean and standard deviation across seeds.

Metrics:
- cross-entropy loss
- KL divergence
- MSE
- column-sum error

## B. Data Volume Ablation

Target:
- `sonar_map/neural_network`

Protocol:
- retrain with 25%, 50%, 75%, and 100% of the available training data.

Question answered:
- does the model saturate early, or is it still data-limited?

Metrics:
- same probabilistic metrics as Experiment A
- training time to convergence

## C. Sonar Configuration Ablation

Target:
- `SonarSweep_dataset` plus downstream models

Protocol:
- generate or preprocess data for at least two sonar settings already documented in the repo:
  - 60 deg horizontal / 12 deg vertical
  - 130 deg horizontal / 20 deg vertical
- train and validate downstream models separately for each setting.

Question answered:
- how sensitive is each model to field-of-view and angular-resolution changes?

Metrics:
- downstream task metrics
- qualitative output quality

## D. Preprocessing Ablation

Targets:
- denoising on/off
- crop-and-enhance on/off

Protocol:
- evaluate four configurations:
  - raw sonar
  - denoised sonar
  - denoised sonar plus image enhancement
  - enhancement only

Question answered:
- which preprocessing step contributes most to performance and robustness?

Metrics:
- same task metrics as the chosen downstream model
- qualitative failure cases

## E. Cross-Domain Transfer For Depth Estimation

Target:
- `sonar_cam_stereo/DPS_sonar_net`

Protocol:
- train on `basin-dataset-1` and validate on `basin-dataset-2`;
- train on `basin-*` and test on `lake-*`;
- optionally fine-tune on one lake split and evaluate on the other.

Question answered:
- how much performance drops when water conditions, aperture, and acquisition setup change?

Metrics:
- `abs_rel`
- `abs_diff`
- `sq_rel`
- `rmse`
- `rmse_log`
- `a1`, `a2`, `a3`

## F. Zero-Shot Real-Scene Qualitative Validation

Targets:
- `dave_sonar`
- later `Eliat`, `Sunboat`, and `uxo` after conversion

Protocol:
- run inference without retraining first;
- collect representative success and failure cases;
- classify failure sources: clutter, low contrast, geometry mismatch, or preprocessing mismatch.

Metrics:
- qualitative ranking
- per-scene runtime
- number of catastrophic failures

## Reporting Template

For every experiment, record:
- dataset name and split definition
- preprocessing choices
- model name and checkpoint
- seed
- input resolution and sonar configuration
- all primary metrics
- 3 to 5 representative visualizations

## Metric Summary

### Probabilistic mapping metrics

Used by `sonar_map`:
- cross-entropy loss: primary optimization target, lower is better
- KL divergence: distributional mismatch, lower is better
- MSE: numerical mismatch, lower is better
- column-sum error: checks whether posterior columns remain valid probabilities, lower is better

### Depth metrics

Used by `DPS_sonar_net`:
- `abs_rel`: relative absolute error, lower is better
- `abs_diff`: mean absolute depth error, lower is better
- `sq_rel`: squared relative error, lower is better
- `rmse`: root mean squared error, lower is better
- `rmse_log`: log-space RMSE, lower is better
- `a1`, `a2`, `a3`: threshold accuracies, higher is better

## Suggested Execution Order

1. Validate the `sonar_map` baselines on the existing local matrix dataset.
2. Standardize the `DPS_sonar_net` dataset conversion and run one basin-only experiment.
3. Add basin-to-lake transfer.
4. Run zero-shot qualitative tests on `dave_sonar`.
5. Convert one archived dataset and treat it as a final held-out benchmark.
