# Noise Histograms（日本語版）

[English](Noise-Histograms)

このページは、雑音に影響しうる変更が main に入るたびに [Noise Histogram ワークフロー](https://github.com/rysolis/torqus/actions/workflows/noise-histogram.yml)が生成しています。予測の求め方とヒストグラムの読み方は [Bootstrap Noise Bounds](Bootstrap-Noise-Bounds-ja) で説明しています。

- コミット: [`031fc18`](https://github.com/rysolis/torqus/commit/031fc184391aafe516e619bfb3e01cab05733dc0)
- パラメータ：[`noise_histogram.cpp`](https://github.com/rysolis/torqus/blob/031fc184391aafe516e619bfb3e01cab05733dc0/tools/noise_histogram/noise_histogram.cpp) の冒頭に固定した 128-bit のパラメータ
- seed: 0

![noise histogram](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.png)

ゲート出力の予測 σ：8.49×10⁻³。

| ゲート | 出力の数 | 実測 RMS | 実測の平均 | 最大 \|誤差\| |
| --- | --- | --- | --- | --- |
| AND | 100 | 3.77×10⁻³ | −1.17×10⁻³ | 1.16×10⁻² |
| OR | 100 | 3.62×10⁻³ | −9.11×10⁻⁴ | 1.07×10⁻² |
| AND-NOT | 100 | 4.17×10⁻³ | −1.93×10⁻³ | 1.02×10⁻² |
| XOR | 100 | 3.54×10⁻³ | −1.18×10⁻³ | 9.97×10⁻³ |
| **全体** | 400 | 3.78×10⁻³ | −1.30×10⁻³ | 1.16×10⁻² |

誤った bit に復号されたゲート出力：0 個。

生データ: [noise.csv](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.csv)
