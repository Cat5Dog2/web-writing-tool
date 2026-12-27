# 実装タスク分解表

## 0. 進め方

この`todo.md`は、Codexで実装を進める前提の作業チェックリストである。
上から順に進めることを基本とし、各タスクは「実装」「最小確認」「関連ドキュメント更新」を1セットで完了扱いにする。

## 1. 実装ルール

- 既存設計書を正とする。
- 実装前に関連する`docs/*.md`を確認する。
- 1タスクの変更範囲を小さく保つ。
- 破壊的なDB変更はMigration作成前に設計書との差分を確認する。
- 秘密情報、APIキー、Webhook URL、Application Passwordをログ、レスポンス、テストデータへ出さない。
- 外部APIの実呼び出しは通常テストでは行わず、Clientはモックまたはテストダブルに差し替える。
- 実装後は最小の確認コマンドを実行し、失敗時は原因を直してから次へ進む。

## 2. MVP完了条件

- .NET / ASP.NET Core Blazor Web Appが起動する。
- ASP.NET Core Identityでログインできる。
- Admin / Userロールで認可が分離される。
- Adminが他ユーザーを削除でき、対象ユーザーに紐づく業務データが物理削除される。
- ユーザー本人が退会でき、対象ユーザーに紐づく業務データが物理削除される。
- 記事の作成、一覧、編集、論理削除ができる。
- 見出し構成、本文生成、リライトをジョブとして登録できる。
- BackgroundServiceがジョブを取得し、成功、失敗、再試行、キャンセルを扱える。
- Google Gemini 3.8 Flashによるテキスト生成Clientが実装される。
- Tavily検索、X API Full-Archive SearchのClient、キャッシュ、重複排除、TTLが実装される。
- X投稿を表示または公開利用する前に再取得できる。
- WordPressサイト登録、接続テスト、下書き投稿ができる。
- Discord Webhook通知設定、送信テスト、ジョブ通知ができる。
- WordPress Application PasswordとDiscord Webhook URLが暗号化保存される。
- 本番/配置用Docker ComposeとCaddyでVPS配置できる構成がある。
- 主要な単体テスト、結合テスト、セキュリティテストが通る。

## 3. フェーズ一覧

| フェーズ | 目的 | 主な成果物 |
| --- | --- | --- |
| P0 | プロジェクト土台 | 開発用.NET SDK Docker環境、Solution、Blazor Web App、テストプロジェクト、最小CI |
| P1 | 認証・認可 | Identity、Admin/User、ログイン |
| P2 | DB基盤 | Entity、DbContext、Migration、Seed |
| P3 | 記事管理 | 記事CRUD、一覧、論理削除 |
| P4 | ジョブ基盤 | Queue、BackgroundService、状態管理 |
| P5 | AI生成 | Gemini Client、タイトル、構成、本文 |
| P6 | 検索連携 | Tavily、X、TTL、strict判定 |
| P7 | 生成結果編集 | 見出し編集、本文編集、HTML変換 |
| P8 | WordPress連携 | サイト管理、接続テスト、下書き投稿 |
| P9 | Discord通知 | 通知設定、送信テスト、ジョブ通知 |
| P10 | 管理者機能 | ユーザー管理、ユーザー物理削除 |
| P11 | セキュリティ | CSRF、XSS、SSRF、秘密情報保護 |
| P12 | 運用 | 本番/配置用Docker Compose、Caddy、ヘルスチェック、Docker CI確認 |
| P13 | テスト仕上げ | 単体、結合、E2E、受け入れ確認、CI品質ゲート |

## 4. P0 プロジェクト土台

- [x] `T-0000` 開発用.NET SDK Docker環境を整備する。
  - 対象: .NET SDK、NuGet cache、作業ディレクトリマウント
  - 参照: `docs/environment-setup.md`, `docs/configuration-reference.md`, `docs/coding-guidelines.md`
  - 成果物: `Dockerfile.dev`, `docker-compose.dev.yml`, `.dockerignore`
  - 完了条件: ホストに.NET SDKを入れずに、Docker経由で`dotnet --info`を実行できる。

- [x] `T-0001` Solution構成を作成する。
  - 参照: `docs/basic-design.md`
  - 成果物: `src/`, `tests/`
  - 完了条件: 開発用.NET SDKコンテナ経由で`dotnet build`が通る。

- [x] `T-0002` Blazor Web Appプロジェクトを作成する。
  - App model: Blazor Web App
  - Render mode: 画面設計に合わせてInteractive Server中心
  - 完了条件: 開発用.NET SDKコンテナ経由でローカル起動してトップページが表示される。

- [x] `T-0003` Application / Infrastructure / Webの責務を分ける。
  - 完了条件: DI登録方針とフォルダ構成が`docs/basic-design.md`と一致する。

- [x] `T-0004` テストプロジェクトを作成する。
  - 対象: Unit、Integration
  - 完了条件: 開発用.NET SDKコンテナ経由で空のテストが実行できる。

- [x] `T-0005` 共通ビルド・テストスクリプトを整備する。
  - 参照: `docs/environment-setup.md`, `docs/coding-guidelines.md`
  - 条件: ホストの.NET SDKではなく、開発用.NET SDKコンテナ経由で実行する。
  - 候補: `scripts/dotnet.ps1`, `scripts/build.ps1`, `scripts/test.ps1`, `scripts/format.ps1`
  - 完了条件: Codexから同じコマンドでDocker経由の`dotnet build`、`dotnet test`、format確認を実行できる。

- [x] `T-0006` 最小CIを整備する。
  - 参照: `docs/ci-cd-design.md`, `docs/environment-setup.md`
  - 対象: GitHub Actions
  - 条件: 共通ビルド・テストスクリプトを使い、ホストの.NET SDKではなくDocker経由で実行する。
  - 完了条件: PRで`scripts/dotnet.ps1 --info`、`scripts/build.ps1`、`scripts/test.ps1`、`scripts/format.ps1`が実行される。

## 5. P1 認証・認可

- [x] `T-0101` ASP.NET Core Identityを導入する。
  - 参照: `docs/security-design.md`, `docs/db-design.md`
  - 完了条件: `AspNetUsers`などIdentityテーブルがMigration対象になる。

- [x] `T-0102` ApplicationUser拡張カラムを追加する。
  - 対象: `DisplayName`, `IsEnabled`, `LastLoginAt`, `CreatedAt`, `UpdatedAt`
  - 完了条件: DB設計と一致する。

- [x] `T-0103` Cookie認証設定を行う。
  - 対象: `Secure`, `HttpOnly`, `SameSite`, ログインパス
  - 完了条件: 未認証時にログインへ遷移する。

- [x] `T-0104` Admin/UserロールをSeedする。
  - 完了条件: 初期Adminユーザーでログインできる。既存Adminがいる場合はSeedがパスワードを上書きしない。

- [x] `T-0105` 認可ポリシーを実装する。
  - 対象: `RequireAdmin`, 所有者チェック
  - 完了条件: 他ユーザーのリソースアクセスが拒否される。

- [x] `T-0106` 本人退会APIと画面導線を実装する。
  - Endpoint: `DELETE /api/account`
  - 条件: 現在パスワード確認、最後のAdmin拒否、Runningジョブあり拒否
  - 完了条件: 対象ユーザーと紐づく業務データがトランザクション内で物理削除され、退会後にセッションが破棄される。

## 6. P2 DB基盤

- [x] `T-0201` 業務Entityを作成する。
  - 対象: `Articles`, `ArticleHeadings`, `ArticleGenerationJobs`, `AiGenerationLogs`, `UsageLedgers`, `SearchResults`, `XSearchPosts`, `WordpressSites`, `WordpressPosts`, `NotificationSettings`, `NotificationLogs`, `AiModelSettings`, `UserUsageLimits`, `AuditLogs`
  - 参照: `docs/db-design.md`

- [x] `T-0202` `ApplicationDbContext`を実装する。
  - 条件: Identity用DbContextを継承する。
  - 完了条件: Entity設定、Index、制約が定義される。

- [x] `T-0203` 論理削除フィルターを実装する。
  - 対象: 記事、見出し、WordPressサイト、通知設定など
  - 完了条件: 通常検索から`DeletedAt`ありの行が除外される。

- [x] `T-0204` 初期Migrationを作成する。
  - 完了条件: PostgreSQLへMigration適用できる。

- [x] `T-0205` 初期Seedを作成する。
  - 対象: Adminロール、Userロール、初期AIモデル、初期Admin
  - 完了条件: 初回起動時にログイン可能なAdminが作成される。

## 7. P3 記事管理

- [x] `T-0301` 記事一覧APIを実装する。
  - Endpoint: `GET /api/articles`
  - 条件: Userは自分の記事のみ、Adminは全記事検索可
  - 完了条件: ページング、検索、タグ絞り込みが動く。

- [x] `T-0302` 記事作成APIを実装する。
  - Endpoint: `POST /api/articles`
  - 完了条件: キーワード、タイトル、タグ、メモを保存できる。

- [x] `T-0303` 一括記事作成APIを実装する。
  - Endpoint: `POST /api/articles/bulk`
  - 完了条件: `キーワード`、`キーワード|タイトル`形式を取り込める。

- [x] `T-0304` 記事詳細、更新、論理削除APIを実装する。
  - Endpoint: `GET/PUT/DELETE /api/articles/{articleId}`
  - 完了条件: Runningジョブがある記事は削除不可。Queuedジョブは削除時にCanceledへ更新される。

- [x] `T-0305` 記事一覧画面を実装する。
  - 参照: `docs/screen-design.md`
  - 完了条件: 作成、検索、ページング、表示、投稿、削除導線がある。

- [x] `T-0306` 記事作成画面を実装する。
  - 完了条件: 画像のような入力項目と詳細設定を扱える。

- [x] `T-0307` 記事作成・一括登録でサイト別ライティング設定を選択できるようにする。
  - 条件: 選択できるのはログインユーザー所有の有効なWordPressサイトのみ。
  - 完了条件: 記事にWritingProfileWordpressSiteIdとWritingProfileSnapshotJsonが保存される。

## 8. P4 ジョブ基盤

- [x] `T-0401` ジョブ登録サービスを実装する。
  - 対象: `TitleGeneration`, `OutlineGeneration`, `BodyGeneration`, `Rewrite`, `WebSearch`, `XFullArchiveSearch`, `WordpressPost`, `Notification`
  - 完了条件: 重複ジョブ制御が動く。

- [x] `T-0402` `BackgroundService`を実装する。
  - 条件: `IDbContextFactory`または`IServiceScopeFactory`を使う。
  - 完了条件: QueuedジョブをRunningへロックして処理できる。

- [x] `T-0403` ジョブ状態APIを実装する。
  - Endpoint: `GET /api/jobs/{jobId}`
  - 完了条件: 所有者またはAdminのみ参照できる。

- [x] `T-0404` ジョブキャンセル、再試行を実装する。
  - 条件: MVPではQueuedのみキャンセル可能
  - 完了条件: Failedジョブを再試行できる。

- [x] `T-0405` ジョブ失敗記録とリトライポリシーを実装する。
  - 完了条件: 429、Timeout、認証失敗などを設計どおり分類する。

## 9. P5 AI生成

- [x] `T-0501` Geminiオプションを実装する。
  - Model: `gemini-3.8-flash`
  - Region: Japan
  - 完了条件: APIキーは環境変数またはSecretから読む。

- [x] `T-0502` Gemini Clientを実装する。
  - 参照: `docs/external-integration-design.md`
  - 完了条件: 成功、429、Timeout、認証失敗を共通結果へ変換できる。

- [x] `T-0503` タイトル候補生成を実装する。
  - 完了条件: キーワードから候補を保存または返却できる。

- [x] `T-0504` 見出し構成生成を実装する。
  - 完了条件: H2/H3階層、文字数目安、順序を保存できる。

