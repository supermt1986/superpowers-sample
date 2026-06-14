# Superpowers 紹介ページ 実装計画

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 社内AIセミナー向けのSuperpowers紹介ランディングページを作成

**Architecture:** 単一HTML + インラインCSS/JS。ビルド不要、GitHub Pages直接公開可能。SVGで図解を描画。

**Tech Stack:** HTML5, CSS3 (インライン), Vanilla JavaScript, SVG

---

## ファイル構成

```
/
├── index.html          # メインページ（単一HTML、全部入り）
├── docs/superpowers/
│   ├── specs/
│   │   └── 2026-06-14-superpowers-intro-page-design.md
│   └── plans/
│       └── 2026-06-14-superpowers-intro-page.md
└── CLAUDE.md
```

---

## タスク一覧

### Task 1: index.html の基本構造とHero Section

**Files:**
- Create: `index.html`

- [ ] **Step 1: index.htmlスケルトン作成**

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Superpowers × Claude Code — 開発ワークフローが変わる</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; line-height: 1.6; color: #333; }
  </style>
</head>
<body>
  <!-- Hero Section -->
  <section id="hero">
    <h1>Superpowers × Claude Code</h1>
    <h2>開発ワークフローが変わる</h2>
    <p>AI驅動開発のはじめ方</p>
    <a href="https://github.com/obra/superpowers" class="cta-button"> скачать试用</a>
  </section>
</body>
</html>
```

- [ ] **Step 2: ブラウザーで表示確認**

Open: `index.html` in browser
Expected: Heroセクションが画面中央に表示される

- [ ] **Step 3: コミット**

```bash
git add index.html && git commit -m "feat: add hero section skeleton"
```

---

### Task 2: CSSスタイル定義（カラーパレット、レイアウト）

**Files:**
- Modify: `index.html`

- [ ] **Step 1: ベーススタイル追加**

```css
:root {
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --accent: #f59e0b;
  --accent-secondary: #fbbf24;
  --bg-light: #f8fafc;
  --bg-white: #ffffff;
  --text-dark: #1e293b;
  --text-gray: #64748b;
  --border: #e2e8f0;
}

html { scroll-behavior: smooth; }
body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; line-height: 1.6; color: var(--text-dark); }
.container { max-width: 1000px; margin: 0 auto; padding: 0 24px; }
section { padding: 80px 0; }
h1, h2, h3 { color: var(--text-dark); }
```

- [ ] **Step 2: Heroセクションのスタイル**

```css
#hero {
  background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
  color: white;
  text-align: center;
  padding: 120px 24px;
}
#hero h1 { font-size: 2.5rem; margin-bottom: 8px; }
#hero h2 { font-size: 3rem; font-weight: 700; margin-bottom: 16px; }
#hero p { font-size: 1.25rem; opacity: 0.9; margin-bottom: 32px; }
.cta-button {
  display: inline-block;
  background: var(--accent);
  color: white;
  padding: 14px 32px;
  border-radius: 8px;
  text-decoration: none;
  font-weight: 600;
  transition: transform 0.2s, background 0.2s;
}
.cta-button:hover { background: var(--accent-secondary); transform: translateY(-2px); }
```

- [ ] **Step 3:  表示確認**

Refresh: `index.html` in browser
Expected: 青グラデーション背景のHeroセクション、CTAボタンにマウスホバーで動きあり

- [ ] **Step 4: コミット**

```bash
git add index.html && git commit -m "feat: add base CSS styles and hero styling"
```

---

### Task 3: 問題提起セクション

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 問題提起セクションのHTML追加**

```html
<section id="problems">
  <div class="container">
    <h2 class="section-title">開発者のよくある悩み</h2>
    <div class="problem-grid">
      <div class="problem-item">
        <span class="problem-icon">🚧</span>
        <h3>どこから始めたらいいかわからない</h3>
      </div>
      <div class="problem-item">
        <span class="problem-icon">🐛</span>
        <h3>デバッグに時間がかかる</h3>
      </div>
      <div class="problem-item">
        <span class="problem-icon">📝</span>
        <h3>ドキュメントを書くのが面倒</h3>
      </div>
      <div class="problem-item">
        <span class="problem-icon">🔄</span>
        <h3>リファクタリングのリスクが怖い</h3>
      </div>
      <div class="problem-item">
        <span class="problem-icon">🧪</span>
        <h3>テスト書く時間が足りない</h3>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: 問題提起セクションのスタイル追加**

