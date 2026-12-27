# 運用設計書

## 1. 目的

本書は、AIライティングツールをVPS上で安定運用するための運用方針、構成、監視、バックアップ、デプロイ、障害対応、セキュリティ運用を定義する。

対象技術は、Blazor Web App、ASP.NET Core、PostgreSQL、EF Core、BackgroundService、Docker Compose、Caddy、VPSである。

## 2. 前提

### 2.1 対象環境

| 項目 | 内容 |
| --- | --- |
| 実行環境 | Linux VPS |
| コンテナ管理 | Docker Compose |
| Web公開 | CaddyによるHTTPS終端、リバースプロキシ |
| アプリ | ASP.NET Core / Blazor Web App |
| DB | PostgreSQL |
| 非同期処理 | ASP.NET Core BackgroundService |
| 永続化 | Docker volume / VPS内ディスク |
| 外部連携 | AI API、Tavily Search API、X API Full-Archive Search、WordPress REST API、Discord Webhook |

### 2.2 運用対象サービス

| サービス | 役割 | 起動方式 |
| --- | --- | --- |
| `caddy` | HTTPS、リバースプロキシ、静的転送 | Docker Compose |
| `app` | Blazor UI、API、BackgroundService | Docker Compose |
| `postgres` | アプリケーションDB | Docker Compose |

MVPでは`app`サービス内でWebアプリとBackgroundServiceを同居させる。ジョブ量が増えた場合は、同一イメージから`web`と`worker`へ分離する。

## 3. 運用方針

- 本番環境への変更はDockerイメージ更新とCompose再起動で行う。
- DBデータ、Data Protectionキー、Caddyデータは永続volumeに保存する。MVPでは画像生成・画像アップロードを扱わない。
- 外部APIキーとDBパスワードは環境変数またはVPS上の秘密情報ファイルで管理する。WordPress Application PasswordとDiscord Webhook URLはユーザーが画面から登録し、DBへ暗号化保存する。
- 本番ログに秘密情報、プロンプト全文、外部APIレスポンス全文を出力しない。
- BackgroundServiceのジョブはDB上の状態で追跡し、コンテナ再起動後も再開できるようにする。
- 障害時は、アプリログ、ジョブログ、DB状態、外部APIレスポンスの順に切り分ける。
- 重大な操作は手順化し、属人化を避ける。

## 4. インフラ構成

### 4.1 論理構成

```mermaid
flowchart LR
    User["User Browser"] --> Internet["Internet"]
    Internet --> Caddy["Caddy :80/:443"]
    Caddy --> App["ASP.NET Core App :8080"]
    App --> Postgres["PostgreSQL :5432"]
    App --> Volume["App Storage Volume"]
    App --> External["External APIs"]
    Caddy --> CaddyData["Caddy Data Volume"]
    Postgres --> DbVolume["PostgreSQL Volume"]
```

### 4.2 ネットワーク方針

| 通信 | 公開範囲 | 備考 |
| --- | --- | --- |
| HTTP 80 | 外部公開 | CaddyがHTTPSへリダイレクト |
| HTTPS 443 | 外部公開 | CaddyでTLS終端 |
| App 8080 | Docker内部のみ | 外部公開しない |
| PostgreSQL 5432 | Docker内部のみ | VPS外部へ公開しない |

### 4.3 VPS要件

| 項目 | MVP目安 | 備考 |
| --- | --- | --- |
| CPU | 2 vCPU以上 | AI生成自体は外部API依存 |
| メモリ | 2GB以上 | PostgreSQL、.NET、Caddyを同居 |
| ディスク | 40GB以上 | DB、ログ、バックアップを保存 |
| OS | Ubuntu LTS系 | Docker公式サポートを優先 |
| swap | 1GB以上 | 小規模VPSでのOOM抑止 |

## 5. Docker Compose運用

### 5.1 Compose管理方針

- スキャン以降にイメージを解決・起動する`up`と`run`は、すべて`scripts/production-compose.ps1`経由にし、
  スキャンで記録したimage IDで起動する。`docker compose up`を直接使わない（14.2）。
- イメージを差し替えるときは、14.2の順序でビルドとスキャンをやり直してから反映する。ラッパーは`build`・`pull`
  コマンドと`--build`・`--pull`を拒否する。
- 止めたコンテナをそのまま再開するときは`docker compose start`を使う。イメージの解決もコンテナの作り直しも
  起きない（19.4）。
- `postgres`のvolumeは削除しない。
- 本番では`restart: unless-stopped`を設定する。
- `app`はヘルスチェック成功後にCaddyから疎通確認する。
- `app`コンテナのhealthcheckは`/health/ready`を確認し、付属Caddyは`service_healthy`後に起動する。
- ホストの共通Caddyを使う場合は`docker-compose.shared-caddy.yml`を重ね、appを`127.0.0.1`へ公開し、付属Caddyを起動しない。PostgreSQLのループバック公開はCaddy要件ではなく、既存互換の保守用経路として扱う。

### 5.2 サービス起動順

| 順序 | サービス | 条件 |
| --- | --- | --- |
| 1 | `postgres` | DB accepting connections |
| 2 | `app` | DB接続、マイグレーション適用済み |
| 3 | `caddy` | `app`のHTTP応答確認 |

`depends_on`だけではアプリケーションレベルの準備完了を保証しないため、アプリ側にreadiness health checkを実装する。

### 5.3 永続volume

| Volume | 保存内容 | バックアップ対象 |
| --- | --- | --- |
| `postgres_data` | PostgreSQLデータ | 対象 |
| `app_storage` | MVPでは画像保存に使用しない。後続フェーズの添付ファイル、エクスポートファイル用 | 後続フェーズで対象 |
| `app_keys` | ASP.NET Core Data Protectionキー | 対象 |
| `caddy_data` | Caddy証明書、ACME情報 | 対象 |
| `caddy_config` | Caddy設定 | 対象 |

## 6. Caddy運用

### 6.1 役割

- HTTP/HTTPSの外部公開口となる。
- Let's Encrypt等によるTLS証明書を自動取得・更新する。
- ASP.NET Coreアプリへリバースプロキシする。
- 必要に応じてアクセスログを出力する。

### 6.2 Caddyfile方針

