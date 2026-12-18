# Noise Histograms

[日本語版](Noise-Histograms-ja)

The [Noise Histogram workflow](https://github.com/rysolis/torqus/actions/workflows/noise-histogram.yml) generates this page each time a change that can affect the noise lands on main. How the prediction is derived and how to read the histogram is explained in [Bootstrap Noise Bounds](Bootstrap-Noise-Bounds).

- Commit: [`a832fa4`](https://github.com/rysolis/torqus/commit/a832fa48ef260f4a7ef33ec82353782ea21bf3b6)
- Parameters: the 128-bit set fixed at the top of [`noise_histogram.cpp`](https://github.com/rysolis/torqus/blob/a832fa48ef260f4a7ef33ec82353782ea21bf3b6/tools/noise_histogram/noise_histogram.cpp)
- Seed: 0

![noise histogram](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.png)

Predicted σ of a gate output: 8.49×10⁻³.

| Gate | Outputs | Measured RMS | Measured mean | Max \|error\| |
| --- | --- | --- | --- | --- |
| AND | 100 | 3.77×10⁻³ | −1.17×10⁻³ | 1.16×10⁻² |
| OR | 100 | 3.62×10⁻³ | −9.11×10⁻⁴ | 1.07×10⁻² |
| AND-NOT | 100 | 4.17×10⁻³ | −1.93×10⁻³ | 1.02×10⁻² |
| XOR | 100 | 3.54×10⁻³ | −1.18×10⁻³ | 9.97×10⁻³ |
| **All** | 400 | 3.78×10⁻³ | −1.30×10⁻³ | 1.16×10⁻² |

Gate outputs that decrypted to the wrong bit: 0.

Raw data: [noise.csv](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.csv)