- [x] `T-0505` 本文生成を実装する。
  - 完了条件: 見出し単位、H3以下一括生成ができる。

- [x] `T-0506` リライトを実装する。
  - 完了条件: 対象本文を更新し、元本文全文をログに出さない。

- [x] `T-0507` サイト別ライティング設定をAI生成プロンプトへ反映する。
  - 対象: タイトル候補、見出し構成、本文生成、リライト
  - 完了条件: 管理人プロフィール、語り手・キャラ設定、読者ペルソナが文体コンテキストとして使われる。

## 10. P6 検索連携

- [x] `T-0601` Tavily Clientを実装する。
  - 完了条件: 検索結果を共通DTOへ変換できる。

- [x] `T-0602` X API Full-Archive Search Clientを実装する。
  - 条件: Pay-per-use、必要時のみ、通常100件、大量調査500件
  - 完了条件: Post IDで重複排除できる。

- [x] `T-0603` 検索条件正規化とQueryHashを実装する。
  - 完了条件: 同一条件でキャッシュヒットする。

- [x] `T-0604` Tavily / XキャッシュTTLを実装する。
  - 対象: dev, staging, production, strict
  - 完了条件: 最短TTLルールが動く。

- [x] `T-0605` strict / compliance_strict判定を実装する。
  - 入力: YAMLまたはJSON辞書
  - 完了条件: legalFinanceHealthとpoliticsSafetyReputationは`compliance_strict`になる。

- [x] `T-0606` X投稿再hydrationを実装する。
  - 完了条件: production/strictでは表示・公開前に必ず再取得する。

- [x] `T-0607` 期限切れ検索キャッシュ削除Workerを実装する。
  - 完了条件: X投稿本文など短期保持データがTTL後に削除またはNULL化される。

## 11. P7 生成結果編集

- [x] `T-0701` 見出し一覧、追加、削除、並び替えAPIを実装する。
  - 完了条件: H2削除時に配下H3も処理できる。

- [x] `T-0702` 本文編集APIを実装する。
  - 完了条件: 本文履歴を作らず、見出し本文、結合本文、HTML本文の現在値を更新できる。

- [x] `T-0703` HTML変換を実装する。
  - 完了条件: H2/H3/段落へ変換できる。

- [x] `T-0704` プレビュー表示を実装する。
  - 条件: HTMLサニタイズ、XSS対策
  - 完了条件: `<script>`が実行されない。

- [x] `T-0705` 生成結果編集画面を実装する。
  - 完了条件: 画像のように左に構成、右に本文編集ができる。

## 12. P8 WordPress連携

- [x] `T-0801` WordPressサイト登録APIを実装する。
  - 条件: HTTPSのみ、SSRF対策、Application Password暗号化
  - 完了条件: レスポンスにAPP-PASSが含まれない。

- [x] `T-0802` WordPress接続テストを実装する。
  - 完了条件: 認証失敗は`success: false`として扱える。

- [x] `T-0803` WordPressカテゴリ取得を実装する。
  - MVP方針: カテゴリ一覧はDBキャッシュせず、WordPress REST APIから都度取得する。
  - 完了条件: 投稿モーダルでカテゴリ選択でき、カテゴリ一覧キャッシュテーブルを作らない。

- [x] `T-0804` WordPress投稿プレビューを実装する。
  - 完了条件: タイトル、HTML本文を確認できる。

- [x] `T-0805` WordPress投稿ジョブを実装する。
  - 条件: 投稿ステータス既定はDraft
  - 完了条件: 投稿成功時にPostId、PostUrl、PostedAtを保存する。

- [x] `T-0806` compliance_strict公開抑止を実装する。
  - 完了条件: 人間確認前はPublish不可、Draftは可。

- [x] `T-0807` 一括登録後のWordPress自動投稿を実装する。
  - 条件: 一括登録で明示的に有効化した場合のみ対象。自動投稿はDraft固定。
  - 完了条件: 本文生成とHTML変換が完了した記事ごとにWordpressPostジョブが重複なく登録される。

- [x] `T-0808` WordPressサイト別ライティング設定を実装する。
  - 対象: 管理人プロフィール、語り手・キャラ設定、読者ペルソナ
  - 完了条件: WordPressサイト登録/更新APIと設定画面で保存・編集でき、APP-PASSは引き続きレスポンスへ含まれない。

## 13. P9 Discord通知

- [x] `T-0901` 通知設定APIを実装する。
  - Provider: Discord
  - 条件: Webhook URL暗号化、レスポンス非表示

- [x] `T-0902` Discord送信Clientを実装する。
  - 完了条件: 送信成功、429、失敗を共通結果へ変換できる。

- [x] `T-0903` 送信テストを実装する。
  - 完了条件: 設定画面からテスト送信できる。

- [x] `T-0904` ジョブ完了、失敗、WordPress投稿完了通知を実装する。
  - 条件: 記事本文全文、秘密情報を通知しない。

## 14. P10 管理者機能

- [x] `T-1001` ユーザー一覧APIを実装する。
  - Endpoint: `GET /api/admin/users`
  - 完了条件: Adminのみ取得できる。

- [x] `T-1002` 管理者によるユーザー作成APIを実装する。
  - Endpoint: `POST /api/admin/users`
  - 条件: `UserManager` / `RoleManager`を使う。パスワードはレスポンス、ログ、監査ログに含めない。
  - 完了条件: UserまたはAdminロール付きでユーザーを作成できる。

- [x] `T-1003` ユーザーロール変更APIを実装する。
  - Endpoint: `PUT /api/admin/users/{userId}/role`
  - 条件: 最後のAdminユーザーはUserへ降格できない。
  - 完了条件: UserをAdminへ昇格でき、監査ログに残る。

- [x] `T-1004` ユーザー更新APIを実装する。
  - Endpoint: `PUT /api/admin/users/{userId}`
  - 条件: MVPでは表示名と有効/無効のみ。最後のAdminユーザーは無効化できない。
  - 完了条件: 表示名と有効状態を更新でき、監査ログに残る。

- [x] `T-1005` 利用上限更新APIを実装する。
  - Endpoint: `PUT /api/admin/users/{userId}/usage-limit`
  - 完了条件: UserUsageLimitsが更新される。

- [x] `T-1006` ユーザー物理削除APIを実装する。
  - Endpoint: `DELETE /api/admin/users/{userId}`
  - 条件: 自分自身、最後のAdmin、Runningジョブありは拒否
  - 完了条件: 本人退会と共通の削除サービスで、対象ユーザーと紐づく業務データがトランザクション内で物理削除される。

- [x] `T-1007` ユーザー管理監査ログAPIを実装する。
  - Endpoint: `GET /api/admin/audit-logs`
  - 条件: 削除対象ユーザーへのFKを持たず、文字列スナップショットを保存する。
  - 完了条件: ユーザー作成、ロール変更、削除件数サマリが確認できる。

- [x] `T-1008` ユーザー管理画面を実装する。
  - 完了条件: 追加、編集、ロール変更、無効化、削除導線がある。

## 15. P11 セキュリティ

- [x] `T-1101` CSRF対策を状態変更操作へ適用する。
  - 完了条件: Tokenなし更新が拒否される。

- [x] `T-1102` SSRF対策を実装する。
  - 対象: WordPress URL、事前学習URL
  - 完了条件: localhost、private IP、metadata IPが拒否される。

- [x] `T-1103` HTMLサニタイズを実装する。
  - 完了条件: プレビューで危険タグ、イベント属性が除去される。

- [x] `T-1104` 秘密情報暗号化サービスを実装する。
  - 対象: WordPress Application Password、Discord Webhook URL
  - 完了条件: DBに平文保存されない。

- [x] `T-1105` ログマスキングを実装する。
  - 完了条件: APIキー、Webhook URL、APP-PASS、Cookie、Authorizationがログに出ない。

- [x] `T-1106` レート制限を実装する。
  - 対象: ログイン、一括登録、ジョブ登録、通知テスト、WordPress投稿
  - 完了条件: 連打が抑制される。

## 16. P12 運用

- [x] `T-1201` 本番/配置用Dockerfileを作成する。
  - 完了条件: 本番/配置用appコンテナが起動する。

- [x] `T-1202` 本番/配置用Docker Composeを作成する。
  - 対象: app, postgres, caddy
  - 条件: P0の開発用Docker Composeとは用途を分ける。
  - 完了条件: Caddy経由でappにアクセスできる。

- [x] `T-1203` Caddy設定を作成する。
  - 条件: HTTPS、HTTP to HTTPS、Reverse Proxy
  - 完了条件: Forwarded Headersが正しく動く。

- [x] `T-1204` Data Protection Key永続化を実装する。
  - 完了条件: コンテナ再作成後もCookieと暗号化データが扱える。

- [x] `T-1205` ヘルスチェックを実装する。
  - Endpoint: `/health/live`, `/health/ready`, `/health/deps`
  - 完了条件: readyでPostgreSQLとBackgroundService状態を確認できる。

- [x] `T-1206` バックアップ、リストア手順を整備する。
  - 完了条件: PostgreSQLバックアップと復元手順が確認できる。

- [x] `T-1207` 本番/配置用Docker CI確認を整備する。
  - 参照: `docs/ci-cd-design.md`, `docs/environment-setup.md`
  - 対象: 本番/配置用Dockerfile、Docker Compose、Caddy、ヘルスチェック
  - 条件: P0の開発用Docker Composeではなく、本番/配置用構成を対象にする。
  - 完了条件: main CIまたは夜間CIでDocker image build、Compose起動確認、`/health/live`確認が実行される。

## 17. P13 テスト仕上げ

- [x] `T-1301` Domain / Application単体テストを実装する。
  - 参照: `docs/test-design.md`
  - 完了条件: タグ処理、文字数計算、残数判定、strict判定が通る。

- [x] `T-1302` Infrastructure単体テストを実装する。
  - 完了条件: 外部Clientのエラー変換、URL検証、通知本文検証が通る。

- [x] `T-1303` API結合テストを実装する。
  - 完了条件: 認証、認可、記事API、Admin APIが通る。

- [x] `T-1304` DB結合テストを実装する。
  - 完了条件: Migration、Index、制約、ユーザー物理削除が通る。

- [x] `T-1305` ジョブ結合テストを実装する。
  - 完了条件: ジョブロック、状態遷移、再試行、キャンセルが通る。

- [x] `T-1306` 外部連携モックテストを実装する。
  - 完了条件: Gemini、Tavily、X、WordPress、Discordが実APIなしで検証できる。

- [x] `T-1307` セキュリティテストを実装する。
  - 完了条件: 未認証、権限不足、CSRF、XSS、SSRF、秘密情報漏えいが検証される。

- [x] `T-1308` 主要画面E2Eを実装する。
  - 対象: ログイン、記事作成、構成生成、本文生成、WordPress投稿、ユーザー削除
  - 完了条件: 主要導線がブラウザで通る。
  - [x] 一括登録の空入力・空白入力・部分成功とH2/H3バッジの回帰テストを追加し、修正前の失敗と修正後の成功、ローカルEdgeでの表示を確認する。

- [x] `T-1309` CI品質ゲートへテスト群を組み込む。
  - 参照: `docs/ci-cd-design.md`, `docs/test-design.md`
  - 対象: Unit、Integration、DB、ジョブ、外部連携モック、セキュリティ、E2E smoke
  - 条件: 通常CIではGemini、Tavily、X API、WordPress、Discordの実APIを呼ばない。
  - 完了条件: PR CIとmain CIで設計どおりのテスト範囲が実行され、失敗時に必要なテスト成果物が保存される。

