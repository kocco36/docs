<!-- SCOPE: このガイドはHTML5 Drag and Drop APIを使ったカンバンボードのカード移動実装について説明します。ドラッグ&ドロップ機能の変更・デバッグ時に参照してください。 -->

# ドラッグ&ドロップ実装ガイド

HTML5 Drag and Drop APIを使用したカンバンカードのカラム間移動の実装パターンをまとめます。

| 項目 | 内容 |
|------|------|
| 対象API | HTML5 Drag and Drop API |
| 使用箇所 | カンバンカードのカラム間移動 |
| 関連ADR | [ADR-001](../adrs/adr-001-single-html-architecture.md), [ADR-002](../adrs/adr-002-vanilla-js.md) |

---

## API概要

### 主要イベント一覧

| イベント | 発火元 | タイミング | 主な用途 |
|----------|--------|------------|----------|
| `dragstart` | ドラッグ対象要素 | ドラッグ開始時 | `dataTransfer`にIDをセット |
| `dragover` | ドロップ先要素 | ドラッグ中・上に乗っている間 | `preventDefault()`でドロップ許可 |
| `dragenter` | ドロップ先要素 | ドラッグ対象が領域に入った時 | ハイライト表示の開始 |
| `dragleave` | ドロップ先要素 | ドラッグ対象が領域から出た時 | ハイライト表示の解除 |
| `drop` | ドロップ先要素 | ドロップ時 | `dataTransfer`からIDを取得し移動処理 |
| `dragend` | ドラッグ対象要素 | ドラッグ終了時（成否問わず） | スタイルのクリーンアップ |

### draggable属性

| 値 | 説明 |
|----|------|
| `draggable="true"` | 要素をドラッグ可能にする（カード要素に付与） |
| `draggable="false"` | デフォルト。ドラッグ不可 |

---

## 実装パターン

### パターン1: ドラッグ開始（カード側）

```javascript
card.addEventListener('dragstart', (e) => {
  e.dataTransfer.setData('text/plain', card.dataset.cardId);
  card.classList.add('dragging');
});
```

### パターン2: ドロップ受け入れ（カラム側）

```javascript
column.addEventListener('dragover', (e) => e.preventDefault());
column.addEventListener('drop', (e) => {
  const cardId = e.dataTransfer.getData('text/plain');
  moveCard(cardId, column.dataset.columnId);
});
```

---

## Do / Don't テーブル

| カテゴリ | Do（推奨） | Don't（非推奨） |
|----------|------------|-----------------|
| ドロップ許可 | `dragover`で必ず`e.preventDefault()`を呼ぶ | `preventDefault()`を省略する（ドロップが無効になる） |
| データ受け渡し | `dataTransfer.setData('text/plain', id)`でIDのみ渡す | DOMの参照やオブジェクトを直接渡そうとする |
| スタイル管理 | `dragend`でスタイルをクリーンアップする | `dragend`を実装せずスタイルが残留するのを放置する |
| ハイライト | `dragenter`/`dragleave`でフィードバックを表示する | ビジュアルフィードバックなしで実装する |
| イベント伝播 | `drop`で`e.preventDefault()`を呼ぶ | ブラウザのデフォルト動作（リンク遷移等）が発火する |

---

## When テーブル（使用シーン判断）

| シーン | 推奨アプローチ | 理由 |
|--------|----------------|------|
| カードをカラム間で移動させたい | HTML5 Drag and Drop API（本ガイドの実装） | 標準API・外部依存なし |
| タッチデバイスでも動作させたい | タッチイベント(`touchstart`/`touchmove`/`touchend`)を追加実装 | HTML5 D&D APIはモバイルで動作しない |
| 細かいアニメーション制御が必要 | `Pointer Events API`またはライブラリ検討 | D&D APIはアニメーション制御が限定的 |
| ネスト構造（カラム内カラム）が必要 | `dragenter`/`dragleave`のカウンター管理パターン | 子要素で`dragleave`が誤発火する問題を回避 |

---

## よくある問題と対処

| 問題 | 原因 | 対処 |
|------|------|------|
| ドロップが動作しない | `dragover`で`preventDefault()`が未実装 | `dragover`ハンドラに`e.preventDefault()`を追加 |
| ドラッグ中スタイルが残る | `dragend`が未実装 | `dragend`でCSSクラスを削除 |
| カラム離脱時にハイライトが消えない | 子要素の`dragleave`が親に伝播 | `dragleave`に`relatedTarget`チェックを追加 |
| `dataTransfer`からデータが取れない | `drop`イベント以外でgetを呼んでいる | `getData()`は`drop`イベント内でのみ使用する |

---

## ブラウザ対応状況

| ブラウザ | サポート |
|----------|----------|
| Chrome 4+ | 対応 |
| Firefox 3.5+ | 対応 |
| Safari 3.1+ | 対応 |
| Edge 12+ | 対応 |
| iOS Safari | 非対応（タッチイベントで代替が必要） |
| Android Chrome | 非対応（タッチイベントで代替が必要） |

---

## メンテナンス

| 項目 | 内容 |
|------|------|
| オーナー | プロジェクト開発者 |
| 最終更新 | 2026-03-22 |
| 更新タイミング | ドラッグ&ドロップ実装変更時、または動作問題発生時 |
| 関連ファイル | `/tmp/kanban-app-test/index.html`（イベントリスナー実装箇所） |
| 参考資料 | [MDN: HTML Drag and Drop API](https://developer.mozilla.org/ja/docs/Web/API/HTML_Drag_and_Drop_API) |
