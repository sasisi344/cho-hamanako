# 初心者向けガイド1本目 サビキ釣りの仕上げ

- 指示と材料はチャットでのユーザー依頼と11月29日の回答
- 状態はローカル反映・検証済み

## やったこと

- `src/content/blog/guide/beginner/hamanako-sabiki-best-season/index.mdx` に、5〜6月の午前10時ごろと午後3時ごろから夕マヅメまでのプラン、T字堤の混雑による選択、タナを変えてから少し移動する手順を反映した。
- `src/content/blog/guide/beginner/hamanako-sabiki-best-season/cover-v2.jpg` を追加し、記事の cover 参照を切り替えた。

| 確認 | 結果 |
|---|---|
| タイトル | 既存の41字。本文と画像を更新する今回の範囲では既存表記を維持 |
| summary | 96字。1文目が初回の時期と行き先 |
| 冒頭 | 約158字。カードなし |
| H2 | 6個。初回プラン、季節、仕掛けと深さ、反応がないとき、釣り場3か所、片付けの順 |
| H2直下と節のつなぎ | 各H2直下でその節の答えを提示。カードで終わる節なし |
| 段落 | 短い段落、箇条書き、手順リストで整理 |
| 本文 | 約2,203字 → 2,554字（見出し込み、タグと空白を除外） |
| 削ったもの | 冒頭の重複、釣果を強調する言い回し、末尾の時期・魚種・ポイントの再掲。時期と釣り方の目安は該当節に残した |
| 見出しの変更 | 「サビキ釣りの魅力」は初回の釣行プランと定義へ。「最適なシーズン」「基本的な釣り方」「情報戦」「ポイント3選」「まとめ」はそれぞれ季節、仕掛け、釣り座、足元・敷石・車横付け、コマセの片付けへ。旧見出しへの参照は検出されなかった |

## 確認

- 元記事の時期、魚、仕掛け、釣り場の違いと、ユーザーが示した実釣上の判断を使用。T-4の潮流と竿の返却時間の確認は既存の新居弁天の個別記事に基づく。
- Astro build は終了コード0、296ページ生成。依存の事前最適化ではアクセス拒否とモジュール解決エラーが出たが、静的生成は完了した。
- 出力HTMLで加筆箇所、新サムネイルの派生画像4点、記事内リンク5件の生成先を確認した。カードIDチェックと差分チェックも通過した。

## 画像

| ID | 保存先 | 寸法・形式 | 手段 | 作り直し | 状態 |
|---|---|---|---|---|---|
| cover | `src/content/blog/guide/beginner/hamanako-sabiki-best-season/cover-v2.jpg` | 1200×675 JPEG | image_gen | 0回 | 生成・目視確認済み |

## 止めた箇所

- 新居弁天の個別記事は夏のサビキを紹介している。今回の5〜6月は筆者が初回にすすめる時期とし、浜名湖全体の季節目安や個別記事の記述は維持した。

## cover の生成プロンプト

```text
Use case: stylized-concept
Asset type: widescreen 16:9 editorial blog thumbnail for Cho! Hamanako, a beginner guide to sabiki fishing at Lake Hamana, Japan.
Scene: the edge of a simple concrete T-shaped fishing jetty with understated metal railing, inspired by Arai Benten Sea Fishing Park, beyond which is open blue-green brackish water and a low unobtrusive horizon.
Subject: one small Japanese horse mackerel (aji) being lifted from the water on a sabiki dropper as droplets arc below it, shown close in the foreground. Accurate streamlined jack profile, silver sides, dark blue-green back and forked tail. A fine fishing line and a subtle suggestion of the sabiki rig convey the method.
Style: vivid polished Japanese editorial digital illustration with crisp silhouettes, dimensional brushwork, and strong warm amber sunlight against jewel-toned teal water. An inviting late afternoon in early summer.
Composition: dynamic low diagonal angle; center the fish and action in the central 80 percent, large enough to read at thumbnail size, simple background; keep the decisive parts above and below the fish within a central 16:9 crop. Use the full canvas with no text area.
Text: none. No logos, watermark, mountains around the lake, recognizable faces, decorative frame, or extra landmarks.
```