- [x] `T-1310` 本人パスワード変更と共通Caddy向け本番配置を強化する。
  - 参照: `docs/api-design.md`, `docs/screen-design.md`, `docs/security-design.md`, `docs/environment-setup.md`, `docs/operation-design.md`
  - 対象: パスワード変更API/画面、app healthcheck、Migration tools profile、共通Caddy用Compose override
  - 完了条件: 正常系・現在パスワード不一致・確認不一致・ポリシー違反が結合テストで検証され、共通Caddy構成のCompose検証と公開URL経由のhealth確認手順が整備される。

- [x] `T-1311` セキュリティヘッダーとCSPを実装する。
  - 参照: `docs/security-design.md`, `docs/basic-design.md`, `docs/test-design.md`
  - 対象: `SecurityHeadersMiddleware`、`Security__ContentSecurityPolicyMode`
  - 条件: 共通Caddy構成でも欠落しないようアプリ側で付与する。CSPは既定`ReportOnly`。
  - 完了条件: `SEC-016`から`SEC-018`が結合テストで検証され、404再実行応答にもヘッダーが残る。

- [x] `T-1312` `/health/ready`の公開範囲を絞る。
  - 参照: `docs/operation-design.md`, `docs/basic-design.md`, `docs/environment-setup.md`
  - 対象: `Caddyfile`、運用手順
  - 完了条件: インターネットからは404になり、private rangeとコンテナhealthcheckからは通る。VPS上からの確認手順が文書化される。

- [x] `T-1313` NuGetとDockerイメージの脆弱性ゲートをCIへ組み込む。
  - 参照: `docs/ci-cd-design.md`
  - 対象: `scripts/scan-nuget.ps1`, `scripts/scan-image.ps1`, `.github/workflows/ci.yaml`
  - 条件: イメージスキャンはイメージ情報を外部送信しないツールを使う。対象は本番Composeがデプロイする全イメージ。
  - 条件: `--ignore-unfixed`で自動通過させない。修正版がなくても個別の受容記録を必須にする。
  - 完了条件: 受容記録のないHigh/Criticalが1件でもあればCIが失敗し、イメージのpullとビルドが`--pull`で行われ、スキャン済みイメージがそのままsmoke testに使われる。

- [x] `T-1314` 性能テストを実装し夜間CIへ組み込む。
  - 参照: `docs/test-design.md`, `docs/ci-cd-design.md`
  - 対象: `NFT-PERF-001`から`NFT-PERF-004`、`scripts/test-performance.ps1`
  - 条件: 通常のテスト実行から除外し、劣化検知目的で`continue-on-error`にする。
  - 完了条件: 記事1,000件、見出し100件、ジョブ10,000件で各基準を満たす。

- [x] `T-1315` リリース前チェックの未達項目を解消する。
  - 参照: `docs/ci-cd-design.md`, `docs/configuration-reference.md`
  - 対象: `RELEASE_NOTES.md`、`APP_IMAGE`の設定文書化、CI Migration手順の統一、開発用Composeのプロジェクト名分離
  - 完了条件: リリース前チェックの全項目が確認できる状態になる。

- [x] `T-1316` インターネット到達可能なCaddyの脆弱性を受容せず解消する。
  - 参照: `docs/ci-cd-design.md`, `security/trivy/README.md`
  - 対象: `Dockerfile.caddy`, `docker-compose.yml`, `security/trivy`
  - 条件: CVE単位で到達性を評価し、到達しうるものは受容せず修正する。
  - 完了条件: caddyイメージのHIGH/CRITICALが0件になり、受容記録は`statement`・`expired_at`・`paths`必須で検証される。

- [x] `T-1317` スキャン済み成果物と本番稼働成果物を一致させる。
  - 参照: `docs/ci-cd-design.md`, `docs/environment-setup.md`, `docs/operation-design.md`
  - 対象: 本番デプロイ手順、`scripts/scan-image.ps1`
  - 条件: CIのスキャンを本番成果物の保証として扱わない。
  - 完了条件: 本番手順から`up -d --build`が消え、VPSでも「ビルド＋スキャン → `up -d --no-build`」の順になる。共通Caddy構成ではスキャン対象からcaddyが外れる。

- [x] `T-1318` PowerShellの版差でスクリプトが壊れないようCIで担保する。
  - 参照: `docs/coding-guidelines.md`, `docs/ci-cd-design.md`
  - 対象: `scripts/check-script-encoding.ps1`, `.github/workflows/ci.yaml`
  - 条件: CIとVPSは`pwsh`、ローカル手順は`powershell`。両方で同じ結果になることを機械的に確認する。
  - 完了条件: `scripts/*.ps1`の非ASCIIとBOMがCIで拒否され、`windows-latest`上のWindows PowerShell 5.1でも受容記録の検証とセルフテストが通る。

- [x] `T-1319` `artifacts/mobile-ui-review-2026-09-16/report.md`のモバイル表示指摘に対応する。
  - 対象: 設定画面の「サイトを追加」導線、記事一覧・ユーザー管理表のモバイル表示、生成結果編集の固定ツールバー、記事削除ダイアログのフォーカス制御、一括作成プレースホルダー、`html lang`とナビゲーショントグルの名前付け。
  - 完了条件: 指摘8件のうちコード対応が必要な7件を修正し、既存E2E一式とSlopwatchが通る。管理画面をユーザーごとの詳細編集へ分割する提案は対象外（スコープ外として見送り）。

- [x] `T-1320` WordPress接続情報の復号失敗でBlazor回路がクラッシュする不具合を修正する。
  - 対象: [WordpressSiteService.CreateConnection](src/WebWritingTool.Infrastructure/Wordpress/WordpressSiteService.cs)、[Articles.razor](src/WebWritingTool.Web/Components/Pages/Articles.razor)の投稿ダイアログ。
  - 経緯: モバイルダイアログ修正の検証中に、暗号化されていない`EncryptedApplicationPassword`で`CryptographicException`が未処理のまま伝播し、投稿ダイアログを開く操作全体がクラッシュすることを発見した。
  - 完了条件: `CreateConnection`の復号失敗を`ExternalIntegrationException`（`UnauthorizedExternalApi`）へ変換し、`TestConnectionAsync`・`GetCategoriesAsync`が例外の代わりに`Failure`を返す。投稿ダイアログはカテゴリ取得失敗時に画面内で案内を表示し、既定カテゴリでの投稿は継続できる。Red/Green確認済みの結合テストを追加し、Slopwatch・結合テスト・E2E一式が通る。

- [x] `T-1321` Discord Webhook URLの復号失敗でBlazor回路がクラッシュする不具合を修正する。
  - 対象: [NotificationSettingService.ResolveDestinationAsync/SendTestAsync](src/WebWritingTool.Infrastructure/Notifications/NotificationSettingService.cs)。
  - 経緯: T-1320のWordPress側修正と同じ形の不具合。`ResolveDestinationAsync`が`SendTestAsync`のtry節の外で`Unprotect`していたため、復号失敗の`CryptographicException`が未処理のまま伝播していた。
  - 完了条件: 復号失敗を`ExternalIntegrationException`（`UnauthorizedExternalApi`）へ変換し、既存の`catch (ExternalIntegrationException)`が例外の代わりに`NotificationTestResponse(Success: false, ...)`を返す。Red/Green確認済みの結合テストを追加し、Slopwatch・単体・結合テスト全件が通る。

- [x] `T-1322` WordPress投稿ダイアログが、接続情報の認証エラー時にも「既定カテゴリで投稿できます」と誤案内する不具合を修正する。
  - 対象: [WordpressSiteService.GetCategoriesAsync](src/WebWritingTool.Infrastructure/Wordpress/WordpressSiteService.cs)、[WordpressEndpoints.ToProblemResult](src/WebWritingTool.Web/Endpoints/WordpressEndpoints.cs)、[Articles.razor](src/WebWritingTool.Web/Components/Pages/Articles.razor)の投稿ダイアログ。
  - 経緯: T-1320で追加した復号失敗の`Failure`変換により、`Articles.razor`のカテゴリ取得失敗案内が復号失敗時にも表示されるようになったが、その案内文は失敗理由を問わず末尾に「既定カテゴリで投稿できます。」と付け足していた。`WordpressPostJobHandler`は投稿時に同じ`EncryptedApplicationPassword`を`Unprotect`するため、接続情報自体が使えない場合は投稿ジョブも同じ理由で必ず失敗する。フォローアップレビューで、この案内が復号不能時にも投稿可能だと断言する誤りだと指摘された。
  - 完了条件: `WordpressServiceError`に`Unauthorized`を追加し、`GetCategoriesAsync`は`ExternalIntegrationErrorCodes.UnauthorizedExternalApi`/`ForbiddenExternalApi`の場合に`Unauthorized`を返す。`Articles.razor`は`Unauthorized`のときだけ「既定カテゴリで投稿できます」を表示せず、設定画面での再確認・再保存を促す案内に切り替える。既存の`GetCategoriesAsync`結合テストの期待値を更新し、実機相当環境（Testcontainers起動のE2Eハーネス）で案内文の切り替わりを確認する。Slopwatch・書式検証・結合テスト・単体テスト全件が通る。
  - 追記（再レビュー）: 案内文「この接続では投稿も失敗します。」は、`ForbiddenExternalApi`（403）がカテゴリ取得側だけの権限不足であり投稿権限不足とは限らない点を踏まえると断定が強すぎると指摘された。「認証または権限の問題があります。設定でサイトの登録情報と権限を確認してください。」に修正。エラー分類（`Unauthorized`が401/403をまとめて扱う判断）自体は変更していない。

- [x] `T-1323` 削除ダイアログのフォーカストラップ初期化中にキャンセルすると、閉じた後もJS初期化が続き未処理例外で回路が停止し得る不具合を修正する。
  - 対象: [Articles.razor.OnAfterRenderAsync](src/WebWritingTool.Web/Components/Pages/Articles.razor:428)、[dialogFocus.js.open](src/WebWritingTool.Web/wwwroot/js/dialogFocus.js:41)。
  - 経緯: コミット前レビューで、削除ダイアログを開いた直後（`dialogFocusModule`のJSモジュールimportを`await`している間）にキャンセルすると`deleteTarget`がnullになりダイアログがDOMから除去されるが、当時`deleteDialogFocusActive`がfalseのため閉じる分岐も実行されない。import完了後、古い処理が対象の存続を再確認せず`open`を呼ぶため、削除済みのElementReferenceがJS側でnullとなり`dialogElement.addEventListener(...)`が例外を投げる。未処理のままOnAfterRenderAsyncへ伝わり、InteractiveServerの回路を停止させ得る。レビューは実際のArticlesコンポーネントとJS transportを差し替えた再現コード（reflection経由でOnAfterRenderAsync/ConfirmDelete/CancelDeleteを直接呼び出し）で`openCalledAfterCancel=True`を実証した。
  - 完了条件: `OnAfterRenderAsync`はJSモジュールimportの`await`後、および`open`呼び出しの`await`後の両方で`deleteTarget`の存続を再確認し、nullならopen呼び出しを中止（またはclose呼び出しのみ行い）、`deleteDialogFocusActive`を立てない。`dialogFocus.js`の`open`はnull／DOM未接続の`dialogElement`を防御的に無視する。レビューの再現手法（reflectionで実コンポーネントを直接操作し、JS transportの完了タイミングを制御するテストダブル）を`tests/WebWritingTool.UnitTests/Articles/ArticlesDeleteDialogFocusTests.cs`として恒久化し、Red（修正前コードで`open`がキャンセル後に呼ばれることを確認）→Green確認済み。Slopwatch・書式検証・単体・結合・E2Eテスト全件が通る。

