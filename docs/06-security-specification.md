# 06. セキュリティ仕様書（Security Specification）

認証・認可・データ保護など、セキュリティ要件を定義する。

## 認証

| アプリ | 方式 | 実装 |
| -------- | ------ | ------ |
| laravel-fullstack | セッション認証 | 自前 `AuthController`（`Auth::attempt` / `Auth::login`）、`auth`/`guest` ミドルウェア |
| laravel-api | トークン認証 | Laravel Sanctum（personal access token、`auth:sanctum`） |
| laminas | セッション認証 | `laminas-authentication`（identity を Session Storage に保持）+ bcrypt 照合 |

- パスワードは全アプリ bcrypt でハッシュ化（Laravel は `'password' => 'hashed'` キャスト、Laminas は `PasswordHasher`）。
- 登録時のパスワードは 8 文字以上を必須とする。

## 認可

- タスクは作成ユーザーに紐付き（`tasks.user_id`）、**ログインユーザー本人のタスクのみ**閲覧・更新・削除できる。
- 他人のタスクへの操作は存在を伏せて 404（Laravel）/ 一覧・削除対象から除外（Laminas）とする。
- ロールベースの権限制御は本サンプルの範囲外（学習課題として拡張可能）。

## 暗号化・データ保護

- パスワードは bcrypt でハッシュ化して保存（平文は保持しない）。
- API トークンは Sanctum がハッシュ化して保存し、平文は発行時のみ返却（一覧では非公開）。
- 通信の TLS 化・保存時暗号化は本番化時の対応事項（ローカル学習環境では未適用）。

## 脆弱性対策

- **XSS**: 出力エスケープ（Blade `{{ }}` / Laminas `escapeHtml`）。
- **CSRF**: セッション認証の 2 アプリ（fullstack / laminas）は全 POST フォームにトークンを必須とする（下記「CSRF 対策の方針」）。API は Cookie を使わない Bearer トークン認証のため対象外。
- **セッション固定攻撃**: セッション認証の 2 アプリは認証成功時にセッション ID を再生成し、未知の ID を採用しない（下記「セッション管理の方針」）。
- **SQL インジェクション**: Eloquent / Laminas TableGateway のバインドパラメータ経由でクエリを構築（生 SQL の文字列結合をしない）。
- **認可**: タスクは `user_id` でスコープし、他人のリソースは 404 / 対象外。
- **アップロード画像**: 公開ディレクトリ外（名前付きボリューム）に保存し、アプリ経由の所有者チェック付きルートでのみ配信（URL を知っても他人は閲覧不可）。`image`/`mimes`/`max:2048` で種別・サイズを検証。
- **CSP（Content-Security-Policy）**: 全レスポンスにヘッダーを付け、XSS が混入したときの被害をブラウザ側で抑える（下記「CSP の方針」）。
- **レートリミット（認証系）**: ブルートフォース耐性のため、認証系エンドポイントの試行回数を制限する（`.claude/rules/security.md`）。
  - **キーを 2 本立てにする**のが設計の要点。**認証情報（email）+ IP** で厳しく数えて 1 アカウントへの総当たりを止め、**IP のみ**で緩く数えて大量試行に頭打ちを設ける。IP だけで厳しく絞ると、同一 NAT 配下の利用者や CI（E2E は 1 つの Runner IP から数十件の登録・ログインを投げる）を巻き込む。
  - **上限中は正しいパスワードでも通らない**。これが総当たり耐性の実体で、テストで固定している。
  - 数値は E2E の実測から決めている。**IP 側を 120 回/分にしているのは、最も試行の多い laminas が 15 秒で 33 件を投げるため**（分換算で約 132 件/分）。60 だと単発では通るが**連続実行で落ちる**（33 + 33 = 66）。上限が正当なピーク流量より低い状態は、アプリの欠陥ではない理由で E2E を落とす。「CI が緑」で満足せず、**制限が効くこと**と **E2E が通ること**の両方を確認する。

  | アプリ | 対象 | 制限 | 超過時 |
  | --- | --- | --- | --- |
  | laravel-api | `POST /api/login` | 5 回/分（email + IP）+ 120 回/分（IP） | **429** JSON（`Retry-After` / `X-RateLimit-*`） |
  | laravel-api | `POST /api/register` | 120 回/分（IP） | 429 JSON |
  | laravel-api | `POST /api/tokens` | 30 回/分（**ユーザー単位**。認証済みのため IP で数えない） | 429 JSON |
  | laravel-fullstack | `POST /login` | 5 回/分（email + IP）+ 120 回/分（IP） | **429** 画面 |
  | laravel-fullstack | `POST /register` | 120 回/分（IP） | 429 画面 |
  | laminas | `/login` / `/register` | 5 回/分（ユーザー名 + IP）+ 120 回/分（IP） | **429** 画面 |

  実装は 3 アプリで**方針と数値を揃え、手段だけが違う**。ここが最も差分の出る題材になっている。

  | アプリ | 手段 | 保存先 | 期限切れの掃除 |
  | --- | --- | --- | --- |
  | laravel-fullstack / laravel-api | `AppServiceProvider::boot()` の `RateLimiter::for()` + ルートの `throttle:<name>`（Laravel 11 以降は `RouteServiceProvider` が無い） | キャッシュ（`CACHE_STORE`） | 不要（TTL がある） |
  | laminas | 自前。`Service\AuthThrottle`（ポリシー）+ `Model\LoginAttemptTable`（保存）に分ける | `lam_login_attempts` テーブル（`docs/05`） | **判定のたびに期間外の行を削除**する（TTL が無いため。掃除用バッチを持たない） |

  laminas をポリシーと保存に分けているのは、Laravel が `RateLimiter`（ポリシー）とキャッシュ（保存）に
  分かれているのと同じ切り方に揃えるため。**同じ設計を、フレームワークが持つ場合と自分で書く場合で読み比べられる。**

  laminas が返すのも **429**（`AuthController::throttled()` で明示設定）。画面を返す点は Laravel の
  fullstack と同じだが、「200 で普通のログイン画面」に見せると E2E からも監視からも区別できないため、
  ステータスは 3 アプリで揃えている。
