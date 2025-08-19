# 設計書

## 概要

HTMLスライドシステムは、既存のHTMLスライド構造（9つのセクション：s0〜s8）を画面切り替え式のモダンなスライドシステムに変更するシステムです。一度に1つのスライドのみを表示し、フェードトランジションで切り替えを行います。素のJavaScriptのみを使用し、既存の構造を破壊することなく、登壇時の操作性とビジュアル体験を向上させます。

## アーキテクチャ

### システム構成

```
HTMLスライドシステム
├── 既存HTMLスライド（保持）
│   ├── header（固定ヘッダー）
│   └── main
│       └── section#s0〜s8（9つのスライド）
├── 追加コンポーネント
│   ├── SlideNavigator（画面切り替えナビゲーション）
│   ├── TransitionManager（フェードトランジション）
│   ├── HelpOverlay（ヘルプ表示）
│   ├── URLHashManager（URL同期）
│   └── AccessibilityManager（アクセシビリティ）
├── モダンデザインシステム
│   ├── タイポグラフィ（システムフォント + 階層）
│   ├── カラーパレット（ダーク/ライトテーマ対応）
│   ├── レイアウトシステム（レスポンシブ）
│   └── アニメーション（フェードトランジション）
└── 印刷スタイル拡張
```

### データフロー

```
キーボード入力 → イベントハンドラー → SlideNavigator → TransitionManager → DOM更新 + URL更新 + アクセシビリティ更新
```

## コンポーネントと インターフェース

### 1. SlideNavigator

**責務**: スライド間の移動制御

**主要メソッド**:
- `goToSlide(index)`: 指定インデックスのスライドへ移動
- `goNext()`: 次のスライドへ移動
- `goPrevious()`: 前のスライドへ移動
- `goFirst()`: 最初のスライドへ移動
- `goLast()`: 最後のスライドへ移動

**状態管理**:
- `currentIndex`: 現在のスライドインデックス（0-8）
- `slides`: スライド要素の配列
- `isTransitioning`: トランジション中フラグ（スロットリング用）

### 2. TransitionManager

**責務**: スライド切り替えのフェードトランジション制御

**主要メソッド**:
- `fadeOut(element)`: 要素をフェードアウト
- `fadeIn(element)`: 要素をフェードイン
- `transition(fromSlide, toSlide)`: スライド間のトランジション実行

**設定**:
- `transitionDuration`: 300ms
- `easingFunction`: ease-in-out

### 3. HelpOverlay

**責務**: キーボードショートカットのヘルプ表示

**主要メソッド**:
- `show()`: ヘルプオーバーレイを表示
- `hide()`: ヘルプオーバーレイを非表示
- `toggle()`: 表示/非表示を切り替え

**DOM構造**:
```html
<div id="kbd-help" hidden>
  <div class="help-backdrop">
    <div class="help-content">
      <!-- ショートカット一覧 -->
    </div>
  </div>
</div>
```

### 4. URLHashManager

**責務**: URLハッシュとスライド位置の同期

**主要メソッド**:
- `updateHash(sectionId)`: ハッシュを更新
- `getInitialSection()`: 初期表示セクションを決定
- `handleHashChange()`: ハッシュ変更時の処理

### 5. AccessibilityManager

**責務**: アクセシビリティ属性の管理

**主要メソッド**:
- `updateAriaCurrent(currentSection)`: aria-current属性を更新
- `announceSlideChange(current, total)`: スライド変更をアナウンス

**DOM要素**:
```html
<div id="slide-announcer" aria-live="polite" class="sr-only"></div>
```

### 6. ModernDesignSystem

**責務**: モダンなビジュアルデザインの提供

**デザイントークン**:
```css
:root {
  /* カラーパレット */
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --secondary: #64748b;
  --background: #ffffff;
  --surface: #f8fafc;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --border: #e2e8f0;
  
  /* タイポグラフィ */
  --font-display: 'Inter', system-ui, sans-serif;
  --font-body: 'Inter', system-ui, sans-serif;
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;
  --text-4xl: 2.25rem;
  
  /* スペーシング */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-12: 3rem;
  --space-16: 4rem;
  
  /* シャドウ */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  
  /* ボーダーラディウス */
  --radius-sm: 0.125rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;
  --radius-xl: 0.75rem;
}
```

**レイアウトシステム**:
- フルスクリーンスライド表示
- センタリングレイアウト
- レスポンシブブレークポイント
- グリッドベースの配置

### 7. KeyboardEventHandler

**責務**: キーボードイベントの処理と振り分け

**キーマッピング**:
```javascript
const keyMappings = {
  next: ['ArrowRight', 'PageDown', 'Space', 'KeyJ', 'KeyL'],
  previous: ['ArrowLeft', 'PageUp', 'KeyK', 'KeyH'],
  first: ['Home'],
  last: ['End'],
  help: ['Slash'], // ? key
  escape: ['Escape']
};
```

## データモデル

### SlideState