```text
example.com {
    encode zstd gzip

    reverse_proxy app:8080 {
        header_up X-Forwarded-Proto {scheme}
        header_up X-Forwarded-Host {host}
    }

    log {
        output file /var/log/caddy/access.log
        format json
    }
}
```

実ドメインは本番環境で設定する。ASP.NET Core側ではForwarded Headersを有効にし、HTTPSリダイレクト、Cookie Secure属性、認証リダイレクトURLが正しく動作することを確認する。

### 6.3 TLS証明書

| 項目 | 方針 |
| --- | --- |
| 取得 | Caddyの自動取得を使用 |
| 更新 | Caddyの自動更新に任せる |
| 保存 | `caddy_data` volume |
| 障害時 | DNS、80/443公開、Caddyログを確認 |

## 7. アプリケーション運用

### 7.1 実行モード

| 項目 | 値 |
| --- | --- |
| `ASPNETCORE_ENVIRONMENT` | `Production` |
| 待受URL | `http://+:8080` |
| 公開URL | `https://{domain}` |
| ログ形式 | JSONまたは構造化ログ |

### 7.2 ヘルスチェック

| エンドポイント | 用途 | 内容 | 公開範囲 |
| --- | --- | --- | --- |
| `/health/live` | liveness | プロセス生存確認 | 匿名。外形監視のため公開 |
| `/health/ready` | readiness | PostgreSQL接続、BackgroundService状態確認 | 匿名。ただしCaddyがインターネットからのアクセスを404で拒否 |
| `/health/deps` | 依存先確認 | 外部APIの簡易疎通 | 管理者限定 |

`/health/live`は軽量にし、外部APIを呼び出さない。外部API障害でコンテナが不必要に再起動されないようにする。

`/health/ready`はDBとBackgroundServiceの稼働状態を返すため、同梱Caddyの`Caddyfile`で
`remote_ip private_ranges`以外からのアクセスを404にする。VPS上や`app`コンテナのhealthcheckからは通る。
共通Caddy構成（`docker-compose.shared-caddy.yml`）ではリポジトリの`Caddyfile`が読まれないため、
VPS側の共通Caddyに同じ制限を設定する。

VPS上から確認する場合は、ループバック経由でリクエストする。

```bash
# 同梱Caddy構成
curl -fsS --resolve example.com:443:127.0.0.1 https://example.com/health/ready

# 共通Caddy構成（appは127.0.0.1へのみ公開）
curl -fsS http://127.0.0.1:8081/health/ready
```

### 7.3 設定値

| 種別 | 管理方法 | 例 |
| --- | --- | --- |
| 非秘密情報 | `appsettings.Production.json`または環境変数 | 文字数上限、ジョブ並列数 |
| 秘密情報 | VPS上の`.env`またはsecret file | DBパスワード、AI APIキー |
| ユーザー設定 | DB | WordPress連携先、通知設定 |
| 実行時状態 | DB | ジョブ状態、使用量、失敗理由 |

`.env`やsecret fileはGit管理しない。

### 7.4 Data Protection

ASP.NET CoreのCookie認証や一部トークン保護に必要なData Protectionキーは、コンテナ再作成で失われないよう永続volumeへ保存する。

| 項目 | 方針 |
| --- | --- |
| 保存先 | `app_keys` volume |
| 暗号化 | VPS単体運用ではファイル権限で保護。必要に応じて証明書保護 |
| バックアップ | 対象 |
| 注意 | キー喪失時は既存ログインセッション等が無効になる |

## 8. PostgreSQL運用

### 8.1 基本方針

- PostgreSQLは外部公開しない。
- アプリ用DBユーザーは必要最小権限にする。
- 管理者用DBユーザーとアプリ用DBユーザーを分ける。
- マイグレーション実行はデプロイ手順内で管理する。
- バックアップは`pg_dump`を基本とする。

### 8.2 接続管理

| 項目 | 方針 |
| --- | --- |
| 接続文字列 | 環境変数で指定 |
| SSL | Docker内部通信のためMVPでは不要。外部DB利用時は必須 |
| Pooling | Npgsql既定値を基準に負荷確認後調整 |
| タイムアウト | 接続、コマンドともに明示設定を検討 |

### 8.3 マイグレーション

| タイミング | 方針 |
| --- | --- |
| 開発 | `scripts/db-migrate.ps1`。ローカルツールマニフェストの`dotnet-ef 10.0.16`を使用 |
| 本番 | デプロイ手順内で明示実行 |
| 自動適用 | MVPでは避ける。起動時自動適用は小規模運用のみ検討 |
| ロールバック | DBバックアップ取得後に実施 |

本番マイグレーション前には必ずDBバックアップを取得する。
本番Composeでは`production-compose.ps1 -ComposeCommand '--profile tools run --rm migrate'`を使用し、リポジトリのローカルツールマニフェストで`dotnet-ef 10.0.16`へ固定する。appコンテナへSDKやEF CLIは含めない。

## 9. BackgroundService運用

### 9.1 監視対象

| 項目 | 正常基準 |
| --- | --- |
| 待機ジョブ数 | 継続的に増え続けない |
| 実行中ジョブ数 | 設定した並列数以内 |
| 失敗ジョブ数 | 突発的増加がない |
| リトライ回数 | 上限到達が頻発しない |
| 平均処理時間 | 設定した目安内 |
| 外部APIエラー率 | 連続失敗がない |
| 検索キャッシュ削除Worker | 定期実行され、期限切れ生データが残り続けない |

### 9.2 ジョブ復旧方針

| 状態 | 復旧方針 |
| --- | --- |
| `Queued` | 通常処理対象 |
| `Running` | `LockedAt`の期限切れ後、再試行可能なら`Queued`へ戻す |
| `Queued` + `NextRunAt`未来 | `NextRunAt`到達後に再実行 |
| `Failed` | MVPでは記事詳細・生成結果画面から再実行可。管理者向け横断画面での復旧は後続フェーズ |
| `Succeeded` | 再実行しない |
| `Canceled` | 再実行しない |

コンテナ再起動時に`Running`のまま残ったジョブは、ロック期限切れ後に再取得する。

### 9.3 ジョブ停止

- 通常停止時は`CancellationToken`を尊重し、実行中の処理を安全に中断する。
- 外部API呼び出し中の中断は、保存済みステップを基準に再開または再実行する。
- WordPress投稿など副作用のある処理は、冪等キーまたは投稿履歴で二重投稿を防ぐ。

