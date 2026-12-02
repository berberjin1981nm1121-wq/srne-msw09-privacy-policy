# プライバシーポリシー（2026年12月3日改正）

本プライバシーポリシーは、Android アプリ「秒で見太郎」（英語名: Fast Monitor、パッケージ名 `com.srne.msw09`、以下「本アプリ」）に適用されます。

本アプリは、ユーザーが自宅などの **ローカル Wi‑Fi 上のハイブリッドインバータ**（SRNE・Modbus・ASCII 方式）との接続を助けるドングル類（EyeBond 系・SOLARMAN 系）から電力・状態情報を取得し、端末上で表示・記録するためのアプリです。任意で Google Drive 同期、Nature Remo E 連携、広告表示、買い切り購入を利用できます。

**診断の自動送信は、初回の質問で「送る」を選んだ場合だけです（初期は送りません。いつでも止められます）。**

## 1. 収集・表示する情報

| 情報 | 内容 | 送られるかどうか |
|------|------|------------------|
| インバータ／ドングルから取得した値 | 電力・電圧・電流・SOC・電力量・時刻・設定値・故障コードなど | 端末内。Drive 同期や診断送信に含まれることがある |
| 機器の識別情報の一部 | 機種名・機種コード、ドングルの PN の末尾4文字など | 診断送信では末尾だけ |
| 接続・設定 | ドングルの IP アドレス（範囲内）、表示・計測の設定など | 端末内。IP は診断送信では `lan1.…` の形に伏せる |
| Nature Remo E | 商用電力（W）など | Nature のクラウドに鍵（トークン）だけ送って取得する |
| Google アカウント | Drive 同期用の認証状態 | Google が処理する |

氏名、メールアドレス、位置情報、連絡先、端末の広告 ID は開発者が意図的に収集しません。端末の情報（機種・Android 版）が出るのは、診断の自動送信だけです（第3節）。

## 2. 端末内に保存するもの

接続・表示設定、運転履歴、診断ログ、購入状態、連携設定（Drive 同期の認証状態、Nature の鍵）を端末内に保存します。自動送信の同意と、送った記録（ハッシュ）も端末内にだけ残します（バックアップに含みません）。

## 3. 開発者へ送るもの（ユーザーが選んだ場合のみ）

### 3-1. 手動で「ログを共有」したとき

アプリ内の「ログを共有」から選んだアプリ（メール等）経由で、伏せた診断ログを開発者へ送れます。ドングルの PN は末尾4文字、メールアドレスと家庭内のネットワーク番号は伏せます。共有先アプリで確定するまで送信は完了しません。

### 3-2. 診断の自動送信（同意した場合のみ）

- **送るとき**：新しい機種の情報、または新しい種類のエラーが記録されたときだけ。1日1回まで、1回約240KBの記録まで。
- **送るもの**：診断ログの重要な記録（型番・設定・測定値、通信やエラーの記録と日時、設定を変えた記録、強制終了の記録）と直近7日の概要、アプリの版・表示言語、端末の機種と Android の版、送信端末か受信端末か、機器の一覧（ID・機種・PN の末尾など）。
- **送らないもの**：氏名、メールアドレス、位置情報、パスワード、運転履歴（電力量の記録そのもの）、広告 ID などの端末の識別子、ドングルの PN 全体（末尾4文字だけ）、家庭内のネットワーク番号（`lan1.…` の形）。
- **送り先と保管**：開発者の Google アカウントの Google Apps Script（受付）が受け取り、開発者の Google Drive に保存します（Google がサービス提供者として処理します）。保存期間は12か月で、その後は自動的に削除します。不具合の調査と機種への対応にだけ使い、第三者へ販売・提供しません。
- **削除の依頼**：送った日時と端末の機種を添えて、下記の問い合わせ先へご連絡ください。

### 3-3. 協力の生データ（未確認機種で同意した場合のみ）

