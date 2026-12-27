# Trivy 受容済みリスク

本番Composeがデプロイするイメージのうち、修正できないHIGH / CRITICAL指摘をここへ記録する。
ここに無いHIGH / CRITICALは`scripts/scan-image.ps1`がCIを止める。

方針と再トリアージ手順は [docs/ci-cd-design.md](../../docs/ci-cd-design.md) 9.2を正とする。

## ファイル

`<イメージのリポジトリ名>.trivyignore.yaml` という名前にする。`scripts/scan-image.ps1` がイメージ名から
このファイルを選ぶ。イメージ単位で分けているため、ベースイメージで受容したCVEがアプリイメージの
同じCVEを隠すことはない。

Trivyは拡張子でフォーマットを判定するため`.yaml`のままにするが、中身はJSONで書く。
JSONはYAMLの部分集合なのでTrivyはそのまま読める。PowerShellが追加モジュールなしで
`ConvertFrom-Json`で検証できるようにするためである。

## 記載ルール

`scripts/scan-image.ps1` が Trivy へ渡す前に検証する。1つでも欠けるとスキャンは失敗する。

| フィールド | 必須 | 内容 |
| --- | --- | --- |
| `id` | 必須 | CVE IDまたはGHSA ID |
| `paths` または `purls` | どちらか必須 | 対象を限定する。同じCVEが同一イメージの別バイナリや別パッケージに出た場合に、それまで抑制しないため。`purls`は1件ごとに`@<版>`が必須 |
| `statement` | 必須 | 到達性の評価と、修正できない理由 |
| `expired_at` | 必須 | RFC3339。将来日付であること。過ぎるとゲートが再び失敗する |

`statement`はCVE単位の到達性評価を書く。「TLS終端だけだから」のような、対象コンポーネント全体を
まとめた説明にしない。実際にその脆弱性の経路へ到達しうるかを書く。

`purls`の版を省くと、Trivyはそのパッケージの全バージョンに一致させる。`pkg:apk/alpine/busybox@`のように版が空の場合と、
`pkg:apk/alpine/busybox?distro=3.25.1`のように修飾子しか無い場合も同じである。評価していない版まで受容しないよう、
どれも検証で失敗させる。

### 評価したファイルの記録（`reviewed_files`）

`purls`を付けず`paths`だけで限定するエントリーは、評価したファイルのSHA256をファイル先頭の`reviewed_files`へ
記録する。無ければ検証で失敗する。

```json
"reviewed_files": [
  { "path": "usr/local/bin/gosu", "sha256": "<sha256sumが出す小文字64桁>" }
]
```

Trivyはパスとパッケージの版しか照合しないため、パスだけの受容は、そこにあるファイルが別物に替わっても効き続ける。
`gosu`は1.19も1.20もGo 1.24.6製で同じ30件が出るので、`purls`でGoの版を限定しても区別できない。

`scripts/scan-image.ps1`はゲートの直前に、イメージ内の実物と記録を照合する。1つでも違うか確認できなければ、
**そのイメージの受容を1件も適用せずに**ゲートを実行する。新しいイメージにHIGH / CRITICALが無ければ通り、
あれば止まる。`reviewed_files`はこのスクリプト独自のキーで、Trivyは無視する。

SHA256は、到達性を評価したバイナリそのものから取る。照合に失敗したときにログへ出る値を書き写すだけでは、
評価したことにならない。`scripts/scan-image.ps1`で最新のイメージを取得した後に、次で取り出す。

```powershell
& {
    New-Item -ItemType Directory -Force artifacts | Out-Null
    $containerId = docker create --pull never --network none postgres:16-alpine true
    if ($LASTEXITCODE -ne 0) { throw 'docker create failed' }
    try {
        docker cp --follow-link "${containerId}:/usr/local/bin/gosu" artifacts/gosu
        if ($LASTEXITCODE -ne 0) { throw 'docker cp failed' }
        (Get-FileHash artifacts/gosu -Algorithm SHA256).Hash.ToLowerInvariant()
    }
    finally {
        docker rm --volumes $containerId | Out-Null
        if ($LASTEXITCODE -ne 0) { throw "docker rm failed: $containerId" }
    }
}
```

コンテナに名前を付けず、作成時に返ったIDだけを削除する。固定の名前を使うと、同名のコンテナが既にあったときに、
そのコンテナのファイルからハッシュを取ったうえ、コンテナと匿名ボリュームまで消してしまう。