## 10. ログ設計

### 10.1 ログ種別

| ログ | 出力元 | 用途 |
| --- | --- | --- |
| アクセスログ | Caddy | リクエスト状況、攻撃兆候 |
| アプリログ | ASP.NET Core | API、画面、認証、例外 |
| ジョブログ | BackgroundService | 生成、投稿、通知の追跡 |
| DBログ | PostgreSQL | 接続、遅延、エラー |
| 外部連携ログ | Infrastructure | API失敗、レート制限、タイムアウト |

### 10.2 ログ項目

| 項目 | 内容 |
| --- | --- |
| `timestamp` | 発生時刻 |
| `level` | `Information` / `Warning` / `Error` |
| `traceId` | HTTPリクエスト追跡ID |
| `userId` | 対象ユーザーID |
| `jobId` | ジョブID |
| `articleId` | 記事ID |
| `provider` | 外部APIプロバイダー |
| `eventName` | イベント名 |
| `elapsedMs` | 処理時間 |
| `errorCode` | アプリ内エラーコード |

### 10.3 ログ禁止項目

- APIキー
- DBパスワード
- WordPress Application Password
- Discord Webhook URL
- 認証Cookie
- ユーザーの秘密メモ
- AIプロンプト全文
- 外部APIレスポンス全文

必要な場合は、トークン数、文字数、ハッシュ値、エラーコードのみ記録する。

### 10.4 ログローテーション

| 対象 | 方針 |
| --- | --- |
| Dockerログ | `json-file`の`max-size`、`max-file`を設定 |
| Caddyアクセスログ | 日次またはサイズベースでローテーション |
| PostgreSQLログ | サイズベースでローテーション |
| 保存期間 | MVPは14日から30日 |

## 11. 監視設計

### 11.1 監視項目

| 分類 | 項目 | 閾値例 |
| --- | --- | --- |
| 死活 | HTTPS応答 | 2回連続失敗 |
| アプリ | `/health/ready` | 2回連続失敗 |
| DB | 接続可否 | 1分以上不可 |
| リソース | CPU | 80%以上が10分継続 |
| リソース | メモリ | 85%以上が10分継続 |
| リソース | ディスク | 80%以上 |
| ジョブ | `Failed`件数 | 1時間で5件以上 |
| ジョブ | `Queued`滞留 | 30分以上 |
| 外部API | レート制限 | 連続発生 |
| Tavily | 検索失敗率 | 連続失敗または429増加 |
| X API | Full-Archive Search失敗率 | 連続失敗または429増加 |
| X API | 月間取得件数 | 10,000から50,000 postsの安全上限に近づく |
| 検索キャッシュ | キャッシュヒット率 | 急激な低下 |
| 検索データ保持 | 期限切れX投稿生データ | 環境別TTL超過が残らない |
| TLS | 証明書期限 | 14日未満 |

### 11.2 通知先

| 通知種別 | 通知先 |
| --- | --- |
| サービス停止 | 管理者メールまたはDiscord |
| ジョブ大量失敗 | Discord |
| ディスク逼迫 | 管理者メール |
| バックアップ失敗 | 管理者メールまたはDiscord |

MVPではVPS外部の簡易死活監視サービスとDiscord通知を組み合わせる。

### 11.3 メトリクス

将来的にPrometheus等を導入する場合、以下を収集対象とする。

| メトリクス | 内容 |
| --- | --- |
| `http_requests_total` | HTTPリクエスト数 |
| `http_request_duration_seconds` | HTTP応答時間 |
| `background_jobs_total` | ジョブ数 |
| `background_job_duration_seconds` | ジョブ処理時間 |
| `external_api_errors_total` | 外部APIエラー数 |
| `ai_tokens_used_total` | AI使用トークンまたは文字数 |
| `db_query_duration_seconds` | DBクエリ時間 |

## 12. バックアップ設計

### 12.1 バックアップ対象

| 対象 | 方式 | 頻度 |
| --- | --- | --- |
| PostgreSQL | `pg_dump` | 日次 |
| app_keys | `tar` | 変更時、日次 |
| caddy_data | `tar` | 週次 |
| Compose設定 | Git管理または別途保管 | 変更時 |
| 環境変数テンプレート | 秘密値を除いてGit管理 | 変更時 |

MVPでは画像ファイルや添付ファイルを保存しないため、`app_storage`はバックアップ対象に含めない。後続フェーズでファイル保存を追加した時点で対象に加える。

### 12.2 保存期間

| 種別 | 保存期間 |
| --- | --- |
| 日次バックアップ | 7日 |
| 週次バックアップ | 4週 |
| 月次バックアップ | 3か月 |

小規模運用では、容量を確認しながら保存期間を調整する。

### 12.3 保存先

| 保存先 | 方針 |
| --- | --- |
| VPS内 | 短期復旧用 |
| 外部ストレージ | 災害復旧用 |

VPS内バックアップだけではVPS障害に対応できないため、最低1日1回は外部ストレージへ退避する。

### 12.4 バックアップ検証

- 月1回、検証環境でリストア手順を実行する。
- `pg_dump`ファイルの存在だけでなく、DBへ復元できることを確認する。
- MVPでは画像データを保存しないため、画像と記事データの参照整合性確認は行わない。
- Data Protectionキー復元後にログインセッションや保護データの挙動を確認する。

## 13. リストア設計

### 13.1 DBリストア手順

1. 現在のサービス状態を確認する。
2. 必要に応じて`app`を停止する。
3. 現在のDB volumeまたはDBを退避する。
4. 対象バックアップを展開する。
5. `psql`または`pg_restore`で復元する。
6. `app`を起動する。
7. `/health/ready`を確認する。
8. 管理画面で記事、ジョブ、WordPress設定を確認する。

### 13.2 ファイルリストア手順

MVPでは画像ファイルや添付ファイルを保存しないため、ファイルリストアは通常不要。後続フェーズで`app_storage`をバックアップ対象に追加した場合は以下を手順化する。

1. `app`を停止する。
2. `app_storage`の現在状態を退避する。
3. バックアップを展開する。
4. ファイル所有者と権限を確認する。
5. `app`を起動する。
6. 記事詳細、投稿画面で参照確認する。