- **送るとき**：これまでに実績がないインバーターの機種で設定の変更を押そうとしたとき、協力の画面で利用者が同意したときだけ 1 回送ります。画面を開くときに、開発者の受付へ「その機種で協力を受け付けているか・お礼の枠が残っているか」を 1 回だけ聞きます（メーカーのサーバーへはつながりません）。枠が無い・受付終了・返事が無い・お礼を受け取り済みの端末では、協力のお願いは出さず「この機種の設定変更は準備中です」とだけ出します。
- **送るもの**：その機種の識別（方式と方式内の機種識別）、設定の生値（番地と値）、例外で答えた番地と例外コード、権限の値（変更の前後）、使った項目表の版、端末ごとの乱数 ID（開発者がお礼を 1 端末 1 回に数えるための ID。氏名・メールアドレスなどの個人情報ではありません）。
- **送らないもの**：利用者が入力したパスワードの数字そのもの、氏名、メールアドレス、位置情報。
- **送り先と保管**：3-2 と同じ開発者の受付（Google Apps Script）が受け取り、開発者の Google Drive の「協力データ」フォルダに月ごとに保存します（Google がサービス提供者として処理します）。未確認機種への対応（設定変更の照合）だけに使い、第三者へ販売・提供しません。保存期間は12か月で、その後は自動的に削除します。それより前の削除は、下記の問い合わせ先への連絡を受けて行います。
- **お礼**：受付が「受け取り・お礼あり」と返したときだけ、その端末で Pro（広告を出さない）が解除されます（1 端末 1 回まで）。お礼があっても未確認機種の設定変更はそのままでは使えません（照合して許可リストに入れるまでの間は「準備中です」です）。
- **削除の依頼**：送った日時と端末の機種を添えて、下記の問い合わせ先へご連絡ください。

開発者は、上記以外の方法でログを取得しません。

## 4. 意図的に取得しない情報

GPS による位置追跡、連絡先・写真ギャラリーへの閲覧、第三者のサーバーへの運転履歴の自動アップロード（診断の自動送信で送るものは第3節のとおり）は行いません。

## 5. ネットワーク通信

| 通信先 | 目的 | タイミング |
|--------|------|------------|
| ドングル類（自宅 Wi‑Fi 内） | 監視データの取得、（購入後）INV 設定変更、ドングルの Wi‑Fi 設定 | 監視中・操作時 |
| Google Drive（利用者自身の Drive） | 監視データの送受信（同期を有効にした場合） | 同期利用中 |
| Nature Cloud | リモ E のメーター値 | 登録・利用時 |
| Google AdMob | 広告表示（購入済みなら非表示） | アプリ利用中 |
| Google Play 課金 | 買い切り商品の購入・復元 | ユーザー操作時 |
| 開発者の診断受付 | 診断の自動送信（同意した場合のみ） | 新しい機種・新しいエラーのとき、1日1回まで |
| 開発者の受付（協力） | 未確認機種の協力の受付状況の確認と、同意した場合の協力の生データ | 協力の画面を開いたとき・同意したとき |

## 6. 第三者サービス

- **Google AdMob**：広告表示のため。Google により広告 ID・IP・おおよその位置（端末設定による）・利用状況などが処理される場合があります。詳細は Google のプライバシーポリシーをご確認ください。購入後は広告を表示しません。
- **Google Play 課金**：支払い情報は Google が処理し、開発者はクレジットカード番号等を受け取りません。
- **Google Drive**：利用者自身の Google アカウントのアプリ用領域にだけ保存されます。開発者が共有で見るものではありません。
- **Nature Remo**：Remo E を登録した場合に限り通信します。Nature のプライバシーポリシーもご確認ください。

## 7. 解析

本アプリは Firebase Analytics 等の利用者行動解析 SDK を使用していません。

## 8. データの削除

- 端末内：Android の「アプリ情報」からストレージを消去、またはアンインストール
- Drive 上：ユーザーの Google Drive（アプリデータ）側の管理／同期停止後の削除
- 購入：Google Play の購入履歴・ポリシーに従う
- 自動送信で開発者へ送った記録：12か月で自動的に削除。それより早い削除は問い合わせ先へ

## 9. お問い合わせ

**a.trading.firm@gmail.com**

（Google Play の「アプリのサポート」にも同じ連絡先を表示します。）

---

# Privacy Policy (revised 3 December 2026)

This Privacy Policy applies to the Android app “秒で見太郎” (English title: Fast Monitor, package `com.srne.msw09`, the “App”).

The App monitors a user-configured **hybrid inverter** through Wi‑Fi dongles on the local network (SRNE, Modbus and ASCII families). Optional features include Google Drive mirroring, Nature Remo E, ads, and a one-time purchase to remove ads and unlock INV setting edits.

**Diagnostic records are sent automatically only if the user chooses “Send” at the first question (off by default; it can be turned off at any time).**

## 1. Information displayed / processed

Inverter and dongle metrics (power, energy, SOC, etc.), the equipment model name (read from the inverter itself), connection settings (including range-internal IP addresses), optional Nature Remo E meter data, and Drive-mirrored copies of monitoring data when sync is enabled.

