# Kiroの仕様駆動開発から見えてきたAIコーディングとの正しい付き合い方

最終成果物は **KiroのspecモードでHTML** 化する前提で、

- 10分LT用の**スライド原稿（Markdown）**
- そのまま配布できる**Context Packテンプレ（Markdown）**
- 変換時に使える**HTMLスライド骨子（たたき台）** を用意しています。

---

## A. スライド原稿（Markdown / 10分 / 8〜10枚）

> 使い方：このままKiroに貼るか、HTML骨子（C章）へ転記して使ってください。

### S0. タイトル（0:30）

**Kiroの仕様駆動開発から見えてきたAIコーディングとの正しい付き合い方**\
副題：プロンプト力より**コンテキスト力**

**話すこと（Speaker Notes）**

- 今日の結論：AIに“行間”は読ませない。読むのは**仕様**。

---

### S1. なぜ今「コンテキストエンジニアリング」？（1:00）

- プロンプト → **コンテキスト**へ重心移動
- 再現性・保守性は**仕様の粒度**で決まる
- 仕様はチーム資産化できる

**Speaker Notes**

- 同じモデル・同じ開発者でも、**仕様の出し方**で結果が大きく変わる。

---

### S2. Kiro概要（0:45）

- **Spec-First**を前提に、**仕様→実装→検証**を一気通貫
- 仕様（テキスト）を**一次成果物**として扱う
- タスク分割・受け入れ条件・差分指示が前提

**Speaker Notes**

- Kiroは“仕様”を中心にAIと協働する作法を持つ。

---

### S3. 仕様駆動（Spec-First）の勘所（1:15）

- 先に書く：**Intent/価値**、**機能/非機能**、**制約**、**IF**、**受入条件**、**非目標**
- 行間の排除＝**曖昧語を禁止**（例："適切に"、"高速に"）
- 受入条件は**数値と例**で固定

**Speaker Notes**

- 曖昧さを潰すほど、AIの初回収束率が上がる。

---

### S4. Vibe vs ウォーターフォール → ベストミックス（1:30）

- 短い**ウォーターフォール（Spec Gate）** × 速い**アジャイル反復**
- 1サイクル：Spec更新 → 生成 → 検証 → 差分指示
- 常に**差分＋根拠**でアップデート

**Speaker Notes**

- "長い要件定義"ではなく**短い要件定義を高速で回す**。

---

### S5. ミニケース：CSVインポート（1:30）

**Before（Vibe）**

- 指示：「CSV取り込んでDBに入れて」→ 仕様漏れ・手戻り

**After（Spec-First）**

- 入力：UTF-8/1万行/ヘッダあり
- 性能：**5分以内**
- 重複：**スキップ＋**``**出力**
- 失敗：**JSONで件数と理由**

**効果**：初回で実用、以降は差分で最適化

**Speaker Notes**

- 受入条件があるだけでレビューが**Yes/No**に変わる。

---

### S6. アンチパターン（1:00）

- 「最初からコード書いて」
- 「行間を読め」
- ロング単発プロンプト（履歴・構造なし）
- 受入条件なし／非機能・**非目標**なし

**Speaker Notes**

- “忖度に頼る設計”はAI時代の生産性ボトルネック。

---

### S7. 使い回せるテンプレ（1:00）

- **Context Pack**（次章B参照）
- チェックリスト：Intent/IF/受入条件/非機能/非目標/差分

**Speaker Notes**

- 今日から**1枚**作れば効果が出る。

---

### S8. まとめ & 次アクション（0:30）

- 要点：**仕様が王／短ウォーターフォール×速アジャイル／差分駆動**
- 次アクション：次のタスクで**Context Packを1枚**作る

**Speaker Notes**

- スライド・テンプレは配布可。KiroでHTML化して実戦投入。

---

## B. Context Pack テンプレ（Markdown）

> そのままコピーして案件ごとに記入してください。**[ ]** は削除せずチェックに使えます。