- [x] `T-1324` T-1323の修正自体に残っていた2件のレース（破棄済みJS参照へのclose呼び出し、import待機中の再オープンによるopen二重呼び出し）を修正する。
  - 対象: [Articles.razor.OnAfterRenderAsync/DisposeAsync](src/WebWritingTool.Web/Components/Pages/Articles.razor:430)。
  - 経緯: フォローアップレビューで、T-1323のnullチェックだけでは防げない2つの残存レースが指摘された。(1) `open`呼び出しの`await`中にキャンセル→画面遷移でDisposeAsyncが`dialogFocusModule`を破棄し、`await`完了後の新しいnull分岐が破棄済みJSObjectReferenceへ`close`を呼んで`ObjectDisposedException`を送出する（JS側のnull/isConnectedガードでは防げない、.NET側の破棄チェックが必要）。(2) import待機中にキャンセルして完了前に再度開くと、古い初期化と新しい初期化のどちらも`deleteTarget`非nullのガードを通過し、同じダイアログに`open`が2回呼ばれる（2回目の呼び出しが`previouslyFocused`を上書きし、閉じた後のフォーカス復帰先を破壊し得る）。レビューは実際のJSRuntime基底クラスを継承し本物のJSObjectReferenceを生成する再現コードで両方を実証した。
  - 完了条件: `OnAfterRenderAsync`開始時に採番する世代カウンター（`deleteDialogGeneration`）で、import・open呼び出し後に「自分が最新の初期化試行か」を再確認し、古ければJSを一切操作せず中断する。`DisposeAsync`の先頭で`disposed`フラグを立て、`OnAfterRenderAsync`内の各`await`後に確認して、破棄後は`close`を含めJS呼び出しを一切行わない。レビューの再現手法（`JSRuntime`基底クラスの薄いテストダブルで完了タイミングを制御）を模した回帰テスト2件を`ArticlesDeleteDialogFocusTests.cs`に追加し、Red（修正の世代・破棄チェック部分のみ一時的に戻し、`ObjectDisposedException`と`openCalls=2`をそれぞれ再現）→Green確認済み。Slopwatch・書式検証・単体・結合・E2Eテスト全件が通る。

- [x] `T-1325` T-1324の修正自体に残っていた2件の不具合（古い初期化が新しいダイアログをcloseする、破棄後に届いたJS参照が解放されない）を修正する。
  - 対象: [Articles.razor.OnAfterRenderAsync/DisposeAsync](src/WebWritingTool.Web/Components/Pages/Articles.razor:430)。
  - 経緯: フォローアップレビューで2件指摘された。(1) `open`呼び出しの`await`中にキャンセルして開き直すと、新しいダイアログが自身の`open`を成功させて`deleteDialogFocusActive=true`になった後、古い（世代不一致の）処理の`await`が完了し、世代不一致を理由に`close`を呼んでしまい、新しいダイアログのキー操作ハンドラーを解除する（open→open→closeとなり、.NET側は有効扱いのままJS側のEscape/Tab制御が失われる）。(2) import待機中に`DisposeAsync`が完了すると、その時点で`dialogFocusModule`はまだnullのため`DisposeAsync`は何も解放できない。import完了後に取得したJS参照は、破棄済みガードでreturnするだけで一度も解放されず、Blazorの公式JS参照解放方針に反してリークする。
  - 完了条件: 世代不一致のみを理由に`close`を呼ばないよう分岐を分離し、世代不一致では常にJSへ触れず中断する（`close`は「現世代かつdeleteTargetがnull」の場合のみ呼ぶ）。import完了直後に`disposed`を検出した場合は、`DisposeAsync`と共通の解放処理（`DisposeDialogFocusModuleAsync`、`JSDisconnectedException`を捕捉）でその場で参照を解放してからreturnする。回帰テスト2件を追加し、Red（修正部分のみ一時的に戻し、`CloseCalls=1`・`DisposeCalls=0`をそれぞれ再現）→Green確認済み。Slopwatch・書式検証・単体・結合・E2Eテスト全件が通る。

- [x] `T-1326` import待機中の再オープンで、並行取得した2件のJS参照のうち1件が未解放になる不具合を修正する。
  - 対象: [Articles.razor.OnAfterRenderAsync](src/WebWritingTool.Web/Components/Pages/Articles.razor:439)。
  - 経緯: フォローアップレビューで、`dialogFocusModule ??= await JSRuntime.InvokeAsync<IJSObjectReference>("import", ...)`が、import待機中にキャンセルして開き直した場合に2回独立して呼ばれることが指摘された。それぞれの呼び出しは別々の`IJSObjectReference`を返すため（公式実装で参照ごとに別IDが採番されることを確認済みとのこと）、`??=`は後から代入された側だけをフィールドに残し、先に解決した側の参照は誰にも解放されずリークする。レビューは、両方の完了に同一のモジュールを返す既存の再オープンテストではこの漏れを検出できない点も指摘した。
  - 完了条件: 進行中のimportを`Task<IJSObjectReference>`型のフィールドで共有し、`??=`で1回しか`JSRuntime.InvokeAsync`を呼ばないようにする（後発の呼び出しは同じTaskを`await`するだけで、独立した2件目のimportを発生させない）。既存の再オープンテストを、import呼び出し回数が1回のままであることを検証するように更新（Red: 修正前は2回になることを確認）。Slopwatch・書式検証・単体・結合・E2Eテスト全件が通る。

- [x] `T-1327` 外部APIなしで記事作成を確認できるダミーモードを追加する。
  - 対象: 生成Client、外部APIのDI切り替え、モード表示、開発用Compose、設定手順。
  - 完了条件: `ExternalApis__UseMocks=true` でタイトル・見出し・本文がAPIキーなしで保存でき、検索・WordPress投稿・Discord通知が実APIを呼ばない。通常モード、境界値、キャンセル、PostgreSQL保存をテストし、関連設計を更新する。

- [x] `T-1328` 検索実行・参考情報表示・生成への反映とダミーキャッシュ分離を実装する。
  - 対象: 記事編集画面の検索パネル、検索API、参考情報サービス、生成プロンプト、検索キャッシュのIsDummy区分とX投稿のスコープ付き一意制約。
  - 完了条件: Web/X検索結果を表示・生成に使え、サンプルは通常キャッシュと分離される。所有者認可、TTL、X再取得失敗、モード変更、PromptHash、実ブラウザーの一連操作を検証し、関連設計と移行手順を更新する。

- [x] `T-1329` ブラウザー検証で判明した検索対象の見出しラベルを修正する。
  - 原因: Razorの暗黙式が文字列中の`H@heading.Level`をそのまま表示していた。
  - 完了条件: 検索対象にH2/H3と見出しタイトルを表示し、回帰テストを追加する。検索・生成・キャッシュ分離のブラウザー検証を完了する。

- [x] `T-1330` 手動取得したWeb資料を自動検索結果より優先する。
  - 観測: 見出し用に手動取得した2件が、本文生成時に自動取得した新しいWeb検索10件より後ろになり、生成への採用上限から外れる場合がある。
  - 完了条件: 手動取得を永続化し、キャッシュ再利用時にも優先指定を保持する。Webの採用上限10件を維持し、手動資料の残り枠に自動結果を採用する。画面の手動取得表示、既存データ移行、再生成・上限・期限・重複・ブラウザーの回帰テストを確認する。
  - 確認: ArticleResearchApiTests 13件、ManualResearchMigrationTests 1件、ArticleResearchFlowTests 1件成功。変更C#のformat、Slopwatch、diffチェック成功。

- [x] `T-1331` ゲストログイン時にユーザー単位のモックモードを適用する。
  - 完了条件: 登録不要のゲストログイン、データ分離、CSRF保護、8時間の非永続セッションを提供する。全体モック設定がfalseでも画面・API・バックグラウンドジョブで実外部APIを呼ばず、通常ユーザーの動作を維持する。関連テストと設計書を更新する。
  - 確認: 関連単体テスト20件、GuestLogin/Account/ArticleResearch/Jobs結合テスト40件、GuestLoginFlowTests E2E 1件成功。全体テストは未実行。

- [x] `T-1332` ゲスト作成から8時間経過後に関連データを自動削除する。
  - 完了条件: 起動時・1分ごとの清掃、Cookieと保持期限の統一、Runningジョブの完了待ち、通常ユーザー・Adminの保護、トランザクションによる関連データ一括削除、境界値・失敗系・起動時のテストと設計書更新。
  - 確認: `dotnet test tests/WebWritingTool.IntegrationTests --filter 'FullyQualifiedName~GuestAccountCleanupTests|FullyQualifiedName~GuestLoginTests|FullyQualifiedName~HealthEndpointTests|FullyQualifiedName~DatabaseIntegrationTests' --no-restore` で24件成功。変更C#のformat、`dotnet slopwatch analyze -d . --exclude 'test-results/**' --fail-on warning`、diffチェック成功。全体テスト・E2Eは今回未実行。

## 17.1 UI/UXレビュー修正（2026-09-18）

- [x] `T-1333` R01/R05: 未保存変更の検知と保存・破棄・キャンセル、まとめて保存、操作単位のスコープ、近接フィードバックを実装する。
- [x] `T-1334` R02: 作成時に保存設定で構成ジョブを1件登録し、編集画面で進捗と生成結果を表示する。失敗時は同じ下書きを再利用する。
- [x] `T-1335` R03: タイトル候補・投稿・未保存確認ダイアログのフォーカス管理、Esc、起点復帰を統一する。
- [x] `T-1336` R04/R08: 本文優先、参考情報の折りたたみ、モバイル切替、長い見出し表示、プレビュー目次を整備する。
- [x] `T-1337` R06/R07: 設定の項目別エラー、説明、ゲストの連携制限表示、利用期限を改善する。
- [x] `T-1338` 共通ブランド、一覧・作成・詳細設定、削除確認、横向き表示、エラー復帰のデザイン改善を反映し、設計書・E2Eで確認する。

確認: E2E全30件、関連単体52件（Linux SDKコンテナー）成功。PC・390×844・667×375で画像確認、`git diff --check`成功。変更記録: `artifacts/reviews/ui-ux-fixes-2026-09-18.md`。

- [x] `T-1339` UI/UX改善で追加した空catch4か所によるSlopwatchのCI失敗を修正する。
  - 完了条件: コンポーネント終了時のキャンセル・回路切断をDebugログで記録し、SlopwatchとWebビルドが成功する。
  - 確認: 修正前にSW003の4件を再現。`./scripts/dotnet.ps1 slopwatch analyze -d . --exclude 'test-results/**' --fail-on warning`で0件、`./scripts/dotnet.ps1 build src/WebWritingTool.Web/WebWritingTool.Web.csproj '--property:RestoreLockedMode=true'`で警告・エラー0件。除外対象はCIに含まれないローカルの過去テスト成果物のみ。

- [x] `T-1340` Slopwatch通過後のE2Eで判明した検索パネル初期化と設定画面の幅検証を修正する。
  - 完了条件: 対話描画前の検索パネル操作を防ぎ、通知先表示を折り返す。設定のE2Eは通知先の登録とリサイズ後の幅を明示的に検証し、関連E2E・Slopwatchを確認する。
  - 確認: CIトレースで初期描画による検索パネルの閉鎖と設定画面の幅検証失敗を確認。修正後の関連E2E2件とSlopwatch、`git diff --check`が成功。

- [x] `T-1341` 一括作成の構成生成開始、見出し数引き継ぎ、不正行の入力保持を修正する。
  - 完了条件: 記事と構成生成ジョブを同時保存し、指定したH2/H3数でゲストの構成生成が完了する。全行不正は元入力を保持、部分成功は不正行のみ残して修正再送できる。PostgreSQL結合テストとE2Eで修正前の失敗・修正後の成功を確認する。
  - 確認: 修正前にジョブ未作成の結合テスト5件、入力保持・ゲスト一括生成のE2E3件の失敗を再現。修正後は関連結合21件とE2E7件成功。生成中の記事を一覧から開いた際の自動更新も確認。変更C#のformat、Slopwatch、diffチェック成功。全体テスト・実API連携テストは未実行。
  - コマンド: `dotnet test tests/WebWritingTool.IntegrationTests --no-restore --filter 'FullyQualifiedName~BulkArticleCreationTests|FullyQualifiedName~ArticleApiTests|FullyQualifiedName~DummyArticleGenerationTests|FullyQualifiedName~JobIntegrationTests'`、`dotnet test tests/WebWritingTool.E2ETests --no-restore --filter 'FullyQualifiedName~E2E003|FullyQualifiedName~GuestLoginFlowTests'`。

