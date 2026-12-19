# Noise Histograms（日本語版）

[English](Noise-Histograms)

このページは、雑音に影響しうる変更が main に入るたびに [Noise Histogram ワークフロー](https://github.com/rysolis/torqus/actions/workflows/noise-histogram.yml)が生成しています。予測の求め方とヒストグラムの読み方は [Bootstrap Noise Bounds](Bootstrap-Noise-Bounds-ja) で説明しています。

- コミット: [`387f2bd`](https://github.com/rysolis/torqus/commit/387f2bdab8df1104e67046e29242d06b2f966445)
- seed: 0

パラメータ（[`noise_histogram.cpp`](https://github.com/rysolis/torqus/blob/387f2bdab8df1104e67046e29242d06b2f966445/tools/noise_histogram/noise_histogram.cpp) の冒頭に固定）：

| Torus | Lwe n | Lwe alpha | Rlwe N | Rlwe alpha | Bg | l | KeySwitch K | t |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 32 bit | 630 | 2⁻¹⁵ | 1024 | 2⁻²⁵ | 16 | 7 | 2 | 11 |

![noise histogram](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.png)

ゲート出力の予測 σ：8.49×10⁻³。

| ゲート出力の数 | 実測 RMS | 実測の平均 | 最大 \|誤差\| |
| --- | --- | --- | --- |
| 400 | 3.78×10⁻³ | -1.30×10⁻³ | 1.16×10⁻² |

## 失敗確率

ゲートは、bootstrap する位相が余裕を外れると失敗します。「予測」は予測した出力の分散から、「実測から」は上で全ゲート出力について測った平均二乗誤差（平均のずれを含む）をその代わりに使って求めた値です。modulus switch の項はどちらも予測値です。どちらも位相の誤差をガウス分布とみなしています。

| ゲート | 余裕 | 予測の log2 p_fail | 実測から |
| --- | --- | --- | --- |
| AND / OR / AND-NOT | 1/8 | -65.6 | -174.5 |
| XOR | 1/4 | -77.1 | -301.3 |

実際の結果：400 個のゲート出力のうち、誤った bit に復号されたものは 0 個。

生データ: [noise.csv](https://raw.githubusercontent.com/wiki/rysolis/torqus/noise-histogram/noise.csv)