- **依存の脆弱性の検出**: 2 層で見る。片方だけでは今回の取りこぼし（issue #138）を防げない。
  - **Dependabot alerts**（リポジトリ設定・有効化済み）: 依存グラフ（`composer.lock` / `package-lock.json`）を常時照合し、**誰も依存を触っていなくても**新規アドバイザリを通知する。マージはブロックしない。**ただし開発用スコープの npm 依存（ルート `package.json` は markdownlint 専用で全体がこれに当たる）は、GitHub の自動トリアージの既定ルールで低影響な脆弱性（ReDoS・リソース枯渇系）が `auto_dismissed` になり、open の一覧に現れない**（issue #156）。npm 側はこの層では見落とし得る前提で扱う。
  - **CI の `composer audit`**（`lint` ジョブ・`deps == 'true'` のときのみ）: composer マニフェストが変わった PR で**マージをブロックする**。`.claude/rules/coding-standards.md` /  本書の「依存を更新したら `composer audit` を実行し、クリーンを維持する」を機械化したもの。`--abandoned=ignore` を付けているのは、abandoned パッケージ 4 件（laminas 側）があるだけで終了コードが 1 になり、ゲートとして機能しなくなるため。
  - 全 PR で `composer audit` を走らせない理由: **新しいアドバイザリが公開されただけで、依存を 1 行も触っていない PR が落ちる**ようになるため。その検出は alerts 側の役割とし、層を分けている。
  - **Dependabot の更新 PR は 3 アプリ分を 1 本にまとめる**: audit は `deps == 'true'` のとき **3 アプリすべての matrix で走る**ため、「1 PR = 1 パッケージ × 1 アプリ」だと、その PR が直していない脆弱性が残って全件赤になる（issue #154 / #185）。`dependabot.yml` の `composer` は `directories` と `groups` で 3 アプリを 1 本にまとめ、間接依存も対象にしている（`docs/09`「依存更新の追跡範囲」）。それでも audit が赤なら、残りはアラートに載っていない脆弱性か、メジャー更新が必要なものである。issue を起票し、1 本の PR で 3 アプリの lock をまとめて更新する。
