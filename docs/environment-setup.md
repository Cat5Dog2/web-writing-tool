# 環境構築手順書

## 1. 目的

本書は、AIライティングツールをローカル開発環境、開発用.NET SDK Docker環境、本番/配置用Docker Compose環境、VPS本番環境で構築するための手順を定義する。

対象技術:

- Blazor Web App
- ASP.NET Core
- ASP.NET Core Identity
- EF Core
- PostgreSQL
- BackgroundService
- Docker Compose
- Caddy
- VPS

## 2. 前提

### 2.1 対象環境

| 環境 | 用途 | 想定 |
| --- | --- | --- |
| local | 開発 | Windows + PowerShell、またはWSL2。`dotnet`は開発用.NET SDKコンテナで実行 |
| docker-local | ローカル統合確認 | 本番/配置用Docker Composeでapp、postgres、caddyを起動 |
| staging | 本番前確認 | VPSまたは本番相当Docker Compose |
| production | 本番 | Linux VPS + Docker Compose + Caddy |

### 2.2 .NETバージョン

新規実装では.NET 10 / ASP.NET Core 10を基本とする。
SDKは`global.json`で完全なバージョンを`rollForward: disable`つきで固定し、コンテナ側はタグではなくdigestで固定する。
`packages.lock.json`はSDKが暗黙で足すパッケージ参照を含むため、ホストとコンテナのSDKがずれるとlocked restoreが失敗する。
別バージョンへ移すときは、`global.json`、`Dockerfile.dev`、本番/配置用Dockerfile、`docker-compose.yml`の`migrate`、
lockファイル、READMEを同じコミットで更新する。手順は[ci-cd-design.md](ci-cd-design.md)9章「SDKイメージのdigest更新」を参照する。

### 2.3 リポジトリ前提

P0完了時点では開発用.NET SDK Docker環境、Solution、Blazor Web App、Unit/Integrationテスト、共通スクリプト、最小CIを用意済みである。
後続フェーズ完了後は以下の構成を想定する。

```text
web-writing-tool/
  src/
    WebWritingTool.Web/
    WebWritingTool.Application/
    WebWritingTool.Domain/
    WebWritingTool.Infrastructure/
  tests/
    WebWritingTool.UnitTests/
    WebWritingTool.IntegrationTests/
    WebWritingTool.E2ETests/
  docs/
  scripts/
  Dockerfile.dev
  docker-compose.dev.yml
  docker-compose.yml
  Dockerfile
  Caddyfile
  todo.md
```

## 3. 必要なツール

### 3.1 ローカル開発

| ツール | 用途 |
| --- | --- |
| Docker Desktop | 開発用.NET SDKコンテナ、PostgreSQL、Docker Compose確認 |
| Git | ソース管理 |
| PowerShell 7以上推奨 | スクリプト実行 |
| Node.js | 必要になった場合のフロントエンド補助。MVP必須ではない |
| .NET SDK 10.x | 任意。原則としてホストには不要 |

確認コマンド:

```powershell
docker --version
docker compose version
git --version
pwsh --version
```

`T-0000`完了後は、ホストの`dotnet`ではなく開発用.NET SDKコンテナを確認する。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 --info
```

PowerShell 5.1でも基本操作は可能だが、スクリプトはPowerShell 7での実行を推奨する。

### 3.2 VPS本番

| ツール | 用途 |
| --- | --- |
| Ubuntu LTS系 | 実行OS |
| Docker Engine | コンテナ実行 |
| Docker Compose Plugin | 複数サービス管理 |
| ufw | ファイアウォール |
| openssh-server | SSH接続 |
| rsyncまたはgit | デプロイ |
| PowerShell 7（`pwsh`） | `scripts/scan-image.ps1`の実行。VPSでビルドした成果物を起動前にスキャンするため必須 |

Ubuntuでは`sudo snap install powershell --classic`でPowerShell 7を入れられる。

VPS要件の目安:

| 項目 | 最小 | 推奨 |
| --- | --- | --- |
| CPU | 2 vCPU | 2 vCPU以上 |
| メモリ | 2GB | 4GB以上 |
| ストレージ | 40GB | 80GB以上 |
| swap | 1GB | 2GB |

## 4. 秘密情報管理

### 4.1 基本方針

- 実APIキー、DBパスワード、Webhook URL、Application PasswordをGit管理しない。
- ローカル開発ではUser Secrets、ローカル環境変数、またはGit管理外の`.env`を使う。
- 開発用.NET SDKコンテナでUser Secretsを使う場合は、User Secrets保存先を永続volumeまたはホストディレクトリへマウントする。
- Docker Composeでは`.env`を使えるが、`.env`はGit管理しない。
- `.env.example`と`.env.production.example`にはダミー値のみ置く。
- WordPress Application PasswordとDiscord Webhook URLはアプリ上ではDB暗号化保存する。
- Gemini、Tavily、X APIキーはDBへ保存しない。

### 4.2 必要な環境変数

| 変数 | 用途 | local | production |
| --- | --- | --- | --- |
| `ASPNETCORE_ENVIRONMENT` | 実行環境 | `Development` | `Production` |
| `ConnectionStrings__DefaultConnection` | PostgreSQL接続文字列 | 必須 | 必須 |
| `POSTGRES_DB` | PostgreSQL DB名 | Docker時必須 | Docker時必須 |
| `POSTGRES_USER` | PostgreSQLユーザー | Docker時必須 | Docker時必須 |
| `POSTGRES_PASSWORD` | PostgreSQLパスワード | Docker時必須 | Docker時必須 |
| `AiProviders__Gemini__ApiKey` | Gemini APIキー | AI実行時必須 | 必須 |
| `AiProviders__Gemini__Model` | GeminiモデルID | `gemini-3.8-flash` | `gemini-3.8-flash` |
| `AiProviders__Gemini__Region` | Gemini利用リージョン | `Japan` | `Japan` |
| `SearchProviders__DefaultRegion` | 検索既定リージョン | `Japan` | `Japan` |
| `SearchProviders__Tavily__ApiKey` | Tavily APIキー | 検索時必須 | 必須 |
| `SearchProviders__X__BearerToken` | X API Bearer Token | X検索時必須 | 必須 |
| `SearchProviders__X__MonthlySafetyLimitPosts` | X API月間取得安全上限 | `10000` | 必須 |
| `SearchCache__Policy` | キャッシュ方針 | `dev` | `production` |
| `Security__DataProtectionKeysPath` | Data Protectionキー保存先 | 任意 | 必須 |
| `App__BaseUrl` | アプリURL | `https://localhost:xxxx` | 本番URL |
| `AdminSeed__Email` | 初期Adminメール | 初回のみ | 初回のみ |
| `AdminSeed__Password` | 初期Adminパスワード | 初回のみ | 初回のみ |