- [x] `T-1342` 一括登録から記事完成までの自動生成とWeb/X個別設定を実装する。
  - 完了条件: 生成範囲・検索件数・X期間を保存し、検索→未入力タイトル→構成→本文→HTMLをジョブで連携する。API省略時は従来互換を維持する。
  - 完了条件: 段階完了と後続登録の原子性、重複防止、未完了本文だけの再開、停止予約、所有者認可、生成中編集拒否、ゲストのサンプル完走を検証する。
  - 完了条件: 一覧・詳細に全体件数と記事別進捗を表示し、関連設計書・PostgreSQL結合テスト・E2Eを更新する。
  - 確認: 新規テスト10件の修正前失敗を確認後、関連単体93件・結合61件・E2E7件成功。ローカルEdgeでもゲストの本文・HTML完成と、停止後の再読み込み・構成生成の再開を確認。全体テスト・実API連携・本番反映は未実施。
  - コマンド: `dotnet test tests/WebWritingTool.UnitTests --no-restore --filter 'FullyQualifiedName~Generation|FullyQualifiedName~Jobs|FullyQualifiedName~Search|FullyQualifiedName~Rendering'`、`dotnet test tests/WebWritingTool.IntegrationTests --no-restore --filter 'FullyQualifiedName~BulkGenerationWorkflowTests|FullyQualifiedName~BulkArticleCreationTests|FullyQualifiedName~JobIntegrationTests|FullyQualifiedName~DummyArticleGenerationTests|FullyQualifiedName~ArticleResearchApiTests|FullyQualifiedName~ArticleApiTests|FullyQualifiedName~GuestAccountCleanupTests|FullyQualifiedName~WordpressPostJobHandlerIntegrationTests'`、`dotnet test tests/WebWritingTool.E2ETests --no-restore --filter 'FullyQualifiedName~E2E003|FullyQualifiedName~GuestLoginFlowTests'`。

- [x] `T-1343` 一括生成のUI/UXレビュー8件を修正する。
  - 対象: プレビュー目次、入力エラー、バッチ履歴・未完了記事の追跡、完成記事詳細、状態表現、設定の分類、タッチ領域、H2/H3の説明。
  - 完了条件: 誤遷移・エラー位置・停止記事の回帰テストを修正前に失敗させ、関連テストとPC/モバイルのブラウザ確認を通す。
  - 検証: 新規E2E 3件の失敗を先に確認し、修正後は関連E2E 19件・結合30件成功。Webビルド、Slopwatch、差分チェック成功。EdgeでPC・390px・320pxのフォーム、エラー、履歴、停止記事、完成詳細、目次を確認した。本番反映・実外部API・全テスト一式は未実施。
  - コマンド: `dotnet test tests/WebWritingTool.E2ETests --no-restore --filter 'FullyQualifiedName~BulkUx_|FullyQualifiedName~E2E003|FullyQualifiedName~GuestLoginFlowTests|FullyQualifiedName~UxReview_|FullyQualifiedName~E2E006And007'`（16件）、同プロジェクトの`--filter 'FullyQualifiedName~E2E005C|FullyQualifiedName~E2E010|FullyQualifiedName~E2E011'`（3件）、`dotnet test tests/WebWritingTool.IntegrationTests --no-restore --filter 'FullyQualifiedName~BulkGenerationWorkflowTests|FullyQualifiedName~BulkArticleCreationTests|FullyQualifiedName~ArticleApiTests'`（30件）。
  - 詳細: `artifacts/reviews/bulk-generation-ui-ux-fixes-2026-09-19.md`。

- [x] `T-1344` 記事詳細の検索説明を一括作成の自動検索と整合させる。
  - 対象: `ArticleResearchPanel.razor`の説明文。詳細画面の検索ボタンによる追加取得と、登録設定に応じた自動検索を区別する。
  - 完了条件: ビルドとブラウザ表示で、新しい説明文が表示されることを確認する。
  - 検証: `dotnet build src/WebWritingTool.Web --no-restore --nologo --verbosity minimal`（警告・エラー0件）、`git -c core.safecrlf=false diff --check`成功。Edgeでゲストの一括登録からWeb/X自動検索・構成完了後の記事詳細を開き、新しい説明とWeb/X各10件の保存結果を確認した。文言のみの変更のため自動テストの追加・再実行は行っていない。

- [x] `T-1345` Geminiの共有利用枠制御と制限待ちからの再開を実装する。
  - 完了条件: PostgreSQLでモデル別RPM・入力TPM・任意RPDと429待機を共有し、設定した安全率で送信前に制御する。日時・RetryInfo・日次QuotaFailureを扱い、秘密情報を出さない。
  - 完了条件: 待機時は試行回数を消費せず再キューし、途中まで完成した本文を再生成しない。実トークンを記録し、単体・PostgreSQL結合テストと関連設計・設定手順を更新する。
  - 検証: 日時形式Retry-After・RetryInfoの未対応を2件の失敗テストで再現後に修正。待機の二重処理も失敗を確認して修正した。関連単体77件、PostgreSQL結合34件成功。変更C#のformat、Slopwatch（0件）、Migration差分なし、`git diff --check`成功。
  - コマンド: `dotnet test tests/WebWritingTool.UnitTests --no-restore --filter 'FullyQualifiedName~Generation|FullyQualifiedName~JobRetryPolicyTests'`、`dotnet test tests/WebWritingTool.IntegrationTests --no-restore --filter 'FullyQualifiedName~GeminiQuota|FullyQualifiedName~JobIntegrationTests|FullyQualifiedName~DummyArticleGenerationTests|FullyQualifiedName~BulkGenerationWorkflowTests|FullyQualifiedName~DatabaseIntegrationTests|FullyQualifiedName~WebCompositionTests'`。
  - 設定: 実モデルのAI Studio上限は未確認。既定はRPM 5・入力TPM 100000に安全率0.8を適用し、RPDのローカル制限は未設定。全ワーカーで同じDB・Scopeを使い、利用環境では追加Migrationを適用する。実API・本番反映・全体テスト・E2Eは未実施。Batch APIと課金枠の変更は運用判断として残す。

- [x] `T-1346` Cookie認証で未認証APIがログイン画面へリダイレクトされる問題を修正する。
  - 完了条件: `/api` 配下は未認証401・権限不足403のProblemDetailsを返し、画面のログイン・権限不足時の遷移を維持する。実Cookie認証の結合テストで修正前の失敗と修正後の成功を確認する。
  - 検証: 修正前に回帰テスト10件の失敗を再現。修正後は回帰12件と、それを含む関連結合44件が成功。変更C#のformat、Slopwatch（0件）、diffチェック成功。本番反映・実API・全体テスト・E2Eは未実施。
  - コマンド: `dotnet test tests/WebWritingTool.IntegrationTests --no-restore --filter 'FullyQualifiedName~CookieAuthenticationTests'`、同プロジェクトの`--no-build --filter 'FullyQualifiedName~CookieAuthenticationTests|FullyQualifiedName~GuestLoginTests|FullyQualifiedName~AccountApiTests|FullyQualifiedName~ArticleApiTests|FullyQualifiedName~AdminApiTests|FullyQualifiedName~SecurityIntegrationTests|FullyQualifiedName~SecurityHeadersTests|FullyQualifiedName~HealthEndpointTests'`。

- [x] `T-1347` 画面の日時表示をサーバーのタイムゾーンに依存しない日本時間へ統一する。
  - 完了条件: 記事の作成日、Web/X資料の取得日時、登録履歴、ゲストの終了予定、設定・管理画面の日時を共通処理で日本時間表示する。UTC環境で修正前の失敗と修正後の成功、日付・年をまたぐ変換、未設定日時を検証する。
  - 検証: UTCの隔離コンテナで修正前の5件失敗を再現し、修正後は日本時間のWindows・UTCのLinuxとも回帰6件成功。Webを含むビルド、変更C#のformat、Slopwatch（0件）、diffチェック成功。本番反映・実API・全体テスト・E2E再実行は未実施。
  - コマンド: `dotnet test tests/WebWritingTool.UnitTests --no-restore --filter 'FullyQualifiedName~DateTimeDisplayTests'`。UTC検証は`Dockerfile.dev`指定のSDKイメージで、ネットワーク無効・テスト出力のみ読み取り専用マウント・`TZ=Etc/UTC`を指定して`dotnet vstest /tests/WebWritingTool.UnitTests.dll --TestCaseFilter:FullyQualifiedName~DateTimeDisplayTests`を実行。

- [x] `T-1348` 編集・プレビュー・一覧のUI/UXレビュー6点を反映する。
  - 完了条件: モバイルの本文優先配置と固定保存操作、保存してプレビュー、完了履歴の折りたたみ、再生成の対象確認、階層を持つ目次、状態表示と操作の整理を実装する。保存失敗時の入力保持、未保存確認、生成中制御を維持し、PC・モバイルのE2Eで検証する。
  - 検証: 改善前に新規E2E5件の失敗を確認。改善後は追加した境界ケースを含む関連E2E16件と、日時表示の回帰6件が成功。320×740、390×844、667×375、1280×900の画面と1280×720の記事一覧を確認。変更C#のformat、Slopwatch（0件）、diffチェック成功。本番反映・実外部API・全体テストは未実施。
  - コマンド: `dotnet test tests/WebWritingTool.E2ETests --no-restore --filter 'FullyQualifiedName~EditorUx_|FullyQualifiedName~UxReview_Unsaved|FullyQualifiedName~UxReview_Mobile|FullyQualifiedName~BulkUx_|FullyQualifiedName~GuestLoginFlowTests|FullyQualifiedName~ArticleResearchFlowTests|FullyQualifiedName~E2E006And007|FullyQualifiedName~MajorScreens_CompleteSmokeFlow'`（関連群と共通手順、追加境界ケースに分けて実行）、`dotnet test tests/WebWritingTool.UnitTests --no-restore --filter 'FullyQualifiedName~DateTimeDisplayTests'`。

- [x] `T-1349` モバイル編集の削除確認・集中表示・保存状態・見出し移動・補助操作とキーボード表示への対応を改善する。
  - 完了条件: 見出し削除の確認を共通ダイアログにし、横向きは本文を優先する。保存状態と失敗への導線を保存バーに表示し、前後の見出し移動でも未保存保護を維持する。並べ替え・削除を補助操作へまとめる。表示領域縮小・復帰・拡大表示時をブラウザーで検証し、実機未確認の範囲を明示する。
  - 検証: 改善前の新規E2E6件失敗を確認し、境界ケースを含む新規7件が成功。既存16件も確認した。関連23件の初回実行で入力エラーテスト1件が失敗したため、未保存状態の反映確認を追加し、保存・プレビューを含む関連10件を再実行して成功。変更C#のformat、Slopwatch（0件）、diffチェック成功。実機Safari／AndroidのOSキーボード、本番反映、全体テストは未実施。
  - コマンド: `dotnet test tests/WebWritingTool.E2ETests --no-restore --filter 'FullyQualifiedName~MobileEditing_|FullyQualifiedName~EditorUx_SaveAndPreview'`。既存回帰はT-1348と同じフィルターへ`FullyQualifiedName~MobileEditing_`を加えて実行。記録は`test-results/mobile-editing-20260924.md`。

