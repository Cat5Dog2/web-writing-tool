# テスト設計書

## 1. 目的

本書は、本システムの品質を検証するためのテスト方針、テスト範囲、テスト種別、観点、実行方法を定義する。
対象は、Blazor Web App、ASP.NET Core Minimal API、EF Core/PostgreSQL、BackgroundService、外部API連携、Docker Compose環境である。

AI生成やWordPress投稿など外部依存が多いため、単体テスト、結合テスト、E2Eテスト、外部APIモックを組み合わせて検証する。

## 2. 基本方針

- テストは層ごとに責務を分ける。
- 純粋な業務ロジックは単体テストで高速に検証する。
- API、DI、認証、EF Core、PostgreSQL、BackgroundServiceは結合テストで検証する。
- 主要ユーザーフローはPlaywrightによるE2Eテストで検証する。
- 外部本番APIは自動テストで直接呼び出さない。
- PostgreSQL依存の挙動は、EF Core InMemoryではなくPostgreSQLまたはそれに近いDBで検証する。
- 秘密情報、APIキー、Application Passwordをテストログへ出さない。
- 失敗系、再試行、権限不足、外部API障害を重視する。
- ゲストの自動削除はPostgreSQLで、8時間の直前・同時刻・直後、論理削除済みデータを含む関連データ削除、通常ユーザーとAdminの保持、Runningジョブ完了待ち、ジョブ取得との競合、失敗時のロールバック、再実行、Worker起動時の回収を検証する。
- ゲストは全体モック設定がfalseでも全外部Clientがダミーになること、通常ユーザーとスコープ・データが分離されることを検証する。実Cookieでログイン・ログアウト・期限・CSRF・管理画面拒否・安全な戻り先を確認し、Cookieなしのジョブでも保存済みゲストClaimからモードを復元する。E2EではゲストのWeb/X検索、構成・本文生成、再読込をAPIキーなしで確認する。

## 3. テスト対象範囲

画面の日本時間表示（T-1347）は`DateTimeDisplayTests`で検証する。記事一覧・設定・管理画面の日付表示と、実際にHTML描画したWeb/X資料の取得日時を具体的な期待文字列と比較する。UTC環境でも9時間差が発生せず、日付・年の境界、UTC以外のオフセットを持つ入力、未設定の最終ログイン日時を正しく扱うことを確認する。

Geminiの利用枠制御（T-1345）では以下を確認する。

- 単体: RPMの安全率・送信間隔、直近60秒の入力TPM、境界時刻・過大な単一入力、RPDと太平洋時間の夏時間切替、実トークン補正、共有待機期限の単調延長と指数バックオフ。
- HTTPスタブ: 送信前の待機でHTTPが発生しないこと、参考資料込みの予約量、使用量レスポンス、秒数・日時・RetryInfoの待機、日次QuotaFailure、不正エラー本文と秘密情報の非露出。
- PostgreSQL: 複数クライアントの同時予約、共有待機、日次カウントの永続性、エイリアス共有、キャンセル、試行回数を消費しない再キューと進捗保持。
- ジョブ結合: 本文を1件保存後に制限待ちが発生しても、再開時に同じ本文を再生成せず、生成ログ・文字数会計が重複しないこと。ゲスト・ダミーの既存生成を維持すること。

| 領域 | 主な対象 |
| --- | --- |
| Domain | enum、状態遷移、値オブジェクト |
| Application | 記事作成、見出し操作、利用上限、HTML変換 |
| Infrastructure | EF Core、外部API Client、暗号化、ファイル保存 |
| Web/API | Minimal API、認証/認可、ProblemDetails |
| Background | ジョブ登録、取得、排他、リトライ、結果保存 |
| UI | Blazor画面、フォーム、モーダル、ジョブ状態表示 |
| Deploy | Docker Compose、health check、PostgreSQL接続 |

## 4. テスト種別

| 種別 | 目的 | 主なツール | 実行頻度 |
| --- | --- | --- | --- |
| 単体テスト | 業務ロジックを高速検証 | xUnit | 常時 |
| コンポーネントテスト | Blazorコンポーネント単体検証 | bUnit + xUnit | 必要時 |
| 結合テスト | API、DI、DB、認証、外部モック検証 | xUnit + WebApplicationFactory | PRごと |
| DBテスト | PostgreSQL固有挙動検証 | xUnit + Testcontainers for .NET | PRごと |
| ジョブテスト | BackgroundService、ロック、リトライ検証 | xUnit + PostgreSQL | PRごと |
| E2Eテスト | 主要画面フロー検証 | xUnit + Playwright for .NET | PR・main・夜間で全件 |
| 性能テスト | 応答時間、検索、ジョブ取得の劣化検知 | xUnit + Testcontainers for .NET | 夜間 + リリース前 |
| 手動受け入れ | 画像に近いUI・操作性確認 | ブラウザ | リリース前 |

### 4.1 テストフレームワーク方針

テストフレームワークはxUnitに固定する。単体テスト、結合テスト、DBテスト、ジョブテスト、E2EテストでNUnit/MSTestを混在させない。

| 種別 | 方針 |
| --- | --- |
| 単体テスト | xUnit |
| 結合テスト | xUnit + `WebApplicationFactory` |
| DBテスト | xUnit + PostgreSQL |
| ジョブテスト | xUnit |
| コンポーネントテスト | bUnit + xUnit |
| E2Eテスト | Playwright for .NETをxUnitランナーで実行 |

新規テストプロジェクトではxUnit v3を第一候補とし、導入時点の開発用.NET SDKコンテナ、Playwright、bUnit、CI環境との互換性に問題がある場合のみxUnit v2を選択する。

### 4.2 Blazorコンポーネントテスト方針

BlazorコンポーネントテストにはbUnitを採用する。ただしMVPでは対象を再利用コンポーネントと状態表示に絞り、主要ユーザーフローはPlaywright E2Eで検証する。

| 項目 | 方針 |
| --- | --- |
| 採用ツール | bUnit |
| テストランナー | xUnit |
| MVP対象 | 再利用コンポーネント、入力フォーム、モーダル、状態表示 |
| 優先対象 | `ArticleSearchForm`、`BulkCreateModal`、`WordpressPostModal`、`JobStatusBadge` |
| 検証観点 | パラメータ反映、入力バリデーション、条件付き表示、ボタン有効/無効、イベント発火 |
| 対象外 | 画面全体の業務フロー、ブラウザ固有挙動、JS依存挙動、ドラッグ操作 |
| 主要フロー | Playwright E2Eで検証 |

## 5. テストプロジェクト構成

```text
tests/
  WebWritingTool.UnitTests/
    Domain/
    Application/
    Infrastructure/
  WebWritingTool.IntegrationTests/
    Api/
    Architecture/
    Data/
    Jobs/
    Performance/
    Security/
    Support/
  WebWritingTool.E2ETests/
    Articles/
    Settings/
    Wordpress/
```

## 6. テストデータ方針

### 6.1 ユーザー

| ユーザー | ロール | 用途 |
| --- | --- | --- |
| `admin@example.com` | Admin | 管理者API、全記事参照 |
| `user1@example.com` | User | 通常操作 |
| `user2@example.com` | User | 所有者チェック |
| `delete-target@example.com` | User | 管理者による物理削除 |
| `disabled@example.com` | User | 無効ユーザー |

### 6.2 記事

