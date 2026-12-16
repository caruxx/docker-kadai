# Go と MySQL の ToDo アプリ

Docker Compose を使って Go 製の ToDo アプリと MySQL 8.0 の開発環境を構築します。ブラウザからタスクの追加、完了・未完了の切り替え、削除ができます。MySQL のデータは名前付きボリュームに保存されるため、コンテナを停止・削除しても保持されます。

## 必要なもの

- Docker Desktop（Docker Compose が利用できること）

## セットアップと起動

1. リポジトリのルートにある `.env.example` をコピーして `.env` を作成します。

   ```sh
   cp .env.example .env
   ```

2. `.env` の各項目を環境に合わせて設定します。`DB_USER` には root 以外のユーザーを指定してください。

   ```dotenv
   MYSQL_ROOT_PASSWORD=
   DB_USER=testuser
   DB_PASSWORD=
   DB_NAME=todo_app_db
   ```

3. アプリとデータベースを起動します。

   ```sh
   docker compose up -d --build
   ```

4. ブラウザで <http://localhost:8080> を開きます。

## 停止

```sh
docker compose down
```

`db-data` ボリュームは `docker compose down` では削除されません。データも含めて初期化する場合のみ、次を実行してください。

```sh
docker compose down -v
```

## 構成

- `app/`: Go アプリケーションと Dockerfile
- `db/init/init.sql`: `todos` テーブルの初期化SQL
- `.env.example`: 環境変数の共有用テンプレート（パスワードは未設定）