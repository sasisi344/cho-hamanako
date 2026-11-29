# 初心者向けの分類（beginner）と FAQ の決まり

2026-11-29 ユーザー決定。`/blog/guide/` を初心者向けの入口ページにし、トップページから「初めて釣りをする人」「浜名湖で釣りをするのは初めての人」を呼び込む。FAQ は各記事の末尾か、読者に注意してほしい箇所に置く。

## 1. beginner（入口ページに載せる記事の分類）

frontmatter に書くと、`/blog/guide/`（`src/pages/blog/guide/index.astro`）の該当する段階に自動で並ぶ。カテゴリ（guide・target・points など）は問わない。

```yaml
beginner:
  audience: [first-fishing, first-hamanako]  # どちらか、または両方
  step: choose      # choose / prepare / safety / after のどれか1つ
  order: 3          # 同じ段階の中の並び。小さいほど先（省略すると後ろ）
```

| audience | 読者 |
|---|---|
| `first-fishing` | 初めて釣りをする人（道具も用語も知らない） |
| `first-hamanako` | 釣りはするが、浜名湖は初めての人（場所・季節・ルール・設備を知りたい） |

| step | first-fishing での見出し | first-hamanako での見出し |
|---|---|---|
| `choose` | 釣り方と魚を選ぶ | 釣り場と季節を選ぶ |
| `prepare` | 道具を借りる・そろえる | 行き方・駐車場・エサの買い方 |
| `safety` | 身を守る準備とルール | 浜名湖のルールと危険 |
| `after` | 釣れたあと | 釣りの前後の過ごし方 |

- 付けるのは、その読者が最初の1回までに読んで役に立つ記事だけ。攻略・理論・上級の釣法には付けない（付けない guide の記事は、入口ページの下の「慣れてきたら」に並ぶ）
- 読者に影響する誤りが残っている記事には、直るまで付けない（例: `target/tako/beginner` は CH-KW-10 が終わってから）
- 新しい初心者向け記事（`.workspace/_draft/beginner-gap/` の候補）は、公開するときに付ける
- 付け外しで入口ページの並びが変わる。並びを見直すときは `order` を直す

## 2. FAQ（よくある質問）

### 書き方

質問と答えは frontmatter の `faq` に書き、本文では `<Faq>` で表示する。記事ページは `faq` 全体から FAQPage の構造化データを作る（`src/lib/jsonld.ts` の `buildFaqPageJsonLd`）。

```yaml
faq:
  - q: 道具を持っていなくても釣りができますか？
    a: できます。新居弁天海釣公園の園内の店で竿を借りられます（エサ代は別）。
    link: { text: 新居弁天海釣公園, href: /points/araibenten-umiduripark/ }
  - q: 子どもが毒のある魚を釣ったら？
    a: 素手で触らず、大人がハリスを切って逃がします。
    group: danger   # 本文の途中に置く質問
```

```mdx
import Faq from "@components/Faq.astro";

（注意してほしい節の終わり）
<Faq items={frontmatter.faq} group="danger" title="この節でよくある質問" level={3} />

（記事の末尾、まとめの前か後）
<Faq items={frontmatter.faq} />
```

- `group` のない質問は、末尾の `<Faq items={frontmatter.faq} />` にまとめて出る。`group` を付けた質問は、同じ `group` を指定した `<Faq>` の場所に出る
- 途中に置くときは `level={3}`（見出しが h3、質問が h4）。末尾は既定の h2「よくある質問」
- `link` は詳しく書いた記事。実在する slug を確かめてから書く（CLAUDE.md の厳守事項）

### 中身の決まり

- 1記事 3〜6問。本文に書いてあることの言い直しではなく、読者が検索で打ちそうな問い（「〜は要る？」「〜でも釣れる？」「子どもは何歳から？」）にする
- 答えは2文まで。最初の1文で結論を言う。続きは `link` か本文の節へ
- 答えに日付・料金・規制など変わる事実を書くときは、本文と同じく出典と確認日を knowledge に残す
- 質問の元は `344ob/08_blog-master/釣！浜名湖/chohama：初心者の悩み解決（既存記事との照合）.md` の悩みを使ってよい
- 筆者の体験を答えにしない（体験は本文に、筆者の入力があるときだけ）
- Google は 2023 年から FAQ のリッチリザルトを公的機関・医療サイトなどに限っている。この FAQ は読者と AI 検索の回答（AEO）に向けたもので、検索結果の見た目は変わらない前提で書く