| データ | 用途 |
| --- | --- |
| Draft記事 | 編集、構成生成前 |
| OutlineReady記事 | 本文生成 |
| Completed記事 | WordPress投稿 |
| Posted記事 | 投稿済み表示 |
| Failed記事 | 再実行、エラー表示 |
| Deleted記事 | 論理削除除外 |

### 6.3 ジョブ

| データ | 用途 |
| --- | --- |
| Queued | 取得対象 |
| Running | ロック中、削除不可 |
| Succeeded | 履歴表示 |
| Failed | 再実行 |
| Canceled | キャンセル表示 |

## 7. 単体テスト設計

### 7.1 Domain

| テストID | 対象 | 観点 |
| --- | --- | --- |
| `UT-DOM-001` | ArticleStatus | 構成生成、本文生成、投稿の状態遷移 |
| `UT-DOM-002` | HeadingStatus | 待機、生成中、生成済み、失敗の遷移 |
| `UT-DOM-003` | JobStatus | QueuedからRunning/Succeeded/Failed/Canceled |
| `UT-DOM-004` | タグ処理 | カンマ区切り、空白除去、重複除去 |
| `UT-DOM-005` | 文字数計算 | 日本語、改行、記号を含む文字数 |

### 7.2 Application

| テストID | 対象 | 観点 |
| --- | --- | --- |
| `UT-APP-001` | 一括登録パーサー | `キーワード`形式 |
| `UT-APP-002` | 一括登録パーサー | `キーワード\|タイトル`形式 |
| `UT-APP-003` | 一括登録パーサー | 空行、不正行、重複 |
| `UT-APP-004` | 構成生成回数判定 | 残数あり |
| `UT-APP-005` | 構成生成回数判定 | 残数なし |
| `UT-APP-006` | HTML変換 | H2/H3/段落変換 |
| `UT-APP-007` | HTML変換 | 句点改行 |
| `UT-APP-008` | プロンプト生成 | タイトル候補 |
| `UT-APP-009` | プロンプト生成 | 見出し構成 |
| `UT-APP-010` | プロンプト生成 | 本文生成、追加プロンプト |
| `UT-APP-011` | 一括登録自動投稿 | 自動投稿有効時のみ投稿先サイトとカテゴリを記事へ保存 |
| `UT-APP-012` | 自動投稿ジョブ登録 | 本文生成完了時にDraftのWordpressPostジョブを重複なく登録 |
| `UT-APP-013` | サイト別ライティング設定 | 管理人プロフィール、キャラ設定、読者ペルソナがプロンプトへ反映される |
| `UT-APP-014` | サイト別ライティング設定 | 記事作成時に設定スナップショットが保存される |

### 7.3 Infrastructure

| テストID | 対象 | 観点 |
| --- | --- | --- |
| `UT-INF-001` | ErrorCode変換 | HTTP 429 -> RateLimited |
| `UT-INF-002` | ErrorCode変換 | HTTP 401 -> UnauthorizedExternalApi |
| `UT-INF-003` | RetryPolicy | 再試行可否 |
| `UT-INF-004` | RetryPolicy | NextRunAt計算 |
| `UT-INF-005` | URL検証 | HTTPS許可 |
| `UT-INF-006` | URL検証 | localhost拒否 |
| `UT-INF-007` | URL検証 | プライベートIP拒否 |
| `UT-INF-008` | 通知本文 | 秘密情報が含まれない |
| `UT-INF-009` | WordPress DTO | 投稿リクエスト生成 |
| `UT-INF-010` | WordPress DTO | 一括自動投稿でも投稿ステータスがDraftになる |

## 8. API結合テスト設計

### 8.1 方針

- `Microsoft.AspNetCore.Mvc.Testing`と`WebApplicationFactory<Program>`を使用する。
- 認証済みユーザーを差し替えられるテスト認証Handlerを用意する。
- 外部API Clientはテストダブルへ差し替える。
- リダイレクトを自動追跡せず、認証/認可ステータスを検証する。

### 8.2 Articles API

| テストID | API | 観点 | 期待 |
| --- | --- | --- | --- |
| `IT-API-001` | `GET /api/articles` | 未認証 | 401 |
| `IT-API-002` | `GET /api/articles` | 認証済み | 自分の記事のみ |
| `IT-API-003` | `GET /api/articles` | 管理者 | 全記事検索可 |
| `IT-API-004` | `POST /api/articles` | 正常 | 201 |
| `IT-API-005` | `POST /api/articles` | キーワード未入力 | 400 ProblemDetails |
| `IT-API-006` | `PUT /api/articles/{articleId}` | 他ユーザー記事 | 403または404 |
| `IT-API-007` | `DELETE /api/articles/{articleId}` | Runningジョブあり | 409 |
| `IT-API-008` | `DELETE /api/articles/{articleId}` | 正常 | 204、論理削除 |
| `IT-API-009` | `DELETE /api/articles/{articleId}` | Queuedジョブあり | 204、QueuedジョブがCanceled |
| `IT-API-010` | `POST /api/articles/{articleId}/human-review` | 人間確認完了 | 200、HumanReviewedAtと確認者が保存される |
| `IT-API-011` | `PUT /api/articles/{articleId}` | 確認後に本文更新 | HumanReviewedAtがNULLへ戻る |
| `IT-API-012` | `POST /api/articles/{articleId}/human-review` | 他ユーザー記事 | 403または404 |
| `IT-API-013` | `POST /api/articles/{articleId}/human-review` | 古いRowVersion | 409 |

### 8.3 Headings API

| テストID | API | 観点 | 期待 |
| --- | --- | --- | --- |
| `IT-API-020` | `GET /api/articles/{articleId}/headings` | 所有者 | 200 |
| `IT-API-021` | `POST /api/articles/{articleId}/headings` | H2追加 | 201 |
| `IT-API-022` | `POST /api/articles/{articleId}/headings` | H3の親が別記事 | 400または422 |
| `IT-API-023` | `PUT /api/articles/{articleId}/headings/order` | 並び替え | 200 |
| `IT-API-024` | `DELETE /api/articles/{articleId}/headings/{headingId}` | 生成中 | 409 |

### 8.4 Jobs API

| テストID | API | 観点 | 期待 |
| --- | --- | --- | --- |
| `IT-API-040` | `POST /api/articles/{articleId}/generation/outline` | 正常登録 | 202、jobId |
| `IT-API-041` | `POST /api/articles/{articleId}/generation/outline` | 利用上限不足 | 422 |
| `IT-API-042` | `POST /api/articles/{articleId}/generation/body` | 多重実行 | 409 |
| `IT-API-043` | `GET /api/jobs/{jobId}` | 所有者 | 200 |
| `IT-API-044` | `GET /api/jobs/{jobId}` | 他ユーザー | 403または404 |
| `IT-API-045` | `POST /api/jobs/{jobId}/cancel` | Queued | 200、Canceled |
| `IT-API-046` | `POST /api/jobs/{jobId}/retry` | Failed | 202、新jobId |

### 8.5 WordPress / Notifications API

