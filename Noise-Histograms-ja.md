# Noise Histograms（日本語版）

[English](Noise-Histograms)

このページは、雑音に影響しうる変更が main に入るたびに [Noise Histogram ワークフロー](https://github.com/rysolis/torqus/actions/workflows/noise-histogram.yml)が生成しています。予測の求め方とヒストグラムの読み方は [Bootstrap Noise Bounds](Bootstrap-Noise-Bounds-ja) で説明しています。

- コミット: [`e70d46b`](https://github.com/rysolis/torqus/commit/e70d46b5b081b991009e28db7972ece37ddd22b0)
- seed: 0

パラメータ（[`noise_histogram.cpp`](https://github.com/rysolis/torqus/blob/e70d46b5b081b991009e28db7972ece37ddd22b0/tools/noise_histogram/noise_histogram.cpp) の冒頭に固定）：

| Torus | Lwe n | Lwe alpha | Rlwe N | Rlwe alpha | Bg | l | KeySwitch K | t |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 32 bit | 750 | 2⁻¹⁶ | 1024 | 2⁻²³ | 32 | 4 | 8 | 4 |

![noise histogram](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.png)

ゲート出力の予測 σ：7.28×10⁻³。

| ゲート出力の数 | 実測 RMS | 実測の平均 | 最大 \|誤差\| |
| --- | --- | --- | --- |
| 400 | 3.72×10⁻³ | -2.06×10⁻⁴ | 1.19×10⁻² |

## 失敗確率

ゲートは、bootstrap する位相が余裕を外れると失敗します。「予測」は予測した出力の分散から、「実測から」は上で全ゲート出力について測った平均二乗誤差（平均のずれを含む）をその代わりに使って求めた値です。modulus switch の項はどちらも予測値です。どちらも位相の誤差をガウス分布とみなしています。

| ゲート | 余裕 | 予測の log2 p_fail | 実測から |
| --- | --- | --- | --- |
| AND / OR / AND-NOT | 1/8 | -78.4 | -159.8 |
| XOR | 1/4 | -100.0 | -294.5 |

実際の結果：400 個のゲート出力のうち、誤った bit に復号されたものは 0 個。

生データ: [noise.csv](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.csv)
