# weipointotuijyuu2_drift_los_sim

`weipointotuijyuu2` のゲート生成・外乱復帰の考え方をベースに、Drift Vector LOS 追従を検証するためのシミュレーションです。

## 目的

このリポジトリは、実機コードではなく制御アルゴリズム検証用です。

主に確認すること：

- ゲート列への Drift Vector LOS 追従
- `Rgate` と `Rmin` の分離
- 横流れ・風・水流に対する外乱ベクトル補正
- Dubins 復帰ゲートとの統合
- ゲート半径倍率による制御余裕の変化

## 重要な考え方

```text
機体の物理最小旋回半径:
  Rmin

通常ゲート生成用の旋回半径:
  Rgate = Rmin × gateRadiusFactor

制御入力の物理上限:
  kappa_max = 1 / Rmin
```

つまり、通常ゲートは少し大回りに作り、外乱補正時には機体の物理限界まで曲率を使えるようにしています。

## Drift Vector LOS

通常の Integral LOS のスカラー積分値ではなく、世界座標の外乱ベクトル `drift.x, drift.y` を推定して使います。

実機では次の形を想定します。

```text
BNO08X yaw:
  船首方向

GNSS speedKmh / courseDeg:
  対地速度ベクトル

推定外乱:
  v_current = v_gps - v_body
```

このシミュレーションでは、制御の性質確認を優先するため、GNSS低速時の course 荒れや HDOP 判定などは簡略化しています。

## 使い方

`index.html` をブラウザで開きます。

まずは以下を試してください。

1. `開始` を押す
2. `流れY` を 0.6 m/s 前後で確認
3. `Rgate/Rmin` を 1.0 / 1.3 / 1.5 で比較
4. `半径倍率を比較` で結果を見る
5. `横外乱を投入` や `手動復帰` で復帰ゲートとの相性を見る

## 元リポジトリとの関係

- `weipointotuijyuu2`: ゲート生成・外乱復帰の基準版
- `weipointotuijyuu2_drift_los_sim`: Drift Vector LOS 統合検証版
