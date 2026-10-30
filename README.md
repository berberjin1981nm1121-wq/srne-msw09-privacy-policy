# プライバシーポリシー / Privacy Policy

**最終更新: 2026年10月31日**


---

# 秒で見太郎 プライバシーポリシー

本プライバシーポリシーは、Android アプリ「秒で見太郎」（英語名: SRNE Fast Monitor、パッケージ名 `com.srne.msw09`、以下「本アプリ」）に適用されます。

本アプリは、ユーザーが自宅などの **ローカル Wi‑Fi 上の SRNE 系ハイブリッドインバータ**（および互換機）と **MS-W-09（EyeBond）Wi‑Fi コレクタ** から電力・状態情報を取得し、端末上で表示・記録するためのアプリです。任意で Google Drive 同期、Nature Remo E 連携、広告表示、買い切り購入を利用できます。

**開発者独自のサーバーへ、利用者を特定する情報や診断ログを自動送信することはありません。** ただし、ユーザーが有効にした第三者サービス（Google、Nature 等）との通信、および端末内への保存は行います（後述）。

## 1. 収集・表示する情報

本アプリは、次のような **技術・運用データ** を画面に表示・記録することがあります。

- インバータ／コレクタから取得した電力・電圧・電流・SOC・電力量・システム時刻など
- インバータの機種名（インバータ自身のレジスタから読み取り、端末内で表示します）
- ユーザーが入力したコレクタの IP アドレス、接続設定
- （Nature Remo E 登録時）スマートメーター経由の商用電力・買電／売電など
- （Drive 同期時）上記の監視データのコピー（ユーザーの Google アカウントのアプリ用領域）

ローカル監視は、ユーザーが指定した同一 Wi‑Fi 上のコレクタとの通信で行い、コレクタやインバータの識別番号（PN・シリアル番号）を第三者のサーバーへ送信しません（ユーザーが Drive 同期を有効にした場合を除く）。

## 2. 端末内に保存する情報

本アプリは、次の情報を主に **端末内** に保存します。

| 種類 | 内容 | 備考 |
|------|------|------|
| 接続・表示設定 | IP、ポーリング間隔、テーマ、データソースモード等 | アプリのプライベート領域 |
| 監視履歴 | 5秒ポール等の時系列・電力量履歴 | 端末内ファイル |
| 診断ログ | 接続成否、エラー概要など | 端末内ファイル（ユーザー操作で共有可能） |
| 購入状態 | 広告削除＋INV設定変更の購入済みフラグ | Google Play 課金と連携 |
| Google アカウント連携 | Drive 同期用の認証状態 | Google のログイン状態に依存 |
| Nature Remo 設定 | トークン等（登録した場合） | 端末内。Nature クラウドとの通信に使用 |

## 3. 開発者へ送る情報（ユーザーの操作がある場合のみ）

不具合調査のため、ユーザーがアプリ内から **診断ログの共有／メール送信** を選んだ場合に限り、ユーザーが選んだアプリ（メール等）経由で開発者へ次を送れます。

- 診断ログファイル
- 端末型番・OS・アプリ版など、共有時に付与される情報
- ユーザーが記入した説明文

**送信はユーザーが共有先アプリで確定するまで完了しません。** 開発者は、それ以外の方法でログを自動取得しません。

## 4. 意図的に取得しない情報

本アプリ（開発者側）は、次を目的とした収集は行いません。

- GPS による継続的な位置追跡
- 連絡先・写真ギャラリーへの閲覧
- 開発者サーバーへの設定・履歴の自動アップロード

広告・課金・クラウド連携に伴う処理は、各第三者のポリシーに従います（後述）。

## 5. ネットワーク通信

| 通信先 | 目的 | タイミング |
|--------|------|------------|
| ローカルの MS-W-09／インバータ経路 | 監視データの取得、（購入後）INV 設定変更 | 監視中・操作時 |
| Google AdMob | 広告表示（購入済みの場合は非表示） | アプリ利用中 |
| Google Play 課金 | 「広告を消す＋INV設定変更」の購入・復元 | ユーザー操作時 |
| Google Drive（アプリデータ） | 監視データのミラー送受信（ユーザーが同期を有効にした場合） | 同期利用中 |
| Nature Cloud | Nature Remo E 登録時のメーターデータ | 登録・利用時 |