```markdown
# Context Pack — [プロジェクト/機能名]

## 0. Intent（目的と価値）
- 誰の、どの課題を、なぜ今解くのか（1〜3行）

## 1. 背景・前提
- 既存システム/運用/制約の要点（簡潔に）

## 2. スコープ
- **In**：今回の対象
- **Out（非目標）**：今回やらないこと（明確に）

## 3. 機能要件（User Stories）
- As a <ロール> I want <価値> so that <成果>。
- ・・・（複数可／優先度を明記）

## 4. 非機能要件（NFR）
- 性能：例）1万レコードで**5分以内**
- 可用性・運用：例）Cron実行／再実行安全
- セキュリティ：例）PIIは保存しない
- 監視・ログ：例）JSON Linesで構造化ログ

## 5. 制約（Tech/運用）
- 言語/ランタイム：例）Python 3.11
- FW/ライブラリ：例）FastAPI / Pydantic v2
- DB/外部：例）PostgreSQL 15 / S3
- コーディング規約：例）PEP8 / 型必須

## 6. インタフェース定義（API/CLI/UI）
- API例：`POST /api/upload-csv`
  - Request（例）：`multipart/form-data`（file, dry_run）
  - Response（例）：`{ "ok": true, "inserted": 9800, "skipped": 200 }`
- エラーコード表：`400/415/422/500` …

## 7. データモデル（必要なら）
- テーブル/スキーマ/主キー/ユニーク制約

## 8. 受入条件（Acceptance Criteria）
- Given/When/Then または 箇条書きで**数値条件**を入れる
- 例：UTF-8/1万行/5分以内/重複はスキップし`skipped.csv`出力

## 9. エッジケース & 失敗時挙動
- 空行/重複/欠損/エンコーディング/タイムアウト/再実行

## 10. タスク分割（DoD付き）
- T1: ・・・（完了の定義）
- T2: ・・・

## 11. テスト項目（自動/手動）
- ユニット/統合/負荷/回帰

## 12. 指示スタイル（Kiro向け）
- **原則：差分＋根拠**（前回との差異を明記）
- 出力：コード＋テスト＋実行手順
- レスポンス言語：日本語

## 13. 変更履歴（Diff Log）
- 2025-08-19: 初版
- yyyy-mm-dd: [変更点]

## 付録：用語集/参考リンク
```

---

## C. Kiro用 HTMLスライド骨子（たたき台）

> Kiro specモードで貼り付けやすい最小構成。必要に応じてクラス名やスタイルを足してください。