### 4.3 `.env.example` / `.env.production.example`

`.env.example`はローカル開発用、`.env.production.example`は本番/配置用Docker Compose用とする。
どちらにも実値は入れず、キーとダミー値のみを置く。

```dotenv
ASPNETCORE_ENVIRONMENT=Development
App__BaseUrl=http://localhost:5080
SearchCache__Policy=dev
Security__RequireHttps=false
Security__ForwardedHeadersEnabled=false
```

本番/配置用は以下を基準にする。

```dotenv
ASPNETCORE_ENVIRONMENT=Production
ASPNETCORE_URLS=http://+:8080
App__BaseUrl=https://example.com
CADDY_SITE_ADDRESS=example.com
CADDY_HTTP_PORT=80
CADDY_HTTPS_PORT=443
APP_HOST_PORT=8081
POSTGRES_HOST_PORT=5433

POSTGRES_DB=web_writing_tool
POSTGRES_USER=web_writing_tool
POSTGRES_PASSWORD=change-me

AiProviders__Gemini__ApiKey=change-me
AiProviders__Gemini__Model=gemini-3.8-flash
AiProviders__Gemini__Region=Japan
AiProviders__Gemini__TimeoutSeconds=120

SearchProviders__DefaultRegion=Japan
SearchProviders__Tavily__ApiKey=change-me
SearchProviders__Tavily__TimeoutSeconds=30
SearchProviders__X__BearerToken=change-me
SearchProviders__X__TimeoutSeconds=30
SearchProviders__X__DefaultMaxResults=100
SearchProviders__X__BulkMaxResults=500
SearchProviders__X__MonthlySafetyLimitPosts=10000
SearchCache__Policy=production

Security__DataProtectionKeysPath=/var/app/keys
Security__RequireHttps=true
Security__ForwardedHeadersEnabled=true
Security__AllowedForwardedHosts__0=example.com

AdminSeed__Email=admin@example.com
AdminSeed__Password=change-me
```

## 5. ローカル開発環境

### 5.1 初回取得

```powershell
git clone <repository-url>
cd web-writing-tool
```

### 5.2 開発用.NET SDKコンテナ確認

ローカル開発の`dotnet`操作は、ホストに.NET SDKを入れず、開発用.NET SDKコンテナ経由で実行する。
共通入口は`scripts/dotnet.ps1`とする。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 --info
```

`global.json`がある場合は、コンテナ内で表示されるSDKバージョンが一致していることを確認する。
`Dockerfile.dev`はSDKバージョン、NuGet cache、作業ディレクトリマウントを定義する。
`docker-compose.dev.yml`は開発用SDKサービスを定義し、本番/配置用`docker-compose.yml`とは分ける。

### 5.3 User Secrets設定

Webプロジェクト作成後、Webプロジェクトディレクトリで実行する。
開発用.NET SDKコンテナでUser Secretsを使う場合、`~/.microsoft/usersecrets`相当の保存先を永続化する。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets init --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "ConnectionStrings:DefaultConnection" "Host=postgres;Port=5432;Database=web_writing_tool;Username=web_writing_tool;Password=change-me" --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "AiProviders:Gemini:ApiKey" "<your-gemini-api-key>" --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "AiProviders:Gemini:Model" "gemini-3.8-flash" --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "AiProviders:Gemini:Region" "Japan" --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "SearchProviders:Tavily:ApiKey" "<your-tavily-api-key>" --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "SearchProviders:X:BearerToken" "<your-x-bearer-token>" --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "SearchCache:Policy" "dev" --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "AdminSeed:Email" "admin@example.com" --project src/WebWritingTool.Web
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 user-secrets set "AdminSeed:Password" "<local-admin-password>" --project src/WebWritingTool.Web
```

実APIを使わない段階では、外部APIキーは未設定でも起動できるように実装する。
外部連携機能を実行した場合だけ、未設定エラーにする。

