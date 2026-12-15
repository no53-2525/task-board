# CLAUDE.md

このファイルは、このリポジトリで作業する Claude Code へのガイドです。

## プロジェクト概要

- プロジェクト名: task-board
- 目的: タスクを追加・完了切り替え・削除できるタスクボードアプリ
- 技術スタック: React 19 + Vite（JavaScript / JSX）
- データ: タスクは state で管理し、変更のたびに localStorage（キー `task-board.tasks`）へ保存する。起動時にそこから読み込む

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
- 公開 URL: https://no53-2525.github.io/task-board/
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
