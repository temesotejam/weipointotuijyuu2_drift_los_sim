# weipointotuijyuu2_drift_los_sim

`weipointotuijyuu2` のゲート生成・外乱復帰の考え方をベースに、**Drift Vector LOS 追従**を検証するためのシミュレーションです。

## シミュレーションURL

GitHub Pages:

```text
https://temesotejam.github.io/weipointotuijyuu2_drift_los_sim/
```

ブラウザで上記URLを開くとシミュレーションを実行できます。

> GitHub Pagesは更新直後に反映待ちやキャッシュの影響で、一時的に古い挙動が残ることがあります。表示はされるのに挙動がおかしい場合は、数分待つ、または `Ctrl + F5` で強制更新してください。

---

## 目的

このリポジトリは、実機コードではなく**制御アルゴリズム検証用**です。

主に確認すること：

- ゲート列への Drift Vector LOS 追従
- `Rgate` と `Rmin` の分離
- 横流れ・風・水流に対する外乱ベクトル補正
- Dubins 復帰ゲートとの統合
- ゲート半径倍率による制御余裕の変化

---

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

```text
ゲート生成:
  Rgate を使う

制御入力の上限:
  Rmin を使う

復帰Dubins:
  Rmin を使う
```

この分離により、通常経路には制御余裕を持たせつつ、大きく外れたときには機体の旋回能力を使って復帰できます。

---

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

このシミュレーションでは、制御の性質確認を優先するため、GNSS低速時の `courseDeg` 荒れや HDOP 判定などは簡略化しています。

実機実装時には、低速時にGNSSの進行方向が荒れやすいため、以下の対策を入れる予定です。

```text
低速時:
  外乱推定を更新しない

GNSS品質が悪い時:
  更新しない

急旋回中:
  推定値は使うが、新規更新は弱める/止める

外乱ベクトル:
  5〜10秒程度のローパスで平均的な流れとして扱う
```

---

## 使い方

1. GitHub Pagesを開く

```text
https://temesotejam.github.io/weipointotuijyuu2_drift_los_sim/
```

2. `開始` を押す
3. `流れY` を 0.6 m/s 前後で確認
4. `Rgate/Rmin` を 1.0 / 1.3 / 1.5 で比較
5. `半径倍率を比較` で結果を見る
6. `横外乱を投入` や `手動復帰` で復帰ゲートとの相性を見る

おすすめの確認順：

```text
1. 自動復帰OFFで通常追従を確認
2. 流れX/Yを変えて外乱補正の効きを確認
3. Rgate/Rminを変えて制御余裕を確認
4. 自動復帰ONでDubins復帰との相性を確認
```

---

## 主な設定値

```text
ゲート半径倍率 Rgate/Rmin:
  通常ゲートをRminよりどれだけ大回りにするか

流れX / 流れY:
  一定方向の風・水流

外乱補正使用率:
  推定したdriftをどれくらい制御に使うか

推定フィルタτ:
  外乱ベクトルをどれくらい滑らかにするか

機体Rmin:
  制御入力の物理上限を決める最小旋回半径
```

---

## 元リポジトリとの関係

- `weipointotuijyuu2`: ゲート生成・外乱復帰の基準版
- `weipointotuijyuu2_drift_los_sim`: Drift Vector LOS 統合検証版

このリポジトリは、現行基準版を直接壊さずに、Drift Vector LOSとRgate/Rmin分離の効果を確認するための別リポジトリです。