```css
#problems { background: var(--bg-light); }
.section-title { text-align: center; font-size: 2rem; margin-bottom: 48px; }
.problem-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 24px; }
.problem-item { background: var(--bg-white); padding: 24px; border-radius: 12px; text-align: center; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
.problem-icon { font-size: 2.5rem; display: block; margin-bottom: 12px; }
.problem-item h3 { font-size: 1rem; font-weight: 500; }
```

- [ ] **Step 3: 表示確認**

Refresh: `index.html` in browser
Expected: 5つの悩みがカード形式で表示

- [ ] **Step 4: コミット**

```bash
git add index.html && git commit -m "feat: add problems section"
```

---

### Task 4: Superpowers解決策セクション（コアスキル紹介）

**Files:**
- Modify: `index.html`

- [ ] **Step 1: 解決策セクションのHTML追加**

```html
<section id="solution">
  <div class="container">
    <h2 class="section-title">Superpowers の解決策</h2>

    <!-- アーキテクチャ図（SVG） -->
    <div class="architecture-diagram">
      <svg viewBox="0 0 800 300" xmlns="http://www.w3.org/2000/svg">
        <!--  boxes -->
        <rect x="20" y="120" width="120" height="60" rx="8" fill="#2563eb"/>
        <text x="80" y="155" text-anchor="middle" fill="white" font-size="12">需求入力</text>

        <rect x="180" y="120" width="120" height="60" rx="8" fill="#7c3aed"/>
        <text x="240" y="155" text-anchor="middle" fill="white" font-size="12">brainstorming</text>

        <rect x="340" y="120" width="120" height="60" rx="8" fill="#059669"/>
        <text x="400" y="155" text-anchor="middle" fill="white" font-size="12">writing-plans</text>

        <rect x="500" y="120" width="120" height="60" rx="8" fill="#ea580c"/>
        <text x="560" y="155" text-anchor="middle" fill="white" font-size="12">実装</text>

        <rect x="660" y="120" width="120" height="60" rx="8" fill="#dc2626"/>
        <text x="720" y="155" text-anchor="middle" fill="white" font-size="12">検証</text>

        <!-- arrows -->
        <line x1="140" y1="150" x2="180" y2="150" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrow)"/>
        <line x1="300" y1="150" x2="340" y2="150" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrow)"/>
        <line x1="460" y1="150" x2="500" y2="150" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrow)"/>
        <line x1="620" y1="150" x2="660" y2="150" stroke="#94a3b8" stroke-width="2" marker-end="url(#arrow)"/>

        <!-- arrow marker definition -->
        <defs>
          <marker id="arrow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
            <path d="M0,0 L0,6 L9,3 z" fill="#94a3b8"/>
          </marker>
        </defs>
      </svg>
    </div>

    <!-- コアスキルカード -->
    <div class="skill-cards">
      <div class="skill-card">
        <h3>brainstorming</h3>
        <p>需求を聞いて、的设计を描く</p>
      </div>
      <div class="skill-card">
        <h3>writing-plans</h3>
        <p>計画を作成して、実装に落とし込む</p>
      </div>
      <div class="skill-card">
        <h3>systematic-debugging</h3>
        <p>体系的に問題を切り分ける</p>
      </div>
      <div class="skill-card">
        <h3>test-driven-development</h3>
        <p>テストファーストで実装</p>
      </div>
      <div class="skill-card">
        <h3>verification-before-completion</h3>
        <p>完成前に検証</p>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: 解決策セクションのスタイル追加**

```css
#solution { background: var(--bg-white); }
.architecture-diagram { margin-bottom: 48px; text-align: center; }
.architecture-diagram svg { max-width: 100%; height: auto; }
.skill-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 16px; }
.skill-card { background: var(--bg-light); padding: 20px; border-radius: 8px; border-left: 4px solid var(--primary); }
.skill-card h3 { font-size: 0.95rem; margin-bottom: 8px; color: var(--primary); }
.skill-card p { font-size: 0.875rem; color: var(--text-gray); }
```

- [ ] **Step 3: 表示確認**

Refresh: `index.html` in browser
Expected: フロー図と5つのスキルカードが表示

- [ ] **Step 4: コミット**

```bash
git add index.html && git commit -m "feat: add solution section with architecture diagram and skill cards"
```

---

### Task 5: ユースケース比較セクション

**Files:**
- Modify: `index.html`

- [ ] **Step 1: ユースケースセクションのHTML追加**

```html
<section id="usecases">
  <div class="container">
    <h2 class="section-title">実際のユースケース</h2>

    <div class="usecase">
      <h3>ケース1: 新機能追加</h3>
      <div class="comparison">
        <div class="before">
          <h4>Before</h4>
          <p>要件定義 → 設計 → 実装 → レビュー...<br><span class="time">数日〜数週間</span></p>
        </div>
        <div class="arrow">→</div>
        <div class="after">
          <h4>After</h4>
          <p>brainstormingで需求 → writing-plansで計画 → 実装 → 自動テスト...<br><span class="time">数日以内</span></p>
        </div>
      </div>
    </div>

    <div class="usecase">
      <h3>ケース2: デバッグ</h3>
      <div class="comparison">
        <div class="before">
          <h4>Before</h4>
          <p>ログ読んで、原因推測して、修正して、リグレッション...<br><span class="time">数時間〜数日</span></p>
        </div>
        <div class="arrow">→</div>
        <div class="after">
          <h4>After</h4>
          <p>systematic-debuggingで体系的に、特定 → 修正 → 検証<br><span class="time">数十分〜数時間</span></p>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: ユースケースセクションのスタイル追加**