- [x] `T-1350` 記事情報パネル表示後のフォーカス移動とキーワード削除の競合を修正する。
  - 完了条件: パネル内の入力フォーカスと文字選択を保持し、通常のパネル誘導は維持する。遅延したフォーカス移動の回帰E2Eと保存・プレビューの既存E2E、関連設計書を更新する。
  - 検証: 修正前にキーワード削除の失敗を再現し、通常のパネル誘導は成功。修正後は回帰2ケースとCI失敗ケースの3件、編集・プレビュー・モバイル・未保存・ダイアログの関連E2E17件が成功。変更C#のformat、Slopwatch（0件）、`git diff --check`成功。全体テスト・実API・CI再実行・本番反映は未実施。
  - コマンド: `dotnet test tests/WebWritingTool.E2ETests --no-build --filter 'FullyQualifiedName~EditorUx_|FullyQualifiedName~MobileEditing_|FullyQualifiedName~UxReview_Unsaved|FullyQualifiedName~UxReview_PostDialog'`。記録は`test-results/editor-focus-fix-20260924/verification.md`。

- [x] `T-1351` 「エラーを確認」のフォーカス後も先行スクロールが続き、エラー説明が画面外へ流れる不具合を修正する。
  - 完了条件: 先行する滑らかなスクロール中でもエラー説明へ確実に移動し、前回追加した入力フォーカス保護を維持する。回帰E2Eで修正前後を確認し、関連設計書を更新する。
  - 検証: 修正前にフォーカス後の画面外移動を再現。修正後は回帰・CI失敗・入力フォーカス保護の4件とE2E全51件が成功。画像確認、変更C#のformat、Slopwatch（0件）、`git diff --check`成功。E2E以外の全体テスト・実API・CI再実行・実機キーボード・本番反映は未実施。
  - コマンド: `dotnet test tests/WebWritingTool.E2ETests --no-build --logger 'trx;LogFileName=full-e2e.trx' --results-directory test-results/editor-error-scroll-fix-20260924`。記録は`test-results/editor-error-scroll-fix-20260924/verification.md`。

- [x] `T-1352` 実装コードを根拠にドキュメントを照合し、矛盾しない説明の不足を補足する。
  - 完了条件: 食い違うコード・記述とバグの疑いは変更せず、根拠と判断事項を要確認リストへ記録する。
  - 変更: 設定読込・設定キー、一括生成APIの戻り値、DBテーブル一覧・RowVersion、テスト実行範囲・Fixtureの説明を補足。[要確認リスト](docs/confirmation-list.md)に実装との差異14件、バグの疑い7件を記録し、索引から案内する。レビュー後、B-002の誤検知を撤回し、追加説明の誤記と各項目の根拠・影響を訂正した。
  - 検証: 相対リンクの参照先と追加記述の実装根拠を静的に確認。`git diff --check`成功。未追跡の`docs/confirmation-list.md`は同コマンドの対象外のため、末尾空白・UTF-8・改行・最終改行を別途確認。アプリコードは未変更。ビルド・単体・結合・E2E・性能テスト、実API・本番操作は未実施。

## 17.2 実装照合の要確認対応（2026-10-02）

[要確認リスト](docs/confirmation-list.md)の「対応方針」に基づく。T-1352の後にB-009を追加し、全項目の方針を決定した。コード修正（T-1353〜T-1362）は上から順に進める。文書整合（T-1363〜T-1365）はコードを変更しないため並行してよい。各タスクは失敗するテストを先に追加し、完了時に要確認リストの該当項目を対応済みとして記録する。

- [ ] `T-1353` B-008: 無効化したユーザーの既存セッションを失効させる。
  - 参照: `docs/security-design.md`, `docs/error-codes.md`, `docs/confirmation-list.md`
  - 対象: `AdminUserService.UpdateUserAsync`、Cookie検証（`OnValidatePrincipal`、`SecurityStampValidatorOptions`）、`AccountPasswordService`と`AccountEndpoints`のパスワード変更、Blazorの認証状態Provider
  - 方針: 無効化時にSecurityStampを更新する。Cookie検証で`IsEnabled`も確認し、検証間隔を数分程度へ短縮する。無効ユーザーのパスワード変更とCookie再発行を拒否する。開いているcircuitは`RevalidatingServerAuthenticationStateProvider`で定期的に再検証する。
  - 完了条件: 実Cookieの結合テストで、無効化後の要求の拒否と、無効ユーザーのパスワード変更の拒否を修正前の失敗から確認する。circuitの再検証は単体テストで確認する。検証間隔の値と根拠を記載し、`docs/security-design.md`26.2の手順2を「無効化で失効する」へ更新する。

- [ ] `T-1354` B-008: 管理者が一時パスワードを設定できるようにする。
  - 参照: `docs/security-design.md`, `docs/api-design.md`, `docs/screen-design.md`
  - 対象: `AdminUserService`、`AdminEndpoints`、`AdminUsers.razor`
  - 方針: 不正ログイン疑いでは攻撃者が現在のパスワードを知っているため、本人の再設定のために有効化し直すと、その間に再ログインされ得る。管理者が一時パスワードを設定し、SecurityStampを更新して監査ログへ記録する。パスワードはログ・監査ログ・レスポンスへ出さない。
  - 完了条件: 設定後に旧パスワードと既存Cookieが使えないこと、Admin以外の拒否、監査ログの記録を結合テストで確認する。`docs/security-design.md`26.2の手順3と、API・画面設計を更新する。

- [ ] `T-1355` B-001/Q-013: WordPress投稿内容を記事の保存内容に限定し、Payloadから本文を除く。
  - 参照: `docs/article-quality-guidelines.md`, `docs/content-rendering-design.md`, `docs/job-design.md`, `docs/data-retention-privacy.md`, `docs/api-design.md`, `docs/screen-design.md`
  - 対象: `WordpressPostService`、`WordpressPostJobHandler`、`WordpressPostPayload`、投稿API、`Articles.razor`の投稿ダイアログ
  - 方針: 投稿のタイトル・HTMLは記事の保存値を使い、投稿ダイアログは確認用の表示にする。修正は編集画面で行い、保存時に人間確認を外す。投稿APIのタイトル・HTML指定は廃止する（MVPの`/api`は互換性保証の対象外）。Payloadには記事ID・サイト・カテゴリ・ステータスと登録時の内容ハッシュだけを保存し、実行時に記事の現在値と照合して、不一致なら投稿しない。
  - 完了条件: 確認済み記事へ別の内容でPublishできないこと、登録後に記事が変わった場合に投稿しないこと、PayloadJsonに本文が残らないことを修正前の失敗から確認する。既存ジョブのPayloadJsonに残る本文を消去するかを決め、消去する場合は手順を用意する。投稿ダイアログのE2Eを更新する。

- [ ] `T-1356` B-005: ジョブ登録の重複確認をトランザクション内で行う。
  - 参照: `docs/job-design.md`, `docs/db-design.md`
  - 対象: `JobService.EnqueueAsync`、`WordpressPostService`（手動・自動投稿）、`ApplicationDbContext`、Migration
  - 方針: トランザクション内で記事行を`FOR UPDATE`でロックしてから重複を確認し、登録する。DB側の保険として、`Queued`・`Running`のWordPress投稿ジョブに記事単位の部分一意索引を追加し、違反は409にする。
  - 完了条件: 2スコープからの同時登録で1件だけ登録されることを、PostgreSQL結合テストで修正前の失敗から確認する。Migration作成前に、既存データに実行中の重複がないことを確認する。`docs/job-design.md`7.3へ、タイトル生成・検索の重複規則も記載する。

- [ ] `T-1357` B-009: WordPress投稿で結果が不明な失敗を自動再試行しない。
  - 参照: `docs/job-design.md`, `docs/external-integration-design.md`, `docs/configuration-reference.md`, `docs/error-codes.md`
  - 対象: `JobRetryPolicy`、`JobLeaseService`（`MarkFailureOrRetryAsync`、`RecoverExpiredLocksAsync`）、`WordpressPostJobHandler`、`WordpressOptions`、`appsettings.json`
  - 方針: WordPress投稿は、送信が拒否されたと確定する429（`RateLimited`）だけ自動再試行する。タイムアウト・通信エラー・5xx・応答不正・不明なエラーなど、送信後の結果が分からない失敗は再送せず失敗とし、WordPress側を確認してから再投稿するよう画面で案内する。送信前に投稿履歴へ送信中を記録し、未送信・送信済み・成功済みを区別する。429など送信が拒否されたと確定した応答では、投稿履歴を未作成の失敗として記録する。Handlerは、同じジョブの投稿履歴が成功済みなら再投稿せず履歴の結果で完了し、送信済みで結果が分からない場合は再送しない。失敗を記録する経路（通常の失敗処理`MarkFailureOrRetryAsync`とロック期限切れの復旧）では、試行回数やエラー種別に関係なく、まず投稿履歴の状態で扱いを決め、一律に失敗にはしない。判定と結果の復元は両経路で共通にする。成功済みなら`Succeeded`とし、履歴の`PostId`・`PostUrl`から結果を復元して、失敗通知ではなく通常の成功時と同じ成功通知を登録する。送信済みで結果が分からなければ再送せず失敗とし、未送信なら通常の再試行規則に従う。未使用の`Wordpress:RetryCount`は削除する（Q-002）。
  - 完了条件: 上記の失敗で再試行されず、429では再試行されることを単体・結合テストで修正前の失敗から確認する。投稿成功後・結果保存前にプロセスが停止した場合は、ロック期限切れの復旧後も再投稿されずに失敗となること、結果保存後・ジョブ完了記録前に停止した場合は、復旧でジョブが`Succeeded`となり、最初の`PostId`・`PostUrl`が結果として残ることを確認する。投稿履歴の保存後に`MarkSucceededAsync`だけが失敗した場合も、通常の失敗処理でジョブが`Succeeded`となり、失敗通知が登録されないことを確認する。`docs/job-design.md`9.3・11.7・12.1・12.2と設定リファレンスを更新する。

- [ ] `T-1358` B-003: 構成再生成・リライト・本文の部分生成で古いHTMLを無効化する。
  - 参照: `docs/screen-design.md`, `docs/content-rendering-design.md`, `docs/job-design.md`
  - 対象: `OutlineGenerationJobHandler`、`RewriteJobHandler`、`BodyGenerationJobHandler`
  - 方針: 手動の見出し編集と同じく、見出しから本文を組み直し、`HtmlBody`をnullにする。全見出しがそろったときに再変換する既存の動作は維持する。
  - 完了条件: 各経路で古いHTMLがプレビューと投稿ダイアログに残らないことを、Handlerの結合テストで修正前の失敗から確認する。

- [ ] `T-1359` B-006: Queuedジョブのキャンセルと完了記録の状態遷移を原子化する。
  - 参照: `docs/job-design.md`
  - 対象: `JobService.CancelCoreAsync`、`JobLeaseService.MarkSucceededAsync`、`JobLeaseService.MarkFailureOrRetryAsync`
  - 方針: キャンセルは`Status = Queued`を条件にした更新とし、更新0件なら409にする。成功・失敗の記録は`Running`からだけ遷移させる。一括生成の停止処理と同じ方式にそろえる。
  - 完了条件: Worker取得後のキャンセルと、キャンセル後の成功・失敗記録で状態が上書きされないことを、PostgreSQL結合テストで修正前の失敗から確認する。

- [ ] `T-1360` B-004: 生成JSONの型を確認し、最終失敗時に記事状態を戻す。
  - 参照: `docs/prompt-design.md`, `docs/job-design.md`, `docs/error-codes.md`
  - 対象: `GenerationOutputParsers`、`TitleGenerationJobHandler`、`OutlineGenerationJobHandler`、`JobLeaseService`
  - 方針: 型を確認してから読む。トップレベル配列（`["候補A"]`、`[{"title":"見出しA"}]`）は受け付け、`{"headings":["見出しA"]}`のような想定外の要素は`ExternalBadResponse`にする。一括生成以外のジョブが再試行上限で失敗した場合も、生成中の記事状態を`Failed`へ戻す。
  - 完了条件: 上記3入力の単体テストと、最終失敗後に`OutlineGenerating`が残らないことの結合テストを、修正前の失敗から確認する。