## 6. 第三者サービス

### Google AdMob

広告表示のため Google AdMob を利用しています。Google により、広告 ID・IP・おおよその位置（端末設定による）・利用状況などが処理される場合があります。詳細は [Google のプライバシーポリシー](https://policies.google.com/privacy) を参照してください。購入後は本アプリの広告を表示しません。

### Google Play 課金

買い切り商品の購入処理は Google Play の課金システムを利用します。支払い情報は Google が処理し、開発者はクレジットカード番号等を受け取りません。

### Google Drive / Google アカウント

ユーザーが Drive 同期を有効にした場合、監視データのコピーがユーザーの Google アカウントのアプリ用領域に保存されます。開発者がそのデータを勝手に閲覧する用途ではありません。

### Nature Remo

ユーザーが Nature Remo E を登録した場合に限り、Nature のクラウドと通信します。Nature のプライバシーポリシーも併せて確認してください。

## 7. 解析

本アプリは **Firebase Analytics 等の利用者行動解析 SDK を使用していません。**

## 8. データの削除

- アプリの設定・履歴・ログ: Android の「アプリ情報」からストレージを消去、またはアンインストール
- Drive 上のミラー: ユーザーの Google Drive（アプリデータ）側の管理／同期停止後の削除操作に従う
- 購入の扱い: Google Play の購入履歴・ポリシーに従う

## 9. お問い合わせ

不具合報告・ご質問:

**a.trading.firm@gmail.com**

（Google Play の「アプリのサポート」にも同じ連絡先を表示します。）

---

# Privacy Policy for 秒で見太郎 (SRNE Fast Monitor)

**Last updated: October 31, 2026**

This Privacy Policy applies to the Android app **秒で見太郎** (English title: **SRNE Fast Monitor**, package `com.srne.msw09`, the “App”).

The App monitors a user-configured **SRNE-compatible hybrid inverter** via an **MS-W-09 (EyeBond) Wi‑Fi collector** on the local LAN. Optional features include Google Drive mirroring, Nature Remo E, ads, and a one-time purchase to remove ads and unlock INV setting edits.

**We do not automatically send personally identifying information or diagnostic logs to developer-operated servers.** Data may be stored on the device and, if the user enables them, shared with third-party services described below.

## 1. Information displayed / processed

Inverter and collector metrics (power, energy, SOC, etc.), the inverter model name (read from the inverter itself and shown on the device), connection settings, optional Nature Remo meter data, and Drive-mirrored copies of monitoring data when sync is enabled.

## 2. Information stored on the device

Connection/UI settings, local history, diagnostic logs, purchase state, Google sign-in state for Drive, and Nature credentials when registered.

## 3. Information sent to the developer (user-initiated only)

Only when the user explicitly shares/sends diagnostic logs via their chosen app (e.g. email). No automatic upload.

## 4. Information we do not collect (developer-side)

No continuous GPS tracking, no contact/photo library access for our purposes, and no automatic upload of settings/history to developer servers.

## 5. Network communication

Local collector/inverter (collector and inverter identification numbers are not sent to third-party servers unless Drive sync is enabled); Google AdMob; Google Play Billing; Google Drive app data (if enabled); Nature Cloud (if Remo E is registered).

## 6. Third-party services

Google AdMob, Google Play Billing, Google Drive/account, and Nature Remo as applicable. See each provider’s privacy policy. Ads are not shown after the remove-ads purchase.

## 7. Analytics

The App does **not** use Firebase Analytics or similar behavioral analytics SDKs.

## 8. Deleting data

Clear app storage or uninstall to remove local data. Drive copies follow the user’s Google account. Purchases follow Google Play policies.

## 9. Contact

**a.trading.firm@gmail.com**