```css
#usecases { background: var(--bg-light); }
.usecase { margin-bottom: 48px; }
.usecase h3 { font-size: 1.25rem; margin-bottom: 16px; }
.comparison { display: flex; align-items: center; gap: 24px; flex-wrap: wrap; }
.before, .after { flex: 1; min-width: 250px; padding: 20px; border-radius: 8px; }
.before { background: #fef2f2; border-left: 4px solid #dc2626; }
.after { background: #f0fdf4; border-left: 4px solid #16a34a; }
.comparison h4 { font-size: 0.875rem; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 8px; }
.comparison p { font-size: 0.95rem; }
.comparison .time { display: block; margin-top: 8px; font-size: 0.8rem; color: var(--text-gray); font-style: italic; }
.arrow { font-size: 2rem; color: var(--text-gray); }
```

- [ ] **Step 3: 表示確認**

Refresh: `index.html` in browser
Expected: 2つのユースケースがビフォー/アfter比較で表示

- [ ] **Step 4: コミット**

```bash
git add index.html && git commit -m "feat: add use cases comparison section"
```

---

### Task 6: クイックスタートセクション

**Files:**
- Modify: `index.html`

- [ ] **Step 1: クイックスタートセクションのHTML追加**

```html
<section id="quickstart">
  <div class="container">
    <h2 class="section-title">クイックスタート</h2>

    <div class="steps">
      <div class="step">
        <div class="step-number">1</div>
        <div class="step-content">
          <h3>Claude Code をインストール</h3>
          <p>Mac: <code>brew install claude-code</code><br>
          Linux: <code>curl -1sLF 'https://claude.com/install.sh' | bash</code></p>
        </div>
      </div>
      <div class="step">
        <div class="step-number">2</div>
        <div class="step-content">
          <h3>Superpowers をクローン</h3>
          <p><code>git clone https://github.com/obra/superpowers.git</code></p>
        </div>
      </div>
      <div class="step">
        <div class="step-number">3</div>
        <div class="step-content">
          <h3>設定ファイルを配置</h3>
          <p><code>cp superpowers/example.settings.json ~/.claude/settings.json</code></p>
        </div>
      </div>
    </div>
  </div>
</section>
```

- [ ] **Step 2: クイックスタートセクションのスタイル追加**

```css
#quickstart { background: var(--bg-white); }
.steps { max-width: 600px; margin: 0 auto; }
.step { display: flex; gap: 20px; margin-bottom: 24px; }
.step-number { width: 40px; height: 40px; background: var(--primary); color: white; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; flex-shrink: 0; }
.step-content h3 { font-size: 1.1rem; margin-bottom: 8px; }
.step-content p { color: var(--text-gray); }
.step-content code { background: var(--bg-light); padding: 2px 6px; border-radius: 4px; font-size: 0.875rem; }
```

- [ ] **Step 3: 表示確認**

Refresh: `index.html` in browser
Expected: 3ステップのクイックスタートガイドが表示

- [ ] **Step 4: コミット**

```bash
git add index.html && git commit -m "feat: add quickstart section"
```

