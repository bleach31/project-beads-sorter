# CAD部品一覧・印刷ガイド

2026-11-29 時点の実機採用構成です。購入品は [BOM](../hardware/BOM.md)、配線は [接続表](../hardware/wiring.md) を参照してください。採用は実機で選ばれた版を意味し、全条件での検証完了を保証するものではありません。

## 1. フィーダー

![フィーダー構成](parts/feeder/preview/final_overview.png)

<img src="https://github.com/user-attachments/assets/613c3914-9a2e-45d6-b396-9f4e79fbb9db" alt="フィーダー内部とC型ローターの断面図" width="420" />

C型ローターが回転し、ビーズを出口のチューブへ送る。

[製作・印刷ガイド](parts/feeder/README_ja.md) / [組立説明](parts/feeder/docs/assembly_ja.md)

- [本体（P1S PLA スライス済）](parts/feeder/print/01_feeder_P1S_PLA_sliced.3mf)
- [台座（P1S PLA スライス済）](parts/feeder/print/02_stand_P1S_PLA_sliced.3mf)

Cローター、V9高さ調整、V11台座。タミヤ70189（314.9:1、3V）を結束バンドで緩く保持する。

## 2. 下部仕分け機構・バスケット

![下部仕分け機構](parts/baskets/images/model-preview.png)

[製作・印刷ガイド](parts/baskets/README.md) / [組立説明](parts/baskets/ASSEMBLY.md)

採用版はv6 straight plus5。新規製作は [駆動一式プレート](parts/baskets/print/01_motion_complete_plus5_P1S.3mf) と [容器・蓋の6プレート](parts/baskets/print/containers/) を使う。交換用スロープ2個は [別プレート](parts/baskets/print/02_two_chutes_plus5_P1S.3mf)。形状・配置のみの3MFなので、ガイドに従い支持材等を設定する。

## 3. 上部排出機構

![v10ガイド位置の設計図](parts/upper-ejector/v10/preview_guide_position.png)

[採用部品・印刷ガイド](parts/upper-ejector/README.md)

| 部品 | 採用データ |
|---|---|
| 上部ベース（G4.8、W7.2） | [03_upper-base_G4p8_W7p2.3mf](parts/upper-ejector/v10/03_upper-base_G4p8_W7p2.3mf) |
| 押し出し棒（C0、厚4.5、M2長穴2.2 mm） | [11_push-rod_C0_M2-2p2.3mf](parts/upper-ejector/v10/11_push-rod_C0_M2-2p2.3mf) |
| ピニオン（一体型・圧入） | [pinion.3mf](parts/pinion/pinion.3mf) |
| 中間ベース | [middle-base.3mf](parts/middle-base/middle-base.3mf) |
| カメラマウント | [camera-mount.3mf](parts/camera-mount/camera-mount.3mf) |

上記の個別3MFにはスライサー設定が含まれない場合があります。v10の参考プレートには不採用候補も含まれます。個別のピニオン・中間ベース・カメラマウントの専用画像は未作成です。

## 旧部品・試作

[archive](parts/archive/README.md) に保存。採用版の製作には使いません。v10の比較プレート・検証資料は再現性維持のためパッケージ内に残しています。各機構の確認用アセンブリは印刷対象ではありません。