### 5.4 PostgreSQL起動

ローカル開発ではPostgreSQLとWebアプリをDockerで起動する。
初回はGit管理外の`.env`を作成し、ローカル用の秘密情報を設定する。

```powershell
Copy-Item .env.example .env
```

`.env`の以下をローカル用の値へ変更する。

- `POSTGRES_PASSWORD`
- `AdminSeed__Email`
- `AdminSeed__Password`

`.env`はGitへコミットしない。
既に`postgres_data` volumeを作成済みの場合、`POSTGRES_PASSWORD`を変更しても既存DBユーザーのパスワードは自動変更されない。
既存DBを残す場合は、DB作成時と同じ`POSTGRES_PASSWORD`を使う。

本番/配置用`docker-compose.yml`の`app`, `postgres`, `caddy`構成とは用途を分ける。
P2以降でDBが必要になるため、PostgreSQLの開発用サービスはP2開始前までに用意する。

### 5.5 Migration適用

初期Migration作成後に実行する。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/db-migrate.ps1
```

EF Core CLIが未導入の場合:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 tool restore
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 tool run dotnet-ef --version
```

`dotnet-ef`はグローバルツールではなく、リポジトリのローカルツールマニフェストで管理する。

### 5.6 アプリ起動

PostgreSQLとWebアプリをまとめて起動する。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/app-up.ps1
```

`scripts/app-up.ps1`はPostgreSQLを起動し、EF Core migrationを適用してからWebアプリを起動する。
また、WindowsとDocker間で`bin/obj`の生成物が混ざってCSS isolationが崩れないよう、起動前にWebプロジェクトをcleanする。
既にmigration適用済みで起動だけしたい場合は、`-SkipMigration`を指定する。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/app-up.ps1 -SkipMigration
```

cleanも省略したい場合は、`-SkipClean`を追加する。

起動後に確認する。

- ログイン画面が表示される。
- 初期Adminでログインできる。
- `/health/live`が成功する。
- PostgreSQL接続が必要な画面でエラーにならない。

### 5.7 開発用HTTPS証明書

ホストに.NET SDKを入れない方針では、ホストOSへ`dotnet dev-certs https --trust`する手順を必須にしない。
HTTPS、Cookie Secure、認証リダイレクト、CSRFを本番寄りに確認する場合は、6章のCaddy経由で確認する。

開発用.NET SDKコンテナ内でHTTPS証明書を生成する場合は、`~/.aspnet/https`相当の保存先を永続化する。
ただし、コンテナ内で信頼した証明書はホストブラウザの信頼ストアとは別物であるため、ブラウザ確認に使う証明書はホスト側で信頼できる形にする。

## 6. 本番/配置用Docker Composeローカル環境

### 6.1 目的

本番/配置用Docker Composeローカル環境では、本番に近い形で以下を起動する。
日常開発の`dotnet build`、`dotnet test`、`dotnet run`は、5章の開発用.NET SDKコンテナで実行する。

- `app`
- `postgres`
- `caddy`

### 6.2 起動

ビルド、スキャン、起動の順に実行する。`up`へ`--build`を付けない。付けるとスキャンした成果物と
起動する成果物が別物になる。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 -ComposeFile docker-compose.yml -Build -ProvenanceOutputPath artifacts/scanned-images.json
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 -ComposeFile docker-compose.yml -ComposeCommand 'up -d --no-build'
docker compose ps
```

### 6.3 ログ確認

```powershell
docker compose logs -f app
docker compose logs -f postgres
docker compose logs -f caddy
```

### 6.4 停止

```powershell
docker compose down
```

DBデータを消す場合のみvolume削除を行う。
通常は実行しない。

```powershell
docker compose down -v
```

### 6.5 永続volume

| Volume | 用途 |
| --- | --- |
| `postgres_data` | PostgreSQLデータ |
| `app_keys` | ASP.NET Core Data Protectionキー |
| `app_storage` | MVPでは未使用。後続フェーズのファイル保存用 |
| `caddy_data` | Caddy証明書、ACME情報 |
| `caddy_config` | Caddy設定 |

## 7. 本番VPS構築

### 7.1 OS初期設定

Ubuntu LTS系を想定する。

```bash
sudo apt update
sudo apt upgrade -y
sudo timedatectl set-timezone Asia/Tokyo
```

### 7.2 作業ユーザー

rootでの常用を避ける。

```bash
sudo adduser deploy
sudo usermod -aG sudo deploy
```

SSH公開鍵認証を設定し、パスワードログインは無効化する。

### 7.3 ファイアウォール

公開するポートはSSH、80、443のみとする。

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status
```

PostgreSQLの5432、アプリの8080は外部公開しない。

### 7.4 Dockerインストール

Docker公式手順に従ってDocker EngineとCompose Pluginを導入する。
導入後に確認する。

```bash
docker --version
docker compose version
```

deployユーザーでDockerを使う場合:

```bash
sudo usermod -aG docker deploy
```

一度ログアウトして再ログインする。

### 7.5 アプリ配置

例:

```bash
sudo mkdir -p /opt/web-writing-tool
sudo chown deploy:deploy /opt/web-writing-tool
cd /opt/web-writing-tool
git clone <repository-url> .
```

Gitを使わずに配置する場合は、CIで生成した成果物またはCompose一式を配置する。

### 7.6 `.env`配置

```bash
cp .env.production.example .env
chmod 600 .env
```