| テストID | API | 観点 | 期待 |
| --- | --- | --- | --- |
| `IT-API-060` | `POST /api/wordpress-sites` | APP-PASS登録 | レスポンスに秘密情報なし |
| `IT-API-061` | `GET /api/wordpress-sites` | 一覧 | APP-PASSなし |
| `IT-API-062` | `POST /api/wordpress-sites/{wordpressSiteId}/test` | 接続失敗 | 200、success false |
| `IT-API-063` | `POST /api/articles/{articleId}/wordpress-posts` | 投稿ジョブ登録 | 202 |
| `IT-API-071` | `POST /api/articles/{articleId}/wordpress-posts` | 人間確認前のPublish指定 | 422、HumanReviewRequired |
| `IT-API-064` | `POST /api/articles/bulk` | WordPress自動投稿指定で記事に自動投稿設定を保存 | 202 |
| `IT-API-065` | `POST /api/articles/bulk` | 他ユーザーのWordPressサイトID指定 | 403または404 |
| `IT-API-066` | `PUT /api/notifications/settings` | 保存 | 200 |
| `IT-API-067` | `POST /api/notifications/test` | 送信テスト | 200 |
| `IT-API-068` | `POST /api/wordpress-sites` | ライティング設定保存 | 201、APP-PASSなし |
| `IT-API-069` | `POST /api/articles` | 他ユーザーのライティング設定サイトID指定 | 403または404 |
| `IT-API-070` | `POST /api/articles` | generateImage true | 400 |

### 8.6 Admin API

| テストID | API | 観点 | 期待 |
| --- | --- | --- | --- |
| `IT-API-079` | `GET /api/admin/users` | 管理者がユーザー一覧取得 | 200 |
| `IT-API-080` | `POST /api/admin/users` | 管理者がUser作成 | 201、パスワードはレスポンスに含まれない |
| `IT-API-081` | `POST /api/admin/users` | 管理者がAdmin作成 | 201、Adminロール付与 |
| `IT-API-082` | `PUT /api/admin/users/{userId}/role` | UserをAdminへ昇格 | 200 |
| `IT-API-083` | `PUT /api/admin/users/{userId}/role` | 最後のAdminを降格 | 400 |
| `IT-API-084` | `DELETE /api/admin/users/{userId}` | 一般ユーザー | 403 |
| `IT-API-085` | `DELETE /api/admin/users/{userId}` | 管理者が他ユーザー削除 | 204、関連データ物理削除 |
| `IT-API-086` | `DELETE /api/admin/users/{userId}` | 自分自身を削除 | 400 |
| `IT-API-087` | `DELETE /api/admin/users/{userId}` | 最後のAdmin削除 | 400 |
| `IT-API-088` | `DELETE /api/admin/users/{userId}` | Runningジョブあり | 409 |
| `IT-API-089` | `PUT /api/admin/users/{userId}` | 表示名、有効状態更新 | 200 |
| `IT-API-090` | `PUT /api/admin/users/{userId}` | 最後のAdmin無効化 | 400 |
| `IT-API-091` | `PUT /api/admin/users/{userId}/usage-limit` | 利用上限更新 | 200 |
| `IT-API-092` | `GET /api/admin/audit-logs` | 監査ログ取得 | 200 |

### 8.7 Account API

| テストID | API | 観点 | 期待 |
| --- | --- | --- | --- |
| `IT-API-093` | `DELETE /api/account` | 本人退会 | 204、関連データ物理削除、Cookie破棄 |
| `IT-API-094` | `DELETE /api/account` | パスワード不一致 | 400 |
| `IT-API-095` | `DELETE /api/account` | 最後のAdmin | 400 |
| `IT-API-096` | `DELETE /api/account` | Runningジョブあり | 409 |
| `IT-API-097` | `PUT /api/account/password` | 正しい現在パスワードと有効な新パスワード | 204、旧パスワード無効、新パスワード有効 |
| `IT-API-098` | `PUT /api/account/password` | 現在パスワード不一致 | 400、旧パスワード維持 |
| `IT-API-099` | `PUT /api/account/password` | 確認入力不一致 | 400、旧パスワード維持 |
| `IT-API-100` | `PUT /api/account/password` | パスワードポリシー違反 | 400、旧パスワード維持 |
| `IT-API-101` | `PUT /api/account/password` | 現在と同じ新パスワード | 400、旧パスワード維持 |
| `IT-API-104` | `PUT /api/account/password` | レート制限上限超過 | 429、ProblemDetails（`title: RateLimited`） |

### 8.8 ヘルスエンドポイント

| テストID | API | 観点 | 期待 |
| --- | --- | --- | --- |
| `IT-API-102` | `GET /health/live` `GET /health/ready` | `RequireHttps=true`でHTTP直アクセス | リダイレクトなしでヘルス応答（liveは200） |
| `IT-API-103` | `GET /login` | `RequireHttps=true`でHTTP直アクセス | 307、httpsへリダイレクト |
| `IT-API-105` | `GET /health/deps` | `RequireHttps=true`でHTTP直アクセス | 307、httpsへリダイレクト |

## 9. DB結合テスト設計

### 9.1 方針

- PostgreSQL固有機能を使うため、PostgreSQLで検証する。
- PostgreSQL結合テストはTestcontainers for .NETを第一候補とする。
- Docker ComposeのテストDBは、本番相当構成の確認、E2E、手動検証で使用する。
- EF Core InMemory ProviderはDB制約、SQL、トランザクション、PostgreSQL型の検証には使用しない。

### 9.2 PostgreSQLテストDB方針

| 項目 | 方針 |
| --- | --- |
| 第一候補 | Testcontainers for .NET |
| 対象 | API結合テスト、DB結合テスト、ジョブ結合テスト |
| DB | 実PostgreSQLコンテナ |
| 初期化 | テスト開始時にMigration適用またはスキーマ作成を行う |
| データ分離 | テストクラスまたはテストコレクション単位でDBを初期化する |
| Docker Compose | 本番相当のCompose起動確認、E2E、手動検証で使用する |
| 禁止 | PostgreSQL依存テストにEF Core InMemory Providerを使わない |

### 9.3 テスト観点

| テストID | 対象 | 観点 |
| --- | --- | --- |
| `IT-DB-001` | Migrations | 初期マイグレーションが適用できる |
| `IT-DB-002` | Articles | `UserId`, `CreatedAt`で一覧取得できる |
| `IT-DB-003` | Articles | 論理削除が通常検索から除外される |
| `IT-DB-004` | ArticleHeadings | H2/H3階層を順序通り取得できる |
| `IT-DB-005` | ArticleHeadings | 別記事H2を親にできない |
| `IT-DB-006` | UsageLedgers | AI生成ごとの利用履歴を保存できる |
| `IT-DB-007` | WordpressSites | Application Passwordが平文保存されない |
| `IT-DB-008` | NotificationSettings | ユーザー/Providerで有効設定が一意 |
| `IT-DB-009` | RowVersion | 同時更新競合を検出できる |
| `IT-DB-010` | Tags | `text[]`とGIN検索が動作する |
| `IT-DB-011` | SearchResults | QueryHashとCacheExpiresAtでキャッシュ判定できる |
| `IT-DB-012` | XSearchPosts | PostIdで同一投稿を重複保存できない |
| `IT-DB-013` | SearchResults | Tavilyデータ種別ごとの保持期限を保存できる |
| `IT-DB-014` | XSearchPosts | X投稿生データの保持期限を保存できる |
| `IT-DB-015` | User hard delete | 管理者削除と本人退会で対象ユーザーの業務データが物理削除される |
| `IT-DB-016` | WordpressSites | ライティング設定を保存、更新できる |
| `IT-DB-017` | Articles | WritingProfileSnapshotJsonを保存できる |
| `IT-DB-018` | Articles | 本文履歴を作らず現在値を更新できる |
| `IT-DB-019` | Migrations | 画像メタデータ用テーブル、画像URLカラムを作成しない |
| `IT-DB-020` | Migrations | WordPressカテゴリ一覧キャッシュテーブルを作成しない |

