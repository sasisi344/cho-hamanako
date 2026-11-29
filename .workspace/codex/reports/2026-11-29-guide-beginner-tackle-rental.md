# 初心者向けガイド3本目 釣具の購入とレンタル

- 指示と材料はチャットでのユーザー依頼と11月29日の回答
- 状態はローカル反映・検証済み

## やったこと

- `src/content/blog/guide/beginner/hamanako-tackle-rental-delivery-guide/index.mdx` を現地購入、当日の新居弁天、事前の宅配という選び方から読める構成にした。
- 筆者が店頭で探す目安として入門セット1組3,000円以内を記載し、水くみバケツ、軍手・手袋、季節の装備、飲み物と食事を加えた。
- 同じフォルダに `cover-v2.jpg` を作成して参照先を切り替えた。

| 確認 | 結果 |
|---|---|
| タイトル | 28字。「浜名湖」と「釣具レンタル」を前半に置き、購入も対象と分かる1案目を採用 |
| summary・冒頭 | 90字・約220字。店頭での相談を先に示し、冒頭にカードなし |
| H2 | 6個。店頭購入、現地、宅配、予約と返却、持ち物、釣り場から選ぶ順 |
| H2直下と節の終わり | 各節の答えを最初に提示し、次のH2の直前にカードなし |
| 本文概算 | 4,530字 → 2,696字。短い段落、比較表、手順リストで整理 |
| 見出しリンク | 旧見出しへの参照は検出されなかった |
| 削ったもの | 手配時期の繰り返し、確認できなかった初心者向けセットの断定、旧料金目安、既存の体験表現。判断に必要な現地料金、既存の宅配送料、手配と返却の流れは維持 |

1. 浜名湖の釣具レンタルと購入｜店頭・新居弁天・宅配の選び方
2. 浜名湖で釣具を買う？借りる？｜初心者向けの現地・宅配レンタル
3. 浜名湖の釣具はどこで用意する？｜入門セットと現地・宅配レンタル

## 出典と判断

- 購入優先、予算の目安、遠方・大人数の判断、追加の持ち物はユーザー回答。
- [今切ショップのレンタル案内](https://www.imagireshop.com/rentarutsurigu.html)で、既存の1時間のべ竿料金とエサ代を確認した（2026-11-29）。
- [キャスティングの公式レンタルストア](https://kauriru.com/casting-rental)で、既存の期間と送料、店頭受取・返却の案内を確認した（2026-11-29）。掲載されていた2,200円のセットは船釣り向けで、旧版のサビキ入門セットとその付属品は確認できなかった。入門セットを前提にする推奨は外し、商品と貸し出せる本数の確認に差し替えた。
- [FMAX公式FAQ](https://www.fishingmax-webshop.jp/pages/faq-rental)のクーラーのみという案内に合わせ、旧版の竿・リールセットの紹介と料金幅を更新した（2026-11-29）。
- 旧版で取り上げた他店の店舗別受付・取扱いは再確認していない。旧版の店名付き判断は改稿時に採用せず、店舗ごとに貸し出しと返却時間を確認する案内を残した。
- [消費者庁の釣り安全情報](https://www.caa.go.jp/policies/policy/consumer_safety/child/project_001/mail/20250725/)で手袋・ライフジャケット・日よけの注意を確認した。
- カードIDと差分のチェックは通過。Astro build は終了コード0で296ページ生成。Viteの依存関係の事前最適化ではアクセス拒否が出た。出力HTMLで本文、記事内リンク6件、出典リンク、サムネイルと派生画像の参照を確認した。

## 画像

| ID | 保存先 | 寸法・形式 | 手段 | 作り直し | 状態 |
|---|---|---|---|---|---|
| cover | `src/content/blog/guide/beginner/hamanako-tackle-rental-delivery-guide/cover-v2.jpg` | 1200×675 JPEG | image_gen | 0回 | 生成・目視確認済み |

## cover の生成プロンプト

```text
Use case: stylized-concept
Asset type: 16:9 editorial blog cover for Cho! Hamanako, for a beginner's guide comparing buying, on-site rental and delivery rental of fishing gear.
Scene: a simple clean concrete shore beside open blue-green brackish Lake Hamana, Japan, with a low soft-focus horizon. Early morning light. No specific building or landmark.
Subject: one open plain kraft parcel as the strong central hero, containing a compact telescopic fishing rod neatly packed in short segments, a small spinning reel and a transparent tackle case. A small blue water-drawing bucket sits near the box as the only supporting object. The scene reads instantly as basic fishing gear delivered for a first fishing trip.
Style: crisp vibrant Japanese editorial digital illustration, subtle textured brushwork, defined shapes and warm amber kraft contrasting against vivid teal water.
Composition: close three-quarter view, central parcel and gear fill roughly 55 percent of the frame. All important elements inside the central 80 percent, minimal background, use the whole frame without reserved text space.
Text: none. No labels, barcode, seals, signatures, logos, brands, watermarks, people, mountains, fishing boats or invented landmarks.
```