### 13.3 RTO/RPO

| 指標 | MVP目標 |
| --- | --- |
| RTO | 4時間以内 |
| RPO | 24時間以内 |

有料ユーザーや業務利用が増えた場合は、バックアップ頻度と冗長化を見直す。

## 14. デプロイ設計

### 14.1 デプロイ前確認

- Gitの対象ブランチ、タグを確認する。
- テスト結果を確認する。
- `RELEASE_NOTES.md`に対象リリースの変更概要があることを確認する。
- NuGetとDockerイメージの脆弱性スキャンが通っていることを確認する。詳細は[CI/CD設計](ci-cd-design.md)。
- VPSにPowerShell 7が入っていることを確認する。本番成果物のスキャンに必要。
- DBマイグレーション有無を確認する。
- 外部API仕様変更や設定追加の有無を確認する。
- `.env`に必要な環境変数が存在することを確認する。`.env.production.example`との差分で確認する。
- 共通Caddy構成の場合、VPS側の共通Caddyで`/health/ready`が外部から遮断されていることを確認する。リポジトリの`Caddyfile`は読まれない。
- 本番DBバックアップと`app_keys`のバックアップの取得手順を確認する。取得自体は14.2の順序で行う。スキャン成功後、Migration前が正しいタイミングになる。

### 14.2 デプロイ手順

1. 本番VPSへログインする。
2. 対象リリースのソースを配置する。
3. Caddyコンテナ構成の場合、`scripts/preflight-external-caddy.ps1`を実行する。何も変更しないので、必ずここで行う。
4. `scripts/scan-image.ps1 -ComposeFile docker-compose.yml -Build -ProvenanceOutputPath artifacts/scanned-images.json`でイメージをビルドし、同じ成果物をスキャンする。DBへ触れる前に行う。ここで失敗したら中断し、DBは変更しないまま残す。manifestも書かれない。
5. マイグレーションを行う場合は、`scripts/scan-image.ps1 -ComposeFile docker-compose.yml -ComposeProfile tools -ServiceName migrate -ScanReceiptOutputPath artifacts/scanned-migrate.json`でmigrateイメージをスキャンする。これもDBへ触れる前に行う。
6. `docker compose stop app`でappを停止する。
7. 本番DBバックアップと`app_keys`のバックアップを取得する。
8. 必要に応じて`scripts/production-compose.ps1 -ComposeFile docker-compose.yml -ComposeCommand '--profile tools run --rm migrate'`でDBマイグレーションを実行する。
9. `scripts/production-compose.ps1 -ComposeFile docker-compose.yml -ComposeCommand 'up -d --no-build app'`でサービスを更新する。`--build`を付けない。付けるとスキャンを通した成果物ではなく、その場で作り直した別の成果物が動く。
10. `docker compose ps`で起動状態を確認する。
11. 公開URLから`curl -fsS`で`/health/live`を確認する。`/health/ready`はVPS上からループバック経由で確認する。7.2参照。
12. 管理者でログインし、`/health/deps`が`Healthy`であることを確認する。外部APIキーの設定漏れはここでしか検知できない。
13. 記事一覧、記事作成ジョブ登録を確認する。
14. Caddyログとアプリログに異常がないことを確認する。

migrateのスキャンを別実行にしているのは、migrateが`tools` profileにいて手順4のスコープへ入らないためである。
このサービスは本番DBへ書き込む唯一のコンポーネントなので、イメージはComposeファイル内でdigest固定し、
デプロイのたびにゲートを通す。`-ServiceName`があるので、手順4で見た3イメージを再スキャンしない。
長期稼働サービスのmanifestへは入れず、migrateだけを記録する単回使用receiptを別に作る。
`production-compose.ps1`はreceiptの鮮度、scannerとDB metadata、Composeのdigest、ローカルimage IDを検証し、
Migration開始前に原子的に消費する。失敗時も再利用しない。詳細は[CI/CD設計](ci-cd-design.md)「migrateイメージ」を参照。

preflightを最初に置くのも、スキャンをMigrationより前に置くのと同じ理由である。外部ネットワークの
不在は`docker compose config`では検出できず、`docker compose up`で初めて失敗する。手順の末尾で
それに当たると、ビルド、app停止、バックアップ、Migrationまで進んだ後で止まる。構成の詳細は
[環境構築](environment-setup.md)7.12を参照。

スキャンをMigrationより前に置くのは、順序を逆にすると失敗時の状態が壊れるためである。
Migrationを先に適用してからスキャンが失敗すると、新しいスキーマだけがDBへ入り、
旧appがそれに接続したまま残る。手順を中断しても元に戻らない状態になる。
スキャンが先なら、失敗しても変わっているのはビルド成果物だけで、DBと稼働中のappは無傷で済む。
CIの`docker-production`ジョブも同じ順序で動く。

起動に`docker compose up`を直接使わないのは、`--no-build`だけではスキャンを通った成果物が起動する保証に
ならないためである。Composeでは`--env-file`よりシェルの環境変数が優先されるので、`APP_IMAGE`をexportした
シェルでデプロイすると、別のイメージが**正常に**起動する。`production-compose.ps1`はスキャン時に記録した
image IDをmanifestから読んで渡し、`up`の後に起動中コンテナの`.Image`を突き合わせる。詳細は
[CI/CD設計](ci-cd-design.md)「スキャンした成果物を起動する」を参照。

**スキャン以降にイメージを解決・起動する`up`と`run`は、すべてラッパー経由にする。** 一部だけタグ解決に
すると、同じ実行の中でpostgresの解決結果が変わり、Composeが稼働中のコンテナを作り直す。両スクリプトの
既定は付属Caddy構成の`docker-compose.yml`である。ホストCaddyまたは外部Caddy構成では、対応するoverrideを
加えた同じ`-ComposeFile`を両方へ明示する。

`-ComposeCommand`へ`-f`、`--profile`等のComposeグローバルオプションを追加してはいけない。
manifest検証後にサービス範囲が変わるのを防ぐため、ラッパーが拒否する。唯一の例外は、別途リスクを管理する
`--profile tools run --rm migrate`の完全一致コマンドである。`up`後は、他サービスが稼働しているだけでは
成功とせず、コマンドが選択した各サービスに稼働中コンテナがあり、そのimage IDが一致することを確認する。