## 10. BackgroundService / ジョブテスト設計

### 10.1 方針

- Handler単体は外部Clientをモックして検証する。
- ジョブ取得、ロック、状態遷移はPostgreSQLを使って検証する。
- Workerの無限ループはテストしづらいため、取得・Dispatch・状態更新の単位に分けて検証する。

### 10.2 ジョブ登録

| テストID | 対象 | 観点 |
| --- | --- | --- |
| `IT-JOB-001` | OutlineGeneration登録 | Jobが作成され、Articleが`OutlineQueued`になる |
| `IT-JOB-002` | BodyGeneration登録 | HeadingId付きJobが作成され、対象Headingが`Queued`になる |
| `IT-JOB-003` | 多重登録防止 | 同一HeadingのRunningがあると409 |
| `IT-JOB-004` | 利用上限 | 上限不足でJobを作らない |

### 10.3 ジョブ取得・排他

| テストID | 対象 | 観点 |
| --- | --- | --- |
| `IT-JOB-020` | JobLeaseService | Queuedを1件取得しRunningへ更新 |
| `IT-JOB-021` | 排他制御 | 2ワーカー同時取得で同一Jobを取らない |
| `IT-JOB-022` | 優先度 | Priority DESC, QueuedAt ASCで取得 |
| `IT-JOB-023` | NextRunAt | 未来時刻のJobは取得しない |
| `IT-JOB-024` | ロック期限 | 期限切れRunningをQueuedへ戻す |

### 10.4 Handler成功系

| テストID | 対象 | 観点 |
| --- | --- | --- |
| `IT-JOB-040` | TitleGeneration | ResultJsonに候補が保存される |
| `IT-JOB-041` | OutlineGeneration | ArticleHeadingsが保存される |
| `IT-JOB-042` | BodyGeneration | Heading.Bodyが保存される |
| `IT-JOB-DUMMY-001` | ダミーモード | APIキーなしでタイトル・構成・本文を生成し、PostgreSQLへ保存して記事がCompletedになる。画面にモードが表示される |
| `IT-JOB-043` | Rewrite | 本文履歴を作らず元本文が置き換わる |
| `IT-JOB-044` | WordpressPost | WordpressPostsとArticles.Statusが更新される |
| `IT-JOB-045` | Notification | NotificationLogsが保存される |
| `IT-JOB-046` | WebSearch | Tavily検索結果がSearchResultsへ保存される |
| `IT-JOB-047` | XFullArchiveSearch | X投稿がXSearchPostsへ保存される |
| `IT-JOB-048` | WordpressPost | status未指定時にDraftで投稿される |
| `IT-JOB-049` | BulkAutoPost | BodyGeneration完了後にWordpressPostジョブが自動登録される |
| `IT-JOB-050` | BulkAutoPost | AutoPostQueuedAt設定済みまたは投稿履歴ありなら二重登録しない |
| `IT-JOB-051` | BodyGeneration | サイト別ライティング設定スナップショットをプロンプト入力へ反映する |

### 10.5 Handler失敗・リトライ

| テストID | 対象 | 観点 |
| --- | --- | --- |
| `IT-JOB-060` | RateLimited | Queuedへ戻りNextRunAt設定 |
| `IT-JOB-061` | Timeout | MaxAttempts未満なら再試行 |
| `IT-JOB-062` | UnauthorizedExternalApi | Failed、再試行なし |
| `IT-JOB-063` | ValidationError | Failed、再試行なし |
| `IT-JOB-064` | MaxAttempts到達 | Failed |
| `IT-JOB-065` | WordPress投稿失敗 | ArticleはCompleted維持 |
| `IT-JOB-066` | AI成功後保存失敗 | UsageLedgersを二重記録しない |
| `IT-JOB-067` | WebSearchキャッシュ | 有効キャッシュがある場合はTavilyを呼ばない |
| `IT-JOB-068` | X投稿重複 | 同じ所有者・記事・見出し・モード・検索条件・PostIdは更新し、別の記事では同じPostIdを保存できる |
| `IT-JOB-069` | SearchCacheCleanupWorker | 環境別TTL超過の本文を削除または匿名化する |
| `IT-JOB-070` | X引用再検証 | WordPress投稿前に引用元投稿を再hydrationする |
| `IT-JOB-071` | 環境別TTL | dev/staging/production/strictのTTLが設定通り適用される |
| `IT-JOB-072` | TTL解決 | 環境、ユーザー、記事、データソース、トピックのうち最短TTLが採用される |
| `IT-JOB-073` | TTL緩和禁止 | ユーザー/記事設定で環境TTLより長くできない |
| `IT-JOB-074` | トピックstrict | news/trend/legal/price等で短TTLが適用される |
| `IT-JOB-075` | compliance_strict | 人間確認必須フラグが立つ |
| `IT-JOB-076` | compliance_strict公開抑止 | 人間確認前は公開投稿できない |
| `IT-JOB-077` | 辞書優先順位 | strictとcompliance_strictの両方に一致した場合compliance_strictになる |
| `IT-JOB-078` | normal判定 | 一般SEO、ハウツー、技術メモはnormalになる |
| `IT-JOB-079` | 除外キーワード | 除外キーワードに一致した場合は過剰なstrict判定を避ける |
| `IT-JOB-080` | 辞書更新 | YAML/JSON更新後の判定結果が期待通りになる |
| `IT-JOB-081` | X引用対象選定 | 公開HTML内の引用Post IDだけを再hydrationする |
| `IT-JOB-082` | X引用編集検知 | 編集または削除を検知した場合は公開失敗、確認済み状態解除 |
| `IT-JOB-083` | X再取得分割 | 101件以上を100件単位で分割して再取得する |
| `IT-JOB-084` | X再取得外部失敗 | 投稿履歴へ失敗を保存しRetryAfterをジョブへ引き継ぐ |

## 11. 外部APIモック設計

### 11.1 方針

- 本番APIキーを自動テストで使わない。
- `IHttpClientFactory`にテスト用`HttpMessageHandler`を差し替える。
- Provider別Clientのレスポンス変換は固定JSONで検証する。
- タイムアウト、429、500、壊れたJSONを明示的にテストする。

### 11.2 AI Provider

| テストID | 観点 |
| --- | --- |
| `IT-EXT-001` | Gemini 3.8 Flash成功レスポンスを共通DTOへ変換 |
| `IT-EXT-002` | Gemini APIのモデルIDが設定値から解決される |
| `IT-EXT-003` | 429をRateLimitedへ変換 |
| `IT-EXT-004` | 401をUnauthorizedExternalApiへ変換 |
| `IT-EXT-005` | JSONパース失敗をExternalBadResponseへ変換 |

### 11.3 Tavily / X Search

ダミーモードの単体テストでは、設定の有効・無効・未指定による全Clientの選択、候補数・H2/H3数の境界、本文操作、未知の操作、キャンセル、検索サンプル、投稿・通知の非送信、APIキー不要の依存ヘルスチェックを検証する。

`ArticleResearchApiTests` は、検索API・所有者認可・入力上限・キャッシュの通常/ダミー分離・モード変更後ジョブの拒否・期限切れXキャッシュ更新・生成リクエストへの参考情報反映とPromptHashを検証する。`ArticleResearchFlowTests` は、実PostgreSQLとダミーClientを使い、検索→結果表示→構成生成→本文生成、検索対象のH2/H3ラベル、モバイルの横溢れをブラウザーで確認する。GeminiのHTTPテストでは、参考情報と安全指示が実際の送信JSONへ含まれることを検証する。