The developer never intentionally collects names, e-mail addresses, location, contacts, or advertising IDs. Phone information (model, Android version) appears only in the automatic diagnostic send (section 3).

## 2. Information stored on the device

Connection/UI settings, local history, diagnostic logs, purchase state, Google sign-in state for Drive, Nature credentials when registered, and the automatic-send choice with the time of the last send and hashes identifying what was sent (excluded from backups).

## 3. Information sent to the developer (only when the user chooses)

**Manual sharing.** When the user shares diagnostic logs via their chosen app (e.g. email). The dongle PN is shortened to its last 4 characters; e-mail addresses and home-network addresses are masked. Nothing is sent until the user confirms in that app.

**Automatic diagnostic send (opt-in).**

- When: only when a new model or a new kind of error is recorded; at most once a day, about 240 KB of log at most.
- What: the important diagnostic log entries (the inverter model, settings and readings; connection and error records with their times; records of setting changes; crash records) with a 7-day summary, the app version and display language, the phone model and Android version, and whether the phone reads the inverter or views another phone’s data, plus a device list (ID, model, PN tail).
- Not sent: names, e-mail addresses, location, passwords, monitoring history (energy records themselves), advertising IDs or other device identifiers. The dongle PN is shortened to its last 4 characters and the home-network addresses are shown as `lan1.…`.
- Where: a Google Apps Script receiver in the developer’s Google account stores it in the developer’s Google Drive (Google processes it as a service provider). Kept for 12 months, then deleted automatically. Used only to fix problems and support more models; never sold or shared.
- Deletion: contact us with the date/time of sending and the phone model.

**Cooperation raw data (only with consent, unconfirmed models).**

- When: only when the user tries to change a setting on an inverter model with no writing clearance yet and consents on the cooperation screen; sent once. Opening the screen first asks the developer's receiver once whether that model accepts cooperation and has thanks slots left (never a manufacturer's server). If there are no slots, cooperation is closed, there is no reply, or the phone already received the thanks, only “Settings change for this model is being prepared” is shown.
- What: the model identifier (protocol plus in-protocol identity), raw setting values (address to value), addresses answered with a Modbus exception and the exception code, the permission values before/after, the catalog version, and a random per-device ID used only to count the thanks once per phone (not personal information).
- Not sent: the password digits the user typed, names, e-mail addresses, location.
- Where: the same developer's Google Apps Script receiver stores it in the developer's Google Drive folder “協力データ” (Google processes it as a service provider). Kept for 12 months, then deleted automatically. Used only to support unconfirmed models; never sold or shared. Deletion before then is done on request via the contact below.
- Thanks: only when the receiver replies received-with-thanks does Pro (ads hidden) unlock on that phone (once per phone). Thanks alone does not enable setting changes for unconfirmed models.
- Deletion: contact us with the date/time of sending and the phone model.

The developer does not obtain logs by any other means.

## 4. Information we do not collect (developer-side)

No continuous GPS tracking, no contact/photo library access, and no automatic upload of monitoring history to the developer (what the automatic diagnostic send contains is described in section 3).

## 5. Network communication

| Destination | Purpose | When |
|-------------|---------|------|
| Dongles on the home Wi‑Fi | Monitoring data, (after purchase) INV setting edits, dongle Wi‑Fi setup | While monitoring / on operation |
| Google Drive (the user’s own Drive) | Monitoring data sync (when enabled) | While syncing |
| Nature Cloud | Remo E meter readings | When registered/used |
| Google AdMob | Ads (hidden after the remove-ads purchase) | While using the app |
| Google Play Billing | The one-time purchase and restore | On user action |
| The developer’s diagnostic receiver | Automatic diagnostic send (opt-in only) | New model / new error, at most once a day |
| The developer’s receiver (cooperation) | Checking whether cooperation is open for an unconfirmed model, and the cooperation raw data when the user consents | When the cooperation screen opens / on consent |

## 6. Third-party services

Google AdMob, Google Play Billing, Google Drive/account, and Nature Remo as applicable. See each provider’s privacy policy. Ads are not shown after the remove-ads purchase. Drive data lives only in the user’s own Drive app-data folder; the developer does not view it.

## 7. Analytics

The App does **not** use Firebase Analytics or similar behavioral analytics SDKs.

## 8. Deleting data

Clear app storage or uninstall to remove local data. Drive copies follow the user’s Google account. Purchases follow Google Play policies. Records sent by the automatic diagnostic send are deleted after 12 months; contact us for earlier deletion.

## 9. Contact

**a.trading.firm@gmail.com**

