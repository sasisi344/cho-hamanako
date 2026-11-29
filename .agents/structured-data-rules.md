# 📊 構造化データ（Frontmatter）定義ルール

このドキュメントでは、釣りポイントやガイド記事のフロントマター（YAML）で使用する構造化データの定義と運用ルールを規定します。これにより、将来的な **Astro上でのフィルタリング** や、**Streamlitを使用した地図データベース連携** を確実に実行できる基盤を維持します。

---

## 🏗️ 共通設計方針

1. **データ型の一致**: Astroの `src/content/config.ts` (Zod Schema) と完全に同期させる。
2. **SEOカニバリズム防止**: 直近の記事作成では、既存WPサイトとの競合を防ぐために必ず `noindex: false` を付与する。
3. **柔軟な真偽値管理**: 施設有無などは `true` / `false` だけでなく、"場所による" などの詳細な補足（string）も許容する仕組みとする。
10: 2. **SEOカニバリズム防止**: 直近の記事作成では、既存WPサイトとの競合を防ぐために必ず `noindex: false` を付与する。
11: 3. **真偽値（Boolean）の活用**: フィルタリングの高速化のため、施設有無などは可能な限り `true` / `false` で管理する。
4. **ユーザー体験（UX）優先**: ユーザーの検索需要が高い項目（車横付け、トイレ、ターゲット魚種など）を必須メタデータとする。

---

## 🛠️ 要素定義（Schema Detail）

### 1. 📍 Location (位置情報)
地図アプリやStreamlit連携の核となるデータ。

| プロパティ名 | 型 | 説明 | 備考 |
| :--- | :--- | :--- | :--- |
| `name` | string | スポットの正式名称 | 乙女園、新居弁天など |
| `address` | string | スポットの住所（概略可） | 静岡県浜松市... |
| `lat` | float | **緯度（任意）** | Google Mapsから取得 |
| `lng` | float | **経度（任意）** | Google Mapsから取得 |
| `googleMapUrl`| url | Google Mapsへの直リンク | 公式URLを推奨 |

### Basic Format
`https://cho-hamanako.info/[category-path]/[article-slug]/`

### SEO Strategy: URL & Breadcrumb Alignment
SEOのベストプラクティス（トピッククラスター強化）に従い、**内部サブカテゴリが存在する場合はURLにも階層を含める** ことを推奨する。これにより、URLとパンくずリスト（Breadcrumb）が完全一致し、クローラーがサイト構造を正確に理解できる。

- **Pattern A (Sub-Categoryあり)**:
    - URL: `/points/omote/otomeen/`
    - Breadcrumb: `Home > Points > Omote > Otomeen`
- **Pattern B (Sub-Categoryなし)**:
    - URL: `/news/site-renewal/`
    - Breadcrumb: `Home > News > Site Renewal`

### Rules
1. **Language**: **English Only**. 日本語URLは禁止。
2. **Case**: **Lowercase Only**.
3. **Separator**: **Hyphen (`-`)**.
4. **Hierarchical Slug**:
    - `category` がサブカテゴリ（例: `omote`）を持つ場合、URLパスは `points/omote` のように連結する。
    - 実装上は、Frontmatterの `slug` に単体スラッグ（`otomeen`）を入力し、ファイルディレクトリ構造（`src/content/blog/points/omote/otomeen/index.md`）からURLを自動生成する構成とする。
5. **Length**: 冗長な単語は省略。

### Examples
- **ポイント (Main/Sub/Post)**: `points/omote/bentenjima-park`
- **ガイド (Main/Sub/Post)**: `guide/beginner/rod-selection`
- **ニュース (Main/Post)**: `news/2026-opening-event`

### 2. 🎣 Fishing Info (釣り情報)
ターゲット選定や難易度によるフィルタリングに使用。

| プロパティ名 | 型 | 説明 | 備考 |
| :--- | :--- | :--- | :--- |
| `difficulty` | string | **難易度** | `Beginner`, `Intermediate`, `Advanced`, `Medium`, `Hard` など |
| `familyFriendly`| boolean| **ファミリー向け特化** | 安全性が高く、記事内容が家族向けなら `true` |
| `bestSeason` | array | おすすめの季節 | `["春", "夏"]` 等。<br>各季節は以下の月別おすすめ記事へのトリガーとなる。<br>・**春**: 3,4,5月<br>・**夏**: 6,7,8月<br>・**秋**: 9,10,11月<br>・**冬**: 12,1,2月 |
| `methods` | array | 推奨される釣り方 | `["サビキ釣り", "投げ釣り"]` |
| `targetFish` | array | 主なターゲット魚種 | `["アジ", "キス", "シーバス"]` |

### 3. 🚗 Facilities (施設・設備)
ユーザーの利便性に直結する、最も強力なフック要素。

| プロパティ名 | 型 | 説明 | 備考 |
| :--- | :--- | :--- | :--- |
| `parking` | bool/str | 駐車場の有無 | `true`, `false`, "有料Pあり" など |
| `parkingFee` | string | 駐車料金 | "無料"、"500円/回" など |
| `toilet` | bool/str | トイレの有無 | `true`, `false`, "公衆トイレあり" など |
| `convenienceStore`| string | コンビニの有無/距離 | "近隣に有り"、"車で5分" など |
| `nightFishing` | bool/str | 夜釣りが可能か | `true`, `false`, "禁止箇所あり" など |
| `streetLights` | bool/str | 常夜灯の有無 | `true`, `false`, "場所による" など |
| `carSide` | bool/str | **車横付け可能** | `true`, `false`, "一部可能" など |

---

## 📝 運用上の最重要ルール

1. **「車横付け (carSide)」の厳格運用**
    - ユーザー需要が非常に高いため、たとえガイド記事であっても「車横付け」について言及している場合は、メタデータに `carSide: true` を設定すること。
2. **「ファミリー向け (familyFriendly)」の基準**
    - 単に釣りができるだけでなく、「足場が良い」「柵がある」「トイレが近い」など、子供連れで安心して楽しめる条件を備えている場合に `true` とする。
3. **精密な座標入力**
    - 緯度緯度は、Streamlitでの地図プロットに直接使用されるため、可能な限り釣り座の中心点を指定する。
4. **小文字・ハイフン繋ぎの徹底 (Slug)**
    - ファイル名および `slug` パラメータは、必ず英小文字とハイフンのみで構成する。
5. **画像生成プロンプトによる「リズム」の創出**
    - 記事の可読性を高めるため、適切な位置に **画像生成プロンプト** を MDX コメント形式（`{/* ... */}`）で挿入する。詳細は `.agents/writing-style/SKILL.md` を参照。

---

## 🔄 今後の拡張計画
- **Streamlit連携**: 本ルールに基づいて蓄積されたMarkdownファイルを解析し、リアルタイムで浜名湖釣りマップを生成。
- **動的レコメンド**: `familyFriendly: true` の記事同士を自動的に「あわせて読みたい」に関連付け。

---
最終更新：2026-02-08
管理：プロジェクトリード（`CLAUDE.md`）

---

## 初心者向けの分類（beginner）と FAQ（faq）

`beginner`（入口ページ `/blog/guide/` に載せる記事の分類）と `faq`（記事のよくある質問。FAQPage の構造化データになる）の書き方は [beginner-and-faq-rules.md](beginner-and-faq-rules.md) を正とする。