```html
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Kiroの仕様駆動開発とAIコーディング</title>
  <style>
    :root { --fg:#111; --muted:#666; --line:#eee; }
    * { box-sizing: border-box; }
    body { font-family: system-ui, -apple-system, Segoe UI, Roboto, "Hiragino Kaku Gothic ProN", Meiryo, sans-serif; color:var(--fg); margin:0; }
    header { padding: 16px 56px; border-bottom:1px solid var(--line); position:sticky; top:0; background:#fff; display:flex; gap:16px; align-items:center; justify-content:space-between; }
    header h1 { font-size:18px; margin:0; font-weight:600; }
    header .meta { font-size:13px; color:var(--muted); white-space:nowrap; }
    main { display:block; }
    section { padding: 64px 56px; border-bottom:1px solid var(--line); max-width: 1080px; margin:0 auto; }
    h1, h2 { margin: 0 0 6px; line-height:1.25; }
    h1 { font-size: 40px; }
    h2 { font-size: 28px; }
    .dur { color:var(--muted); font-size:12px; margin: 0 0 12px; }
    p { margin: 8px 0 0; }
    ul { margin: 8px 0 0 20px; line-height: 1.7; }
    li { margin: 6px 0; }
    code { padding:2px 6px; border:1px solid var(--line); border-radius:6px; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 90%; }
    .muted { color:var(--muted); }
    .foot { color:var(--muted); font-size: 13px; margin-top: 20px; }
    details.notes { margin-top: 10px; }
    details.notes > summary { cursor: pointer; color: #0a7; font-weight:600; }
    figure.diagram { margin: 16px 0 0; }
    figure.diagram svg text { font-size: 14px; fill: var(--fg); }
    @media print { section { page-break-after: always; } header { position:static; } }
  </style>
</head>
<body>
  <header>
    <h1>Kiroの仕様駆動開発 × AIコーディング（10分LT）</h1>
    <div class="meta">ながやま / 2025年8月25日</div>
  </header>
  <main>
    <!-- S0 タイトル -->
    <section id="s0">
      <h1>Kiroの仕様駆動開発から見えてきたAIコーディングとの正しい付き合い方</h1>
      <div class="dur">⏱️ 0:30</div>
      <p class="muted">副題：プロンプト力より <strong>コンテキスト力</strong></p>
      <p class="muted">登壇者：ながやま　｜　2025年8月25日</p>
      <details class="notes"><summary>Speaker Notes</summary>
        今日の結論：AIに“行間”は読ませない。読むのは仕様。
      </details>
    </section>

    <!-- S1 なぜ今コンテキスト -->
    <section id="s1">
      <h2>なぜ今「コンテキストエンジニアリング」？</h2>
      <div class="dur">⏱️ 1:00</div>
      <ul>
        <li>プロンプト → <strong>コンテキスト</strong>へ重心移動</li>
        <li>再現性・保守性は <strong>仕様の粒度</strong> で決まる</li>
        <li>仕様はチーム資産化できる</li>
      </ul>
      <details class="notes"><summary>Speaker Notes</summary>
        同じモデル・同じ開発者でも、仕様の出し方で結果が大きく変わる。
      </details>
    </section>

    <!-- S2 Kiro概要 -->
    <section id="s2">
      <h2>Kiro概要</h2>
      <div class="dur">⏱️ 0:45</div>
      <ul>
        <li><strong>Spec-First</strong>で 仕様→実装→検証 を一気通貫</li>
        <li>仕様（テキスト）を <strong>一次成果物</strong> として扱う</li>
        <li>タスク分割・受入条件・差分指示が前提</li>
      </ul>
      <details class="notes"><summary>Speaker Notes</summary>
        Kiroは“仕様”を中心にAIと協働する作法を持つ。
      </details>
    </section>

    <!-- S3 仕様駆動の勘所 -->
    <section id="s3">
      <h2>仕様駆動（Spec-First）の勘所</h2>
      <div class="dur">⏱️ 1:15</div>
      <ul>
        <li>先に書く：<strong>Intent/価値</strong>、<strong>機能/非機能</strong>、<strong>制約</strong>、<strong>IF</strong>、<strong>受入条件</strong>、<strong>非目標</strong></li>
        <li>行間の排除＝<strong>曖昧語を禁止</strong>（例："適切に"、"高速に"）</li>
        <li>受入条件は<strong>数値と例</strong>で固定</li>
      </ul>
      <details class="notes"><summary>Speaker Notes</summary>
        曖昧さを潰すほど、AIの初回収束率が上がる。
      </details>
    </section>

    <!-- S4 ベストミックス -->
    <section id="s4">
      <h2>Vibe × ウォーターフォールのベストミックス</h2>
      <div class="dur">⏱️ 1:30</div>
      <ul>
        <li>短い <strong>ウォーターフォール（Spec Gate）</strong> × 速い <strong>アジャイル反復</strong></li>
        <li>1サイクル：Spec更新 → 生成 → 検証 → 差分指示</li>
        <li>常に<strong>差分＋根拠</strong>でアップデート</li>
      </ul>
      <details class="notes"><summary>Speaker Notes</summary>
        "長い要件定義"ではなく<strong>短い要件定義を高速で回す</strong>。
      </details>
    </section>

    <!-- S5 ミニケース -->
    <section id="s5">
      <h2>ミニケース：CSVインポート</h2>
      <div class="dur">⏱️ 1:30</div>
      <ul>
        <li><em>Before</em>：「CSV取り込んでDBに入れて」→ 仕様漏れ・手戻り</li>
        <li><em>After</em>：入力：UTF-8/1万行/ヘッダあり／性能：<strong>5分以内</strong></li>
        <li>重複：<strong>スキップ＋<code>skipped.csv</code>出力</strong>／失敗：<strong>JSONで件数と理由</strong></li>
        <li><strong>効果</strong>：初回で実用、以降は差分で最適化</li>
      </ul>
      <figure class="diagram" aria-label="Before/After 図">
        <svg viewBox="0 0 960 260" width="100%" height="260" role="img" aria-label="VibeからSpec-Firstへの変化">
          <!-- 左：Before -->
          <rect x="40" y="30" width="360" height="180" rx="14" ry="14" fill="#fff5f5" stroke="#f4b4b4" />
          <text x="60" y="60" font-weight="700">Before：Vibe（場当たり）</text>
          <circle cx="70" cy="90" r="4" fill="#e66" /><text x="85" y="94">単発指示（「CSV入れて」）</text>
          <circle cx="70" cy="120" r="4" fill="#e66" /><text x="85" y="124">仕様漏れ（エンコーディング/重複）</text>
          <circle cx="70" cy="150" r="4" fill="#e66" /><text x="85" y="154">手戻り多・再生成の繰り返し</text>

          <!-- 矢印 -->
          <defs>
            <marker id="arrow" markerWidth="10" markerHeight="10" refX="6" refY="3" orient="auto" markerUnits="strokeWidth">
              <path d="M0,0 L0,6 L6,3 z" fill="#55a" />
            </marker>
          </defs>
          <line x1="420" y1="120" x2="540" y2="120" stroke="#55a" stroke-width="3" marker-end="url(#arrow)" />
          <text x="458" y="105" class="muted">Spec Gate</text>

          <!-- 右：After -->
          <rect x="560" y="30" width="360" height="180" rx="14" ry="14" fill="#f5fff5" stroke="#b4e4b4" />
          <text x="580" y="60" font-weight="700">After：Spec-First（短ウォーターフォール×速アジャイル）</text>
          <circle cx="590" cy="90" r="4" fill="#2a2" /><text x="605" y="94">Context Pack（Intent/IF/NFR/非目標）</text>
          <circle cx="590" cy="120" r="4" fill="#2a2" /><text x="605" y="124">受入条件：数値＋例（1万行→5分以内）</text>
          <circle cx="590" cy="150" r="4" fill="#2a2" /><text x="605" y="154">差分指示で反復（変更点だけ伝える）</text>
        </svg>
      </figure>
      <details class="notes"><summary>Speaker Notes</summary>
        受入条件があるだけでレビューがYes/Noに変わる。
      </details>
    </section>

    <!-- S6 アンチパターン -->
    <section id="s6">
      <h2>アンチパターン</h2>
      <div class="dur">⏱️ 1:00</div>
      <ul>
        <li>「最初からコード書いて」</li>
        <li>「行間を読め」</li>
        <li>ロング単発プロンプト（履歴・構造なし）</li>
        <li>受入条件なし／非機能・<strong>非目標</strong>なし</li>
      </ul>
      <details class="notes"><summary>Speaker Notes</summary>
        忖度に頼る設計はAI時代の生産性ボトルネック。
      </details>
    </section>

    <!-- S7 テンプレ案内 -->
    <section id="s7">
      <h2>使い回せるテンプレ（Context Pack）</h2>
      <div class="dur">⏱️ 1:00</div>
      <ul>
        <li><strong>Context Pack</strong>（Intent / IF / 受入条件 / 非機能 / 非目標 / 差分）</li>
        <li><strong>チェックリスト</strong>：Intent/IF/受入条件/非機能/非目標/差分</li>
      </ul>
      <p class="foot">※ 詳細テンプレは本ドキュメントのB章（Markdown）を参照。今日から<strong>1枚</strong>作れば効果が出る。</p>
      <details class="notes"><summary>Speaker Notes</summary>
        今日から1枚作るだけでもチームの再現性が上がる。
      </details>
    </section>

    <!-- S8 まとめ/CTA -->
    <section id="s8">
      <h2>まとめ & 次アクション</h2>
      <div class="dur">⏱️ 0:30</div>
      <ul>
        <li>要点：<strong>仕様が王</strong> ／ 短ウォーターフォール × 速アジャイル ／ 差分駆動</li>
        <li>次アクション：次のタスクで<strong>Context Packを1枚</strong>作る</li>
      </ul>
      <p class="foot">スライド・テンプレは配布可。KiroでHTML化して実戦投入。／ ご清聴ありがとうございました</p>
    </section>
  </main>
</body>
</html>
```