手動資料の優先順位は、記事全体/見出し別の手動2件と自動10件による本文生成・再生成で検証する。手動0/2/10/12件、自動結果100件超、重複URL、期限切れ、別モード・見出し、不正URL・空本文、キャッシュの手動優先への変更と自動再利用も確認する。`ManualResearchMigrationTests` は専用のPostgreSQLテストDBで既存データの移行を検証し、成功した手動検索履歴に一致する資料だけが復元されることを確認する。E2Eでは記事キーワードとは異なる手動検索語を使い、手動取得バッジと生成本文への反映を確認する。

| テストID | 観点 |
| --- | --- |
| `IT-EXT-010` | Tavily成功レスポンスをSearchResultへ変換 |
| `IT-EXT-011` | Tavily 429をRateLimitedへ変換 |
| `IT-EXT-012` | Tavily検索条件が正規化される |
| `IT-EXT-013` | X Full-Archive Search成功レスポンスをXSearchPostへ変換 |
| `IT-EXT-014` | X検索で期間、言語、除外条件が設定される |
| `IT-EXT-015` | X 429をRateLimitedへ変換 |
| `IT-EXT-016` | X検索の通常max_resultsが100に制限される |
| `IT-EXT-017` | X検索の大量調査max_resultsが500に制限される |
| `IT-EXT-018` | 月間安全上限超過見込みでX検索を停止する |

### 11.4 WordPress

| テストID | 観点 |
| --- | --- |
| `IT-EXT-020` | 接続テスト成功 |
| `IT-EXT-021` | 接続テスト認証失敗 |
| `IT-EXT-022` | カテゴリ一覧をWordPress REST APIから都度取得する |
| `IT-EXT-023` | 投稿成功でPostId/PostUrl取得 |
| `IT-EXT-024` | 投稿失敗時にErrorCode保存 |
| `IT-EXT-025` | 投稿ステータス省略時にDraftになる |

### 11.5 Discord

| テストID | 観点 |
| --- | --- |
| `IT-EXT-040` | 通知送信成功 |
| `IT-EXT-041` | 通知送信失敗 |
| `IT-EXT-042` | 通知本文に秘密情報が含まれない |

## 12. Blazor UI / E2Eテスト設計

### 12.1 方針

- Playwright for .NETを使用する。
- テスト前にDBを既知状態へリセットする。
- 外部APIはモック応答を使用する。
- UIの細かな見た目より、主要業務フローと状態表示を優先する。

### 12.2 シナリオ

| テストID | シナリオ | 期待 |
| --- | --- | --- |
| `E2E-001` | ログイン | 記事一覧へ遷移 |
| `E2E-002` | 記事一覧検索 | 条件に一致する記事のみ表示 |
| `E2E-003` | 一括登録 | 複数記事とジョブが作成される |
| `E2E-004` | 記事作成 | キーワード入力から構成ジョブ登録 |
| `E2E-005` | タイトル候補 | 候補を選択してタイトル反映 |
| `E2E-006` | 生成結果編集 | 見出し選択、本文編集、保存 |
| `E2E-007` | HTML変換 | HTML本文が生成される |
| `E2E-008` | WordPress投稿 | 投稿モーダルからジョブ登録 |
| `E2E-009` | 通知設定 | 送信テスト成功 |
| `E2E-010` | 権限不足 | 他ユーザー記事へアクセス不可 |
| `E2E-011` | サイト別ライティング設定 | WordPressサイトに設定を保存し、記事作成で選択できる |
| `E2E-012` | 本人パスワード変更 | 変更後もログイン状態を維持し、旧パスワードを拒否して新パスワードでログインできる |

`MajorScreenFlowTests.DisplayRegression.cs`では、一括登録と見出し表示の回帰を次の観点で検証する。

| 対象 | 入力・操作 | 期待 |
| --- | --- | --- |
| `E2E-003` 空入力 | 空文字と空白のみのキーワード一覧 | 成功表示なし、登録不可のエラーを保持、再描画後もエラーが残る、一覧は変化しない |
| `E2E-003` 集約エラー | 登録可能な行が0件 | 集約エラーに「0 行目:」を付けず、実際の不正行には行番号を表示 |
| `E2E-003` 部分成功 | 有効2行と区切り文字が多い不正1行 | 記事2件の自動生成開始表示と2行目の理由を併記、不正行のみ入力欄に残る。修正して再送すると重複せず計3件になる |
| `E2E-003` 全行不正 | 不正形式、空白行、キーワードなし | 成功表示なし、元の入力全体を保持し、集約エラーに「0 行目:」を付けない |
| `E2E-003` ゲスト自動生成 | 全体モック無効、Web/X有効、2件をH2=1・H3=0で一括作成 | 一覧にいるままで2記事が本文まで完成。未入力タイトル補完、検索サンプル、本文保存と再読込を確認する |
| `E2E-006` 見出しレベル | H2/H3追加、選択切り替え、再読み込み | 本文編集欄のバッジが選択中の階層に応じてH2/H3を表示 |

追加の一括登録テストはケースごとに専用ユーザーを用意し、ユーザー単位の回数制限が他のテストへ影響しないようにする。全件成功は既存の`E2E003_BulkCreate_CreatesMultipleArticles`で検証する。

`BulkArticleCreationTests`ではPostgreSQLを使い、有効行ごとの記事・構成生成ジョブ・レスポンスの対応、H2/H3の上下限と未指定、範囲外で記事もジョブも保存しないことを検証する。通常モックとゲスト（全体モック無効）の双方で、保存済みジョブを実行して指定した見出し数が生成されることを確認する。

`BulkGenerationWorkflowTests`は、詳細画面を開かずにタイトル・構成・本文・HTMLまで完成すること、Web/Xの4組み合わせ、全体モック無効のゲスト、入力範囲、指定済みタイトル保持、段階連携の重複防止、本文失敗後の未完了部分だけの再開、所有者認可、停止・再開、構成のみの終了、生成中編集拒否、無効ソースの保存資料除外を検証する。各段階を新しいDIスコープで処理し、ブラウザ状態に依存しないことを確認する。

`GuestAccountCleanupTests`では自動生成履歴が記事とともに削除されることも確認する。外部APIはダミーまたは制御可能なテストClientを使用し、実APIを呼ばない。

### 12.3 E2E実行範囲

Issue単位でmainから作業ブランチを切り、PR作成時にCIを実行する。

| 実行タイミング | 対象 | 方針 |
| --- | --- | --- |
| PR | 全件 | `e2e-smoke`ジョブがテストフィルターなしでE2Eプロジェクト全件をChromiumで実行する |
| mainマージ後 | 全件 | 同じ`e2e-smoke`ジョブが実行される |
| 夜間 | 全件 + 追加検証 | 全E2Eに加え、`docker-production`ジョブが本番相当構成を確認する |
| リリース前 | 全件 + 手動受け入れ | 全E2E成功後、画面崩れや操作性を手動で確認する |

最低限押さえる観点は、ログイン（`E2E-001`）、記事検索（`E2E-002`）、記事作成（`E2E-004`）、
生成結果編集（`E2E-006`）、認可拒否（`E2E-010`）である。現在の実行時間では絞る必要がないため
フィルターを掛けていない。実行時間が問題になった段階でこの観点を最小セットとして導入する。

