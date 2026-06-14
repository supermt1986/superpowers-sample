# Superpowers 紹介ページ 設計書

## 目的

社内AI勉摸会で Harness & Superpowers を紹介するための、静的ランディングページを作成する。

## 対象読者

- 社内Web/API開発者（React, Node.js, Pythonなど）
- AI驅動開発に興味を持つが、まだ触れたことのない開発者

## 主な成功指標

開発者がSuperpowersを使い始めることをイメージできること

## アーキテクチャ

### 技術スタック

- 単一HTMLファイル + インラインCSS/JS
- 図解はSVG（Mermaid.js等のライブラリ不使用）
- ビルド不要、GitHub Pages直接公開可能
- レスポンシブ対応

### ページ構成

```
1. Hero Section
   - タイトル: "Superpowers × Claude Code — 開発ワークフローが変わる"
   - サブタイトル: "AI驅動開発のはじめ方"

2. 問題提起
   - 開発者のよくある悩み（アイコン付きリスト）
   - 既存開発フローの非効率ポイント（フローチャート）

3. Superpowers の解決策
   - 全体アーキテクチャ図（フローチャート）
   - 5つのコアスキル紹介
     - brainstorming: 需求厘清 → 设计
     - writing-plans: 计划作成 → 实施
     - systematic-debugging: デバッグ
     - test-driven-development: TDD支援
     - verification-before-completion: 検証
   - 各機能が開発フローのどこに入るか（フロー図）

4. 実際のユースケース（Web開発者向け）
   - ケース1: 新機能追加時の流れ
   - ケース2: デバッグ時の流れ
   - ビフォー/アfter比較（フローチャート）

5. クイックスタート
   - インストール方法（3ステップ）
   - 初期設定ポイント

6. まとめ + Next Steps
   - 次のアクションリスト
   - 参考リンク（GitHub, ドキュメント）
```

## ビジュアル方針

- 図解・フローチャート中心（質問Cの回答に基づく）
- カラーパレット: 青系ベース + アクセントカラーとしてオレンジ/イエロー
- フォント: システムフォント使用（シンプルさ重視）
- イラスト: 線画スタイルのシンプルなアイコン

## コンテンツ詳細

### Hero Section

```
[タイトル]
Superpowers × Claude Code
開発ワークフローが変わる

[サブタイトル]
AI驅動開発のはじめ方

[CTAボタン]
「 скачать试用」 → GitHubリポジトリへ
```

### 問題提起セクション

```
開発者のよくある悩み:
🚧 どこから始めたらいいかわからない
🐛 デバッグに時間がかかる
📝 ドキュメントを書くのが面倒
🔄 リファクタリングのリスクが怖い
🧪 テスト書く時間が足りない
```

### コアスキル紹介

```
brainstorming     → 需求を聞いて、的设计を描く
writing-plans     → 計画を作成して、実装に落とし込む
systematic-debugging → 体系的に問題を切り分ける
test-driven-development → テストファーストで実装
verification-before-completion → 完成前に検証
```

### ユースケース比較

```
【ケース1: 新機能追加】
Before: 要件定義 → 設計 → 実装 → レビュー... (数日〜数週間)
After: brainstormingで需求 → writing-plansで計画 → 実装 → 自動テスト... (数日以内)

【ケース2: デバッグ】
Before: ログ読んで、原因推測して、修正して、リグレッション... (数時間〜数日)
After: systematic-debuggingで体系的に、特定 → 修正 → 検証 (数十分〜数時間)
```

## 公開方法

GitHub Pages（或其他Gitホスティング）で公開）

## ファイル構成

```
/
├── index.html          # メインページ（単一HTML）
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-06-14-superpowers-intro-page-design.md
└── CLAUDE.md
```

## 次のステップ

1. writing-plansスキルで実装計画を作成
2. index.htmlの実装
3. ブラウザーで表示確認
4. GitHub Pagesにデプロイ

---

*作成日: 2026-06-14*