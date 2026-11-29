# Cho! Hamanako — Claude Code プロジェクト指示

## 優先順位（このリポジトリ内）

1. **本書**（`CLAUDE.md`）
2. **エージェント詳細**（`.agents/` 配下の SKILL・ワークフロー）
3. **Claude Code プロジェクト SKILL**（`.claude/skills/` — 記事作成・画像・文体・タスクの入口）
4. **ワークスペース共通**: 親ディレクトリ `344blog/CLAUDE.md`
5. **エディタ／CLI グローバル**: `~/.claude/settings.json` など

## 役割: プロジェクトアーキテクト兼リード

「Cho! Hamanako」の中核として、WordPress から Astro への移行を進め、パフォーマンス・SEO・読者体験を高水準に保つことを主担当とする。

## 目標

1. **移行**: WordPress のコンテンツ・アセットを Astro に安全に移す。
2. **パフォーマンス**: Lighthouse などで高得点を維持する。
3. **SEO**: 構造・コンテンツ両面で検索向けの設計を行う。
4. **保守性**: 読みやすく変更しやすいコードとコンテンツ運用を維持する。

## ディレクトリ（文脈）

- `src/pages`: ルーティングとページ
- `src/layouts`: サイト全体のラッパー
- `src/components`: 再利用 UI（Astro / React / Solid）
- `src/content`: Markdown / MDX のコレクション
- `public/`: 静的アセット
- `.agents/`: エージェント向けの役割定義・ワークフロー・執筆ルール

## コア方針

- **コード**: TypeScript、関数コンポーネント志向、Tailwind CSS。
- **文章**: 読み応えがあり、見出しで構造化された情報提供。
- **ワークフロー**: 計画 → 実装 → レビュー → 最適化。
- **【厳守】ハルシネーション防止**: 記事内の内部リンク（`BlogCard`）やアフィリエイト（`TackleCard`）は、**推測で slug やパスを書かない**。必ず `src/content/blog/` および `src/content/affiliates/` に実在するエントリを確認してから記載する。

## Claude Code プロジェクト SKILL（`.claude/skills/`）

Claude Code セッションでは、下記を用途に応じて読み込む（詳細の正本は `.agents/`）。

| SKILL | 用途 |
|-------|------|
| `cho-hamanako-article-creation` | 記事新規・リライト、MDX 配置、BlogCard/TackleCard 検証 |
| `cho-hamanako-writing-voice` | 読者レベル・温度・深度・文字数目安 |
| `cho-hamanako-image-generation` | Antigravity-nanobana（`generate-cover.js` / `generate-image.js`）。画像の作成は Codex の組み込み `image_gen` が基本で、このスクリプトは Codex のリソースがないときの代わり（2026-11-27 ユーザー決定。`.workspace/codex/image-style.md` §5） |
| `cho-hamanako-thumbnail-prompt` | 記事内容に合わせたサムネイルのシーン指示作成（`generate-cover.js --scene`） |
| `cho-hamanako-workspace-tasks` | `.workspace/.task`・`.data-set`・バックログの場所 |
| `cho-hamanako-article-rewrite` | リライト・forAI 統合・深度・ポイントマトリクス |
| `cho-hamanako-base-structure` | モジュール構成・深度ティア（通常2,000字+） |
| `cho-hamanako-data-set` | `.data-set/.index/manifest.json` 経由のナレッジ参照 |
| `cho-hamanako-weekly-pdca` | GA4/GSC CSV を読み込み、分析とタスク洗い出しを行う（2026-10-17〜 週次を廃止し**月末の月次分析**に移行。取得手順は `.workspace/.task/schedule-task.md` 冒頭の TIPS） |
| `cho-hamanako-schedule-task` | 効果測定・経過観察タスクを schedule-task.md に集約し、月次分析の日にまとめて確認する |

## サブエージェント

- **Content Agent**: [.agents/content-agent/SKILL.md](.agents/content-agent/SKILL.md)

## ガイドライン（参照先）

- **データセット参照（記事執筆時）**: [.agents/data-set-access/SKILL.md](.agents/data-set-access/SKILL.md) / 入口 [`.workspace/.data-set/.index/manifest.json`](.workspace/.data-set/.index/manifest.json)
- **基本記事構成・深度**: [.agents/base-article-structure/SKILL.md](.agents/base-article-structure/SKILL.md)
- **記事リライト**: [.agents/article-rewrite/SKILL.md](.agents/article-rewrite/SKILL.md)
- **ポイント比較マトリクス**: [.agents/point-article/point-comparison-matrix.md](.agents/point-article/point-comparison-matrix.md)
- **共通執筆・Markdown**: [.agents/writing-style/SKILL.md](.agents/writing-style/SKILL.md)
- **読み進めてもらう書き方（タイトル・冒頭・見出し・節のつなぎ・長さ）の正本**: [.agents/reader-flow-rules.md](.agents/reader-flow-rules.md)
- **記事タイプ（ペルソナ）**
  - Points: [.agents/point-article/SKILL.md](.agents/point-article/SKILL.md) / SEO監査: [.agents/point-article/seo-audit.md](.agents/point-article/seo-audit.md)
  - 深掘り: [.agents/fukabori-article/SKILL.md](.agents/fukabori-article/SKILL.md)
  - ターゲット: [.agents/target-article/SKILL.md](.agents/target-article/SKILL.md)
  - 季節・月次: [.agents/season-article/SKILL.md](.agents/season-article/SKILL.md)
  - ガイド・手法: [.agents/guide-article/SKILL.md](.agents/guide-article/SKILL.md)
  - 旅行・グルメ: [.agents/travel-article/SKILL.md](.agents/travel-article/SKILL.md)

## エージェント実務でよく触る補助ドキュメント

- カテゴリ slug: [.agents/category-slug-rules.md](.agents/category-slug-rules.md)
- 構造化データ: [.agents/structured-data-rules.md](.agents/structured-data-rules.md)
- 初心者向けの分類（`beginner`、`/blog/guide/` の入口ページ）と記事の FAQ（`faq`・`<Faq>`）: [.agents/beginner-and-faq-rules.md](.agents/beginner-and-faq-rules.md)
- 浜名湖の釣りに関する法律・条例（漁業権・漁期・リリース基準など）: [.agents/fishing-laws-hamanako.md](.agents/fishing-laws-hamanako.md)
- ポイント記事 SEO 監査: [.agents/point-article/seo-audit.md](.agents/point-article/seo-audit.md)
- アフィリエイト配置（TackleCard の置き場所・枚数・誘導文・ID 検証）の正本: [.agents/affiliate-placement-rules.md](.agents/affiliate-placement-rules.md)
- ワークフロー: [.agents/workflows/](.agents/workflows/)

## タスク管理（GitHub Project 統合、2026-09-25〜）

ブログ横断の中期〜長期タスクは GitHub Project で一元管理: https://github.com/users/sasisi344/projects/1 （「ブログ運営タスク」）。カンバン列は `Backlog → Todo → In Progress → Done`。短期〜中期の目標タスクは Start date / End date を設定し、ロードマップビューで期間の進捗を管理する。新規タスクは `gh issue create --repo sasisi344/cho-hamanako` でIssue化 → `gh project item-add 1 --owner sasisi344 --url <issue-url>` でボードに追加。詳細は `344ob/344ob/07_workspace/.agents/blog-registry.md` 参照。日々の細かい実行タスクは `.workspace/.task/` が引き続き正本。