外部APIはモック応答を使い、失敗時のみtrace、screenshot、videoを成果物として保存する。

### 12.4 レスポンシブ確認

| 幅 | 観点 |
| --- | --- |
| 1366px | 2カラム編集が崩れない |
| 1024px | テーブル、フォームが収まる |
| 390px | 1カラム表示、ボタン折り返し、モーダル表示 |

## 13. セキュリティテスト設計

| テストID | 観点 | 期待 |
| --- | --- | --- |
| `SEC-001` | 未認証APIアクセス | 401 |
| `SEC-002` | 他ユーザー記事更新 | 403または404 |
| `SEC-003` | 管理者APIへ一般ユーザーアクセス | 403 |
| `SEC-004` | WordPress APP-PASSレスポンス混入 | 含まれない |
| `SEC-005` | ログの秘密情報混入 | 含まれない |
| `SEC-006` | SSRF localhost URL | 拒否 |
| `SEC-007` | SSRF private IP | 拒否 |
| `SEC-008` | HTMLプレビューXSS | スクリプト実行されない |
| `SEC-009` | CSRF対象操作 | 保護される |
| `SEC-010` | 管理者ユーザー削除 | 自分自身と最後のAdminは削除できない |
| `SEC-011` | Admin追加 | Seedは既存Adminのパスワードを上書きせず、管理画面経由の昇格は監査ログに残る |
| `SEC-012` | 他ユーザーのライティング設定サイトID指定 | 403または404 |
| `SEC-013` | サイト別ライティング設定本文のログ混入 | プロンプト全文として出力されない |
| `SEC-014` | 本人退会 | 現在パスワード必須、最後のAdminとRunningジョブありは拒否 |
| `SEC-015` | 本人パスワード変更 | 認証・CSRF・現在パスワードを必須とし、パスワード値をログとレスポンスへ出さない |
| `SEC-016` | セキュリティヘッダー | `X-Content-Type-Options`、`Referrer-Policy`、`X-Frame-Options`、CSPが応答に付く |
| `SEC-017` | CSPモード切り替え | `ReportOnly`はReport-Onlyヘッダー、`Enforce`は強制ヘッダー、`Disabled`はどちらも出さない |
| `SEC-018` | 再実行応答のヘッダー | 404再実行後の応答にもセキュリティヘッダーが残る |
| `SEC-019` | CSPモード未定義値 | 起動時に失敗する。ヘッダーが黙って欠落しない |
| `SEC-020` | `/health/ready`の公開遮断 | 非privateな送信元からは404、`/health/live`は200 |

| `SEC-021` | 脆弱性受容記録の書式と対象ファイル | `statement`、`expired_at`、`paths`/`purls`が揃い、期限切れがない。`paths`だけの受容は、評価したファイルのSHA256がイメージ内の実物と一致するときだけ適用される |
| `SEC-022` | スキャン済みイメージの固定起動 | Composeスコープを後から変える引数を拒否し、`up`対象の全サービスをimage IDで照合し、早期失敗でも古いmanifestを残さない |
| `SEC-023` | Migrationスキャンreceipt | migrateだけを記録し、期限切れ、別digest、不正image ID、scanner/DB metadata欠落を拒否して単回使用する |

`SEC-001`と`SEC-003`は、認証スタブによるAPIテストに加え、`CookieAuthenticationTests`で実際のIdentity Cookie認証を検証する。未認証GET（大文字パス・末尾スラッシュ・クエリ付きも含む）とPOST/PUT/DELETEは401、一般ユーザーの管理者APIアクセスは403のProblemDetailsを返し、`Location`ヘッダーを付けない。フォームログイン後の所有記事取得とログアウト後の401、画面の`/login`・`/forbidden`への302遷移も確認する。PostgreSQLはテスト用コンテナを使用し、実外部APIは呼び出さない。

`SEC-016`から`SEC-019`は`SecurityHeadersTests`で検証する。ヘッダーの実際の値は
[セキュリティ設計](security-design.md)18.2、18.3を正とする。

`SEC-021`は`scripts/scan-image.ps1 -ValidateOnly -SelfTest`で検証する。検証ロジックはこのスクリプトだけが
持ち、C#側へ複製しない。片方だけ退行しても気付けなくなるためである。`-SelfTest`は
`security/trivy/testdata`のフィクスチャを使い、正常系4件と異常系12件を確認する。

| 区分 | 内容 |
| --- | --- |
| 正常系 | `paths`と`reviewed_files`、`purls`のみ指定、`paths`と`purls`の併用（`reviewed_files`は不要）、`statement`本文にエスケープされた`expired_at`がある場合 |
| 異常系 | `id`欠落、`statement`欠落、対象（`paths`/`purls`）欠落、`expired_at`欠落、非RFC3339、期限切れ、エントリー外に`expired_at`キー、`purls`の版指定なし、`paths`だけで`reviewed_files`なし、`reviewed_files`のパス欠落、どのエントリーも指さないパス（大文字小文字の違いを含む）、SHA256の書式不正 |

`-SelfTest`は続けて、Dockerの代わりの記録器で照合の流れを確認する。ファイルが一致すれば受容を渡し、内容の違い、
読み取り失敗、コンテナ作成失敗のどれでも渡さない。コンテナの削除に失敗したらスキャンを失敗させる。実際の
イメージに対する判定は、`docker-production`ジョブの`-DockerSelfTest`が確認する。

日時の書式検証はJSONの生テキストに対して行うため、エントリー外に`expired_at`キーがあると
エントリーとの対応がずれる。推測せず失敗させる。
JSONは文字列内の引用符をエスケープするので`statement`本文の文字列がキーと誤認されることはなく、
その前提も正常系フィクスチャで固定する。

`SEC-022`は`scripts/test-production-compose.ps1`で検証する。Composeグローバルオプションとスキャン後の
build/pullを拒否すること、明示した`up`対象だけを必須の照合対象にすること、対象appが不在のときに別の
postgresが稼働していても失敗することをDocker非依存で確認する。また子PowerShellで`scan-image.ps1`を
リソース値エラーにし、スキャン前の早期失敗でも既存manifestが削除される実際の制御順序を確認する。

`SEC-023`は同じスクリプトでreceiptの鮮度、Compose referenceとの完全一致、image ID形式、scannerと
脆弱性DB metadata、migrateだけのscopeをDocker非依存で検証する。子PowerShellでは早期失敗時に古いreceiptが
削除されることも確認する。PRの`migration-image-gate`ジョブは実Dockerでprofile/service選択、SDKスキャン、
receipt内のimage IDとローカルイメージの一致まで確認する。

CIはDockerを使わない`build-test`ジョブで`SEC-021`から`SEC-023`を実行する。スクリプトは`powershell`
（Windows PowerShell 5.1）と`pwsh`（PowerShell 7）の両方で同じ結果になることを確認する。理由は
[CI/CD設計](ci-cd-design.md)9.3を参照。

`SEC-020`はCIの`docker-production`ジョブで検証する。Dockerのポート公開はブリッジのゲートウェイ経由になり、
ホストからのcurlは常にprivate rangeに見える。そのためCaddyをTEST-NET-3（`203.0.113.0/24`）の
ネットワークへ追加し、非privateな送信元アドレスからリクエストする。

## 14. 非機能テスト設計

### 14.1 性能

