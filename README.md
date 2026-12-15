# 概要

Googleアカウントでログインし、自分のノートを作成・編集できるWebアプリケーションです。

- ノートの作成・一覧表示
- タイトルと本文の編集・自動保存
- Tiptapによるリッチテキスト編集（見出し、リスト、コードブロックなど）
- Googleログイン・ログアウト

Next.js 16（App Router）、React 19、TypeScriptで実装しています。UIにはTailwind CSS 4とshadcn/ui、認証にはBetter Auth、データベースにはPostgreSQLとPrisma 7を使用しています。AWS向けのインフラ構成はSSTで定義しています。

# 環境構築

## 必要なもの

- Node.js 22.12以上の22系、または24系（Prisma・Viteの対応バージョンに合わせる）
- npm（Node.jsに付属。依存関係は`package-lock.json`で管理）
- DockerとDocker Compose v2（ローカルのPostgreSQL 15を起動するため）
- Google CloudのプロジェクトとOAuthクライアント情報

以下はリポジトリのルートディレクトリで実行します。ローカル起動にはAWSやCloudflareの認証情報は不要です。

## 1. リポジトリの取得・依存関係のインストール

```bash
git clone https://github.com/negisosu/note.git
cd note
npm ci
```

## 2. Googleログインの設定

[Google Cloud Console](https://console.cloud.google.com/)でプロジェクトを選択し、Google Auth Platformで次の設定を行います。

1. OAuth同意画面を設定します。公開ステータスがテストの場合は、ログインに使うGoogleアカウントをテストユーザーに登録します。
2. OAuthクライアントIDを「ウェブ アプリケーション」として作成します。
3. 承認済みのJavaScript生成元に`http://localhost:3000`を登録します。
4. 承認済みのリダイレクトURIに`http://localhost:3000/api/auth/callback/google`を登録します。
5. 発行されたクライアントIDとクライアントシークレットを、次の手順の`.env`に設定します。

リダイレクトURIの詳細は[Better AuthのGoogle認証ドキュメント](https://www.better-auth.com/docs/authentication/google)を参照してください。

## 3. 環境変数の設定

ルートディレクトリに`.env`を作成し、以下を設定します。既にファイルがある場合は、必要な項目を編集してください。

```dotenv
DATABASE_URL="postgresql://postgres:prisma@localhost:5432/postgres?schema=public"
BETTER_AUTH_URL="http://localhost:3000"
BETTER_AUTH_SECRET="生成したランダムな文字列"
GOOGLE_CLIENT_ID="GoogleのクライアントID"
GOOGLE_CLIENT_SECRET="Googleのクライアントシークレット"
```

| 変数 | 用途 |
| --- | --- |
| `DATABASE_URL` | PostgreSQLの接続先。上記は同梱のCompose設定に対応しています。 |
| `BETTER_AUTH_URL` | 認証に使うアプリのURL。Googleに登録するリダイレクトURIの生成元になります。 |
| `BETTER_AUTH_SECRET` | 認証用の秘密鍵。以下のコマンドで生成した値を設定します。 |
| `GOOGLE_CLIENT_ID` | Google OAuthのクライアントID。 |
| `GOOGLE_CLIENT_SECRET` | Google OAuthのクライアントシークレット。 |

秘密鍵はNode.jsで生成できます。

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
```

`.env`はGitの管理対象外です。認証情報はコミットしないでください。Next.jsとPrisma CLIの両方が読み込めるよう、ローカル開発用の設定は`.env`に記載します。

## 4. PostgreSQLの起動

Dockerを起動した状態で実行します。

```bash
docker compose -f docker-compose.postgres.yml up -d
docker compose -f docker-compose.postgres.yml exec postgres pg_isready -U postgres -d postgres
```

`accepting connections`と表示されれば接続受付が始まっています。起動直後に接続できない場合は、少し待って確認コマンドを再実行してください。

ホスト側の`5432`ポートを使用します。別のPostgreSQLなどが使用している場合は、Composeのポート設定と`DATABASE_URL`を合わせて変更してください。

現在のComposeファイルではヘルスチェックのユーザーが`prisma`、実際の接続ユーザーが`postgres`になっています。接続確認には上記の`-U postgres`を指定したコマンドを使用してください。

## 5. データベースの初期化・Prisma Clientの生成

```bash
npx prisma migrate deploy
npx prisma generate
```

既存のマイグレーションを適用し、アプリが参照するPrisma Clientを`app/generated/prisma`に生成します。`npm run dev`には生成処理が含まれていないため、初回起動前に実行してください。

スキーマを変更する開発では、次のコマンドでマイグレーションを追加し、Clientを再生成します。

```bash
npx prisma migrate dev --name change_description
npx prisma generate
```

## 6. 開発サーバーの起動

```bash
npm run dev
```

[http://localhost:3000](http://localhost:3000)を開き、Googleアカウントでログインします。ログイン後は`/dashboard`でノートを作成・編集できます。

ポートやホスト名を変更する場合は、`BETTER_AUTH_URL`とGoogle OAuthの登録内容も変更してください。

## その他の開発コマンド

| コマンド | 用途 |
| --- | --- |
| `npm run lint` | ESLintによるコードチェック。 |
| `npm run storybook` | Storybookを`http://localhost:6006`で起動。 |
| `npm run build-storybook` | Storybookの静的ファイルを生成。 |
| `npm run build` | Prisma Clientを生成し、Next.jsの本番ビルドを作成。 |
| `npm start` | ビルド済みのアプリを起動。事前に`npm run build`が必要。 |
| `docker compose -f docker-compose.postgres.yml down` | ローカルDBを停止。データは名前付きボリュームに保持されます。 |

`npm run build`ではDBマイグレーションは実行されません。アプリを動かすには、環境変数の設定とマイグレーション済みのPostgreSQLが必要です。

## AWS向けの構成について

`sst.config.ts`には、AWSのVPC・PostgreSQL・Next.jsアプリとCloudflare DNSの構成があります。この構成を利用する場合は、AWSの認証情報に加え、`CLOUDFLARE_API_TOKEN`と`CLOUDFLARE_DEFAULT_ACCOUNT_ID`、対象ドメインの管理権限が必要です。Google OAuthのリダイレクトURIと`BETTER_AUTH_URL`も公開先に合わせて設定します。

ドメインは現在`<stage>.note.negisosu.com`に固定されています。別のドメインで利用する場合は`sst.config.ts`を変更してください。SSTによるAWSリソースの作成は、上記のローカル環境構築には含まれません。