---

### Task 7: まとめ・Next Stepsセクションとフッター

**Files:**
- Modify: `index.html`

- [ ] **Step 1: まとめセクションとフッターのHTML追加**

```html
<section id="summary">
  <div class="container">
    <h2 class="section-title">まとめ</h2>
    <div class="summary-content">
      <p>Superpowers は、AI驅動開発のためのスキルフレームワークです。</p>
      <p>brainstorming → writing-plans → systematic-debugging → verification-before-completion...</p>
      <p>これらのスキルを組み合わせることで、開発ワークフローが大幅に改善されます。</p>

      <h3>次のアクション</h3>
      <ul class="next-steps">
        <li><a href="https://github.com/obra/superpowers">GitHub で Superpowers をチェック</a></li>
        <li><a href="https://docs.anthropic.com/claude-code">Claude Code ドキュメントを読む</a></li>
        <li>今日のセミナーで学んだことを試してみる</li>
      </ul>
    </div>
  </div>
</section>

<footer>
  <div class="container">
    <p>&copy; 2026 Superpowers 紹介ページ | 社内AIセミナー用</p>
  </div>
</footer>
```

- [ ] **Step 2: まとめセクションとフッターのスタイル追加**

```css
#summary { background: var(--primary); color: white; }
#summary .section-title { color: white; }
.summary-content { max-width: 600px; margin: 0 auto; text-align: center; }
.summary-content p { margin-bottom: 16px; font-size: 1.1rem; }
.summary-content h3 { margin-top: 32px; margin-bottom: 16px; font-size: 1.25rem; }
.next-steps { list-style: none; text-align: left; display: inline-block; }
.next-steps li { margin-bottom: 12px; padding-left: 24px; position: relative; }
.next-steps li::before { content: "→"; position: absolute; left: 0; }
.next-steps a { color: var(--accent-secondary); }
footer { background: var(--text-dark); color: white; text-align: center; padding: 24px 0; font-size: 0.875rem; }
```

- [ ] **Step 3: 表示確認**

Refresh: `index.html` in browser
Expected: まとめセクション（青背景）とフッターが表示

- [ ] **Step 4: コミット**

```bash
git add index.html && git commit -m "feat: add summary section and footer"
```

---

### Task 8: 最終確認・レスポンシブ対応

**Files:**
- Modify: `index.html`

- [ ] **Step 1: レスポンシブスタイル追加**

```css
@media (max-width: 768px) {
  #hero h1 { font-size: 1.75rem; }
  #hero h2 { font-size: 2rem; }
  section { padding: 60px 0; }
  .problem-grid { grid-template-columns: 1fr; }
  .comparison { flex-direction: column; }
  .arrow { transform: rotate(90deg); }
}
```

- [ ] **Step 2: 最終表示確認（モバイルサイズ）**

Test: Resize browser to 375px width
Expected: レイアウト崩れなし、 요소が適切に表示

- [ ] **Step 3: 全セクションの最終確認**

Check each section:
- [ ] Hero — タイトル、 CTAボタン表示
- [ ] Problems — 5つの悩みカード
- [ ] Solution — フロー図、5つのスキルカード
- [ ] Use Cases — 2つのユースケース比較
- [ ] Quickstart — 3ステップ
- [ ] Summary — まとめ、リンク
- [ ] Footer — コピーライト

- [ ] **Step 4: 最终コミット**

```bash
git add index.html && git commit -m "feat: add responsive styles and final polish"
```

---

## セルフレビュー結果

| 設計項目 | カバレッジ |
|---------|----------|
| Hero Section | ✅ Task 1 |
| 問題提起 | ✅ Task 3 |
| 解決策（アーキテクチャ図 + スキル紹介） | ✅ Task 4 |
| ユースケース比較 | ✅ Task 5 |
| クイックスタート | ✅ Task 6 |
| まとめ + Next Steps | ✅ Task 7 |
| レスポンシブ対応 | ✅ Task 8 |
| SVG図解 | ✅ Task 4 |
| カラーパレット（青 + オレンジアクセント） | ✅ Task 2 |

---

## 実行方法

**Plan complete and saved to `docs/superpowers/plans/2026-06-14-superpowers-intro-page.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - 各タスクを独立したサブエージェントに託し、タスク間でレビュー

**2. Inline Execution** - このセッションでタスクを逐次実行

**どのアプローチにしますか？**