## 現在の受容内容

| イメージ | 対象 | 概要 |
| --- | --- | --- |
| `postgres:16-alpine` | `usr/local/bin/gosu` | Go stdlib由来30件。29件は対象パッケージが`gosu`にリンクされておらず、残る1件（CVE-2026-39822）も該当関数が入っていない |
| `postgres:16-alpine` | `busybox` / `busybox-binsh` / `ssl_client` 1.38.0-r9 | CVE-2026-124747の1件。`wget`のFTP再開処理だけの問題で、このコンテナは`wget`を実行しない。Alpineは修正済みで、上流イメージの再ビルド待ち |
| `mcr.microsoft.com/dotnet/sdk` | `dotnet-user-jwts`同梱の`Microsoft.Bcl.Cryptography` 10.0.2 | CVE-2026-128145の1件。migrateが起動しない開発用コマンドの同梱物。最新のSDK 10.0.405でも10.0.2のまま |

期限は、SDKが`2027-01-19T00:00:00Z`（2027-01-12に予定される.NETの月例更新の1週間後）、postgresが
`2027-01-26T00:00:00Z`である。appとcaddyに受容は無い。

### postgres（2026-12-27の再評価）

最新の`postgres:16-alpine`（2026-12-16作成、Alpine 3.25.1）は`gosu 1.20`へ上がったが、`gosu 1.20`も
Go 1.24.6でビルドされているため、Go stdlibの指摘は消えない。
[gosuの方針](https://github.com/tianon/gosu/blob/1.20/SECURITY.md)では、`gosu`が使わないパッケージのCVEを理由に
再ビルドしない。`gosu`はリリースバイナリなので、`apk upgrade`でも置換できない。

これまでの22件は同じ文面の使い回しだったため、30件すべてを次の方法で評価し直し、CVE単位で書き直した。

- イメージから取り出した`gosu`を`govulncheck -mode=binary`（v1.11.0、2026-12-16更新のDB）で調べた。脆弱な関数が
  入っているという検出（symbolレベル）は0件だった。
- `gosu 1.20`のソースを、バイナリと同じGo 1.24.6・`CGO_ENABLED=0`で`go list -deps`にかけた。`net`、`net/http`、
  `net/url`、`net/mail`、`crypto/tls`、`crypto/x509`、`encoding/asn1`、`encoding/xml`、`html/template`、`mime`は
  いずれも依存に無い。
- `os`だけはリンクされている。CVE-2026-39822が対象とする`os.Root`系の関数は入っておらず、ソースも使っていない。

CVE-2026-124747は、`wget -c`でFTPサーバーから再開ダウンロードするときのヒープ書き込みである。エントリーポイント、
ヘルスチェック（`pg_isready`）、Compose定義のどれも`wget`を呼ばない。Alpine 3.25のリポジトリには修正版があるが、
`postgres:16-alpine`も土台の`alpine:3.25`も1.38.0-r9のままで、`16-alpine3.24`はHIGHがさらに2件多い。
`purls`を1.38.0-r9に限定したので、イメージが再ビルドされて版が変われば受容は効かなくなる。

`gosu`の30件は、評価したlinux/amd64の`gosu 1.20`のSHA256を`reviewed_files`へ記録した。上流が`gosu`を差し替えると、
期限前でも受容が外れて再評価になる。`gosu`は配布済みのリリースバイナリなので、イメージが再ビルドされただけでは変わらない。

再評価では同じ2つのコマンドをやり直し、新しいCVEの対象パッケージが依存に入っていないかを確認する。
`gosu`が替わっていたら、新しいバイナリで評価してから`sha256`を書き換える。

digest固定したベースの指摘を、Dockerfileの`apt-get upgrade`ではなく受容で扱う理由は
[docs/ci-cd-design.md](../../docs/ci-cd-design.md) 9.2を参照。

2026-10-28の再評価で、公式のSDK 10.0.403 / ASP.NET Core 10.0.14のlinux/amd64イメージ
（2026-10-26作成）が、`libssl3t64` / `openssl`に修正版の3.0.13-0ubuntu3.16を含むことを確認した。
[UbuntuのCVE情報](https://ubuntu.com/security/cves/CVE-2026-84782.json)が示す修正版と一致するため、
`Dockerfile`、`Dockerfile.dev`、`docker-compose.yml`の固定digestを更新し、CVE-2026-84782の受容を解消した。
appとSDKの受容ファイルは削除した。

SDK 10.0.401 / ASP.NET Core 10.0.12には、同梱の.NETライブラリやPowerShellにもHIGH / CRITICALが
残るため、OpenSSLだけを修正した同バージョンのイメージではゲートを通らない。SDK 10.0.403へそろえ、
`global.json`とWebプロジェクトのlockファイルにある暗黙参照`Microsoft.AspNetCore.App.Internal.Assets`も
10.0.14へ更新した。再生成したlockファイルの差分はこの1参照だけである。

SDK 10.0.400の同梱PowerShell 7.6.4にあった`System.Security.Cryptography.Xml` 10.0.6由来の5件は、
SDK 10.0.401がPowerShell 7.6.6（同 10.0.10）を同梱したことで既に解消している。
`scripts/scan-image.ps1`は中身が空の受容ファイルを拒否するので、受容が0件になったらファイルごと消す。

### SDK（2026-12-27の再評価）

SDK 10.0.405 / ASP.NET Core 10.0.16（2026-12-24作成）へ固定digestを更新した。`libbrotli1`が修正版の
1.1.0-2ubuntu0.1になり、CVE-2026-111497の受容を消した。

代わりに、`dotnet-user-jwts`に同梱された`Microsoft.Bcl.Cryptography` 10.0.2のCVE-2026-128145が出た。修正版は
10.0.16だが、10.0系で最新のSDK 10.0.405が10.0.2を同梱しているため、digest更新では解消できない。このパッケージを
参照する`deps.json`はイメージ内でこの1つだけで、共有フレームワークは修正済みの10.0.16である。
`dotnet-user-jwts`は開発用のテストJWTを作るコマンドで、`dotnet user-jwts`と打ったときだけ起動する。migrateの
locked restore、tool restore、`dotnet-ef database update`は起動しない。`paths`をその`deps.json`、`purls`を10.0.2に
限定した。対象のパスかパッケージの版が変わると、受容は効かなくなる。パスにはSDKの版が入るため、SDKの版を上げた
ときはこれに当たる。digestだけが変わったとき（同じSDKの版のままOSパッケージが更新された場合など）は、受容が
そのまま効く。Trivyも`scripts/scan-image.ps1`もdigestを照合しないためで、digestを更新したら必ず再評価する。

### caddy（2026-12-27の再評価）

`caddy`は、公開イメージのバイナリがGo 1.26.3ビルドで、インターネットから到達可能な
TLSのKeyUpdate DoS（CVE-2026-56862）を含んでいたため、修正版Goでビルドし直す
[Dockerfile.caddy](../../Dockerfile.caddy) へ切り替えてHIGH / CRITICALを0件にした。
2026-10-08（UTC）公開のHTTP/TLS指摘も受容せず、Go 1.27.2と`x/net v0.60.0`への更新で対応した。

2026-12-27に、唯一の受容だった`go-jose/v3`のCVE-2026-116587を依存の更新で解消し、
`web-writing-tool-caddy.trivyignore.yaml`を削除した。`go-jose/v3`を要求していたsmallstepが、
`smallstep/certificates` v0.31.0と`go.step.sm/crypto` v0.96.0でv4へ移ったためである。Caddy 2.11.4はこの組み合わせで
コンパイルできないので、Caddyを2.11.9へ上げた。詳細は[docs/ci-cd-design.md](../../docs/ci-cd-design.md) 9.1を参照。

受容が必要になったときのファイル名は、CIと`docker-compose.yml`が使うイメージ名から
`web-writing-tool-caddy.trivyignore.yaml`になる。wwt-seo-infraは同じ`Dockerfile.caddy`から共通Caddyをビルドし、
このリポジトリ名のタグでスキャンするため、受容も、受容が無いことも、共通Caddyへそのまま適用される。

## 再トリアージ

1. `scripts/scan-image.ps1` のレポート出力で、現在の指摘と修正版の有無を確認する。
2. 上流イメージの更新で解消していれば、該当エントリーを削除する。
3. 解消していなければ、CVE単位で到達性を評価し直し、`statement`と`expired_at`を書き直す。
   `reviewed_files`のファイルが替わっていれば、新しいファイルを評価したうえで`sha256`も書き換える。
4. 到達しうると判断したら、受容せずイメージの差し替えか自前ビルドで対応する。`Dockerfile.caddy`が前例。
