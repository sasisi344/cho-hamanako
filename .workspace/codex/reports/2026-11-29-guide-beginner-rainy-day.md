# 初心者向けガイド5本目 雨上がりの釣り場と中止の判断

- 指示と材料はチャットでのユーザー依頼と11月29日の回答
- 状態はローカル反映・検証済み

## やったこと

- `src/content/blog/guide/beginner/hamanako-rainy-day-fishing/index.mdx` を、出発前の中止判断、到着後の足元・水面・濁り、5か所の注意点、装備の順に整理した。
- 記事と同じフォルダに `cover-v2.jpg` を追加し、記事の参照を切り替えた。

| 確認 | 結果 |
|---|---|
| タイトル | 30字。検索語の浜名湖・雨の日・釣りと、雨上がりの判断を含む1案目を採用 |
| summary・冒頭 | 98字・約154字。先に足元と水面に触れ、冒頭にカードなし |
| H2 | 5個。見送り、足元・水面・濁り、初心者向け候補、残る3か所、装備 |
| H2直下と節の終わり | 各節の答えを最初に提示。次のH2の直前にカードなし |
| 本文概算 | 1,928字 → 2,551字。比較表と手順リストで整理 |
| 見出し参照 | 旧見出しへの参照は検出されなかった |
| 削ったもの | 雨天での安全の断定、屋根まで30mという目安、ボートレース施設の避難先・利用可能箇所の断定 |

1. 浜名湖で雨の日に釣りはできる？｜雨上がりの5か所と中止の目安
2. 浜名湖で雨上がりに釣りをするなら｜足元と濁りで決める5か所
3. 浜名湖の雨の日の釣り場5か所｜足元・濁りと中止の目安

## 確認と出典

- コンクリートでも滑り方が違うこと、適度な濁りと豪雨後の泥濁り、砂揚げ場・イオンタウン湖西、各釣り場の注意はユーザー回答。
- [気象庁の雷対策](https://www.jma.go.jp/jma/kishou/know/toppuu/thunder4-3.html)と[福岡管区気象台の資料](https://www.data.jma.go.jp/fukuoka/chosa/files/harerun0069.pdf)を照合し、壁のないあずまやを雷の避難先に含めなかった。
- [海上保安庁の釣り安全ガイド](https://www6.kaiho.mlit.go.jp/watersafety/fishing/01_action/)で荒天予想時の中止判断を確認した。
- 砂揚げ場の護岸、イオンタウン湖西裏手の公園と駐車場は既存の個別記事を参照。ボートレース浜名湖の個別記事は陸からのアクセスは限られると記載し、雨天記事の旧版と食い違うため、施設を避難先として扱わず、現地で入れる範囲の確認を案内した。雨上がりの初心者候補は2か所にした。
- カードIDと差分のチェックは通過。
- mainへの取り込み時に、既存の濁り解説へのリンクを雨上がりの判断の節へ移した。
- Astro build は終了コード0で296ページ生成。Viteの依存関係の事前最適化ではアクセス拒否が出た。出力HTMLで加筆内容、記事内リンク9件、出典の参照、新サムネイルと派生画像を確認した。

## 画像

| ID | 保存先 | 寸法・形式 | 手段 | 作り直し | 状態 |
|---|---|---|---|---|---|
| cover | `src/content/blog/guide/beginner/hamanako-rainy-day-fishing/cover-v2.jpg` | 1200×675 JPEG | image_gen | 0回 | 生成・目視確認済み |

## cover の生成プロンプト

```text
Use case: stylized-concept
Asset type: 16:9 editorial blog cover for Cho! Hamanako about deciding whether to fish after rain on Lake Hamana, Japan.
Scene: a broad flat concrete fishing quay just after a shower, small shallow rain puddles behind a well-defined quay edge, calm blue-green brackish water and a low distant horizon under clearing light.
Subject: a single angler's pair of practical dark fishing boots stopped well back from the wet edge, with a restrained glimpse of warm orange waterproof trousers at the top of the frame. Damp concrete texture and a small puddle are clearly visible. Depict a moment of assessing the surface before setting up, with no fishing rod deployed.
Style: vivid Japanese editorial digital illustration with sharp clean forms and subtle hand-painted texture. Teal and slate-blue water, gray concrete, warm amber-orange accent and a bright break in soft clouds.
Composition: low diagonal close view of feet and textured pavement, lake behind and beyond the edge. Keep the boots, puddle and quay edge readable within the central 80 percent, with no title area. Deliberate calm, post-rain daylight.
Text: none. No logos, extra people, storm, lightning, large waves, unsafe stance, mountains, signs, fences or invented buildings.
```
