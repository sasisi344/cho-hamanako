# 初心者向けガイド6本目 釣り禁止エリアとマナー

- 指示と材料はチャットでのユーザー依頼と11月29日の回答
- 状態はローカル反映・検証済み

## やったこと

- `src/content/blog/guide/beginner/hamanako-fishing-rules-and-manners/index.mdx` で、看板・柵・ロープを先に確かめ、釣りができる範囲で足場と周囲との間隔を見て釣り座を選ぶ手順を加えた。
- 「来たときよりきれいに」を筆者の判断として反映し、コマセを水で洗い流す、ゴミを持ち帰る、仕掛けが流れる方向まで見て間隔を取る行動につなげた。
- 記事フォルダに新しいサムネイルを追加し、参照を切り替えた。

| 確認 | 結果 |
|---|---|
| タイトル | 既存の36字を維持 |
| summary・冒頭 | 94字・約224字。冒頭にカードなし |
| H2 | 8個。今切口、漁業権、魚介、漁法、罰則、マナー、安全、出発前の確認 |
| H2直下と節の終わり | 各節の答えを直下に置き、次のH2の直前にカードなし |
| 本文 | URLとタグを除く概算で8,316字 → 8,672字。既存の採捕条件・漁法・安全案内と今回の現場判断を一つの記事で読める構成を保った |
| 見出し参照 | 当該記事への既存のアンカー付きリンクは検出されなかった |
| 内部リンク・商品カード | 前後のBlogCard計13件、既存の商品カード1件を維持 |

mainへの取り込み時に、main側で追加済みの関連記事への導線、弁天島の観光船への配慮、親子向けの装備と商品カード2件も引き継いだ。海水浴期間中の釣りは公園の利用案内を確認する記述に整理した。

## 確認と出典

- 看板の見方、釣り人の立ち位置の参考、足場と間隔、コマセの片付け、ゴミ拾いはユーザー回答による。
- [静岡県掲載の今切口遊漁禁止水域の協定資料](https://www.pref.shizuoka.jp/_res/projects/default_project/_page_/001/028/117/2023_24_imakireguti_kinnsisuiiki.pdf)は2ページを画像で確認した。A図の色の範囲を優先し、資料本文で確認できる船の釣り禁止を記載した。旧版の橋を起点にした距離と一律の停泊禁止は、この協定からは確認できなかった。陸は立入表示・施設ルールを別に確認する案内にした。
- [静岡県の遊漁ルール](https://www.pref.shizuoka.jp/sangyoshigoto/suisan/suisanshigen/1047550/1028113.html)と[浜名湖総合環境財団の潮干狩りの案内](https://hamanako-zaidan.or.jp/cp-bin/wordpress/rules/012_sio/)を照合。アサリ・ハマグリは2026年から当分の間という公表に合わせた。
- マダコの旧版「10月〜翌4月は禁漁」は、県の一般遊漁者向け資料で根拠を確認できなかった。本文では許容期間を断定せず、採捕条件を確認する案内に変更。[浜名湖養魚漁業協同組合の食材情報](https://www.hamanako-eel.jp/kumiai-blog/%E6%B5%9C%E5%90%8D%E6%B9%96%E6%97%AC%E3%81%AA%E9%A3%9F%E6%9D%90%E3%80%8C%E3%83%9E%E3%83%80%E3%82%B3%E3%80%8D/)に明記された5〜9月は「旬」として扱った。サイト内の既存の関連記述は本件の対象外。
- [水産庁の沿岸密漁対策資料](https://www.jfa.maff.go.jp/j/enoki/attach/pdf/mitsuryotaisaku-16.pdf)に沿って「拘禁刑」に更新した。罰金額は同資料で一致を確認。「現行犯が前提」の説明は根拠を確認できなかったため削った。
- 不法投棄は[廃棄物処理法第16条](https://laws.e-gov.go.jp/document?lawid=345AC0000000137)を確認。舞阪港内個々の閉鎖原因をゴミだけと断定する旧版の記述は改め、ゴミが釣り場に与える影響を残した。
- 差分とカードIDのチェックは通過。
- Astro build は終了コード0で296ページ生成。Viteの依存関係の事前最適化ではアクセス拒否が出た。出力HTMLで加筆、公式PDF、記事内リンク13件、新サムネイルと派生画像を確認した。

## 画像

| ID | 保存先 | 寸法・形式 | 手段 | 作り直し | 状態 |
|---|---|---|---|---|---|
| cover | `src/content/blog/guide/beginner/hamanako-fishing-rules-and-manners/cover-v2.jpg` | 1200×675 JPEG | image_gen | 1回（看板の背面が見えて行動が伝わりにくかったため） | 生成・目視確認済み |

## cover の生成プロンプト

```text
Use case: stylized-concept
Asset type: wide 16:9 editorial blog cover for Cho! Hamanako, about checking angling rules and access before entering a Lake Hamana quay.
Single scene: a Lake Hamana shore access path on dry land. An adult angler with compact zipped rod case and an orange life jacket has come to a stop to check a generic waterfront notice board next to the path. The angler is seen in side profile and is clearly reading the FRONT of the board. Camera is off to one side and sees that same FRONT face at an angle. Make the visible face an illustrated placard with a single large graphical shoreline map-like diagram of water and concrete, clean unlabelled shapes, and a red border. No typographic symbols, letters, words, numbers, punctuation, labels or arrows. No back of the board visible. Board is an illustrative prop without representing a real regulation or location.
Background: blue-green brackish water, low distant shore, neutral concrete quay and soft greenery; angle along shore, no bridge or landmark. Bright daytime.
Style: crisp vivid Japanese editorial illustration, polished dimensional brushwork, strong warm orange accents against teal water, clean shapes. Main elements inside the central 80 percent, visually legible as a small thumbnail, no dedicated text area, no watermark or logos.
```