---

## D. 付録：チェックリスト（登壇前確認）

-

---

必要に応じて、A→Cの反映（Markdown→HTML化）もここで一緒に調整できます。



---

## E. Kiro用プロンプト（HTMLスライド：キーボード操作の追加）

> このプロンプトをKiroのspecモードに貼り付けて、C章のHTMLに**キーボード操作**を実装してください。

```spec
# 目的
HTMLスライド（C章）に、キーボードでのセクション移動・ヘルプ表示・ノート開閉などの操作を追加し、登壇時の操作性を向上させる。

# 対象
- C章のHTML（`<main>`直下の`<section id="s0" ...>`〜`s8`構成）
- 既存のスタイル・構造は保持すること（破壊的変更なし）

# 要件（機能）
1. **セクション移動**
   - 次へ：`ArrowRight` / `PageDown` / `Space`（非Shift） / `J` / `L`
   - 前へ：`ArrowLeft` / `PageUp` / `Shift+Space` / `K` / `H`
   - 先頭：`Home`
   - 末尾：`End`
2. **ノート開閉**
   - `S`：全`details.notes`の一括開閉トグル（現在の状態を反転）
3. **ヘルプオーバーレイ**
   - `?`：ショートカット一覧のオーバーレイ表示／`Esc`で閉じる
4. **URLハッシュ同期**
   - 現在表示しているセクションの`id`（例：`#s3`）を`location.hash`に反映
   - 直接`#sN`でアクセスされた場合も当該セクションへスクロール
