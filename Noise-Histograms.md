# Noise Histograms

[日本語版](Noise-Histograms-ja)

The [Noise Histogram workflow](https://github.com/rysolis/torqus/actions/workflows/noise-histogram.yml) generates this page each time a change that can affect the noise lands on main. How the prediction is derived and how to read the histogram is explained in [Bootstrap Noise Bounds](Bootstrap-Noise-Bounds).

- Commit: [`28392b9`](https://github.com/rysolis/torqus/commit/28392b9d4b9432fc9544324c05130c8995c25a28)
- Seed: 0

Parameters, fixed at the top of [`noise_histogram.cpp`](https://github.com/rysolis/torqus/blob/28392b9d4b9432fc9544324c05130c8995c25a28/tools/noise_histogram/noise_histogram.cpp):

| Torus | Lwe n | Lwe alpha | Rlwe N | Rlwe alpha | Bg | l | KeySwitch K | t |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 32 bit | 750 | 2⁻¹⁶ | 1024 | 2⁻²³ | 32 | 4 | 8 | 4 |

![noise histogram](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.png)

Predicted σ of a gate output: 7.28×10⁻³.

| Gate outputs | Measured RMS | Measured mean | Max \|error\| |
| --- | --- | --- | --- |
| 400 | 3.72×10⁻³ | -2.06×10⁻⁴ | 1.19×10⁻² |

## Failure probability

A gate fails when the phase it bootstraps leaves its margin. "Predicted" uses the predicted output variance; "from measurement" uses the mean square error measured over all gate outputs above (mean included) in its place, with the modulus-switch term predicted as before. Both treat the phase error as Gaussian.

| Gate | Margin | Predicted log2 p_fail | From measurement |
| --- | --- | --- | --- |
| AND / OR / AND-NOT | 1/8 | -78.4 | -159.8 |
| XOR | 1/4 | -100.0 | -294.5 |

Observed: 0 of 400 gate outputs decrypted to the wrong bit.

Raw data: [noise.csv](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.csv)
