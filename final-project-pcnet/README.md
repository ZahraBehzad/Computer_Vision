# Final Project: Practical Compact Deep Compressed Sensing (PCNet)

An implementation study of:

> Bin Chen and Jian Zhang, *Practical Compact Deep Compressed Sensing*, IEEE Transactions on Pattern Analysis and Machine Intelligence.

Official code and pretrained weights by the paper's authors: <https://github.com/Guaishou74851/PCNet>

## Contents

| Path | Description |
|---|---|
| `pcnet_code.ipynb` | Training with reduced settings, then testing |
| `pcnet-test-on-pretrained.ipynb` | Testing with the authors' pretrained weights |
| `report.pdf` | Project report |
| `presentation_file/PCNet.pptx` | Class presentation with speaker notes |
| `results/` | Output folders (no output files are included) |

## Data and weights

Not included in this repository. Training uses the `pristine_images` set of the Waterloo Exploration Database, testing uses Set11. The notebooks expect Kaggle paths (`/kaggle/input/...`); change them to match your setup.

## Results (average PSNR in dB / SSIM, from the notebook outputs)

| CS ratio | Own training run | Authors' pretrained weights |
|---|---|---|
| 0.01 | 11.81 / 0.2564 | 22.57 / 0.6272 |
| 0.04 | 11.81 / 0.2557 | 27.87 / 0.8370 |
| 0.10 | 11.81 / 0.2546 | 32.26 / 0.9195 |
| 0.20 | 11.82 / 0.2507 | 36.23 / 0.9591 |
| 0.25 | 11.82 / 0.2476 | 37.58 / 0.9674 |
| 0.30 | 11.82 / 0.2447 | 38.76 / 0.9730 |
| 0.40 | 11.83 / 0.2372 | 40.82 / 0.9806 |
| 0.50 | 11.83 / 0.2287 | 42.74 / 0.9858 |

## Known issue

In the training log of `pcnet_code.ipynb`, the loss first becomes `NaN` at epoch 23 of 50. Before that, the validation PSNR at CS ratio 0.50 reached 32.93 dB (epoch 20). The low scores of the own training run should therefore not be read as the performance of the method with reduced settings.
