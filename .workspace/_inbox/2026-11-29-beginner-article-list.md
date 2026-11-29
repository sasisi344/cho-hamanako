---
created: 2026-11-29
tags:
  - inbox
  - 釣！浜名湖
---
> [!important]
> 入口ページ `/blog/guide/`（はじめての浜名湖釣りガイド）に並べる、ビギナーに該当する記事のリスト。新規記事の土台を作ったあとで、ユーザーが最終確認と調整をする。分類の付け方は `.agents/beginner-and-faq-rules.md`。
> 作業ブランチ: `feat/beginner-guide`（`edcf7c6` で A の26本に `beginner` を付けた。main に未反映）

読者: **初** = first-fishing（初めて釣りをする人）／**浜** = first-hamanako（浜名湖で釣りをするのは初めての人）
段階: choose（選ぶ）→ prepare（準備）→ safety（安全とルール）→ after（釣れたあと・前後）

## A. 分類済み（26本）

### choose
| order | 読者 | 記事 | パス |
|---|---|---|---|
| 1 | 初・浜 | 新居海釣り公園（新居弁天）の釣りポイント | `points/omote/araibenten-umiduripark` |
| 2 | 初・浜 | 家族で行きやすい釣り場7選 | `points/family-car-points` |
| 3 | 浜 | 浜名湖釣りカレンダー | `season/yearly-fishing-calendar` |
| 3 | 初 | サビキ釣り入門（アジ・サバ） | `target/aji-saba-sappa/beginner` |
| 4 | 浜 | 浜名湖でサビキ釣りを楽しもう（シーズン・ポイント） | `guide/beginner/hamanako-sabiki-best-season` |
| 4 | 初 | ちょい投げ・投げ釣り完全ガイド | `guide/method/cho-nage-fishing` |
| 5 | 初 | ハゼ釣り入門 | `target/haze/beginner` |
| 6 | 初 | キス釣り入門 | `target/kisu/beginner` |
| 7 | 初 | カサゴ・穴釣り＆探り釣り入門 | `target/mebaru-kasago/beginner` |
| 8 | 初 | ハゼクラ（ルアーでハゼ） | `target/haze/beginner/hazekura-intro` |
| 9 | 初 | サヨリ釣り入門 | `target/sayori/beginner/sayori-beginner-guide` |
| 10 | 初 | カレイ釣り入門 | `target/karei/beginner` |

### prepare
| order | 読者 | 記事 | パス |
|---|---|---|---|
| 1 | 浜 | 駐車場・トイレ完備ポイントマップ | `guide/logistics/parking-toilet-guide` |
| 2 | 初・浜 | 釣具の宅配レンタル比較 | `guide/beginner/hamanako-tackle-rental-delivery-guide` |
| 3 | 浜 | 電車で行ける釣り場4選 | `guide/beginner/hamanako-train-fishing-spots` |
| 4 | 初・浜 | 浜名湖の釣具店15選 | `guide/logistics/shops` |
| 5 | 浜 | エサの自販機ガイド | `guide/logistics/bait-vending-machines` |
| 6 | 初 | 浜名湖完全装備ガイド（タックル） | `guide/logistics/hamanako-complete-tackle-guide` |
| 7 | 初 | 冬の釣りの防寒 | `guide/logistics/winter-cold-protection-guide` |

### safety
| order | 読者 | 記事 | パス |
|---|---|---|---|
| 1 | 初・浜 | 釣り禁止エリア・漁業権・マナー（FAQ 4問あり） | `guide/beginner/hamanako-fishing-rules-and-manners` |
| 2 | 初・浜 | 毒魚・危険魚の見分け方 | `guide/beginner/hamanako-poisonous-fish-guide` |
| 3 | 初・浜 | 天気予報の使い方と釣行判断 | `guide/theory/hamanako-weather-vs-hamamatsu` |
| 4 | 初・浜 | 雨でも行ける釣り場5選 | `guide/beginner/hamanako-rainy-day-fishing` |

### after
| order | 読者 | 記事 | パス |
|---|---|---|---|
| 1 | 初 | 小アジの唐揚げレシピ | `cooking/beginner/koaji-karaage-recipe` |
| 2 | 初 | アジ・サバ・サッパの食べ方 | `target/aji-saba-sappa/cooking` |
| 1 | 浜 | 釣り×観光 完全ガイド | `travel/hamanako-kanko-hub` |

## B. 分類の候補（未分類。タグやパスに「初心者」「beginner」がある記事）

確認して、付けるなら読者・段階・order を決める。「CC の案」は目安。

