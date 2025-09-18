# Todo App 設計書

## 概要
高機能なTodoアプリケーション。タスクの追加、編集、完了、削除機能を持つSPA。

## システム構成図

```mermaid
graph TB
    A[ユーザー] --> B[ブラウザ]
    B --> C[index.html]
    C --> D[HTML構造]
    C --> E[CSS スタイル]
    C --> F[JavaScript ロジック]
    
    D --> G[入力フォーム]
    D --> H[タスクテーブル]
    
    F --> I[タスク管理]
    F --> J[DOM操作]
    F --> K[イベント処理]
```

## アーキテクチャ図

```mermaid
graph LR
    A[プレゼンテーション層] --> B[ビジネスロジック層] --> C[データ層]
    
    A1[HTML/CSS] --> A
    A2[DOM要素] --> A
    
    B1[タスク操作] --> B
    B2[イベント処理] --> B
    B3[バリデーション] --> B
    
    C1[メモリ配列] --> C
    C2[タスクオブジェクト] --> C
```

## データ構造

```mermaid
erDiagram
    TASK {
        number id PK
        string text
        boolean completed
    }
    
    TASKS_ARRAY {
        array tasks
        number taskId
    }
    
    TASKS_ARRAY ||--o{ TASK : contains
```

## 機能フロー図

```mermaid
flowchart TD
    A[アプリ開始] --> B[初期化]
    B --> C[ユーザー入力待機]
    
    C --> D{操作選択}
    
    D -->|タスク追加| E[入力値検証]
    E --> F[タスク作成]
    F --> G[DOM更新]
    G --> C
    
    D -->|完了切替| H[ステータス変更]
    H --> I[表示更新]
    I --> C
    
    D -->|編集| J[インライン編集]
    J --> K[値保存]
    K --> L[表示更新]
    L --> C
    
    D -->|削除| M[タスク削除]
    M --> N[DOM削除]
    N --> C
```

## コンポーネント構成

```mermaid
graph TB
    A[TodoApp] --> B[InputSection]
    A --> C[TaskTable]
    
    B --> D[TaskInput]
    B --> E[AddButton]
    
    C --> F[TableHeader]
    C --> G[TaskRow]
    
    G --> H[TaskText]
    G --> I[StatusCell]
    G --> J[ActionButtons]
    
    J --> K[CompleteButton]
    J --> L[EditButton]
    J --> M[DeleteButton]
```

## 状態管理

```mermaid
stateDiagram-v2
    [*] --> 未完了
    未完了 --> 完了 : 完了ボタン
    完了 --> 未完了 : 完了ボタン
    未完了 --> 編集中 : 編集ボタン
    編集中 --> 未完了 : 保存
    完了 --> 編集中 : 編集ボタン
    編集中 --> 完了 : 保存
    未完了 --> [*] : 削除
    完了 --> [*] : 削除
    編集中 --> [*] : 削除
```

## ファイル構成

```
todo-app/
├── index.html          # メインアプリケーション
├── README.md          # プロジェクト説明
└── DESIGN.md          # 設計書
```

## 技術仕様

### フロントエンド
- **HTML5**: セマンティックマークアップ
- **CSS3**: Flexbox、グラデーション、アニメーション
- **JavaScript ES6+**: IIFE、アロー関数、DOM API

### デザインパターン
- **IIFE**: グローバル汚染防止
- **イベント駆動**: ユーザーアクション処理
- **MVC風**: 表示とロジックの分離

### セキュリティ対策
- **XSS防止**: textContentによるエスケープ
- **入力検証**: trim()による空文字チェック
- **エラーハンドリング**: try-catch文

## API仕様

### 内部関数

| 関数名 | 引数 | 戻り値 | 説明 |
|--------|------|--------|------|
| addTask() | なし | void | 新しいタスクを追加 |
| toggleComplete(id) | number | void | 完了状態を切り替え |
| editTask(id) | number | void | タスクを編集モードに |
| deleteTask(id) | number | void | タスクを削除 |
| renderNewTask(task) | object | void | 新しいタスクをDOM追加 |
| updateTaskRow(task) | object | void | タスク行を更新 |

### データモデル

```javascript
// タスクオブジェクト
{
  id: number,        // 一意識別子
  text: string,      // タスク内容
  completed: boolean // 完了状態
}
```

## 今後の拡張予定

```mermaid
mindmap
  root((拡張機能))
    データ永続化
      LocalStorage
      IndexedDB
      サーバー連携
    UI/UX改善
      ドラッグ&ドロップ
      カテゴリ分類
      検索機能
    機能追加
      期限設定
      優先度
      通知機能
```