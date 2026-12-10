# Variational Quantum Bottleneck Conditioning for Speech Enhancement

This project studies a six-qubit variational circuit as a conditioning module for a phase-aware U-Net. The model adapts its bottleneck features to the input speech segment and is evaluated under unseen noise and joint speaker–noise shift.

## How the model works

1. A complex-spectral U-Net extracts features from noisy speech.
2. Channel-wise means and standard deviations summarize features across the encoder and bottleneck. A learned projection maps the resulting 896 values to six input angles.
3. A four-layer variational circuit re-encodes the six angles at each layer and uses an ordered CNOT ring. Its readout returns six single-qubit \(Z\) expectations and six adjacent-pair \(ZZ\) expectations.
4. The twelve readout features drive bounded, channel-wise scale and bias adjustments at the U-Net bottleneck.

The classical comparison uses the same U-Net backbone and conditioning interface. Both cores store 72 scalar parameters, and each complete conditioned model has 529,823 stored parameters. Six terminal rotation angles in the quantum core cannot affect its computational-basis readout.

## Evaluation

The experiments use 16 kHz mixtures of VCTK-derived speech and ESC-50 noise. Each test condition contains 276 mixtures, evaluated for training seeds **17, 23, and 123**.

| Test condition | Speakers | Noise |
| --- | --- | --- |
| Unseen noise | Speakers represented in training or validation | Held-out siren and helicopter recordings |
| Joint speaker and noise shift | Seven speakers absent from training and validation | The same held-out noise pool |

## Results

### Revised manuscript

The table reports the mean quantum-minus-classical difference for each metric. Positive values favor the quantum-conditioned model.

| Test condition | Δ SI-SDR (dB) | Δ PESQ | Δ ESTOI |
| --- | ---: | ---: | ---: |
| Unseen noise | +1.04972 | +1.01239 | +0.10089 |
| Joint speaker and noise shift | +1.69704 | +1.71256 | +0.10059 |

## Training protocol

The published trainer starts both conditioned models from a shared pretrained backbone for each seed. It freezes the backbone during conditioner warm-up and unfreezes it during joint fine-tuning. The trainer saves `best.pt` when the total validation loss decreases by more than `1e-4`.

The archived study configuration records core learning rates of `8e-4` for the classical model and `6.5e-4` for the quantum model.

## Repository guide

| Path | Contents |
| --- | --- |
| [Data preparation](notebooks/data_preparation/) | Notebook for constructing the speech and noise mixtures |
| [Parameter-matched experiments](notebooks/main_experiments/qunet_multivqc_parameter_matched.ipynb) | Model definitions, training stages, and evaluation code |
| [10K feasibility notebook](notebooks/main_experiments/qunet_10k_amp_feasibility.ipynb) | Separate mixed-precision and runtime feasibility study |
| [Unseen-noise results](results/unseen_noise_seed_17_23_123/) | Earlier per-seed and per-mixture evaluation records |
| [Joint-shift results](results/double_ood_seed_17_23_123/) | Earlier per-seed and per-mixture evaluation records |
| [Manuscript archive](paper/) | Archived manuscript and supporting documents |

## Running the notebooks

The notebooks require local copies of the speech and noise datasets. Set the dataset paths and output directory in the notebook configuration before running the data preparation, training, and evaluation cells. The public repository contains result exports for the earlier evaluation. Raw audio and trained checkpoints are required to rerun inference.

## Scope

The enhancement experiments use ideal statevector simulation. The manuscript separately analyzes computational-basis measurement statistics and the effect of readout estimation error on bottleneck modulation. The reported gains compare the simulated variational conditioner with the specific classical conditioner described above.

## Authors

Bhavin Makwana, Deep Bhatt, Manjunath Joshi, and Jaideep Mulherkar.