- [ ] `T-1361` Q-007: 構成生成の残数を登録時に確認し、実行開始時に消費する。
  - 参照: `docs/requirements.md`, `docs/api-design.md`, `docs/job-design.md`, `docs/error-codes.md`
  - 対象: 構成生成ジョブを登録する全経路（`JobService.EnqueueAsync`、`ArticleService.BulkCreateAsync`ほか）、一括生成の再開（`BulkGenerationService.RetryAsync`）、`JobLeaseService.TryAcquireAsync`、`UserUsageLimits`
  - 方針: 登録時は、ユーザーの`UserUsageLimits`行（なければ既定値40で作成）を`FOR UPDATE`でロックしてユーザー単位で直列化し、残数から予約数を引いた値が登録に必要な数以上かを確認してから登録する。予約数は、`Status = Queued`かつ`StartedAt`がnullの構成生成ジョブ数と、構成生成より前の段階（検索・タイトル生成）にある`Queued`・`Running`の一括生成Run数の合計とする。キャンセル・停止・失敗したジョブとRunは、`StartedAt`がnullのままでも含めない。不足なら`UsageLimitExceeded`（422）で拒否し、一括作成は全件を拒否する。画面では送信時に残数不足を表示し、ボタンの無効化は行わない（画面設計どおり）。残数をまだ消費していないRun（構成生成より前の段階、または未開始の構成生成ジョブで停止・失敗したもの）を再開する場合も同じ確認を行う。ロックはユーザー行、記事行の順に取り、T-1356とそろえる。消費は構成生成ジョブの初回の実行開始時に、取得と同じトランザクション内の条件付き更新で1減らす。その時点で0なら実行せず`UsageLimitExceeded`で失敗とし、再試行しない。このとき記事の状態も失敗へ戻し、一括生成ではRunも失敗にする。同じジョブの再試行・制限待ちからの再開・一括生成の段階再開では追加消費しない。残数は返却しないため、管理者が0にした停止状態がキャンセルで解除されることはない。
  - 完了条件: 次をPostgreSQL結合テストで修正前の失敗から確認する。残数0での登録拒否、0にした後の待機ジョブが実行されないこと、0にした後に待機ジョブをキャンセルしても0のままで新規登録が拒否されること、一括生成の停止で未実行分を消費しないこと、残数1で登録したジョブまたはRunを未実行のまま停止・キャンセルした後に、新規登録と再開のどちらも受け付けられること、残数1で一括生成Runが構成生成前の段階で待機中のときに追加登録が拒否されること、同じユーザーが別の記事を同時に登録しても残数分しか受け付けないこと、同時実行で0未満にならないこと。API設計15.5の停止手順と画面設計の記述を、待機中のジョブも実行されない動作に合わせて更新する。

- [ ] `T-1362` Q-005/Q-006: APIエラー応答の本文なし404と英語の`detail`を直す。
  - 参照: `docs/error-codes.md`, `docs/api-design.md`
  - 対象: `src/WebWritingTool.Web/Endpoints`の`Results.NotFound()`（11か所）と英語の`detail`、レート制限とCSRFフィルターの応答
  - 方針: 404もProblemDetailsの本文を返し、ステータスコードページの再実行でHTMLにならないようにする。`detail`は「です・ます」調の日本語にし、英語の`title`は維持する。`errorCode`・`traceId`は外部公開API（`/api/v1`）の導入時に追加するとし、MVPの範囲を`docs/error-codes.md`と`docs/api-design.md`へ明記する。
  - 完了条件: 404が`application/problem+json`で返ること、`detail`が日本語であることを結合テストで確認し、既存テストの期待値を更新する。

- [ ] `T-1363` Q-001/Q-002/Q-004/Q-008: 設定・構成・ヘルスチェックの記述を実装に合わせる。
  - 対象: `docs/configuration-reference.md`, `docs/basic-design.md`, `docs/coding-guidelines.md`, `docs/external-integration-design.md`, `docs/job-design.md`, `docs/test-design.md`, `docs/ci-cd-design.md`, `docs/observability-logging.md`, `docs/environment-setup.md`, `docs/operation-design.md`, `docs/security-design.md`
  - 方針: Options一覧を実際のクラスとセクション（`GeminiOptions`と`AiProviders:Gemini`、`SearchCachePolicyOptions`と`SearchCache`など）へ合わせ、未実装クラスと重複行を整理する。`BackgroundJobs:DefaultMaxAttempts`と`Seed:Enabled`を削除し、`Security:CookieSecurePolicy`は固定値の説明に、`App:BaseUrl`は現状未使用と明記する。Response CompressionはCaddyの`encode`が担うと記載し、`IDbContextFactory`とOpenAPIは不採用または後続とする。ProblemDetailsは共通登録（`AddProblemDetails`）を行わず、各Endpointが`Results.Problem`で返すと基本設計4.1へ記載し、`errorCode`・`traceId`の共通付与は`/api/v1`導入時とする（T-1362）。`/health/deps`は外部APIキーの設定確認とし、管理者限定で監視ツールからは使わないため、HTTPステータスは変えず本文で判定すると記載する。
  - 完了条件: 記載した名前と値がコードと一致し、相対リンクが解決する。コードは変更しない（`Wordpress:RetryCount`はT-1357で扱う）。

- [ ] `T-1364` Q-003/Q-009〜Q-012: サービス名・ログ・TTL・生成出力・参考情報の記述を実装に合わせる。
  - 対象: `docs/basic-design.md`, `docs/job-design.md`, `docs/coding-guidelines.md`, `docs/observability-logging.md`, `docs/data-retention-privacy.md`, `docs/security-design.md`, `docs/test-design.md`, `docs/prompt-design.md`
  - 方針: サービス一覧を現在の契約名と実装の配置へ合わせる。ログは現行のメッセージテンプレートと記録項目を記載する。検索キャッシュTTLは環境ポリシーとトピック区分で決まると記載する。生成JSONはコードフェンスなしを要求し、受信時はフェンスを除去して解釈すると記載する。AIへ渡す参考情報は現行の4項目を記載する。`eventName`の統一、ユーザー・記事単位のTTL、参考情報の項目拡張は後続フェーズ候補とする。
  - 完了条件: 記載した名前と項目がコードと一致し、相対リンクが解決する。コードは変更しない。

- [ ] `T-1365` Q-014/B-007: WordPress再投稿と単一Worker前提を運用文書に明記する。
  - 対象: `docs/content-update-maintenance.md`, `docs/operation-design.md`, `docs/job-design.md`
  - 方針: アプリから再投稿すると新規投稿になり、既存記事の差し替えはWordPress側で行うと記載する。ジョブのロックを延長しないため1プロセス1Workerを前提とし、Workerを複数にする場合は先にロック延長を実装すると記載する。
  - 完了条件: 記載内容がコードと一致し、相対リンクが解決する。コードは変更しない。

## 17.3 本番Docker smokeの脆弱性ゲート修正（2026-10-10）

- [x] `T-1366` CaddyのGo依存を更新し、PostgreSQLの新規指摘を個別にトリアージする。
  - 対象: `Dockerfile.caddy`, `security/trivy/postgres.trivyignore.yaml`, `security/trivy/README.md`, `docs/ci-cd-design.md`, `RELEASE_NOTES.md`
  - 原因: Production Docker smokeのイメージスキャンで、CaddyにHIGH 4件、PostgreSQLの`gosu`に未受容のHIGH 3件が残り、起動確認前に失敗した。
  - 完了条件: CaddyをGo 1.27.2と`x/net v0.60.0`で再ビルドし、要求される`x/crypto`と`x/text`の固定も合わせる。`gosu`のHTTP/TLS経路への到達性をCVE単位で記録し、pathと期限を限定する。修正前のゲート失敗と修正後の成功、受容記録の検証、Caddyの設定読込・転送を確認する。
  - 検証: 同じ脆弱性DB（2026-10-10 07:01:36 UTC更新）で修正前のHIGH 4件・3件と終了コード1を再現。修正後はCaddyのHIGH / CRITICAL 0件、app・postgres・caddyのゲート成功、manifestの3サービスと実image IDの一致を確認。実バイナリのGoと置換モジュール、Caddyfileの検証、ネットワーク隔離コンテナでのHTTP/HTTPS転送4ケース、PowerShell 5.1/7のセルフテスト、文書リンク・UTF-8・`git diff --check`も成功。
  - コマンド: `docker build --pull --file Dockerfile.caddy --tag web-writing-tool-caddy:ci-fix-20261010 .`、修正前は`pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 -ServiceName 'postgres,caddy'`、修正後は`CADDY_IMAGE`を検証用タグに設定して`pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 -AppImage web-writing-tool-app:local -ProvenanceOutputPath test-results/docker-vulnerability-fix-20261010/scanned-images.json`。受容記録は`powershell`と`pwsh`で`-File scripts/scan-image.ps1 -ValidateOnly -SelfTest`を実行。ログは`test-results/docker-vulnerability-fix-20261010/`（Git管理外）。GitHub Actions再実行、Migration、DBを含むCompose起動、アプリの全体テスト、本番反映は未実施。

## 17.4 OpenSSL受容期限切れによるCI失敗の修正（2026-10-28）

- [x] `T-1367` .NETの公式ベースイメージを修正済みOpenSSLを含むdigestへ更新する。
  - 対象: `Dockerfile`, `Dockerfile.dev`, `docker-compose.yml`, `global.json`, `src/WebWritingTool.Web/packages.lock.json`, `security/trivy`, `docs/ci-cd-design.md`, `RELEASE_NOTES.md`
  - 原因: `CVE-2026-84782`の受容期限（2026-10-27 00:00 UTC）が切れ、CIの3ジョブがイメージスキャン前の検証で停止した。
  - 完了条件: SDK 10.0.403 / ASP.NET Core 10.0.14とOpenSSL 3.0.13-0ubuntu3.16を含む公式イメージへ固定digestを更新し、同梱ライブラリの追加指摘も解消する。SDKの固定箇所と暗黙参照のlockファイルをそろえ、不要な受容ファイルを削除する。受容記録の検証、locked restore、本番appのビルド、appとmigrateの脆弱性ゲート、非ブラウザテストを確認する。
  - 検証: 修正前の期限切れと、SDK更新時のNU1004を再現。修正後はPowerShell 5.1/7の受容検証・セルフテスト、本番appビルド、appとmigrateのHIGH / CRITICAL 0件とゲート成功、migrateのreceipt生成、単体148件・結合125件、NuGet脆弱性0件、スクリプト文字コード、Compose・通知の回帰テスト、7プロジェクトのlockファイル確認、`git diff --check`が成功した。
  - コマンド: `scripts/scan-image.ps1 -ValidateOnly -SelfTest`（`powershell`と`pwsh`）、`scripts/scan-image.ps1 -ComposeProfile tools -ServiceName migrate`、`scripts/scan-image.ps1 -AppImage web-writing-tool-app:ci-openssl-fixed-20261028 -ServiceName app`。ビルド・非ブラウザテスト・NuGetスキャンはGit管理対象の検証用コピーで実行し、302件のソース・設定と全lockファイルの一致を確認した。詳細とログは`test-results/openssl-ci-fix-20261028/verification.md`（Git管理外）。E2E・性能・Caddy/PostgreSQLの再スキャン・GitHub Actions再実行・本番Migrationと反映は未実施。

## 17.5 CaddyとPostgreSQLの新規HIGHによるmain CI失敗の修正（2026-10-28）

