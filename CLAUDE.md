# CLAUDE.md

このファイルは、このリポジトリで作業する Claude Code へのガイドです。

## プロジェクト概要

- プロジェクト名: task-board
- 目的: タスクを追加・完了切り替え・削除できるタスクボードアプリ
- データ: タスクは state で管理し、変更のたびに localStorage（キー `task-board.tasks`）へ保存する。起動時にそこから読み込む

## デプロイ先

https://no53-2525.github.io/task-board/

## 技術スタック

| 分類 | 使用技術 | バージョン |
|---|---|---|
| UI ライブラリ | React / React DOM | 19.3 |
| ビルドツール | Vite（+ @vitejs/plugin-react） | 8.4（プラグイン 6.3） |
| 言語 | JavaScript（JSX）。TypeScript は使っていない | — |
| スタイル | 素の CSS（CSS Modules や Tailwind などは使っていない） | — |
| 状態管理 | React の `useState` / `useEffect` のみ（外部ライブラリなし） | — |
| データ保存 | ブラウザの localStorage（サーバーや DB はない） | — |
| ホスティング | GitHub Pages（GitHub Actions で自動デプロイ） | — |

- モジュールは ES Modules（`package.json` の `"type": "module"`）。
- ライブラリを追加するときは、必要性をユーザーに確認してから入れる。

## コンポーネントの命名規約

いまは `App` だけだが、コンポーネントを増やすときは既存のコードに合わせて次のように書く。

- **コンポーネント名**: PascalCase（例: `App`、`TaskItem`、`TaskForm`）。
- **ファイル名**: コンポーネント名と同じにし、拡張子は `.jsx`（例: `src/TaskItem.jsx`）。1 ファイル 1 コンポーネントを基本にする。
- **定義と export**: `export default function TaskItem() { ... }` のように関数宣言で書き、default export する。クラスコンポーネントは使わない。
- **CSS ファイル**: コンポーネントと同じ名前にする（例: `TaskItem.css`）。
- **CSS クラス名**: 小文字の kebab-case（例: `add-form`、`task-list`）。状態は修飾クラスを足して表す（例: 完了済みは `task done`）。
- **イベントハンドラ**: 「動詞 + 対象」の camelCase（例: `addTask`、`toggleTask`、`deleteTask`）。props で渡すときは `onAdd`、`onToggle`、`onDelete` のように `on` で始める。
- **state**: 名詞の camelCase と、`set` + PascalCase のセッター（例: `tasks` / `setTasks`、`text` / `setText`）。真偽値は `done` のように状態を表す名前にする。
- **定数**: モジュールの先頭に UPPER_SNAKE_CASE で置く（例: `STORAGE_KEY`）。
- **localStorage のキー**: `task-board.<データ名>` の形にする（例: `task-board.tasks`）。
- **画面の文言**: 日本語で書く。アイコンだけのボタンなど文字が見えない要素には、日本語の `aria-label` を付ける。

## ディレクトリ構成

- `index.html` … エントリーの HTML
- `src/main.jsx` … React のマウント
- `src/App.jsx` … タスクボード本体（追加・完了切り替え・削除）
- `src/App.css` … スタイル（完了済みタスクは `.task.done` でグレー表示）

## 開発コマンド

```
npm install      # 依存パッケージのインストール
npm run dev      # 開発サーバー起動（http://localhost:5173）
npm run build    # 本番ビルド（dist/ に出力）
npm run preview  # ビルド結果の確認
```

テストと Lint はまだ導入していない。プッシュ前は `npm run build` が通ることを確認する。

## デプロイ（GitHub Pages）

- `main` にプッシュすると `.github/workflows/deploy.yml` がビルドして GitHub Pages に公開する。
- `vite.config.js` でビルド時の `base` を `/task-board/` にしている。リポジトリ名を変えたらここも合わせる。
- リポジトリの Settings → Pages の Source は「GitHub Actions」にしておく必要がある。

## Git 運用ルール

### コードを変更するたびに GitHub へプッシュする

- コードを変更したら、その都度コミットして GitHub にプッシュする。
- 変更をローカルにためこまず、意味のある単位ごとにすぐ `git push` する。
- プッシュの前に、動作確認（テストや Lint があれば実行）をする。失敗したままプッシュしない。

### 手順

```
git status                # 変更内容を確認する
git add <変更したファイル>  # 関係のあるファイルだけをステージする（git add -A や git add . は使わない）
git commit -m "<変更内容の要約>"
git push
```

### コミットのルール

- コミットメッセージは日本語で、何をなぜ変えたかが分かるように書く。
  - 例: `タスクの削除ボタンを追加`、`期限切れタスクの色が変わらない不具合を修正`
- 1 コミット 1 目的を基本にする。無関係な変更は分けてコミットする。
- `.env`、認証情報、秘密鍵などの秘密情報はコミットしない。必要に応じて `.gitignore` に追加する。

### 注意事項

- `git push --force`、`git reset --hard` などの破壊的な操作は、ユーザーに確認してから行う。
- プッシュが拒否された場合（リモートに新しいコミットがある場合）は、`git pull --rebase` で取り込んでから再度プッシュする。コンフリクトが起きたら内容を確認し、判断がつかないときはユーザーに相談する。
- コミット・プッシュの対象がこのプロジェクトのファイルだけであることを `git status` で確認してから実行する。
