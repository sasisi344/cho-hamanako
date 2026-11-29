# 初心者向けガイド4本目 電車で行ける浜名湖の釣り場

- 指示と材料はチャットでのユーザー依頼と11月29日の回答
- 状態はローカル反映・検証済み

## やったこと

- `src/content/blog/guide/beginner/hamanako-train-fishing-spots/index.mdx` を、赤鳥居も楽しむ弁天島、サビキをする新居弁天、天浜線の2か所、電車で持ち帰る準備の順に整理した。
- `cover-v2.jpg` を記事と同じフォルダに追加し、既存の画像を残して記事の参照先を切り替えた。

| 確認 | 結果 |
|---|---|
| タイトル | 28字。既存の検索語と4か所の具体性が先に分かる1案目を採用 |
| summary・冒頭 | 97字・約159字。どこを選ぶか先に示し、冒頭にカードなし |
| H2 | 6個。比較、弁天島、新居弁天、天浜線、準備、帰りの順 |
| H2直下・節の終わり | 各節の答えを最初に提示し、H2の直前にカードなし |
| 本文概算 | 3,168字 → 2,495字。短い段落と比較表で整理 |
| 見出しリンク | 旧見出しへの既存の参照なし |
| 削ったもの | 挨拶と誇張、行き先を問わず現地でエサが買えるという断定、施設の中にあると確認できなかった店舗の記述。観光、道具、帰りのマナー、4か所の案内は維持 |

1. 電車で行ける浜名湖の釣り場4選｜弁天島と新居弁天の選び方
2. 浜名湖の電車釣行4選｜駅近の弁天島とサビキの新居弁天
3. 浜名湖の釣り場に電車で行くなら｜JR・天浜線の4か所

## 確認と出典

- 弁天島の赤鳥居、新居弁天で携帯しやすい竿を使うサビキ、釣り場での声かけ、エサの持参・現地調達、帰りの魚の扱いはユーザー回答。針に生エサを付ける手間がないことと、コマセを準備する場合を分けて記述した。
- [浜松市の案内](https://www.city.hamamatsu.shizuoka.jp/maps/n-kaihin.html)に沿い、弁天島駅からの所要時間の表記は既存どおり徒歩3分。ユーザーの距離感は「駅を降りてすぐ」の表現に反映した。
- [湖西市の案内](https://www.city.kosai.shizuoka.jp/kosodate_kyoiku/kosodate/nenreibetsu/shogakusei/kosodatejoho/17785.html)に沿って、新居町駅から新居弁天までの徒歩約10分を約30分に修正し、バスの選択肢を加えた。公園内は[今切ショップ](https://www.imagireshop.com/rentarutsurigu.html)と、駅から徒歩圏の[大橋屋つり具センター](https://hamanako-kosai.jp/location/2199/)を分けた。
- 佐久米海岸の所要時間は、既存の釣り場記事の約3分に合わせた。天浜線の区間は[運行会社](https://www.tenhama.co.jp/)の案内を確認した。
- カードIDチェックと差分チェックは通過した。
- Astro build は終了コード0で296ページ生成。Viteの依存関係の事前最適化ではアクセス拒否が出た。出力HTMLで本文、記事内リンク6件、新サムネイルと派生画像を確認した。

## 画像

| ID | 保存先 | 寸法・形式 | 手段 | 作り直し | 状態 |
|---|---|---|---|---|---|
| cover | `src/content/blog/guide/beginner/hamanako-train-fishing-spots/cover-v2.jpg` | 1200×675 JPEG | image_gen | 0回 | 生成・目視確認済み |

## cover の生成プロンプト

```text
Use case: stylized-concept
Asset type: widescreen 16:9 editorial blog cover for Cho! Hamanako, a guide to reaching Lake Hamana fishing spots by train and on foot.
Scene: Bentenjima Seaside Park in Shizuoka, Japan. Lake Hamana's iconic vermilion torii stands offshore on its low sandbar across a bright broad expanse of teal brackish water, viewed from the public waterfront path. Low quiet shoreline on the horizon.
Subject: the red torii framed by the viewpoint of a single day-trip angler, on the park path on the landward side, in rear three-quarter view, with a small daypack and a short closed fishing rod sleeve. The rod sleeve and modest backpack indicate a trip on foot with light gear.
Style: vivid Japanese editorial digital illustration, crisp shapes, dimensional clean brushwork. Strong vermilion and warm sunlight against blue-green water and a clear sky, welcoming daytime.
Composition: diagonal promenade with lake behind, torii visible and prominent, all main elements within the central 80%, enough clear detail to recognize the torii at a small card size. No dedicated title space.
Text: none. No station signage, train, rails, watermark, logos, bridges, added monuments, invented buildings or mountainous terrain.
```
