
# Q3 — Final Experimental Results and Interpretation

## Q3(a): Convolutional Autoencoder Capacity

Three convolutional autoencoders were trained with bottleneck
dimensions of 64, 256, and 1024. The bottleneck dimension was the
architectural variable; the remaining architecture and training
procedure were kept consistent.

| Model | Bottleneck | Parameters | Best epoch | Validation MSE |
|---|---:|---:|---:|---:|
| CAE-64 | 64 | 1,557,891 | 25 | 0.125010 |
| CAE-256 | 256 | 3,130,947 | 40 | 0.051836 |
| CAE-1024 | 1024 | 9,423,171 | 38 | 0.047012 |

CAE-1024 was selected using validation reconstruction MSE. Its
test reconstruction MSE was 0.046724.

Increasing bottleneck capacity substantially improved reconstruction,
although the improvement from 256 to 1024 dimensions was smaller
than the improvement from 64 to 256 dimensions.

## Q3(b): Denoising Autoencoder and Classification

A denoising autoencoder was trained using Gaussian-corrupted images
as inputs and clean images as targets. No class labels were used
during autoencoder training.

A fixed CNN was evaluated on the same test images under four
conditions:

| Condition | CNN test accuracy |
|---|---:|
| Clean images | 78.50% |
| Gaussian-corrupted images | 66.87% |
| Clean AE reconstructions | 58.68% |
| Denoising AE reconstructions | 58.12% |

Test reconstruction MSE:

| Condition | Test MSE |
|---|---:|
| Gaussian-corrupted images | 0.062507 |
| Clean AE reconstructions | 0.060190 |
| Denoising AE reconstructions | 0.050535 |

The denoising autoencoder achieved the lowest pixel-wise reconstruction
error. However, its reconstructions did not improve the frozen CNN's
classification accuracy over the corrupted inputs or clean-AE
reconstructions.

This demonstrates that lower pixel-wise reconstruction error does
not necessarily imply better preservation of classifier-relevant
information.

## Q3(c): Linear Probes on Frozen Representations

The encoders were frozen. Representations were extracted from clean
images, and a linear classifier was trained on each representation.
Only the linear probe was trained; encoder parameters were not updated.

| Encoder | Bottleneck | Validation accuracy | Test accuracy |
|---|---:|---:|---:|
| CAE-64 | 64 | 38.80% | 39.06% |
| CAE-256 | 256 | 51.50% | 51.26% |
| CAE-1024 | 1024 | 59.70% | 58.90% |
| Denoising-AE-1024 | 1024 | 59.46% | 58.75% |

Linear-probe accuracy increased with bottleneck dimension for the
clean autoencoders. CAE-1024 achieved the highest validation and
test accuracy.

The denoising encoder achieved similar performance to CAE-1024.
Their test accuracy difference was only 0.15 percentage points;
this small difference is not evidence of a meaningful advantage
without repeated-seed statistical evaluation.

## Overall Conclusion

The experiments show that bottleneck capacity affects both
reconstruction quality and the amount of linearly accessible
class information in frozen representations.

However, reconstruction quality and classification utility are
different objectives. In particular, the denoising autoencoder
reduced pixel-wise reconstruction error without improving the
classification performance of the fixed CNN.

The results support evaluating representation quality using both
reconstruction metrics and downstream classification probes,
rather than relying on reconstruction error alone.

## Experimental Cautions

1. Validation results were used for model selection; test results
   are reported for final evaluation.
2. The frozen CNN was not retrained for the Q3(b) comparisons.
3. Encoders were frozen during Q3(c) linear-probe training.
4. Q3(c) representations were extracted from clean images.
5. The 0.15 percentage-point difference between the two
   1024-dimensional encoders should not be treated as significant
   without repeated-seed evaluation.
6. Q3(a) clean reconstruction and Q3(b) denoising reconstruction
   validation losses have different input-target conditions and
   should not be compared as directly equivalent measurements.