- [x] `T-1368` CaddyとPostgreSQLのイメージに出た新規HIGHを解消し、解消できないものを到達性評価のうえ受容する。
  - 対象: `Dockerfile.caddy`, `security/trivy`, `docs/ci-cd-design.md`, `RELEASE_NOTES.md`
  - 原因: `33f04f8`のmainのCIで、`Production Docker smoke`の脆弱性ゲートがCaddy（Go stdlib 1.27.2、`go-jose/v3` v3.0.5、`go-jose/v4` v4.1.4、`klauspost/compress` v1.18.6）と`postgres:16-alpine`の`gosu`（Go 1.24.6）のHIGHで失敗した。PRではこのジョブが走らないため、マージ後に初めて検出された。リリース候補が通知されず、wwt-seo-infraの本番デプロイは期限切れの受容記録を持つ`4135893`のまま停止していた。
  - 完了条件: Caddyを修正版のGoと依存モジュールで再ビルドする。修正版の無い`go-jose/v3`と`gosu`のCVEを、CVE単位の到達性評価とともに対象を限定して受容する。キャッシュされた`apk upgrade`層が修正済みのAlpineパッケージを隠さないよう、ランタイムステージに名前を付ける。
  - 検証: 修正前のCaddy（Go 1.27.2ビルド）で、`go-jose/v4`・`klauspost/compress`・stdlibのHIGH 3件と終了コード1を再現した（`go-jose/v3`は新しい受容で抑制され、v4は抑制されないことも確認）。修正後のCaddyは`--no-cache-filter runtime`で再ビルドし、`caddy build-info`でGo 1.27.3、`go-jose/v4` v4.1.6、`klauspost/compress` v1.18.7を確認した。Alpine層とCaddyのHIGH / CRITICALは0件、`postgres:16-alpine`もゲートに成功した。wwt-seo-infraの`caddy/compose.yaml`経由で`web-writing-tool-caddy:shared-*`のタグをスキャンするとゲートに成功し、manifestのimage IDはビルドしたIDと一致した。従来どおり`sha256:`のIDでスキャンすると`go-jose/v3`で失敗した。PowerShell 5.1の受容検証・セルフテストも成功した。
  - コマンド: `docker build --pull --no-cache-filter runtime --file Dockerfile.caddy --tag web-writing-tool-caddy:ci-fix-20261028 .`、`CADDY_IMAGE`を設定して`powershell -NoProfile -File scripts/scan-image.ps1 -ServiceName 'postgres,caddy'`、`powershell -NoProfile -File scripts/scan-image.ps1 -ValidateOnly -SelfTest`。ログは`test-results/caddy-postgres-cve-fix-20261028/`（Git管理外）。pwsh 7での検証、appイメージの再スキャン、E2E、GitHub Actionsの実行、本番反映は未実施。

## 17.6 SDKイメージのbrotli HIGHによるschedule CI失敗の修正（2026-10-29）

- [x] `T-1369` migrateのSDKイメージに出た`libbrotli1`のHIGHを到達性評価のうえ受容する。
  - 対象: `security/trivy`, `docs/ci-cd-design.md`, `RELEASE_NOTES.md`
  - 原因: `779ee0b`のscheduleのCIで、`Production Docker smoke`の`Migration image vulnerability scan`が、固定digestのSDKイメージの`libbrotli1` 1.1.0-2build2に出たCVE-2026-111497（HIGH、CISA KEV掲載）で失敗した。Ubuntuは1.1.0-2ubuntu0.1（USN-8956-1、2026-10-26）で修正済みだが、`sdk:10.0`、`sdk:10.0-noble`、`sdk:10.0.403`はいずれも固定中のdigest（2026-10-26作成）のままで、digest更新では解消できない。PRでは`migration-image-gate`が同じゲートを通るため、修正までPRも止まる。
  - 完了条件: CVE単位の到達性評価とともに、`purls`を固定中の版に限定して受容する。CISA KEV掲載のため期限は11月の.NET月例更新の1週間後（2026-11-17）とする。上流の再ビルド後はdigestを更新して受容ファイルを消す。
  - 検証: 修正前のmigrateスキャンでHIGH 1件と終了コード1を再現した。イメージ内で`libbrotli1`に依存するのは`libcurl4t64`（curl）と`libcurl3t64-gnutls`（git）だけで、`libSystem.IO.Compression.Native`はlibcとlibmしかリンクせず、`/usr/share/dotnet`と`/usr/share/powershell`に`libbrotli`を読み込むファイルは無いことを確認した（唯一の一致はNativeAOT用の静的ライブラリ一覧）。ログインシェルのprofile、SDKのMSBuildターゲット、リポジトリのプロジェクトにcurl / gitの実行は無い。appの`aspnet`ベースには`libbrotli1`が無い。修正後はPowerShell 5.1の受容検証・セルフテストとmigrateのゲートが成功し、receiptを生成した。purlの版を1.1.0-2build1へ一時的に変えるとゲートが失敗することも確認した。
  - コマンド: `powershell -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 -ValidateOnly -SelfTest`、`powershell -NoProfile -ExecutionPolicy Bypass -File scripts/scan-image.ps1 -ComposeProfile tools -ServiceName migrate -ScanReceiptOutputPath <一時パス>`。pwsh 7での検証、app・postgres・caddyの再スキャン、Migrationの実行、GitHub Actionsの再実行、本番反映は未実施。

## 17.7 夜間CIの連続失敗の修正（2026-12-27）

- [x] `T-1370` 依存パッケージ、ベースイメージ、受容記録を更新し、2026-11-05から失敗し続けていたCIを復旧する。
  - 対象: `*.csproj`, `packages.lock.json`, `.config/dotnet-tools.json`, `global.json`, `Dockerfile`, `Dockerfile.dev`, `Dockerfile.caddy`, `docker-compose.yml`, `security/trivy`, `docs`, `RELEASE_NOTES.md`
  - 原因: 複数の失敗が重なり、後の失敗が前の失敗を隠していた。(1) 2026-11-05から、aptのCVE-2026-109518など上流イメージの新規HIGHで`Production Docker smoke`が失敗。(2) 2026-11-08から、`ubuntu-latest`のUbuntu 26.04への切り替えにより、Playwright 1.56.0がChromiumをインストールできず`E2E smoke`が失敗。(3) 2026-11-17にSDK、2026-11-24にpostgresとcaddyの受容期限が切れ、イメージスキャンの前に停止。以後は新しい指摘もE2Eの失敗も表に出なくなった。(4) 2026-12-10に公開された.NETの勧告（GHSA-fq9x-gv3c-8fxr、GHSA-47j5-f64q-w7xc）でNuGetの検査が失敗。
  - 完了条件: 修正版のあるものは更新で解消し、不要になった受容を消す。残る受容はCVE単位で到達性を評価し直し、対象と期限を限定する。検査の基準とステップは変えない。NuGetの検査、app / postgres / caddy / sdkのイメージゲート、既存テストがすべて通る。
  - 検証: NuGetの脆弱性0件。4イメージのゲート成功（appとcaddyは受容なし）。受容の版を1つずらすとSDKとpostgresのゲートが失敗することを確認。単体148件、結合125件、E2E 51件（WindowsとUbuntu 26.04コンテナの両方）、性能テスト、Format、Slopwatch、lockファイル、受容記録のセルフテスト（PowerShell 5.1と7）が成功。CIの`Production Docker smoke`と`External Caddy topology`の手順をローカルで実行し、Migration 6件、ヘルスチェック、外部からの`/health/ready`の404、PostgreSQLの隔離を確認した。Caddyは2.11.4と2.11.9を同じCaddyfileで動かして比較し、差を`docs/ci-cd-design.md` 9.1へ記録した。
  - コマンド: `docs/ci-cd-design.md`「SDKイメージのdigest更新」の手順と、`.github/workflows/ci.yaml`の各ステップ。検証はGit管理対象だけのクリーンなクローンで行った。GitHub Actionsの実行と本番反映は未実施。
- [x] `T-1371` パスだけで限定した受容が、差し替わった別のバイナリへ適用されないようにする。
  - 対象: `scripts/scan-image.ps1`, `security/trivy`, `docs/ci-cd-design.md`, `docs/test-design.md`, `RELEASE_NOTES.md`
  - 原因: `T-1370`のレビューで判明した。`gosu`の受容30件は`paths`だけで限定しており、`gosu` 1.19と1.20はハッシュが違うのに、どちらにも適用された。両方ともGo 1.24.6製なので、`purls`でGoの版を限定しても区別できない。
  - 完了条件: `purls`の無い受容に、評価したファイルのSHA256（`reviewed_files`）を必須にする。イメージ内の実物と違うか確認できなければ、そのイメージの受容を適用せずにゲートを実行する。SDKの受容がdigestの変更で必ず失効するという誤った説明も直す。`purls`には版の指定を必須にする（省くとTrivyが全バージョンに一致させる）。
  - 検証: 最新の`postgres:16-alpine`の`gosu`だけを1.19へ差し替えたイメージで、変更前の条件は終了コード0、変更後は1になることを確認した。4イメージのゲート、`-DockerSelfTest`、`-ValidateOnly -SelfTest`（PowerShell 5.1と7）、`scripts/test-production-compose.ps1`（同）、Slopwatchが成功。照合や検証を壊した10通りの変更は、すべてセルフテストが検出した。`security/trivy/README.md`のハッシュ取得手順は、同名コンテナがある場合、作成の失敗、取り出しの失敗でも、既存のコンテナを消さず、作ったコンテナを残さないことを確認した。
  - コマンド: `scripts/scan-image.ps1 -Build`、`scripts/scan-image.ps1 -ComposeProfile tools -ServiceName migrate`、`scripts/scan-image.ps1 -DockerSelfTest`、`scripts/scan-image.ps1 -ValidateOnly -SelfTest`

## 18. Codex向け実装プロンプト例

### 18.1 1タスク実装

```text
todo.md の T-0301 を実装して。
関連ドキュメントは docs/api-design.md、docs/db-design.md、docs/security-design.md を確認してから進めて。
実装後は最小のテストを実行し、変更ファイルと確認コマンドを報告して。
```

### 18.2 フェーズ単位実装

```text
todo.md の P1 認証・認可を順番に実装して。
各タスク完了ごとに todo.md のチェックを更新して。
```

### 18.3 テスト修正

```text
todo.md の T-1303 API結合テストを実装して。
失敗した場合はテストログを確認して、仕様に合うように実装修正して。
```

## 19. 実装順序の推奨

1. P0 プロジェクト土台
2. P1 認証・認可
3. P2 DB基盤
4. P3 記事管理
5. P4 ジョブ基盤
6. P5 AI生成
7. P6 検索連携
8. P7 生成結果編集
9. P8 WordPress連携
10. P9 Discord通知
11. P10 管理者機能
12. P11 セキュリティ
13. P12 運用
14. P13 テスト仕上げ

## 20. 後続フェーズ候補

- 画像生成
- アイキャッチ画像作成
- 外部画像URLの保存・表示
- 画像メタデータ保存
- note投稿
- ライター管理
- 月次利用量集計
- 利用文字数の課金
- Provider別TokenCounterによるトークン事前見積もり
- WordPressメディアアップロード
- WordPress投稿時のアイキャッチ画像URL指定
- Discord以外の通知プロバイダー
- Gemini以外のAI Provider選択（OpenAI GPT、Anthropic Claudeなど）
- Workerコンテナ分離
- MFA
- CSP強制化
- CSP違反レポート収集エンドポイント（匿名書き込み経路とレポートURLの保持設計が前提）
- Secret Manager導入
- 脆弱性スキャンCI
- 外部公開API（`/api/v1`）とProblemDetailsの`errorCode`・`traceId`（要確認Q-005）
- WordPress既存投稿の更新・差し替え（要確認Q-014）
- ユーザー・記事・データソース単位の検索キャッシュTTL指定（要確認Q-010）
- 構造化ログの`eventName`統一（要確認Q-009）
- AIへ渡す参考情報の資料種別・日時・信頼性の独立項目化（要確認Q-012）
- 複数Worker向けのジョブロック延長（要確認B-007）
