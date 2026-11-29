# 初心者向けガイド7本目 毒魚・危険生物の見分け方と対応

- 指示と材料はチャットでのユーザー依頼と11月29日の回答
- 状態はローカル反映・検証済み

## やったこと

- `src/content/blog/guide/beginner/hamanako-poisonous-fish-guide/index.mdx` の冒頭に、サッパ・サバの釣りに見慣れない魚が交じった場合の行動を置いた。
- 魚バサミとプライヤーで外せる条件、ハリスを切る判断、魚のトゲとヒョウモンダコの傷の対応、6種類の特徴、必要な持ち物を整理した。
- 記事フォルダに新しいサムネイルを追加し、参照を切り替えた。

| 確認 | 結果 |
|---|---|
| タイトル | 34字。浜名湖・毒魚・見分け方を残し、タコを含むため危険生物とした1案目を採用 |
| summary・冒頭 | 101字・約191字。最初に魚から距離を取る行動を提示。冒頭にカードなし |
| H2 | 6個。初動、傷の対応、ゴンズイとアイゴ、ハオコゼとミノカサゴ、アカエイとヒョウモンダコ、道具 |
| H2直下と節の終わり | 各節の答えを先に提示。次のH2の直前にカードなし |
| 本文概算 | 2,803字 → 2,631字（URL、HTMLタグ、空白を除外） |
| 見出し参照 | 旧見出しへの既存の参照は検出されなかった |
| 削ったもの | 45〜60℃の温度幅、毒を絞る手順、トゲを一律に抜く案内、根拠を確認できない危険度の星評価・増加や分布の断定。6種類と必要な道具は残した |

1. 浜名湖の毒魚・危険生物6種｜見分け方と釣れたとき・刺されたときの対処
2. 浜名湖の毒魚・危険魚｜ゴンズイ・アイゴの見分け方と対処
3. 浜名湖で毒魚が釣れたら｜魚バサミとハリスを切る判断

## 確認と出典

- サッパ・サバ、慣れた人が魚バサミとプライヤーで外す、慣れない人はアイゴやゴンズイのハリスを切る判断はユーザー回答。素手でつかむ、足で押さえる、無理に身を乗り出す方法をすすめていない。
- 魚のトゲでは[日本中毒情報センター](https://www.j-poison-ic.jp/report/160831/)の45℃以下と[日本創傷外科学会](https://www.jsswc.or.jp/general/sashikizu.html)の深い異物を抜かない案内、緊急時は[厚生労働省の119番通報案内](https://kakarikata.mhlw.go.jp/kakaritsuke/urgency.html)を確認。旧版の温度の矛盾や応急処置の順序を改めた。
- ヒョウモンダコは[静岡県水産・海洋技術研究所](https://fish-exp.pref.shizuoka.jp/hamanako/6_pro/pdf_hamana/hamana557.pdf)と[京都府海洋センター](https://www.pref.kyoto.jp/kaiyo/jyouhou201606.html)に基づき、かまれたら直ちに救急を要請する案内にした。魚の温湯処置と分けた。
- 魚の特徴は既存記事に加え、[国立科学博物館](https://www.kahaku.go.jp/research/db/zoology/uodas/fish_in_focus/kiken/)、[海上保安庁](https://www6.kaiho.mlit.go.jp/watersafety/fishing/25_fish/index.html)、[福井県海浜自然センター](https://fcnc.pref.fukui.lg.jp/wakasawananimal/1040/)と照合。サムネイルは識別用の実物写真の代わりに使わない。
- 入門7本の差分チェックとTackleCard IDチェックは通過。
- Astro build は終了コード0で296ページを生成。Viteの依存関係の事前最適化ではアクセス拒否が出た。入門の全7記事の出力HTMLで新しいサムネイルのOGP参照と生成ファイルを照合。毒魚記事で変更後の応急処置、出典リンク、マナー記事へのリンクを確認した。

## 画像

| ID | 保存先 | 寸法・形式 | 手段 | 作り直し | 状態 |
|---|---|---|---|---|---|
| cover | `src/content/blog/guide/beginner/hamanako-poisonous-fish-guide/cover-v2.jpg` | 1200×675 JPEG | image_gen | 0回 | 生成・目視確認済み |

## cover の生成プロンプト

```text
Use case: stylized-concept
Asset type: wide 16:9 text-free editorial thumbnail for Cho! Hamanako, a Lake Hamana guide to recognizing venomous fish.
Subject: A single Japanese striped eel catfish (gonzui, Plotosus japonicus) swimming just below the surface near the quiet submerged concrete wall of a fishing pier. Recognizable dark chocolate-brown head and elongated eel-like body, with TWO narrow clear yellow-cream horizontal stripes on the visible side, short catfish mouth barbels and small rounded eyes. Show its first dorsal fin and visible pectoral fin, a believable fish swimming, no exaggerated stinger or threatening mouth. Keep the dark brown fish and yellow stripes highly legible in a small thumbnail.
Scene: bright clear teal brackish water in Lake Hamana, Japan. Soft surface-light rays, restrained few gold highlights, simple dark-to-teal background with one subtle suggestion of the submerged quay wall. No human, hand, touch, hook or line.
Style: crisp vivid Japanese editorial digital painting, high contrast, accurate fish silhouette and markings, dynamic low diagonal side view. Head and two stripes inside center 80% of the 16:9 frame. No reserved text field.
Text: none. No labels, symbols, brands, watermark, extra fish, swim through mountain lake scenery, injury, blood or gore.
```