appを停止してからバックアップとMigrationを行うのは、Migration中に旧appが新しいスキーマへ
書き込むのを防ぐためである。停止から`up -d --no-build`までがダウンタイムになる。

上記コマンドは付属Caddy構成の例である。ホストCaddyまたは外部Caddyコンテナを使う場合は
[環境構築](environment-setup.md#712-vps上の共通caddyを使う場合)の構成別コマンドを使い、
スキャンと全ラッパー呼び出しへ同じ`-ComposeFile`を明示する。

CIでスキャンしたイメージはレジストリへ push していないため、VPSへは配布されない。
本番へ出る成果物はVPS上でビルドしたものになるので、ゲートもVPS上で通す必要がある。
CIのスキャンはコード変更時点の確認であり、本番成果物の保証ではない。

### 14.3 ロールバック方針

| 状況 | 対応 |
| --- | --- |
| アプリ起動失敗 | 前バージョンのイメージへ戻す |
| マイグレーション前 | 前バージョンへ戻す |
| マイグレーション後 | DBバックアップから復元するか、互換性のある前バージョンへ戻す |
| 外部API障害 | 対象機能を停止、ジョブを再試行待ちにする |

DBスキーマ変更を含むリリースでは、アプリの前後方互換性を優先する。

## 15. 障害対応設計

### 15.1 障害分類

| 分類 | 例 |
| --- | --- |
| Web停止 | HTTPS接続不可、Caddy停止 |
| App停止 | コンテナ終了、起動失敗 |
| DB障害 | 接続不可、ディスク不足、ロック滞留 |
| ジョブ障害 | 生成停止、失敗大量発生 |
| 外部API障害 | AI APIエラー、Tavily検索失敗、X投稿検索失敗、WordPress投稿失敗、Discord通知失敗 |
| データ障害 | 記事欠損、二重投稿 |
| セキュリティ | 不正ログイン、秘密情報漏えい疑い |

### 15.2 初動

1. 影響範囲を確認する。
2. 直近のデプロイ、設定変更、外部API障害情報を確認する。
3. `docker compose ps`でサービス状態を確認する。
4. Caddy、app、postgresのログを確認する。
5. `/health/live`を確認する。`/health/ready`はVPS上からループバック経由で確認する。7.2参照。
6. 必要に応じて一時的にジョブ投入を停止する。

### 15.3 主な切り分け

| 症状 | 確認箇所 | 対応 |
| --- | --- | --- |
| HTTPSに接続できない | DNS、Caddy、80/443、証明書 | Caddy再起動、DNS確認 |
| ログインできない | Cookie、Data Protectionキー、DB | キーvolume、認証ログ確認 |
| 記事作成が進まない | ジョブ状態、Workerログ、外部API | ジョブ再実行、APIキー確認 |
| 検索結果が取得できない | Tavily APIキー、X Bearer Token、検索条件、レート制限 | 条件見直し、キャッシュ利用、再試行 |
| WordPress投稿失敗 | URL、認証、カテゴリ、REST API | 接続テスト、資格情報更新 |
| 通知が届かない | Discord Webhook URL、HTTPステータス、APIレスポンス | 送信テスト、設定確認 |
| DB接続失敗 | postgres状態、接続文字列、ディスク | DB再起動、容量確保 |

### 15.4 事後対応

- 障害発生時刻、検知時刻、復旧時刻を記録する。
- 原因、影響範囲、対応内容、再発防止策を記録する。
- 必要に応じて監視閾値、ログ、ジョブリトライ設定を見直す。

## 16. セキュリティ運用

### 16.1 VPS

- SSHは公開鍵認証を使用する。
- パスワードログインを無効化する。
- root直接ログインを無効化する。
- OSパッケージを定期更新する。
- 80/443/SSH以外は原則公開しない。
- SSHポートは必要に応じて接続元制限を行う。

### 16.2 アプリ

- 管理者機能は認証必須にする。
- ユーザーごとの記事、WordPress設定、ジョブは認可で分離する。
- 初期AdminはSeedで作成し、2人目以降のAdminは管理画面から追加または昇格する。
- Adminロール追加、降格、無効化は監査ログへ記録する。
- 本人退会と管理者によるユーザー削除は物理削除であり、対象ユーザーに紐づく業務データも削除される。
- 本人退会では、現在パスワード確認、Runningジョブなし、最後のAdminではないことを確認する。
- 管理者によるユーザー削除では、削除前に対象ユーザー、Runningジョブ有無、最後のAdminではないことを確認する。
- 最後のAdminユーザーの降格、無効化、削除は拒否する。
- CSRF対策を有効化する。
- Cookieは`Secure`、`HttpOnly`、`SameSite`を適切に設定する。
- 外部入力をHTML表示する場合はXSS対策を行う。
- WordPress Application Passwordは平文表示しない。

### 16.3 秘密情報

| 秘密情報 | 運用 |
| --- | --- |
| AI APIキー | 環境変数、定期ローテーション |
| Tavily APIキー | 環境変数、ログ出力禁止 |
| X API Bearer Token | 環境変数、ログ出力禁止 |
| DBパスワード | 強固な値、Git管理禁止 |
| WordPress Application Password | DB暗号化保存、画面再表示不可 |
| Discord Webhook URL | DB暗号化保存、ログ出力禁止 |
| Caddy証明書 | volume権限保護 |

初期Adminパスワードは初回Seed後にローテーションし、`.env`または秘密情報ファイルから削除または無効化する運用を推奨する。

### 16.4 インシデント時

秘密情報漏えいが疑われる場合は、対象キーを即時無効化し、再発行する。影響範囲を確認し、該当期間のアクセスログ、ジョブログ、外部連携ログを確認する。

## 17. パフォーマンス運用

### 17.1 監視観点

- 記事一覧の応答時間
- 記事詳細の表示時間
- ジョブ登録APIの応答時間
- BackgroundServiceの平均処理時間
- DBクエリ時間
- 外部API待ち時間

### 17.2 改善方針

| 課題 | 方針 |
| --- | --- |
| 記事一覧が遅い | ページング、インデックス、必要列のみ取得 |
| ジョブが滞留する | 並列数調整、worker分離 |
| DB負荷が高い | クエリ最適化、インデックス追加 |
| 外部API待ちが長い | タイムアウト、リトライ、段階保存 |

## 18. 定期メンテナンス

### 18.1 日次

- サービス死活確認
- バックアップ成功確認
- ジョブ失敗件数確認
- ディスク使用量確認
- 期限切れ検索キャッシュ削除結果確認
- X投稿生データの環境別TTL超過残存確認

### 18.2 週次

- OS、Docker、アプリログのエラー傾向確認
- PostgreSQLバックアップの外部退避確認
- Caddy証明書更新状況確認
- 不要な一時ファイル、古いログの削除
- Tavilyメタデータ、X集計データの保持件数確認
- X API Full-Archive Searchの月間取得件数確認

### 18.3 月次

- リストア訓練
- セキュリティ更新適用
- 外部APIキー、WordPress連携失敗状況の棚卸し
- DBサイズ、記事数、ジョブ数の増加傾向確認
- 監視閾値の見直し
- 検索キャッシュ保持期間の見直し
- トピック判定辞書の見直し
- 誤判定ログ、手動修正履歴、テストケース追加状況の確認
- 公開済み記事の更新対象、統合候補、削除候補の確認

### 18.4 トピック判定辞書メンテナンス

| 項目 | 方針 |
| --- | --- |
| 担当 | 運営者本人 |
| 更新頻度 | 月1回 + 誤判定に気づいた時 |
| 更新対象 | strict判定キーワード、除外キーワード、トピックカテゴリ、TTLポリシー |
| 管理形式 | YAMLまたはJSON |
| 反映条件 | テストケース追加、判定結果確認後に反映 |

### 18.5 検索キャッシュ保持期間

| 環境 | Tavily検索結果JSON | Tavily本文・要約・スニペット | X投稿生データ | X ID | X表示・公開前 |
| --- | --- | --- | --- | --- | --- |
| `dev` | 24時間 | 24時間 | 6時間 | 長期保持可 | 任意 |
| `staging` | 6時間 | 24時間 | 6時間 | 長期保持可 | 推奨 |
| `production` | 24時間 | 7日 | 24時間 | 長期保持可 | 必ず再取得 |
| `strict` | 24時間 | 24時間 | 1時間 | 長期保持可 | 必ず再取得 |

productionとstrictでは、X投稿を画面表示またはWordPress投稿本文に引用する前に必ず再取得し、削除、非公開化、編集の有無を確認する。

### 18.6 AIモデル切り替えとロールバック

既定モデルを切り替える場合は、シードの`SortOrder`、`GeminiOptions.DefaultModel`、`appsettings.json`とDocker Composeの既定値、実環境の`AiProviders__Gemini__Model`を更新する。`GeminiOptions.Model`は設定バインドされるため、定数だけを変更しても実効値は変わらない。旧モデルは`AiModelSettings`から削除せず、選択可能な状態で残す。

モデル解決順は「ジョブPayloadの`GenerationModel`」「記事の`GenerationModel`」「`AiProviders__Gemini__Model`」であり、ジョブ実行時に`AiModelSettings.Enabled`を再検証しない。このためロールバックは影響範囲ごとに対応する。

| 対象 | 対応 |
| --- | --- |
| 新規記事の選択肢 | 対象モデルの`AiModelSettings.Enabled`を`false`にする。シードは既存行の`Enabled`を上書きしないため再起動後も維持される |
| 既存記事 | 保存済みの`GenerationModel`は変わらないため、必要に応じて旧モデルへ変更する |
| 登録済みジョブ | Payloadの`GenerationModel`は変わらないため、ジョブ状態に応じてキャンセルまたは再登録する |
| 既定値の完全復元 | シード、コードと設定ファイルの既定値（`GeminiOptions.DefaultModel`、`appsettings.json`、Docker Compose）、および実環境の`AiProviders__Gemini__Model`を旧モデルへ戻して再デプロイする |

`AiProviders__Gemini__Model`はフォールバック設定であり、単独ではロールバック手段にならない。

## 19. 運用コマンド例

実際のサービス名、Composeファイル名、パスは本番環境に合わせて調整する。

### 19.1 状態確認

```bash
docker compose ps
docker compose logs --tail=200 app
docker compose logs --tail=200 postgres
docker compose logs --tail=200 caddy
```

### 19.2 再起動

```bash
docker compose restart app
docker compose restart caddy
```

### 19.3 PostgreSQLバックアップ

```bash
mkdir -p backups
chmod 700 backups

BACKUP_FILE="backups/web_writing_tool_$(date +%Y%m%d_%H%M%S).dump"
docker compose exec -T postgres \
  sh -c 'pg_dump \
    --format=custom \
    --no-owner \
    --no-privileges \
    --username "$POSTGRES_USER" \
    "$POSTGRES_DB"' > "$BACKUP_FILE"

sha256sum "$BACKUP_FILE" > "$BACKUP_FILE.sha256"
ls -lh "$BACKUP_FILE" "$BACKUP_FILE.sha256"
```

注意:

- 本番Migration前とデプロイ前には必ずバックアップを取得する。
- `.env`に定義した`POSTGRES_DB`、`POSTGRES_USER`を使う。
- バックアップファイルはDB内容を含むため、VPS上では権限を制限し、外部ストレージへ退避する。
- `app_keys`もCookieと暗号化済みデータの復号に必要なため、DBバックアップと同じタイミングで退避する。

Data Protectionキーのバックアップ:

```bash
KEYS_BACKUP_FILE="backups/app_keys_$(date +%Y%m%d_%H%M%S).tar.gz"
docker run --rm \
  -v web-writing-tool_app_keys:/source:ro \
  -v "$(pwd)/backups:/backup" \
  alpine:3.20 \
  tar -czf "/backup/$(basename "$KEYS_BACKUP_FILE")" -C /source .

sha256sum "$KEYS_BACKUP_FILE" > "$KEYS_BACKUP_FILE.sha256"
```

### 19.4 PostgreSQLリストア

リストアは既存DBを書き換えるため、必ず対象バックアップ、Gitリビジョン、現在のサービス状態を確認してから実行する。

```bash
RESTORE_FILE="backups/web_writing_tool_YYYYMMDD_HHMMSS.dump"
sha256sum -c "$RESTORE_FILE.sha256"

docker compose ps
docker compose stop app

SAFETY_BACKUP_FILE="backups/pre_restore_$(date +%Y%m%d_%H%M%S).dump"
docker compose exec -T postgres \
  sh -c 'pg_dump \
    --format=custom \
    --no-owner \
    --no-privileges \
    --username "$POSTGRES_USER" \
    "$POSTGRES_DB"' > "$SAFETY_BACKUP_FILE"

docker compose exec -T postgres \
  sh -c 'pg_restore \
    --clean \
    --if-exists \
    --no-owner \
    --no-privileges \
    --username "$POSTGRES_USER" \
    --dbname "$POSTGRES_DB"' < "$RESTORE_FILE"

docker compose start app
curl -fsS --resolve example.com:443:127.0.0.1 https://example.com/health/ready
```

appの再開には`docker compose start app`を使う。止めたコンテナをそのまま再開するので、イメージの再解決や
コンテナの作り直しが起きない。`docker compose up`を直接使うと、シェルの`APP_IMAGE`や`.env`のタグから
イメージを解決し直し、スキャンしていないイメージでappが起動したり、稼働中のpostgresが作り直されたりしうる（14.2）。

復元後確認:

- `/health/ready`が成功する。
- 管理者ログイン、記事一覧、記事詳細、ジョブ一覧が確認できる。
- WordPress設定とDiscord通知設定が暗号化データとして復号できる。
- 復元対象時点以降のデータが失われることを関係者へ共有済みである。

Data Protectionキーのリストアが必要な場合:

```bash
KEYS_RESTORE_FILE="backups/app_keys_YYYYMMDD_HHMMSS.tar.gz"
docker compose stop app
docker run --rm \
  -v web-writing-tool_app_keys:/target \
  -v "$(pwd)/backups:/backup:ro" \
  alpine:3.20 \
  tar -xzf "/backup/$(basename "$KEYS_RESTORE_FILE")" -C /target
docker compose start app
curl -fsS --resolve example.com:443:127.0.0.1 https://example.com/health/ready
```

### 19.5 ヘルスチェック

```bash
# インターネットから確認できるのは /health/live だけ
curl -fsS https://example.com/health/live

# /health/ready はVPS上からループバック経由で確認する
curl -fsS --resolve example.com:443:127.0.0.1 https://example.com/health/ready
```

## 20. 運用受け入れ基準

- VPS上で`scripts/production-compose.ps1`経由の`up -d --no-build`により全サービスが起動し、起動中のイメージが
  スキャンで記録したimage IDと一致する。
- HTTPSでアプリへアクセスできる。
- `/health/live`、`/health/ready`が正常応答する。
- DB、Data Protectionキー、Caddyデータが永続化される。
- 日次DBバックアップが取得され、リストア検証ができる。
- アプリログ、ジョブログ、Caddyログを確認できる。
- 記事作成ジョブの失敗を検知できる。
- WordPress投稿失敗、Discord通知失敗を追跡できる。
- デプロイ手順とロールバック方針が定義されている。
- 秘密情報がGit、ログ、画面に露出しない。

## 21. MVP運用決定事項と見直し条件

MVPでは以下の初期方針を採用する。運用実績、利用者数、記事生成量、契約・プライバシーポリシー要件により見直す。

| 項目 | MVP方針 | 見直し条件 |
| --- | --- | --- |
| 本番ドメイン | 単一の本番FQDNを使用する。Cookie Domainは原則未設定とし、認証Cookieはホスト限定にする。Caddyfile、`PublicBaseUrl`、通知URLは同一ドメインを基準に設定する。 | サブドメイン間で認証共有が必要になった場合、またはステージング・本番のURL構成を分離する場合 |
| VPSスペック | 初期推奨値は2 vCPU、4GB RAM、80GB SSDとする。最低要件は4.3の2 vCPU、2GB RAM、40GB SSDを下限とする。 | CPU 80%以上が10分継続、メモリ85%以上が10分継続、ディスク80%以上、またはジョブ滞留が継続する場合 |
| 外部バックアップ先 | S3互換ストレージへ日次退避する。VPS内バックアップは短期復旧用、外部バックアップは災害復旧用として扱う。 | 添付ファイル保存開始、RPO短縮、有料ユーザー増加、またはバックアップ容量・費用が増加した場合 |
| 監視サービス | MVPでは外部Uptime監視サービスとDiscord通知を組み合わせる。`/health/live`を外部監視し、`/health/ready`とジョブ失敗は運用通知で確認する。 | SLA管理、メトリクス分析、リソース推移の可視化、オンコール運用が必要になった場合 |
| worker分離時期 | MVPでは`app`内のBackgroundServiceとして同居させ、同時実行数1を基本とする。 | `Queued`ジョブ滞留が30分以上続く、Web UI応答が悪化する、メモリ高止まりが発生する、またはジョブ種別ごとのスケール・再起動が必要になった場合 |
| ログ保存期間 | MVPでは30日保存を基本とする。Dockerログ、Caddyアクセスログ、PostgreSQLログはローテーションを設定する。 | 契約、監査、プライバシーポリシー、ディスク容量、インシデント調査要件により保存期間を変更する場合 |
| AI使用量制限 | MVPでは課金連動の月次集計ではなく、事故防止用の月間安全上限とユーザー別停止設定を扱う。上限到達時は新規ジョブ登録を拒否し、管理者へ通知する。 | 課金、プラン別上限、残量表示、Provider別トークン換算、月次集計を実装する段階 |

## 22. CDリリース候補通知運用

web-writing-toolのmain CI成功をinfraリポジトリ（`INFRA_REPOSITORY`）へ通知する運用手順を定義する。
設計と契約は[CI/CD設計](ci-cd-design.md)23章を正とする。通知はrepository_dispatchの送信までであり、
本番デプロイの実行、GHCR等外部レジストリへのイメージ配布、複数リポジトリの一括更新はこのリポジトリの
範囲外である。それらはinfra側（例: wwt-seo-infra）が行う。

### 22.1 設定するVariables / Secrets（web-writing-tool側）

リポジトリの Settings → Secrets and variables → Actions で設定する。

| 種別 | 名前 | 例 | 用途 |
| --- | --- | --- | --- |
| Repository Variable | `CD_ENABLED` | `true` | 文字列`"true"`と完全一致する場合だけ通知を有効化する。未設定・`false`・大文字小文字違いは無効のまま |
| Repository Variable | `INFRA_REPOSITORY` | `your-org/wwt-seo-infra` | 通知先。`owner/repository`形式 |
| Repository Variable | `CD_APP_ID` | `123456` | 通知用GitHub AppのApp ID |
| Repository Secret | `CD_APP_PRIVATE_KEY` | （PEM形式の秘密鍵） | 通知用GitHub Appの秘密鍵。改行を含むPEM全体を貼り付ける |

`CD_APP_PRIVATE_KEY`はGitHub Actions Secretとして扱い、`.env`や平文ファイルへ保存しない。値の運用は
16章「セキュリティ運用」16.3の秘密情報運用に準じる。

### 22.2 GitHub Appの準備（infra側の準備が必要）

通知用GitHub Appは**`INFRA_REPOSITORY`が指すリポジトリ（infra側）へインストールする**。
web-writing-tool自体へのインストールは不要である。web-writing-tool側はApp IDと秘密鍵から
インストールトークンを発行するだけであり、そのトークンはインストール先のリポジトリしか操作できない。

| 項目 | 内容 |
| --- | --- |
| 作成場所 | Organization または個人アカウントの Developer settings → GitHub Apps |
| インストール先 | infra側リポジトリのみ（Only select repositories）。web-writing-tool、seo-intelligence-platformへはインストールしない |
| Repository permissions | Contents: Read and write。`repository_dispatch`の送信に必要な権限のみを付与し、他の権限は付与しない |
| Webhook | 不要。Active のチェックを外してよい |
| 発行物 | App ID（→`CD_APP_ID`）、秘密鍵.pem（→`CD_APP_PRIVATE_KEY`） |

Contents: Read and writeは`repository_dispatch`送信に必要な権限としてGitHubのAPIドキュメントが
要求するものである。実際にSecretを設定し`CD_ENABLED=true`にした直後の初回送信で、権限不足による
HTTPエラー（401/403）が出ないことを受け入れ確認として行う。

infra側であらかじめ用意しておく必要があるもの（web-writing-tool側のCD実装には含まれない）:

- 上記GitHub Appの作成と、infra対象リポジトリへのインストール。
- `event_type: app-release-candidate-v1`のrepository_dispatchを受け取るworkflow。`client_payload`の
  `component`（本リポジトリからは常に`"wwt"`）から送信元リポジトリを特定し、`source_sha` /
  `source_run_id` / `source_run_attempt`以外の値（任意のURLやコマンド）は受け取らない設計にする。
- 受信した`source_sha`を使った検証、採用SHA更新PRの作成、本番デプロイの実装。

### 22.3 有効化手順

1. GitHub Appを作成し、infra側リポジトリへインストールする（22.2）。
2. web-writing-toolリポジトリへ`CD_APP_ID`、`CD_APP_PRIVATE_KEY`、`INFRA_REPOSITORY`を設定する。
3. `CD_ENABLED`を`true`に設定する。
4. mainへ変更をpushし、CIが成功することを確認する。
5. Actionsタブで`Notify release candidate`workflowが実行され、`gate`ジョブに続けて`notify`ジョブが
   走り、`リリース候補を通知済み`が表示されることを確認する。
6. infra側で対応する`repository_dispatch`（`app-release-candidate-v1`、`component: "wwt"`）を
   受信できたことを確認する。

`workflow_run`はワークフローファイルがデフォルトブランチに存在して初めて発火する。この仕組みを
追加するマージコミット自体が、その時点でファイルを含んだ状態でmainへ入るため、`CD_ENABLED=true`
など他の条件を満たしていれば、導入コミット自身のmain push CI成功から通知され得る。確実な猶予期間は
ない。実際に最初の通知が発生するのは、`CD_ENABLED`を`true`にした後で最初に成功するmain push CIである
（22.3の手順どおりに進めた場合、通常はworkflow追加時点ではまだ`CD_ENABLED`が`true`になっていない）。

### 22.4 無効化・一時停止

`CD_ENABLED`をリポジトリ設定から削除するか`false`に変更する。次のCI完了以降、`gate`ジョブが
`should_notify=false`を返し、`notify`ジョブ（GitHub Appトークン発行、送信処理を含む）は実行されなく
なる。`CD_APP_PRIVATE_KEY`等を削除する必要はない。`gate`が`false`を返す限り読み出されない。

### 22.5 通知失敗時の再実行

`notify`ジョブが失敗すると、workflow run全体が失敗として記録される（成功時のみ「リリース候補を
通知済み」と表示され、失敗を成功として扱う経路はない）。

1. Actionsタブで失敗した`Notify release candidate`のworkflow runを開く。
2. 失敗したステップのログを確認する。想定される原因は、GitHub Appトークン発行の失敗（App ID/秘密鍵の
   誤り、Appがinfra側にインストールされていない）、`INFRA_REPOSITORY`の設定ミス、権限不足による
   HTTPエラー、GitHub側の一時的な障害などである。
3. 原因に応じてVariables/Secretsの再設定、GitHub Appの権限またはインストール先の見直し、
   `INFRA_REPOSITORY`の訂正を行う。
4. Actionsタブから同じworkflow runを「Re-run failed jobs」で再実行する。`source_sha`等は元CIの
   `workflow_run`イベントから再取得されるため、再実行しても送信内容（`component`、SHA、run id、
   run attempt）は変わらない。
5. 本workflowは`workflow_run`専用で`workflow_dispatch`を持たないため、即席の手動起動はできない。
   任意のCI runに対して再送したい場合は、そのCI runをActionsタブから「Re-run」し、
   `workflow_run`を再発火させる。

通知が最終的に失敗しても、mainのCIそのもの（ビルド・テスト・スキャン）や本番運用には影響しない。
そのコミットがinfra側で本番反映の候補にならないだけである。CDを使わずに反映する場合は、14.2の
手動手順を使う。

### 22.6 監視・ログ上の注意

`actions/create-github-app-token`が発行するインストールトークンはActionsログ上でマスクされる。
`CD_APP_PRIVATE_KEY`自体もGitHub ActionsのSecretマスキングで出力されない。通知workflowを初めて
有効化した際は、ログに秘密鍵やトークンの断片がそのままの形で出ていないことを一度確認する。