```javascript
const slideState = {
  currentIndex: 0,           // 現在のスライドインデックス
  totalSlides: 9,           // 総スライド数
  isTransitioning: false,   // トランジション中フラグ
  helpVisible: false,       // ヘルプ表示状態
  lastTransitionTime: 0     // 最後のトランジション時刻（スロットリング用）
};
```

### SlideInfo

```javascript
const slideInfo = {
  id: 's0',                 // スライドID
  element: HTMLElement,     // DOM要素
  index: 0,                 // インデックス
  visible: false            // 表示状態
};
```

## エラーハンドリング

### 1. 無効なスライド指定

```javascript
function goToSlide(index) {
  // 範囲チェック
  const clampedIndex = Math.max(0, Math.min(index, slides.length - 1));
  // 処理続行
}
```

### 2. DOM要素の不存在

```javascript
function initializeSlideSystem() {
  const slides = document.querySelectorAll('main > section');
  if (slides.length === 0) {
    console.warn('No slide sections found');
    return false;
  }
  // 初期化続行
}
```

### 3. トランジション中の重複処理

```javascript
function handleNavigation(direction) {
  const now = Date.now();
  if (now - lastTransitionTime < THROTTLE_DELAY || isTransitioning) {
    return; // スロットリング
  }
  lastTransitionTime = now;
  // ナビゲーション処理
}
```

## テスト戦略

### 1. ユニットテスト

**対象**: 各コンポーネントの個別機能
- SlideNavigator: スライド移動ロジック
- TransitionManager: フェードトランジション
- URLHashManager: ハッシュ同期ロジック
- AccessibilityManager: ARIA属性更新

**テスト方法**: Jest + jsdom

### 2. 統合テスト

**対象**: コンポーネント間の連携
- キーボード入力 → スライド移動 → フェードトランジション → URL更新
- ハッシュ変更 → スライド移動
- ヘルプ表示/非表示

**テスト方法**: Playwright

### 3. アクセシビリティテスト

**対象**: スクリーンリーダー対応
- aria-current属性の正確な更新
- ライブリージョンでのアナウンス
- キーボードナビゲーションの動作

**テスト方法**: axe-core + 手動テスト

### 4. 印刷テスト

**対象**: PDF出力時の表示
- 各スライドの改ページ
- ヘッダーの位置調整
- スピーカーノートの非表示

**テスト方法**: ブラウザの印刷プレビュー + 手動確認

## 実装詳細

### CSS追加

```css
/* スライド表示システム */
main > section {
  display: none;
  opacity: 0;
  transition: opacity 300ms ease-in-out;
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  min-height: 100vh;
  padding: var(--space-16);
}

main > section.active {
  display: block;
  opacity: 1;
  position: relative;
}

/* モダンデザインシステム */
:root {
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --secondary: #64748b;
  --background: #ffffff;
  --surface: #f8fafc;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --border: #e2e8f0;
  
  --font-display: 'Inter', system-ui, sans-serif;
  --font-body: 'Inter', system-ui, sans-serif;
  
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --space-8: 2rem;
  --space-16: 4rem;
  
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --radius-lg: 0.5rem;
}

/* ヘルプオーバーレイ */
#kbd-help {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
}

#kbd-help[hidden] {
  display: none;
}

.help-backdrop {
  background: rgba(0, 0, 0, 0.8);
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.help-content {
  background: var(--background);
  padding: var(--space-8);
  border-radius: var(--radius-lg);
  max-width: 500px;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: var(--shadow-lg);
}

/* アクセシビリティ */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* 印刷時の追加スタイル */
@media print {
  main > section {
    display: block !important;
    opacity: 1 !important;
    position: static !important;
    page-break-after: always;
    page-break-inside: avoid;
  }
  
  main > section:last-child {
    page-break-after: auto;
  }
  
  #kbd-help,
  details.notes {
    display: none !important;
  }
  
  header {
    position: static !important;
  }
}
```

### JavaScript構造

```javascript
(function() {
  'use strict';
  
  // 状態管理
  const state = { /* ... */ };
  
  // DOM要素取得
  const elements = { /* ... */ };
  
  // ユーティリティ関数
  const utils = { /* ... */ };
  
  // コンポーネント
  const SlideNavigator = { /* ... */ };
  const TransitionManager = { /* ... */ };
  const HelpOverlay = { /* ... */ };
  const URLHashManager = { /* ... */ };
  const AccessibilityManager = { /* ... */ };
  
  // イベントハンドラー
  const EventHandlers = { /* ... */ };
  
  // 初期化
  function init() { /* ... */ }
  
  // DOMContentLoaded時に初期化
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
```

## パフォーマンス考慮事項

### 1. スロットリング

キーボード連打時の処理負荷軽減のため、100msのスロットリングを実装

### 2. DOM操作の最小化

- スライド要素は初期化時に一度だけ取得
- aria-current属性の更新は必要時のみ実行
- CSSトランジションを活用してJavaScriptアニメーションを回避

### 3. メモリリーク防止

- イベントリスナーの適切な管理
- 不要な参照の削除

### 4. 印刷時の最適化

- @media printでJavaScript処理を無効化
- 不要な要素の非表示化