5. **アクセシビリティ**
   - 現在セクションに`aria-current="true"`を付与、画面外へ移動する前の要素には外す
   - ライブリージョン（`aria-live="polite"`）で「n/N枚目」を簡潔に読み上げ

# 非機能要件（NFR）
- 依存ライブラリ：**なし**（素のJSのみ）
- サイズ：新規JSは**2KB以下**を目安（圧縮不要）
- パフォーマンス：スクロールは`behavior: 'smooth'`、連打時は**50ms**のスロットリング
- 互換性：最新Chrome/Edge/Firefox/Safari（デスクトップ）
- 印刷：`@media print`時は挙動に影響を与えない（イベント無効）

# 実装ガイド（方針）
- `const sections = [...document.querySelectorAll('main > section')];`
- **現在インデックス**は以下のいずれかで決定：
  1) `location.hash`があれば一致する`id`のセクション
  2) なければ最初のセクション（`s0`）
- `keydown`ハンドラ：`event.target`が`input, textarea, [contenteditable]`等の場合は**無視**
- 移動関数`goTo(i)`：範囲を`0..sections.length-1`にクランプし、`scrollIntoView({behavior:'smooth'})`、`history.replaceState`でハッシュ更新、`aria-current`更新
- 現在位置のハイライト（任意）：現在セクションに`.active`クラスを付与（既存CSSを壊さない）
- ヘルプオーバーレイ：`<div id="kbd-help" hidden>`を`body`直下に追加し、ショートカット一覧を表示。`Esc`で閉じる。

# 受入条件（AC）
- [ ] `Right`で`s0→s1`、`Left`で`s1→s0`へ移動する
- [ ] `Home`で`s0`、`End`で`s8`に移動する
- [ ] ハッシュが`#s3`の状態でリロードすると`s3`が表示される
- [ ] `?`でヘルプが開き、`Esc`で閉じる
- [ ] `S`で全ノート（`details.notes`）が開閉トグルする
- [ ] 入力フォーカスが`input/textarea/contenteditable`内のとき、キー操作は発火しない
- [ ] 印刷プレビューでレイアウトが崩れない／イベントは無効

# 変更範囲
- `<body>`末尾に**スクリプト1本**、および**ヘルプ用DIV**を挿入
- `<style>`へ最小限の追加（`#kbd-help`表示/非表示、半透明背景 など）
- 既存のHTML構造・文言には手を入れない

# 注意点
- Macの`fn + ←/→`は`Home/End`に相当する場合があるが、挙動差は許容
- スクロール中に連続入力された場合、最後の入力だけを処理（スロットリング）
- 履歴は`replaceState`で**1ページ内**に留め、戻るボタンの履歴汚染を避ける

# テスト
- Chrome/Safariで手動テスト：各キー操作とノート・ヘルプ、ハッシュ同期
- `#sN`へ直接アクセスの確認（`s0`と`s8`で試す）
- 入力要素を`section`内に一時追加して無視判定を確認

# 完了の定義（DoD）
- すべてのACがグリーン
- 追加JS/CSSが**C章**のコードブロックに反映済み
- 既存の見た目・印刷に副作用なし
```