| テストID | 対象 | 目安 | 実装 |
| --- | --- | --- | --- |
| `NFT-PERF-001` | 記事一覧 | 10件表示が1秒以内 | `DataVolumePerformanceTests` |
| `NFT-PERF-002` | 記事検索 | 1,000件規模で2秒以内 | `DataVolumePerformanceTests` |
| `NFT-PERF-003` | 見出し取得 | 100見出しで2秒以内 | `DataVolumePerformanceTests` |
| `NFT-PERF-004` | ジョブ取得 | Queued 10,000件で取得が安定 | `DataVolumePerformanceTests`。20回連続取得の最大値が1秒未満 |

性能テストは`Category=Performance`を付け、`scripts/test.ps1`から除外する。実行は
`scripts/test-performance.ps1`だけが行う。計測は1回のウォームアップ後に3回測り、中央値で判定する。
ウォームアップを外すのはEFモデル構築、接続確立、JITが1回目に乗るためである。

記事1,000件、見出し100件、ジョブ10,000件を投入するため、夜間CIの「データ量増加ケース」も兼ねる。

#### 14.1.1 実行方針

性能テストはPR CIの必須チェックには含めない。PRでは単体、結合、DB、ジョブ、E2E smokeを品質ゲートにし、性能劣化の検知は夜間CIと手動実行で行う。

| 実行タイミング | 対象 | 方針 |
| --- | --- | --- |
| PR | 対象外 | 実行時間とCI環境差による不安定さを避ける。極端な遅延は通常テストのタイムアウトで検知する |
| mainマージ後 | 対象外 | `performance`ジョブは`schedule`と`workflow_dispatch`でしか動かない。main pushでは実行されない |
| 夜間 | `NFT-PERF-001`から`NFT-PERF-004` + データ量増加ケース | 継続的な劣化傾向を確認する。CIの`performance`ジョブが`continue-on-error`で実行する |
| リリース前 | `NFT-PERF-001`から`NFT-PERF-004` | mainのコミットで`workflow_dispatch`を実行する。手順は[CI/CD設計](ci-cd-design.md)8.1 |

共有CIでは実行時間が環境に左右されるため、夜間CIの性能テストは初期段階では劣化検知と通知を主目的にし、`continue-on-error`で実行する。リリース前確認では本番相当のDB件数、ジョブ件数、同時利用想定に近い条件で基準を満たすことを確認する。

### 14.2 可用性・復旧

| テストID | 対象 | 期待 |
| --- | --- | --- |
| `NFT-AVL-001` | アプリ再起動 | Queuedジョブが残る |
| `NFT-AVL-002` | Worker停止 | Running期限切れを復旧できる |
| `NFT-AVL-003` | PostgreSQL再起動 | 復旧後に接続できる |
| `NFT-AVL-004` | 外部API障害 | 再試行またはFailedへ遷移 |

### 14.3 ヘルスチェック

| テストID | Path | 観点 |
| --- | --- | --- |
| `NFT-HC-001` | `/health/live` | アプリ生存 |
| `NFT-HC-002` | `/health/ready` | PostgreSQL接続 |
| `NFT-HC-003` | `/health/ready` | Worker状態 |
| `NFT-HC-004` | `/health/deps` | 外部依存先の簡易疎通結果が秘密情報なしで返る |

## 15. Docker / CIテスト

### 15.1 ローカル実行

想定コマンド:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/test.ps1
```

`scripts/test.ps1`は開発用.NET SDKコンテナ経由で`dotnet test`を実行する。E2Eは常に除外する。

PostgreSQLを使う結合テストはTestcontainers for .NETでPostgreSQLを起動する。

Docker ComposeのテストDBは、本番相当構成の確認、E2E、手動検証が必要な場合に使用する。

E2Eを含める場合:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/test.ps1 -IncludeE2E
```

