# Rails + Docker + MySQL 開発環境セットアップ手順

## 前提条件
- Docker Desktopがインストールされていること（Windows/Mac/Linux対応）
- このリポジトリをローカルにクローン済みであること

## 初回セットアップ手順

### 1. Dockerイメージのビルド
アプリケーションの依存関係（Ruby, Gem, Node.js, MySQLクライアント等）を含んだDockerイメージを作成します。

```
docker compose build
```

### 2. データベースの作成
MySQLコンテナが起動し、Railsから開発用・テスト用DBを作成します。

```
docker compose run -e RAILS_ENV=development web bin/rails db:create
```
- 既にDBが存在する場合は「already exists」と表示されます。
- DB接続エラーが出る場合は、`docker compose up -d db` でDBコンテナを先に起動し、数秒待ってから再実行してください。

### 3. サーバーの起動
RailsサーバーとMySQLが連携した状態で起動します。

```
docker compose up
```
- サーバーをバックグラウンドで起動したい場合は `-d` オプションを付けてください。
- 停止は `Ctrl+C` または `docker compose down` で行えます。

### 4. ブラウザでアクセス

```
http://localhost:3000
```
- 初期画面が表示されればセットアップ成功です。

## よくあるトラブルと対処法
- **MySQLに接続できない場合**
  - `config/database.yml` の `host: db`、`username: root`、`password: password` が `docker-compose.yml` の `db` サービスと一致しているか確認してください。
  - DBコンテナの起動が遅い場合は、`docker compose up -d db` でDBのみ先に起動し、数秒待ってから `db:create` を実行してください。
- **production環境で起動したい場合**
  - `config/master.key` を用意し、`SECRET_KEY_BASE` を環境変数で渡す必要があります。

## 補足
- DB接続情報は `config/database.yml` で管理しています。
- MySQLのユーザーやパスワードは `docker-compose.yml` の `db` サービスで設定しています。
- GemやNode.jsのバージョンは `Dockerfile` で管理しています。
- その他のコマンド例やカスタマイズは適宜追記してください。