| 記事 | パス | CC の案 |
|---|---|---|
| タコ入門 | `target/tako/beginner` | 初 choose。**CH-KW-10（漁期の誤り）を直してから** |
| マダコ釣り6月開幕2026 | `target/tako/season/june-tako-opening` | CH-KW-10 と同じ誤りがないか確かめてから判断 |
| GW 家族でサビキデビュー | `travel/golden-week-family-sabiki-debut` | 初 choose（家族の最初の1回） |
| 冬の浜松・浜名湖へ誘うには | `travel/hamanako-nature-rest-trip` | 初 after か choose（誘われる未経験者向け） |
| 浜名湖のサビキ釣り（秋のアジ） | `target/aji-saba-sappa/sabiki-guide` | トップからリンクしている。サビキ入門と重なるので、どちらか一方に |
| 冬は穴釣り一択 | `season/winter-anazuri-guide-2026` | 初 choose（冬の最初の1回） |
| エギング入門 | `target/eging/beginner` | 初 choose（2回目以降向き。付けるなら order 後ろ） |
| カワハギ入門 | `target/kawahagi/beginner` | 同上 |
| クロダイ釣り入門 | `target/kurodai/beginner` | 同上 |
| シーバス入門・キビレ入門・メジナ入門・ヒラメマゴチ入門 | `target/{seabass,kibire,mejina,flatfish}/beginner` | 付けない案（夜釣り・泳がせなど最初の1回には難しい） |
| メバル釣り完全ガイド | `target/mebaru-kasago/mebaru-beginner` | 付けない案（夜のルアー中心） |
| カサゴ釣り | `target/mebaru-kasago/kasago-guide` | カサゴ入門と重なる。付けない案 |
| キス釣りポイント5選・5月攻略・夏の攻略 | `target/kisu/points-top5` ほか | 付けない案（キス入門に寄せる） |
| 車横付けできる釣り場まとめ | `guide/beginner/family-car-fishing-points` | `points/family-car-points` と内容が重なる。付けない案（統合かリダイレクトを別に検討） |
| ボート釣り入門・カヤックSUP入門 | `guide/method/hamanako-boat-fishing`・`method-kayaking-intro` | 付けない案（免許・装備が要る） |
| 村櫛漁港・イオンタウン湖西・舘山寺・ポコちゃん海岸・三ヶ日駅周辺 | `points/naka/*`・`points/oku/*` | 浜 choose の候補。設備（トイレ・駐車場・柵）を見て2〜3か所に絞る |
| 網干場・レークサイドウェイ・佐久城跡 | `points/*` | 付けない案（立入範囲・急深） |
| 表浜名湖エリアガイド | `travel/omote-area-travel` | 浜 after の候補 |
| 理論系（月齢・ストラクチャー・濁り・風向きなど） | `guide/theory/*` | 付けない（「慣れてきたら」に並ぶ） |

## C. 新規の土台（`.workspace/_draft/beginner-gap/`、11本）

公開するときに `beginner` を付ける。段階は案。

| # | 仮タイトル | 読者 | 段階 |
|---|---|---|---|
| 01 | 浜名湖で初めての釣り、最初の1回はこう決める | 初・浜 | choose（order 0 か 1 で先頭に） |
| 02 | 虫エサを触らずに浜名湖で釣る方法 | 初 | choose |
| 03 | 子どもと浜名湖で釣りをする前に決めること | 初 | prepare |
| 04 | 釣れた魚、逃がす・持ち帰る・締めるの判断 | 初 | after |
| 05 | 釣りのあとの片付けと、マンションでの道具の置き方 | 初 | after |
| 06 | 根掛かり・糸絡み・お祭り、現地で慌てない対処 | 初 | safety か prepare |
| 07 | 一人・女性一人で行きやすい浜名湖の釣り場 | 初・浜 | choose |
| 08 | 釣り初心者が最初に出会う言葉 | 初 | prepare |
| 09 | 昔の釣りを再開する人へ | 浜 | prepare |
| 10 | 足腰・手指に不安があっても楽しめる釣り場 | 初・浜 | choose |
| 11 | 動画で見るだけの人へ、浜名湖の釣りはここが楽しい | 初 | choose（入口の最初の1本の候補） |

## D. FAQ を置く候補

まず A の safety と prepare の記事から。質問の元は `344ob/08_blog-master/釣！浜名湖/chohama：初心者の悩み解決（既存記事との照合）.md`。

- 置いた: `guide/beginner/hamanako-fishing-rules-and-manners`（4問）
- 次の候補: 新居弁天（借りる・駐車・トイレ）、家族で行きやすい7選（子ども・柵）、宅配レンタル（破損・返却）、毒魚（触ったら）、サビキ入門（何が要る・いつ）