E2Eだけを実行する場合:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/test-e2e.ps1
```

E2Eはコンテナではなくホストで実行する。`scripts/test.ps1 -IncludeE2E`はコンテナで単体・結合テストを実行した後、`scripts/test-e2e.ps1`へ委譲する。

ホスト実行にする理由は次の2点である。

- `docker-compose.dev.yml`が`ArtifactsPath`を`/tmp`へ向けるため、ビルド出力がバインドマウント外へ出て`E2ETestFixture`がリポジトリルートを解決できない。
- `Dockerfile.dev`にPlaywrightのブラウザーと依存パッケージが含まれていない。

`scripts/test-e2e.ps1`はrestore、build、Chromiumインストール、`dotnet test`を実行する。この手順の単一情報源はこのスクリプトであり、`.github/workflows/ci.yaml`のE2Eジョブもこのスクリプトを直接呼ぶ。CI側に手順を重複して書かない。

ホストに.NET SDKとDockerが必要であり、`--artifacts-path`は指定しない。ブラウザー導入済みなら`-SkipBrowserInstall`でインストールを省略できる。trxログは`test-results/e2e/trx/e2e.trx`へ出力する。

### 15.2 CI実行順

mainからIssue単位で作業ブランチを切り、PRで以下を実行する。mainへのマージ条件は、PR CI成功とレビュー完了とする。

1. 開発用.NET SDKコンテナ確認
2. format check
3. build
4. unit tests
5. integration tests
6. E2E smoke tests
7. publish artifact

PR CIのE2Eは現行workflowではフィルターなしで全件実行する。外部APIは実APIではなくモックまたはスタブを使用する。

性能テストはPR CIとmain CIに含めない。`performance`ジョブは`schedule`と`workflow_dispatch`でのみ実行する。リリース前はmainのコミットで`workflow_dispatch`を実行して確認する。

## 16. テスト環境設定

### 16.1 環境変数

| 変数 | 用途 |
| --- | --- |
| `ASPNETCORE_ENVIRONMENT=Test` | テスト環境 |
| `ConnectionStrings__DefaultConnection` | テストDB |
| `ExternalApis__UseMocks=true` | 外部APIモック |
| `Seed__Enabled=true` | テストデータ投入 |

### 16.2 禁止事項

- 本番DBへ接続しない。
- 本番APIキーを使用しない。
- 実WordPressへ投稿しない。
- 実Discordチャンネルへ通知しない。
- 実Tavily API、実X APIを通常の自動テストで呼び出さない。
- `.env`や秘密情報をコミットしない。

### 16.3 結合テストの初期化と差し替え範囲

結合テストの実際の初期化は [IntegrationTestFixture.cs](../tests/WebWritingTool.IntegrationTests/Support/IntegrationTestFixture.cs) と [TestApplicationFactory.cs](../tests/WebWritingTool.IntegrationTests/Support/TestApplicationFactory.cs) を参照する。FixtureはTestcontainersのPostgreSQLを起動し、Migrationを適用してからWebApplicationFactoryを作成する。Factoryは `Test` 環境とテスト設定を使い、Hosted Serviceを常に除去し、認証・URL安全性検証・WordPress Clientをテスト用の実装へ差し替える。したがって、このFactoryでAPIテストが成功しても、常駐Workerの自動巡回や本番Cookie認証まで検証したことにはならない。

ジョブの個別処理や取得・状態遷移は [JobIntegrationTests.cs](../tests/WebWritingTool.IntegrationTests/Jobs/JobIntegrationTests.cs) 等、Cookie認証は [CookieAuthenticationTests.cs](../tests/WebWritingTool.IntegrationTests/Security/CookieAuthenticationTests.cs) を参照する。`ArticleJobWorker` の巡回ループを直接検証する結合テストは現時点ではない。一方、[E2ETestFixture.cs](../tests/WebWritingTool.E2ETests/Support/E2ETestFixture.cs) はダミーモードまたはゲストジョブ有効時にWorkerを有効にしてアプリを起動する。

## 17. 受け入れ基準

MVP実装完了時点で以下を満たす。

- 単体テストがすべて成功する。
- API結合テストがすべて成功する。
- DBマイグレーションがテストPostgreSQLへ適用できる。
- ジョブ取得、成功、失敗、再試行、キャンセルの結合テストが成功する。
- 外部APIモックによるAI生成、Tavily検索、X投稿検索、WordPress投稿、Discord通知のテストが成功する。
- X投稿検索で同じ投稿が重複保存されない。
- X投稿本文、投稿者名、プロフィール情報、メディアURLが最大24時間で削除または匿名化される。
- 生成済み記事内のX引用は公開前に再検証される。
- productionとstrictではX投稿の表示・公開前に必ず再取得される。
- strictではX投稿生データが1時間で期限切れになる。
- X API Full-Archive Searchは必要時のみ実行され、通常100件、大量調査時500件を超えない。
- X APIの月間安全上限10,000から50,000 postsを超える見込みの場合は停止または管理者確認になる。
- 環境単位TTLより緩い上書きが拒否または無効化される。
- ユーザー、記事、データソース、トピック単位の指定でTTLを厳しくできる。
- compliance_strict記事はstrict TTLになり、人間確認前の公開投稿が抑止される。
- legalFinanceHealth、politicsSafetyReputation一致時はcompliance_strictになる。
- freshness、newsTrend、pricing、productAvailability、comparisonReview、techSaaS、sourceSignals一致時はstrictになる。
- 辞書更新時はテストケースを追加し、判定結果を確認してから反映する。
- WordPress投稿ステータスの初期値が下書きである。
- 主要E2Eシナリオが成功する。
- 未認証、権限不足、他ユーザー記事アクセスが拒否される。
- 秘密情報がレスポンスとログに出ない。


## UI/UXレビューの回帰確認（T-1333〜T-1338）

- `MajorScreenFlowTests.UxReview.cs`: 構成ジョブの1件登録、未保存のキャンセル／保存／破棄、ヘッダー・サイドメニュー経由の移動と再読込後の本文、投稿ダイアログのフォーカス循環とEsc復帰、設定の項目別エラーと初期フォーカスを検証する。
- 同テストで390×844の本文到達位置、見出し切替、長い見出しの折返し、プレビュー目次と見出し編集リンク、667×375のナビゲーション折りたたみ・横はみ出しを確認し、画面画像を保存する。
- 設定画面の幅検証はテスト内でDiscord通知先を登録し、他のテストの実行順序に依存させない。リサイズ後の文書幅は再試行付きアサーションで検証する。
- `ArticleResearchFlowTests`: 外部APIモックで検索・構成・本文生成後に再読込なしで本文と記事情報を連続保存し、片方の保存がもう片方の未保存変更を破棄しないことを検証する。
- `GuestLoginFlowTests`: 全体モック無効でもゲストはサンプル生成・検索を完了でき、外部認証情報のフォームがなく、利用期限を確認できる。
- E2Eの各fixtureは別々のログファイルを使い、通常・ダミー・ゲスト環境の同時実行でログが競合しないようにする。

### 一括生成のUI/UX回帰確認（T-1343）

- `MajorScreenFlowTests.BulkUx.cs`: 390px幅でH2を範囲外にし、項目名付きエラー・フォーカス・可視位置を検証する。値を修正すると登録できることも確認する。
- 同テストで2回の一括登録、旧登録の停止記事の継続表示、履歴切替、再読み込み後の一覧からの再開、44px以上の操作領域を確認する。
- プレビュー目次クリック後に記事プレビューのURLを維持し、対象見出しが表示領域内に入ることを確認する。
- `GuestLoginFlowTests`: 完成後の記事名、320px幅で縮小された進捗欄と横はみ出しのない表示を確認する。
- `BulkGenerationWorkflowTests.Overview_KeepsOlderStoppedRun_AndFiltersHistoryByOwner`: PostgreSQLで履歴の並び、未完了記事の継続取得、従来APIの絞り込み、所有者分離、削除記事の除外を確認する。

### 編集・プレビューのUI/UX回帰確認（T-1348）

- `MajorScreenFlowTests.EditorUx.cs`: 未保存の記事情報・本文を保存してプレビューに反映すること、本文保存後のプレビュー更新案内、保存時の入力エラー・空本文の変換失敗時に遷移せず修正できることを確認する。
- 記事情報のフォーカス処理を実行直前で保留し、先にキーワードを選択した場合も、処理再開後のDeleteで全文を削除でき、未保存状態になることを検証する（T-1350）。先に入力しない場合は通常どおりパネルへフォーカスすることも確認する。保存エラーのE2Eはパネルへのフォーカス移動完了とキーワードの空文字を確認してから保存へ進む。
- 再生成ダイアログの対象と置換範囲、Escによるキャンセルとフォーカス復帰、キャンセル時にジョブを登録しないこと、確定後の1件登録と編集中の無効化を確認する。
- 空の見出しへ手入力した本文を「保存して続ける」で保存した場合も、生成前に置換確認を表示し、キャンセルした本文が再読み込み後も残ることを確認する。
- 320×740、390×844、667×375、1280×900で本文到達位置、固定操作、44px以上のボタン、ページ末尾が固定操作に隠れないこと、横はみ出しを確認する。目次のH2/H3の入れ子と対応する見出しへの編集復帰も検証する。
- `GuestLoginFlowTests`: 自動生成完了後の進捗を100px未満へ縮小し、一覧を初期表示領域内に表示すること、履歴の再展開、320px幅の本文と保存操作、生成操作の折りたたみを確認する。
- 関連する既存E2Eの未保存変更の保護、記事情報と本文の独立保存、停止・再開、履歴切替、目次アンカー移動も継続して実行する。外部APIはモックを使う。

### モバイル編集の回帰確認（T-1349）

- `MajorScreenFlowTests.MobileEditing.cs`: 320px幅の本文画面から削除確認を開き、親見出しと配下件数、Escの復帰先、確定後の兄弟見出し保持を確認する。
- 前後移動で位置表示と境界の無効化、未保存のキャンセル／保存後の移動、再読み込み後の保存内容を確認する。
- 667×375の集中表示で本文領域を確保し、画面回転と全体表示の切替でも入力を保持する。別画面へ移動するとナビゲーションが戻ることを確認する。
- 固定欄の未保存・保存済み・保存失敗とエラー説明へのフォーカス、入力を修正した後の再保存を確認する。
- エラーへのフォーカス処理を実行直前で保留し、下方向への滑らかなスクロールが始まってから再開する回帰E2Eを追加する（T-1351）。エラーが一時的に見えている場合でも、スクロール終了後にフォーカスと説明全体が画面内に残ることを検証する。
- VisualViewportをテスト内で置き換え、キーボード相当の可視高さ410px／300px、上端オフセット、スクロール、閉じた後の復帰を確認する。API非対応の画面リサイズとscale=2の拡大表示も確認する。実機Safari／AndroidのOSキーボードは別途手動確認する。
- レイアウトの自動検証に加え、保存した画像を確認する。外部APIはモック、DBは隔離したPostgreSQLを使う。