`.env`には本番値を設定する。
このファイルをGitへコミットしない。

### 7.7 Caddyfile設定

本番ドメインを設定する。

```caddyfile
example.com {
    encode gzip zstd

    reverse_proxy app:8080
}
```

実装時には以下も検討する。

- アクセスログ
- リクエストボディサイズ上限
- `/health/ready`をインターネットへ出さない設定。同梱`Caddyfile`と同じく`remote_ip private_ranges`以外を拒否する

セキュリティヘッダーはアプリ側の`SecurityHeadersMiddleware`が付与するため、共通Caddy側の設定は不要。

### 7.8 DNS設定

ドメインのAレコードまたはAAAAレコードをVPSへ向ける。

確認:

```bash
dig example.com
```

Caddyの証明書発行には、80/443が外部から到達可能である必要がある。

### 7.9 PostgreSQL起動

PostgreSQLは、7.10でイメージをスキャンした後に`production-compose.ps1`経由で起動する。スキャン前に
`docker compose pull`や`docker compose up -d postgres`で起動しない。ゲートを通っていないイメージが本番DBとして
動くうえ、7.10のラッパーがスキャン済みのimage IDでコンテナを作り直すことになるためである。postgresのような
第三者イメージの取得は、7.10の`scripts/scan-image.ps1`がスキャンの前に行う。

### 7.10 ビルドとスキャン、初回Migration

**DBへ触れる前に、ビルドとイメージスキャンを済ませる。** スキャンが失敗したらここで中断し、
DBは変更しないまま残す。逆順にすると、スキャンが落ちたときに新しいスキーマだけがDBへ入り、
旧appがそれに接続したまま残る。手順を中断しても元に戻らない状態になる。
CIの`docker-production`ジョブも同じ順序で動く。詳細は[CI/CD設計](ci-cd-design.md)を参照。

本番DBへMigrationを適用する前に、必ずバックアップを取得する。
初回は空DBのためバックアップ対象がない場合でも、手順として確認する。

本番appイメージにSDKやEF CLIは含めない。`migrate`サービスは`tools` profileでのみ起動し、プロジェクトと同じ`dotnet-ef 10.0.16`を使用する。

`migrate`は長期稼働サービスのmanifestに入らないため、Migrationの前に別にスキャンし、単回使用のreceipt
（`artifacts/scanned-migrate.json`）を作る。ラッパーは、receiptが無い、24時間より古い、現在のmigrateイメージと
食い違う、のいずれかに当たるとMigrationを拒否し、使ったreceiptは成否にかかわらず消費する。Migrationを
やり直すときは、migrateのスキャンからやり直す。

```bash
pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 \
  -ComposeFile docker-compose.yml \
  -Build \
  -ProvenanceOutputPath artifacts/scanned-images.json
pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 \
  -ComposeFile docker-compose.yml \
  -ComposeProfile tools \
  -ServiceName migrate \
  -ScanReceiptOutputPath artifacts/scanned-migrate.json
pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml \
  -ComposeCommand 'up -d postgres'
pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml \
  -ComposeCommand '--profile tools run --rm migrate'
```