- **PHP 本体の脆弱性**: 上記の 2 層は Composer / npm の依存しか見ないため、**PHP 本体（ベースイメージ `php:8.3-fpm`）の脆弱性は検出しない**。PHP 本体の修正はコード変更を伴わず、**イメージを作り直す**ことで取り込む（`make build` → `make up`。タグ `8.3-fpm` は pull し直したときだけ最新のパッチ版に追従する）。`make build` は手元のタグ `php:8.3-fpm` を `docker pull` で更新してからビルドする。**`make up` / `make setup` の `--build` はベースイメージを pull しない**ため、それだけでは手元にキャッシュされた旧パッチ版のまま動き続け、エラーにもならない（issue #160）。**`docker compose build --pull` でも足りない**: BuildKit はそのビルドでだけ最新を使い、手元のタグを書き換えないため、次の `make up` が古いタグから作り直して旧パッチ版へ黙って戻る（8.3.36 → 8.3.35 を実測）。取り込めたかは `docker compose exec php-fs php-fpm -v` の版数で確認する（`docker run php:8.3-fpm` は手元のタグを見るだけで、動いているイメージの確認にならない）。
  - **CVE-2026-109618 / CVE-2026-109619（php2shell・2026-10-21・CVSS v4.0 9.2）**: Web リクエストを処理する全 SAPI（本リポジトリの **PHP-FPM** を含む）で、**認証なしのリクエスト 1 つがアプリのコードより前に** RCE を起こし得る（[php.net の告知](https://www.php.net/archive/2026.php#2026-10-21-5)）。修正版は 8.3.36。Laravel / Laminas 側の対策では防げない層である。
  - **未使用の `session.upload_progress` を恒久的に無効化した**（issue #158）。CVE-2026-109619 はこの機能（既定 On）を経由した攻撃が実証されている。3 アプリとも Upload Progress を使っておらず、修正版で直った後も**使わない攻撃面を開けておく理由が無い**ため、修正後も残す設定とした。`docker/php/session.ini` を `conf.d/` に置き（`ini_set()` / `.user.ini` ではリクエスト解析に間に合わない）、`scripts/setup.sh` が **php-fpm 本体の `-i`** で 3 サービスとも Off であることを検証する（CI の e2e ジョブで強制）。設定の取りこぼしは何のエラーにもならず全テストが緑のまま攻撃面が開くため、明示的に落とす。
  - **公式が挙げた他の緩和策は恒久設定にしない**: `memory_limit=-1` は CVE-2026-109618 の暫定策だが、メモリ上限による DoS 耐性を外すため採らない。`post_max_size` / `upload_max_filesize` は既に 6M / 5M で、公式の目安（アップロードありなら 32M 以下・`upload_max_filesize` < `post_max_size`）を満たしている（`docs/09`「リクエストサイズの上限」）。
- **SSRF 対策（URL プレビュー）**: ユーザー登録 URL をサーバーが取得する機能（`LinkPreviewService`）は次で防御する:
  - スキームを `http`/`https` に限定（`url:http,https` ＋ サービス側で再確認）
  - ホストを DNS 解決し、public IP 以外（private/loopback/link-local/予約：例 `127.0.0.1`・`10/8`・`192.168/16`・`169.254.169.254`）は拒否
  - 検証した IP に接続をピン留め（`CURLOPT_RESOLVE`）して DNS リバインディングを防止
  - リダイレクトは自動追従せず、各ホップを再検証
  - 接続/読み込みタイムアウトと、**受信そのものを打ち切る**本文サイズ上限（512KB。下記「本文サイズ上限の効かせ方」）
  - 取得 HTML はそのまま出さず `title`/`og:image` だけ抽出し、表示時にエスケープ（`og:image` は http(s) のみ採用）
  - セキュリティの核 `isPublicIp()` は単体テストで担保
  - **取得失敗は握りつぶさずログに残す**（下記「URL プレビュー失敗時のログ」）
- **シークレットの Git 混入**: CI の `secret-scan` ジョブが、`.env` 系・秘密鍵（`*.key` / `*.pem` / `id_rsa` 等）・証明書・サービスアカウント鍵が Git の追跡対象に入っていないかを**全 PR / push で検査**する（`docs/09`）。`.gitignore` は未追跡ファイルにしか効かず「混入させない」側しか担保できないのに対し、こちらは「**追跡された時点で落とす**」検出側にあたる。一度 push した秘匿ファイルは追跡除外しても履歴に残り、対処は鍵・トークンのローテーションしかない（不可逆）ため、混入前に止めることに価値がある。**ファイル名のみの検査**で中身は読まないため、ソースコードへ直書きされた認証情報は検出できない（下記「既知の注意点」の DB 認証情報の平文はこれに該当し、本ジョブでは検出されない）。

### 本文サイズ上限の効かせ方

プレビュー取得は本文を 512KB (`MAX_BYTES`) までしか受信しない。**上限は「解析に使う長さを切る」ことではなく「それ以上受信しない」ことで担保する。**

**実体は `sink`（応答本文の書き込み先）に渡す `SizeCappedSink`。** cURL は書き込み関数が渡されたバイト数より少ない値を返すと**転送そのものを中断する**（`CURLE_WRITE_ERROR`）。上限に達したら短い値を返すことで、残りを受信せずに打ち切る。

- **`Content-Length` を上限判定の根拠にしない。** あの値は取得先が自己申告するもので、偽った値を送るだけで迂回できる。上限は「受け取る側が受け取るのをやめる」ことでのみ成立し、この方式なら `Content-Length` を持たない chunked 応答でも同じ理屈で守れる。
- **`stream => true`（本文の遅延受信）は使わない。** このオプションを付けると Guzzle はリクエストを cURL ではなく `StreamHandler`（PHP のストリームラッパー）へ回すため（`GuzzleHttp\Handler\Proxy::wrapStreaming()`）、**`CURLOPT_RESOLVE` による接続先 IP のピン留めが黙って無効になる**（上記 SSRF 対策の 3 点目が失われる）。サイズ上限のために SSRF 対策を落とすことはしない。
- **2 層で守る。** `SizeCappedSink` が「転送を止める」層、`LinkPreviewService::readCapped()` が「解析に使う長さを保証する」層。後者は sink を通らない経路（テストのフェイク等）でも成立する。
- 上限を超えた場合は**切り詰めて解析を続ける**（失敗にしない）。`title` / `og:image` は `<head>` にあるため先頭 512KB で足りるのが通常であり、巨大なページでもプレビューが付く方がユーザーには有益なため。切り詰めが起きたことは `info` で記録し、「プレビューの内容がおかしい」と言われたときに切り詰めを疑えるようにする。

> リダイレクト応答の本文は読まない（`Location` を検証して次のホップへ進むだけ）。**本文を読むのはリダイレクトでない最終応答 1 つだけ**なので、リダイレクトを最大 3 ホップ（`MAX_REDIRECTS`）追従しても、1 回のプレビュー取得で受信する本文は 512KB を超えない。

**検証の限界**: 「実際に転送が止まること」は自動テストで確認できない。`Http::fake` はハンドラ（cURL）を通らず、`sink` も Laravel がエミュレートする（`PendingRequest::sinkStubHandler` はスタブ本文を全量読んでから書き出す）。実サーバーを立てて転送量を測る検証は、SSRF ガードが `localhost` を拒否するため本アプリでは行えない。そのため**テストで固定するのは `SizeCappedSink` の契約**（上限に達したら短い値を返す）とし、その契約が cURL に転送を中断させるという前提は本ドキュメントに記録して担保する。

### URL プレビュー失敗時のログ

プレビュー取得の失敗はユーザー操作を止めない（`null` を返して継続する）。ただし**ログにも残さないと、壊れたこと自体に誰も気づけない**。`.claude/rules/error-handling.md` の「安全に失敗させる」と「スタックトレースを含めてログ出力する」は両立させる。

| 失敗 | `reason` | 併記する情報 |
| --- | --- | --- |
| 通信エラー（タイムアウト・接続失敗など） | `request_failed` | 例外オブジェクト（スタックトレース付き） |
| 2xx 以外の応答 | `http_error` | HTTP ステータス |
| リダイレクトなのに `Location` が無い | `redirect_without_location` | HTTP ステータス |
| リダイレクト上限超過 | `too_many_redirects` | 到達した深さ |

- **level は warning に揃える**。「プレビューが付かなかった」という 1 つの事象を 1 回の検索で拾えるようにし、原因は `reason` で判別する。
- **URL 全体は記録せず、ホストのみ**を記録する。ユーザー入力の URL には認証情報（`user:pass@`）やクエリ文字列中のトークンが含まれ得るため（`.claude/rules/error-handling.md`「センシティブ情報はログに含めない」）。原因の切り分けにはホストと `reason` で足りる。
  - 通信エラー時に記録する例外メッセージには要求 URI が含まれる（`cURL error ... for <URI>`）が、**Guzzle 側でパスワードが `***` に伏せられ、クエリ文字列も除去された形**になる（`CurlFactory::sanitizeCurlError()` / `Psr7\Utils::redactUserInfo()`。例: `http://alice:s3cret@example.com/p?token=xxx` → `http://alice:***@example.com/p`）。残るのはユーザー名とパスで、いずれも `tasks.url` として DB に平文保存しているのと同じユーザー入力である。**この伏せ字は Guzzle の実装に依存する**ため、依存を更新したときは挙動が変わっていないか確認する。
- **捕捉するのは `\Exception` までとし、`\Error` は伝播させる**。`\Throwable` を捕まえると `TypeError` などの実装バグまで「プレビューが付かないだけ」に化けて、ログにも残らず発見が遅れる。SSRF 対策の `BlockedUrlException` は `try` の外で送出され、`TaskController` が 422 に変換する（この catch の役割は通信起因の失敗に限定する）。

## CSRF 対策の方針

セッション認証は Cookie が自動送信されるため、外部サイトが仕込んだリクエストでも認証が通ってしまう。2 段で防ぐ。

### 1. 状態を変える操作は POST に限定する

GET で状態が変わると、`<img src="http://host/tasks/delete/1">` を含むページを開かせるだけで操作が成立する（トークン以前の問題）。

| アプリ | ログアウト | 複製 | 削除 | 確認画面のキャンセル |
| --- | --- | --- | --- | --- |
| laravel-fullstack | POST | POST | DELETE | POST |
| laminas | POST | POST | POST | —（確認画面なし） |

laminas は POST 以外を **405 Method Not Allowed**（`Allow: POST` 付き）で拒否する。実装は `Application\Controller\RequiresPostTrait`。

### 2. 全 POST に CSRF トークンを要求する

| アプリ | 発行 | 検証 |
| --- | --- | --- |
| laravel-fullstack | Blade の `@csrf` | `VerifyCsrfToken` ミドルウェア（フレームワーク標準・419） |
| laminas | ビューヘルパー `$this->csrfInput()` | `Module::onBootstrap` の `MvcEvent::EVENT_ROUTE` リスナー（**403**） |

**laminas は個々のアクションで検証しない。** 各アクションに書く形にすると、新しい POST を足したときの書き忘れがそのまま無防備になるため、ルーティング後に全 POST を一括で検証する（`security.md`「ミドルウェアを付け忘れたら公開になる実装にしない」）。

### トークンの実装（laminas）

`Application\Service\CsrfGuard` が同期トークンパターンを持つ。

- 生成: `bin2hex(random_bytes(32))`（256 bit・CSPRNG）
- 保存: laminas-session のコンテナ（認証の identity と同じセッション）
- 比較: `hash_equals()` による定数時間比較
- 寿命: セッション内で不変（毎回変えると複数タブ・ブラウザバックで壊れる）。Laravel の `_token` と同じ方針

laminas-validator / laminas-session の `Csrf` バリデータは使わない。**双方とも 3.0 で削除予定の非推奨 API**（`getHash()` を含む）で、抑制コメントを重ねることになるため。実体は「乱数 + 定数時間比較」だけなので自前で持つ。

### 拒否時の応答

| 状況 | 応答 |
| --- | --- |
| 状態変更を GET で叩く | 405 Method Not Allowed |
| CSRF トークンが無い / 不正 | 403 Forbidden |

**リダイレクトで隠さない。** 他人のリソースを 404 で隠すのは「存在を教えない」ためだが、CSRF の拒否は逆に**攻撃が失敗したことを明示的に記録**したい。リダイレクトだと成功と区別できず、テストでも運用ログでも検知できない。

Laravel が CSRF 不一致に 419（フレームワーク独自）を返すのに対し、laminas は標準的な 403 を使う。

## セッション管理の方針

セッション認証は「Cookie の値を知っている人＝本人」として扱う。ID を攻撃者に握られた時点で認証が意味を失うため、**ID のライフサイクル**を明示的に管理する。対象は fullstack / laminas の 2 アプリ（api は Cookie を使わない Bearer トークン認証のため対象外）。

### セッション固定攻撃（Session Fixation）への対策

攻撃者があらかじめ用意した ID を被害者のブラウザに持たせ、被害者がその ID のままログインすると、同じ ID で認証済みセッションに相乗りできる。**仕込ませない**対策と**仕込まれた後に無効化する**対策の 2 段で塞ぐ。

| 段 | 対策 | 実装 |
| --- | --- | --- |
| 1. 仕込ませない | 未知のセッション ID を採用せず、常にサーバーが発行した ID だけを使う | `session.use_strict_mode = 1` |
| 2. 無効化する | 認証に成功した瞬間に ID を振り直し、旧 ID のセッションを削除する | 下表「再生成のタイミング」 |

### 再生成のタイミング

| 契機 | 動作 |
| --- | --- |
| ログイン成功 | ID を再生成（データは引き継ぐ）→ その後に identity を書き込む |
| 登録＝自動ログイン | 同上（登録直後の自動ログインも「認証成功」として扱う） |
| ログアウト | セッションの中身を破棄し、ID も作り直す（CSRF トークンも失効する） |

**identity を書き込む前に再生成する。** この順序なら「認証済み状態は、必ず新しい ID の下でだけ存在する」と言い切れる。再生成では旧 ID のデータを削除し（`deleteOldSession = true` 相当）、仕込まれた ID が生き残らないようにする。

### アプリごとの実装

| アプリ | 実装 |
| --- | --- |
| laravel-fullstack | フレームワーク任せ。`Auth::attempt()` / `Auth::login()` が内部で `SessionGuard::updateSession()` → `session()->migrate(true)` を実行する。ログアウトは `session()->invalidate()` + `session()->regenerateToken()` |
| laminas | `Application\Service\AuthSessionInterface`（本番実装 `AuthSession`）に集約し、`AuthController` から呼ぶ。実体は laminas-session の `SessionManager::regenerateId(true)` |

**laminas だけ自分で書く必要がある。** laminas-authentication は「認証」だけを担い、セッション管理は laminas-session の担当で、両者を繋ぐのはアプリの責務だから。フルスタックとマイクロフレームワークの責務境界の差がそのまま現れる箇所。

CSRF のように `Module::onBootstrap` のリスナーで一括処理はしない。「認証に成功した瞬間」は横断的に判定できずコントローラにしか分からないため、リスナー化しても判定を渡すだけの間接化になる。

### セッション Cookie の属性（laminas）

`module/Application/config/module.config.php` の `session_config` で指定する。

| 設定 | 値 | 理由 |
| --- | --- | --- |
| `use_strict_mode` | `true` | 未知の ID を採用しない（上記 1 段目） |
| `cookie_httponly` | `true` | JavaScript から読めなくし、XSS でのセッション持ち出しを防ぐ |
| `cookie_samesite` | `Lax` | 外部サイト起点のリクエストに Cookie を載せない（CSRF の多層防御） |
| `cookie_secure` | 未設定 | ローカルが HTTP のため。本番では有効化が必須（下記「既知の注意点」） |

`SessionManager` はコンテナ経由の単一インスタンスとし、CSRF トークン・identity・ID 再生成のすべてが同じセッションを見るようにする。既定の `Container::getDefaultManager()` に任せると、設定の効いていない暗黙のインスタンスを掴む。

### テストでの担保

ID が実際に変わることは ext/session の挙動なので、**E2E（`e2e/tests/laminas/session.spec.ts`）で担保する**。攻撃者が仕込んだ ID を被害者に持たせてログインさせ、攻撃者側が認証済みにならないことまで再現する。IT では「認証に成功した経路でだけ・identity を書く前に再生成が走る」ことを検証する（`docs/08`）。

## CSP の方針

XSS 対策の出力エスケープが 1 箇所漏れても即被害にならないよう、多層防御としてすべての HTML/JSON 応答に `Content-Security-Policy` を付与する。

### 適用箇所（アプリごとに実装層が違う）

| アプリ | 実装 | 理由 |
| --- | --- | --- |
| laravel-fullstack | `App\Http\Middleware\ContentSecurityPolicy`（グローバルミドルウェア） | リクエストごとに nonce を発行し `View::share` で Blade へ渡す |
| laravel-api | `App\Http\Middleware\ContentSecurityPolicy`（グローバルミドルウェア） | JSON のみのため nonce を持たない |
| laminas | `Application\Service\ContentSecurityPolicy` + `Module::onBootstrap` の `MvcEvent::EVENT_FINISH` リスナー | ミドルウェア層が無いため MVC ライフサイクル終端で付与する。nonce は ServiceManager の共有インスタンスで、ヘッダーと PHTML の値を一致させる |

**nginx では設定しない。** nonce はリクエストごとにアプリが生成して HTML へ埋め込む必要があり、nginx 側で同じ値を作れない。両方で設定するとヘッダーが重複し、ブラウザは全ポリシーの積を適用するため意図が読めなくなる。

### ポリシー

fullstack / laminas（HTML）:

| ディレクティブ | 値 | 意図 |
| --- | --- | --- |
| `default-src` | `'self'` | 既定は自ホストのみ |
| `script-src` | `'self' 'nonce-<リクエストごと>' https://cdn.tailwindcss.com https://cdn.jsdelivr.net` | インライン script は nonce でのみ許可。`'unsafe-inline'`・`'unsafe-eval'` は付けない |
| `style-src` | `'self' 'unsafe-inline' https://cdn.jsdelivr.net` | Tailwind Play CDN が実行時に `<style>` を注入するため（下記の妥協） |
| `img-src` | fullstack=`'self' data: https:` / laminas=`'self' data:` | fullstack のみ OGP プレビュー画像が任意の外部ホストから来る |
| `object-src` / `frame-ancestors` | `'none'` | プラグイン埋め込みとクリックジャッキングを禁止 |
| `base-uri` / `form-action` | `'self'` | ベース URL 書き換えと送信先すり替えを禁止 |

api（JSON・画像バイナリのみ）: `default-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'`。

フレームワーク雛形の `/`（Laravel 既定のランディングページ）もこの対象になるが、本アプリの成果物ではないため、そのページの見た目のために API のポリシーを緩めない。

### nonce の生成

- Laravel: `Str::random(24)`（英数字）
- Laminas: `bin2hex(random_bytes(16))`（16 進数）。base64 だと `+` `/` `=` を含み、PHTML の `escapeHtmlAttr()` が実体参照へ変換するため、生 HTML と値が一致しなくなる（ブラウザは復号するので動作はする）

### 検証

- ヘッダー内容: `CspHeaderTest`（Laravel ×2）/ `CspHeaderIntegrationTest`（laminas）。`script-src` に `'unsafe-inline'` が混入する退行を検出する（CSP は nonce/hash があると `'unsafe-inline'` を無視するため、混入しても静かに壊れる）
- 実挙動: `e2e/tests/*/csp.spec.ts` で、実ブラウザでの CSP 違反ゼロ・Tailwind 適用・flatpickr 初期化・nonce 無しインライン script が実行されないことを確認する

### 開発環境と本番の差

現状は HTTP（compose）で動かすため `upgrade-insecure-requests` や `Strict-Transport-Security` は設定していない。本番化時は HTTPS 必須化（本書「通信」）とあわせてこれらを追加する。また `report-uri` / `report-to` による違反レポート収集も未導入で、CSP の破れは E2E でのみ検出している。

## 既知の注意点（学習用の妥協）

- **Laravel の依存にセキュリティアドバイザリ（解消済み）**: 初期構築時は Laravel 11 系全バージョンが advisory（CVE-2026-48019: デフォルト email ルールの CRLF インジェクション）該当で、`--no-security-blocking` で暫定導入していた。本 CVE は Laravel 11 系に修正版が存在しない（修正は 12.60.0+ / 13.10.0+）ため、**Laravel 12.61.1 へアップグレードして解消**した。両 Laravel アプリで `composer audit` がクリーンであることを確認済み。今後も依存更新時は `composer audit` を実行すること。
- **guzzle 依存の CVE（解消済み）**: Larastan 導入（依存更新）時の `composer audit` で `guzzlehttp/guzzle`（CVE-2026-55767 / CVE-2026-55568）・`guzzlehttp/psr7`（CVE-2026-55766）が検出されたため、両 Laravel アプリで guzzle 7.14+ / psr7 2.12+ へ更新して解消した（`composer audit` クリーンを確認）。guzzle は `laravel/framework` の依存。
  - **2026-09-08 に再発（解消済み）**: 同じ `guzzlehttp/guzzle` で新たに 6 件（うち high 1: CVE-2026-69246 「Noncanonical host can bypass host-based checks」）、`league/commonmark` で 10 件（high 8 / medium 2）が検出された（issue #138）。guzzle 7.15.5 / psr7 2.13.1 / commonmark 2.10.1 へ更新して解消。**この high は上記「SSRF 対策」のホスト判定を迂回できる欠陥**であり、単なるバージョン遅れではなかった。再発の根本原因は「解消済み」と書いただけで**再発を検知する仕組みが無かった**こと（発見も laminas の依存追加のついでだった）。対策として上記「依存の脆弱性の検出」の 2 層を導入した。
- **phpcs の CVE（解消済み）**: laminas に `slevomat/coding-standard` を追加（issue #135）した際の `composer audit` で、**既存の** `squizlabs/php_codesniffer` 3.13.5 が CVE-2026-67434（OS コマンドインジェクション・high / 影響版 `<3.13.6`）に該当していたことが判明した。`^3.7` の制約内で 3.13.6 へ更新して解消（`composer audit` クリーンを確認）。**検出が依存追加のついでになった**のが問題で、当時は 3 アプリの `composer.json` が Dependabot に未登録で、誰かが依存を触るまで気づけない構造だった（issue #185 で登録した。`docs/09` の「依存更新の追跡範囲」）。
- **commonmark / framework / flysystem のアドバイザリ（解消済み）**: 2026-10-04 に Dependabot の更新 PR（#148 / #152 / #153）の CI で、両 Laravel の `composer audit` が `league/commonmark` 2.10.1（high: GFM の二次時間 DoS / medium: `DisallowedRawHtml` の回避）・`laravel/framework` 12.61.1（low: デバッグページの XSS）・`league/flysystem` 3.34.0（low: パス正規化の制御文字検出）を検出した（issue #154）。framework 12.69.3 / commonmark 2.10.3 / flysystem 3.36.0 へ両アプリで更新して解消（`composer audit --abandoned=ignore` クリーンを確認）。いずれも `laravel/framework` 経由の間接依存。laminas は該当なし。
- **3 アプリの依存アドバイザリ（解消済み）**: 2026-12-19 に、Dependabot の更新 PR 7 件（#174 / #179〜#184）がすべて `composer audit` で落ちていることを確認した（issue #185）。main の lock には laminas に 12 件（8 パッケージ）、両 Laravel に各 84 件（14 パッケージ）が該当した。3 アプリの lock を同一メジャー内でまとめて更新して解消した（`composer audit --abandoned=ignore` クリーンを確認）。**laminas の 12 件は Dependabot alerts に 1 件も上がっていなかった**。Packagist のアドバイザリを見る `composer audit` と alerts では、検出できる範囲が違う。
- **`braces` のアドバイザリ（取り下げ・npm・開発ツールのみ）**: ルート `package.json`（markdownlint 専用）の推移依存 `braces` 3.0.3 に対する high（GHSA-vfj7-8cjw-p6xm）は、修正版が無いため既知の残存としていたが、**2026-10-23 に GitHub がアドバイザリ自体を取り下げた**。対応は不要になり、`npm audit` にも現れない（issue #185 で確認）。なお、このアラートは `auto_dismissed` で open の一覧に出ていなかった（issue #156）。npm の開発用依存は、`markdownlint-cli2` を更新するときに手元の `npm audit` でも確認する。
- **`re2js` のアドバイザリ（解消済み・npm・開発ツールのみ）**: `markdownlint` の依存 `re2js` 2.8.6 の high（GHSA-gg6h-894w-4m9c・Dependabot alert `51`）は、`markdownlint-cli2` を 0.24.2 へ更新して解消した（`re2js` 2.9.1。issue #185）。
- **markdown-it / smol-toml のアドバイザリ（解消済み・npm・開発ツールのみ）**: 2026-10-20〜21 に、ルート `package.json`（markdownlint 専用）の推移依存 `markdown-it` 15.0.1（high ×2 / low ×1: 計算量が 2 乗で増える DoS。Dependabot alert `45`〜`47`）と `smol-toml` 1.8.0（moderate: GHSA-r4xh-jqrq-34v2・同種の DoS。**alerts には上がらず `npm audit` でのみ検出**）が公開された（issue #162）。どちらも `markdownlint-cli2` が完全固定で依存しているため lock だけでは上げられず、`markdownlint-cli2` 0.24.0（`markdown-it` 15.0.3 / `smol-toml` 1.9.1 / `markdownlint` 0.42.0）へ更新して解消した。
  - **既知の残存（`katex`・low）**: `markdownlint` → `micromark-extension-math` → `katex` 0.16.47 に GHSA-238p-pmpm-9mq7（プロトタイプ汚染が残っている環境で `trust` の制限を回避できる）がある。修正版は **0.18.2 以降**（0.18.x と 0.19.0）だが、`micromark-extension-math` が `^0.16.0` を要求するため、上流が制約を緩めるまで取り込めない。`overrides` で強制しない（上流が検証していない 0.x のメジャー相当の組み合わせになる）。markdownlint は数式を構文解析するだけで KaTeX の描画を使わず、入力もリポジトリ内の Markdown のみのため、悪用の経路が無い。
    - **追跡は Dependabot alert `48`（open）で行い、dismiss しない**。上流が制約を緩めれば、`markdownlint-cli2` の更新でアラートが fixed になるので、取り込めたことを状態で確認できる（`braces` は `auto_dismissed` になったため状態で追跡できない。上記）。
    - 訂正（issue #164）: 当初は「修正版は 0.19.0 のみ」「alerts には上がっていない」と記録していた。前者は最新版だけを見た誤りで、`npm audit` の影響範囲「0.11.0 - 0.18.1」から 0.18.2 以降で直っていると読み取れた。後者は記録時点では正しかったが、#162 のマージで main の lock が変わった直後に alert `48` が作られた。アドバイザリの公開は 2026-10-05 で、**それまでの main の lock にも同じ `katex` 0.16.47 があったのに、アラートは 16 日間作られていなかった**。alerts の状態は時点の観測として扱い、「上がっていない」を恒久的な性質として書かない。
- **CORS を設定していない（意図的な妥協）**: `.claude/rules/security.md` は「CORS は許可するオリジンを明示的に指定する」と定めるが、本リポジトリでは**設定していない**（issue #68）。`laravel-api` は E2E も含め**同一オリジンの HTTP 直叩き**でしか使われておらず、ブラウザからの別オリジンアクセスが 1 つも無いため、`config/cors.php` を publish しても**実質 no-op** になる。「設定はあるが誰も通らない」状態は `.claude/rules/dead-code.md` の「将来使うかもしれないものを残さない」に反する。**SPA や別ドメインのフロントから API を叩く構成にした時点で、許可オリジンを明示して導入すること**（`*` は使わない）。
- **DB 認証情報の平文（公開リポジトリでも許容する）**: 学習用のため `compose.yaml`（root/root・app/secret の既定値）/ `.env.example` / Laminas `global.php` に開発用認証情報を記載している。**本リポジトリは public であり、これらの値は誰でも読める前提**で扱う。許容できる根拠は 2 点: (1) ローカル compose 内でしか使われない使い捨ての値で、他のどの環境の認証情報でもない。(2) `compose.yaml` のホスト公開ポート（MySQL 3306 / nginx 8001〜8003）を `127.0.0.1` に限定しており、同一 LAN の第三者から既定の認証情報で到達されない（issue #146）。**公開ポートのバインド先を `127.0.0.1` から外さないこと**（外すと既知のパスワードで LAN から MySQL に入られる）。本番相当の環境へ載せる場合は、秘密情報をリポジトリ管理外（Laminas の `local.php`・シークレットストア）へ移すこと。
- **CSRF / セッション**: Laravel web・Laminas はセッション認証（フォームは CSRF 前提）。API は Sanctum のステートレストークン。
- **セッション Cookie の `Secure` 属性が未設定**: ローカルは HTTP（compose）で動かすため `cookie_secure` を有効にしていない（有効にすると平文 HTTP では Cookie が送られず、ログインできなくなる）。本番化時は HTTPS 必須化（本書「通信」）とあわせて `cookie_secure = true` を設定すること。
- ~~API 認証なし~~（解消済み）: `laravel-api` に Sanctum トークン認証を導入済み。
- **CSP の `style-src` に `'unsafe-inline'` が必要**: Tailwind CSS（Play CDN）は実行時に `<style>` 要素を DOM へ注入するため、nonce が付かない。CSP は `style-src` に nonce/hash があると `'unsafe-inline'` を無視する仕様のため、両立できない（実ブラウザで確認済み: `style-src 'self'` のみだと画面が完全に無スタイルになる）。`script-src` は nonce のみで運用し `'unsafe-inline'` を付けていない。Tailwind を CLI/Vite でビルドして self-host すれば `style-src` からも外せる。
- **フロントを CDN 読み込み（SRI 未設定）**: 日付ピッカー flatpickr（jsDelivr 固定版 @4.6.13）と Tailwind CSS（Play CDN）をブラウザから読み込んでいる。学習用のため Subresource Integrity（`integrity`）は付けていない（Tailwind Play CDN は動的スクリプトのため SRI 非対応）。本番化時は flatpickr に SRI 付与、Tailwind は CLI/Vite でビルドして self-host することが望ましい。
