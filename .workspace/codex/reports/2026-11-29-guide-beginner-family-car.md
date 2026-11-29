# 初心者向けガイド2本目 親子の車横付け釣行

- 指示と材料はチャットでのユーザー依頼と11月29日の回答
- 状態はローカル反映・検証済み

## やったこと

- `src/content/blog/guide/beginner/family-car-fishing-points/index.mdx` を、砂揚げ場で竿を出す前の確認、親子の短時間釣行、混雑時の乙女園へと進む構成に変更した。
- `cover-v2.jpg` を同じ記事フォルダに追加し、既存画像を残して記事の参照を切り替えた。

| 確認 | 結果 |
|---|---|
| タイトル | 既存の37字を維持 |
| summary・冒頭 | 91字・約173字。行き先の判断を先に提示し、冒頭にカードなし |
| H2 | 7個。砂揚げ場、五目釣り、魚種別、乙女園、駐車場の近い釣り場、マナー、出発前の判断 |
| H2直下・節の終わり | 各節の答えを冒頭に置き、次のH2の直前にカードを置いていない |
| 段落と本文 | 短い段落と既存の箇条書きを使用。概算2,604字 → 2,946字 |
| 削ったもの | あいさつ、重複した総括、安全を言い切る表現。既存の魚種別の狙い方と買い出し情報は維持した |
| 見出しリンク | 旧見出しへの参照は検出されなかった |

## 確認

- 7〜9月、3本針、少量の青ジャムシ、約2時間、混雑時の判断はユーザー回答。乙女園の所在地・駐車場・芝生・トイレはサイト内の乙女園記事と家族向け釣り場記事で照合。駐車台数はサイト内で表記が揃っていないため数値を追加していない。
- はしごは出発前の判断材料として使用せず、現地で竿を出す前に上がれる箇所があるか確かめる旨を書いた。特定箇所にはしごがあるとは記載していない。既存のライフジャケットと見守りの案内は消費者庁の釣り安全情報と照合した。
- `git diff --check` とカードIDチェックが通過。
- Astro build は終了コード0で296ページを生成。Viteの依存関係の事前最適化ではアクセス拒否が出た。
- 出力HTMLで加筆内容、記事リンク10件の生成先と新しいサムネイルの参照を確認した。

## 画像

| ID | 保存先 | 寸法・形式 | 手段 | 作り直し | 状態 |
|---|---|---|---|---|---|
| cover | `src/content/blog/guide/beginner/family-car-fishing-points/cover-v2.jpg` | 1200×675 JPEG | image_gen | 0回 | 生成・目視確認済み |

## cover の生成プロンプト

```text
Use case: stylized-concept
Asset type: a 16:9 no-text blog cover for Cho! Hamanako about family fishing from a car-accessible quay at Sunaageba, Lake Hamana, Japan.
Scene: flat working-port concrete quay against calm blue-green brackish water, a low distant shore and open summer sky. One parked compact Japanese car on the quay, its plain rear hatch open with a little fishing gear visible. The car and the family have generous space from the quay's edge, and no other infrastructure is added.
Subject: the single scene of a parent next to their child, both in properly fitted bright orange life jackets, getting a short fishing rod and gear ready by the rear of the parked car on the landward side. The car and family read as one uncluttered group, shown from a distance or in three-quarter rear profile.
Style: vivid, crisp Japanese editorial digital illustration, confident shapes and strong amber-orange against teal water. Sunny late summer morning. Diagonal quay and understated ripples provide motion. Important elements contained in the central 80 percent. No dedicated title space.
Text: none. No logos, legible license plate, watermarks, restroom, vending machine, ladder, fencing, bridges, mountain ranges, or invented landmarks. No child standing or sitting directly at the water's edge.
```