更新時は[運用設計 19.3 PostgreSQLバックアップ](operation-design.md#193-postgresqlバックアップ)を実行してから適用する。Migrationサービスは起動時にソースをコンテナ内へコピーするため、ホスト側の`bin`/`obj`を書き換えない。
更新時のappの停止タイミングを含む全体の順序は[運用設計](operation-design.md)14.2に従う。

### 7.11 起動確認

スキャンとMigrationが成功してから、appと付属Caddyを起動する。

7.10の`scripts/scan-image.ps1 -Build`が`docker compose build --pull`でイメージを作り、解決した
image IDをスキャンしてmanifestへ記録する。起動は同じComposeファイルを指定した
`production-compose.ps1`経由にする。`up -d --build`はスキャン後に成果物を変えるため、ラッパーが拒否する。

```bash
pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml \
  -ComposeCommand 'up -d --no-build app caddy'
```

```bash
docker compose ps
docker compose logs --tail=100 app
docker compose logs --tail=100 caddy
docker compose logs --tail=100 postgres
```

ブラウザまたはcurlで確認する。

```bash
curl -fsSI https://example.com
curl -fsS https://example.com/health/live

# /health/ready はインターネットからは404になる。VPS上でループバック経由に切り替える。
curl -fsS --resolve example.com:443:127.0.0.1 https://example.com/health/ready
```

確認項目:

- HTTPSでアクセスできる。
- HTTPがHTTPSへリダイレクトされる。
- ログイン画面が表示される。
- 初期Adminでログインできる。
- `/health/ready`が成功する。
- PostgreSQLが外部公開されていない。
- Caddyログに証明書取得エラーがない。

### 7.12 VPSの共通Caddyを使う構成

同じVPSで複数アプリを公開する場合は、付属Caddyを起動せず、共通のCaddyへTLS終端を寄せる。
共通Caddyの動かし方によってoverrideが2つある。**どちらも実在する構成で、置き換え関係ではない。**

| override | 共通Caddyの動かし方 | appへの経路 | PostgreSQL |
| --- | --- | --- | --- |
| `docker-compose.shared-caddy.yml` | ホスト上のsystemd等 | `127.0.0.1:${APP_HOST_PORT:-8081}` | 既存の保守用経路として`127.0.0.1:${POSTGRES_HOST_PORT:-5433}`へ公開（Caddyは使用しない） |
| `docker-compose.external-caddy.yml` | 別Composeプロジェクトのコンテナ | 外部ネットワーク経由で`wwt-app:8080` | ホストへ公開しない |

ホストCaddyはDockerネットワークに参加しないので、appのループバック公開が必要になる。PostgreSQLの
ループバック公開はCaddyの要件ではなく、既存運用との互換性のために残している保守用経路である。
新しい保守手順では`docker compose exec postgres`を優先し、このポートへ依存しない。

どちらのoverrideでも付属Caddyは`bundled-caddy` profileへ隔離されるため、`docker compose config`から外れ、
スキャン対象にも入らない。TLS終端は共通Caddyが担うので、そちらの脆弱性管理は別途行う。

#### ホストCaddy構成

付属Caddyを起動せず、リポジトリ同梱のoverrideを明示的に重ねる。

```bash
pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.shared-caddy.yml \
  -Build \
  -ProvenanceOutputPath artifacts/scanned-images.json

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.shared-caddy.yml \
  -ComposeProfile tools \
  -ServiceName migrate \
  -ScanReceiptOutputPath artifacts/scanned-migrate.json

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.shared-caddy.yml \
  -ComposeCommand 'up -d postgres'

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.shared-caddy.yml \
  -ComposeCommand '--profile tools run --rm migrate'

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.shared-caddy.yml \
  -ComposeCommand 'up -d --no-build app'
```

ここでもスキャンがMigrationより前に来る。理由は7.10と同じで、スキャンが失敗したときに
DBを変更しないまま中断できるようにするためである。

この構成では付属Caddyが`bundled-caddy` profileへ隔離されるため、`docker compose config`から外れ、
スキャン対象にも入らない。TLS終端はVPS側の共通Caddyが担うので、そちらの脆弱性管理は別途行う。

このoverrideはappを`127.0.0.1:${APP_HOST_PORT:-8081}`、PostgreSQLを`127.0.0.1:${POSTGRES_HOST_PORT:-5433}`にだけ公開し、付属Caddyを`bundled-caddy` profileへ隔離する。外部インターフェースへは公開しない。

ホストCaddyの例:

```caddyfile
writing.example.com {
    encode zstd gzip
    request_body {
        max_size 20MB
    }
    reverse_proxy 127.0.0.1:8081
}
```

反映前に検証し、共通Caddy経由でhealth checkを行う。

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
curl -fsS https://writing.example.com/health/live

# 共通Caddyでも/health/readyを外部へ出さない設定にした場合は、appへ直接確認する。
curl -fsS http://127.0.0.1:8081/health/ready
```

#### Caddyコンテナ構成

`docker-compose.external-caddy.yml`を重ねる。appは外部ネットワークへ`wwt-app`というaliasで参加し、
共通Caddyはそのaliasで`wwt-app:8080`へ到達する。PostgreSQLはホストへ公開しない。

**前提として、外部ネットワークが先に存在している必要がある。**

```bash
docker network create web-writing-tool-caddy
```

存在しない場合、`docker compose config`は成功するのに`docker compose up`が
`network ... declared as external, but could not be found`で失敗する。静的な検証では捕まらないため、
デプロイ手順の途中で当たると、ビルド、app停止、バックアップ、Migrationまで進んだ後で止まる。
状態を変える前に確認する。

```bash
pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/preflight-external-caddy.ps1
```

このpreflightは読み取りだけを行い、何も変更しない。外部ネットワークの存在に加えて、appが`default`と
`caddy`の両方に参加していること、`wwt-app` aliasがあること、PostgreSQLが`caddy`ネットワークに参加せず
ホストへも公開されていないこと、appがループバックにだけ公開されていること、付属Caddyがスコープ外で
あることを確認する。

デプロイの順序は7.10と同じで、スキャンがMigrationより前に来る。

```bash
pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/preflight-external-caddy.ps1

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.external-caddy.yml \
  -Build \
  -ProvenanceOutputPath artifacts/scanned-images.json

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.external-caddy.yml \
  -ComposeProfile tools \
  -ServiceName migrate \
  -ScanReceiptOutputPath artifacts/scanned-migrate.json

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.external-caddy.yml \
  -ComposeCommand 'up -d postgres'

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.external-caddy.yml \
  -ComposeCommand '--profile tools run --rm migrate'

pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 \
  -ComposeFile docker-compose.yml,docker-compose.external-caddy.yml \
  -ComposeCommand 'up -d --no-build app'
```

`scan-image.ps1`と`production-compose.ps1`の`-ComposeFile`は必ず同じ値にする。両方の既定は
`docker-compose.yml`だけなので、external Caddy構成では省略できない。スキャン以降にイメージを解決・起動する
`up`と`run`は、すべてラッパー経由にする。一部だけタグ解決にすると、同じ実行の中でpostgresの
解決結果が変わり、Composeが稼働中のコンテナを作り直す。

起動に`docker compose up`を直接使わないのは、`--no-build`だけではスキャンを通った成果物が起動する保証に
ならないためである。Composeでは`--env-file`よりシェルの環境変数が優先されるので、`APP_IMAGE`や
`POSTGRES_IMAGE`をexportしたシェルでデプロイすると、別のイメージが**正常に**起動する。
`production-compose.ps1`は`-ProvenanceOutputPath`で記録されたimage IDをmanifestから読んで渡し、
`up`の後に起動中コンテナの`.Image`を突き合わせる。manifestが無い、壊れている、スコープと食い違う
場合は起動を拒否する。詳細は[CI/CD設計](ci-cd-design.md)「スキャンした成果物を起動する」を参照。

共通Caddy側の例。`wwt-app`はaliasなので、Compose project名やコンテナ名が変わっても影響しない。

```caddyfile
writing.example.com {
    encode zstd gzip

    request_body {
        max_size 20MB
    }

    # /health/ready はDBとBackgroundServiceの内部状態を返すので外部へ出さない。
    handle /health/ready {
        respond 404
    }

    handle {
        reverse_proxy wwt-app:8080 {
            header_up Host {host}
        }
    }
}
```

共通CaddyはWWT側では`web-writing-tool-caddy`ネットワークへ参加させ、WWTの`default`ネットワークには
参加させない。同じCaddyがSEOも公開する場合は、SEO専用の`seo-intelligence-caddy`ネットワークにも
参加させる。各アプリのDBはそれぞれ別の内部ネットワークに残るので、Caddyからは到達できない。

```bash
curl -fsS https://writing.example.com/health/live

# /health/ready は外部から404になるので、VPS内のループバックで確認する。
curl -fsS http://127.0.0.1:8081/health/ready
```

CIの`external-caddy`ジョブが、この構成の前提をPRを含むすべてのCIトリガーで検証する。preflightがネットワーク不在で止まること、
`docker compose config`だけでは同じ不在を検出できないこと、Caddyネットワーク上のコンテナが`wwt-app:8080`へ
到達できること、同じネットワークからPostgreSQLへ名前でもアドレスでも到達できないこと、PostgreSQLが
ホストへ公開されないことを確認する。

## 8. appsettings方針

### 8.1 Git管理する設定

`appsettings.json`、`appsettings.Development.json`には秘密情報を入れない。

入れてよい例:

- 既定のページサイズ
- ジョブポーリング間隔
- ジョブ同時実行数
- GeminiモデルID
- キャッシュTTLの既定値
- ログレベル

### 8.2 Git管理しない設定

- DBパスワード
- Gemini API Key
- Tavily API Key
- X API Bearer Token
- Discord Webhook URL
- WordPress Application Password
- 初期Adminパスワード

## 9. Data Protection

ASP.NET Core IdentityのCookie、暗号化保存、トークン保護のため、Data Protectionキーは永続化する。

### 9.1 local

ローカルでもアプリをコンテナで起動する場合は、Data Protectionキーを永続volumeへ保存する。
開発用.NET SDKコンテナで`dotnet run`する場合は、開発用Composeの`app_keys`相当のvolume、またはホスト側の開発用ディレクトリへ保存する。
本番/配置用Docker Compose localでは`app_keys` volumeへ保存する。

### 9.2 production

productionでは必ず永続volumeへ保存する。

例:

```text
/var/app/keys
```

コンテナ再作成後にキーが失われると、ログインCookieや暗号化済みデータの復号に影響する。

## 10. 外部APIキー準備

### 10.1 Gemini

| 項目 | 値 |
| --- | --- |
| Provider | Google Gemini |
| Model | Google Gemini 3.8 Flash |
| Model ID | `gemini-3.8-flash` |
| Region | Japan |

設定:

```text
AiProviders__Gemini__ApiKey
AiProviders__Gemini__Model=gemini-3.8-flash
AiProviders__Gemini__Region=Japan
AiProviders__Gemini__TimeoutSeconds=120
```

### 10.2 Tavily

設定:

```text
SearchProviders__Tavily__ApiKey
SearchProviders__Tavily__TimeoutSeconds=30
```

### 10.3 X API

契約:

- Pay-per-use
- Full-Archive Searchは必要時のみ
- 通常`max_results`は100
- 大量調査時は500
- 月間安全上限は10,000から50,000 posts程度から開始

設定:

```text
SearchProviders__X__BearerToken
SearchProviders__X__TimeoutSeconds=30
SearchProviders__X__DefaultMaxResults=100
SearchProviders__X__BulkMaxResults=500
SearchProviders__X__MonthlySafetyLimitPosts=10000
```

### 10.4 WordPress

WordPress Application Passwordは環境変数ではなく、ユーザーが画面から登録する。

登録時の注意:

- WordPress URLはHTTPSのみ。
- Application PasswordはDB暗号化保存。
- レスポンスと画面再表示に平文を出さない。
- 投稿ステータスの既定値はDraft。

### 10.5 Discord

Discord Webhook URLはユーザーまたは管理者が画面から登録する。

登録時の注意:

- Webhook URLはDB暗号化保存。
- ログとレスポンスへ出さない。
- 通知本文に秘密情報、プロンプト全文、記事本文全文を含めない。

## 11. Adminユーザー準備

### 11.1 初期Admin

初期Adminは初回起動時のSeedで作成する。

設定:

```text
AdminSeed__Email
AdminSeed__Password
```

方針:

- `UserManager` / `RoleManager`を使って作成する。
- `Admin`ロールがなければ作成する。
- 既にAdminユーザーが1人以上存在する場合、Seedは新規作成しない。
- 既存Adminのパスワードを起動時に上書きしない。
- パスワードをログ、監査ログ、レスポンスへ出さない。
- 初回ログイン後は、アカウント画面で初期Adminパスワードを変更する。
- 変更成功後は`AdminSeed__Email`と`AdminSeed__Password`を`.env`から削除または空にし、`scripts/production-compose.ps1 -ComposeCommand 'up -d --no-build app'`でappを作り直す。`.env`の変更はコンテナを作り直さないと反映されないため、`start`ではなく`up`を使う。`-ComposeFile`は配置時と同じ値にし、共通Caddy構成では7.12節と同じ2つのComposeファイルを指定する。`docker compose up`を直接使わない（[運用設計](operation-design.md)14.2）。

### 11.2 2人目以降のAdmin

通常運用では、管理画面からAdminを追加する。

方法:

- 既存ユーザーをAdminへ昇格する。
- 管理者が新規ユーザーを作成し、作成時にAdminロールを付与する。

禁止:

- DBへ直接`AspNetUserRoles`をINSERTする。
- 固定Adminパスワードをコードへ埋め込む。
- 起動のたびにAdminパスワードを上書きする。

### 11.3 緊急復旧

Adminが全員ログイン不能になった場合に備え、後続実装でCLIまたは一時Seedコマンドによる復旧導線を用意できる設計にする。
通常運用では使用しない。

## 12. ヘルスチェック

実装予定:

| Endpoint | 用途 | 公開範囲 |
| --- | --- | --- |
| `/health/live` | プロセス生存確認 | 外部監視可 |
| `/health/ready` | DB、BackgroundService確認 | 外部監視可。詳細情報は返さない |
| `/health/deps` | 外部API疎通確認 | 管理者限定 |

確認コマンド:

```bash
curl -fsS https://example.com/health/live
curl -fsS https://example.com/health/ready
```

`ready`と`deps`には秘密情報、接続文字列、外部APIレスポンス全文を出さない。

## 13. よく使うコマンド

### 13.1 build

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/build.ps1
```

`scripts/build.ps1`は開発用.NET SDKコンテナ経由で`dotnet build`を実行する。

### 13.2 test

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/test.ps1
```

`scripts/test.ps1`は開発用.NET SDKコンテナ経由で`dotnet test`を実行する。E2Eは常に除外する。

### 13.3 E2E test

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/test-e2e.ps1
```

E2Eを含めて全テストを実行する場合:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/test.ps1 -IncludeE2E
```

`scripts/test-e2e.ps1`はコンテナではなくホストで実行する。ホストに.NET SDKとDockerが必要である。

必要なSDKは`global.json`の`version`と完全に一致するものだけである。`rollForward: disable`のため、
別のパッチが入っていても`dotnet`は動かず、`A compatible .NET SDK was not found.`で止まる。E2Eを
ローカルで実行する場合はそのバージョンを入れる。それ以外の`dotnet`操作は開発用.NET SDKコンテナ経由の
ため、ホストにSDKが無くても影響しない。CIは`actions/setup-dotnet`へ`global-json-file`を渡すので自動で揃う。

ホスト実行にする理由は次の2点である。

- `docker-compose.dev.yml`が`ArtifactsPath`を`/tmp`へ向けるため、ビルド出力がバインドマウント外へ出て`E2ETestFixture`がリポジトリルートを解決できない。
- `Dockerfile.dev`にPlaywrightのブラウザーと依存パッケージが含まれていない。

初回実行時はChromiumを自動でインストールする。導入済みなら`-SkipBrowserInstall`で省略できる。テスト成果物は`test-results/e2e`へ出力する。

`-Configuration Release`も指定できる。スクリプトはテスト実行中だけ`E2E_DOTNET_CONFIGURATION`へ同じ構成を設定し、終了時に元の値へ戻す。この環境変数は`E2ETestFixture`が`dotnet run --no-build`で起動するWebアプリの構成を決めるため、設定しないとRelease実行時にDebugのWebアプリを起動してしまう。

### 13.4 静的解析（Slopwatch）

初回のみローカルツールを復元する。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 tool restore
```

解析する。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 slopwatch analyze -d . --fail-on warning
```

`--fail-on warning`はCIと同じ判定にするために付ける。付けない場合、警告レベルの新規検出は表示だけされて終了コード0になる。

ホストに.NET SDKがある場合は`dotnet tool restore`と`dotnet slopwatch analyze -d . --fail-on warning`を直接実行してもよい。判定基準と`.slopwatch/baseline.json`の扱いは[コーディング規約](coding-guidelines.md)を参照する。

### 13.5 format

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/format.ps1
```

`scripts/format.ps1`は開発用.NET SDKコンテナ経由で`dotnet format`を実行する。

### 13.6 Migration追加

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/dotnet.ps1 tool run dotnet-ef migrations add <MigrationName> --project src/WebWritingTool.Infrastructure --startup-project src/WebWritingTool.Web --context ApplicationDbContext
```

### 13.7 Migration適用

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/db-migrate.ps1
```

### 13.8 開発用Docker Compose

```powershell
Copy-Item .env.example .env
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/app-up.ps1
docker compose --env-file .env -f docker-compose.dev.yml ps
docker compose --env-file .env -f docker-compose.dev.yml down
```

### 13.9 本番/配置用Docker Compose

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 -ComposeFile docker-compose.yml -Build -ProvenanceOutputPath artifacts/scanned-images.json
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 -ComposeFile docker-compose.yml -ComposeProfile tools -ServiceName migrate -ScanReceiptOutputPath artifacts/scanned-migrate.json
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 -ComposeFile docker-compose.yml -ComposeCommand 'up -d postgres'
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 -ComposeFile docker-compose.yml -ComposeCommand '--profile tools run --rm migrate'
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/production-compose.ps1 -ComposeFile docker-compose.yml -ComposeCommand 'up -d --no-build app caddy'
docker compose ps
docker compose logs -f app
docker compose down
```

スキャンはMigrationより前に置く。理由は7.10を参照。

## 14. トラブルシュート

### 14.1 PostgreSQLへ接続できない

確認:

- `docker compose -f docker-compose.dev.yml ps`
- 本番/配置用Compose確認時は`docker compose ps`
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `ConnectionStrings__DefaultConnection`
- Dockerネットワーク上のホスト名が`postgres`になっているか

### 14.2 Migrationが失敗する

確認:

- DBが起動しているか
- 接続文字列が正しいか
- 既存MigrationとDB状態がずれていないか
- 破壊的変更を含んでいないか

本番ではMigration前に必ずバックアップを取得する。

### 14.3 ログインできない

確認:

- 初期Admin Seedが成功しているか
- 既にAdminユーザーが存在する場合、Seedがパスワードを上書きしない仕様であること
- Data Protectionキーが永続化されているか
- Cookie Secure設定とHTTPSが一致しているか
- CaddyのForwarded HeadersがASP.NET Coreへ伝わっているか
- アプリAでは`Security__ForwardedHeadersEnabled=true`と`Security__AllowedForwardedHosts__0=<公開ホスト名>`が設定されているか

### 14.4 HTTPSに接続できない

確認:

- DNSがVPSへ向いているか
- 80/443が開いているか
- Caddyコンテナが起動しているか
- CaddyログにACMEエラーがないか

### 14.5 Gemini / Tavily / X検索が失敗する

確認:

- APIキーまたはBearer Tokenが設定されているか
- 環境変数名がOptionsクラスと一致しているか
- レート制限または月間安全上限に達していないか
- ログに秘密情報を出さず、エラーコードだけ確認する。

### 14.6 WordPress投稿が失敗する

確認:

- WordPress URLがHTTPSか
- Application Passwordが正しいか
- WordPress REST APIが有効か
- カテゴリIDが存在するか
- `HumanReviewRequired`によりPublishが抑止されていないか

### 14.7 Discord通知が届かない

確認:

- Webhook URLが正しいか
- Webhookが削除されていないか
- Discord側のレート制限に当たっていないか
- 通知本文が長すぎないか

## 15. セキュリティ確認チェックリスト

- [ ] `.env`がGit管理されていない。
- [ ] User Secrets、ローカル環境変数、またはGit管理外の`.env`に実APIキーを保存している。
- [ ] 開発用.NET SDKコンテナのUser Secrets保存先が必要に応じて永続化されている。
- [ ] appsettingsに秘密情報が入っていない。
- [ ] PostgreSQL 5432を外部公開していない。
- [ ] app 8080を外部公開していない。
- [ ] Caddyのみ80/443を公開している。
- [ ] Data Protectionキーが永続化されている。
- [ ] WordPress Application PasswordがDB暗号化保存される。
- [ ] Discord Webhook URLがDB暗号化保存される。
- [ ] ログにAPIキー、Webhook URL、Application Password、Cookieが出ていない。
- [ ] CaddyでHTTPSアクセスできる。
- [ ] Forwarded HeadersによりCookie Secureとリダイレクトが正しく動く。

## 16. 初回構築完了条件

local:

- [ ] `scripts/dotnet.ps1 --info`が成功する。
- [ ] `scripts/build.ps1`が開発用.NET SDKコンテナ経由で成功する。
- [ ] `scripts/test.ps1`が開発用.NET SDKコンテナ経由で成功する。
- [ ] `scripts/test-e2e.ps1`がホスト実行で成功する。
- [ ] `scripts/dotnet.ps1 tool restore`後に`scripts/dotnet.ps1 slopwatch analyze -d . --fail-on warning`が0件で成功する。
- [ ] PostgreSQLへMigration適用できる。
- [ ] 初期Adminでログインできる。
- [ ] 管理画面から2人目以降のAdminを追加または昇格できる。
- [ ] 記事一覧画面へアクセスできる。

docker-local:

- [ ] `scripts/scan-image.ps1 -ComposeFile docker-compose.yml -Build -ProvenanceOutputPath artifacts/scanned-images.json`が成功する。
- [ ] `scripts/production-compose.ps1 -ComposeFile docker-compose.yml -ComposeCommand 'up -d --no-build'`で`app`, `postgres`, `caddy`が起動し、image IDの照合が成功する。
- [ ] Caddy経由でアプリへアクセスできる。
- [ ] PostgreSQLデータが再起動後も保持される。
- [ ] Data Protectionキーが再起動後も保持される。

production:

- [ ] DNSがVPSへ向いている。
- [ ] 80/443のみ公開されている。
- [ ] HTTPS証明書がCaddyで発行される。
- [ ] app、postgres、caddyが自動再起動設定になっている。
- [ ] 本番DBバックアップ手順が確認済み。
- [ ] ログ、ヘルスチェック、Discord運用通知を確認できる。
