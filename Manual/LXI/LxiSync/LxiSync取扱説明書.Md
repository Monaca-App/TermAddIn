# LxiSync（IEEE 1588 PTPv2 時刻同期 & WTB）アドイン取扱説明書

👉 [← TermAddIn_LxiSync 製品トップに戻る](https://github.com/Monaca-App/TermAddIn_LxiSync)  
👉 [← プロパティ設定画面取扱説明書（共通）](../../プロパティ設定画面取扱説明書.Md) ／ [← TermEmulator 操作説明書（共通）](https://github.com/Monaca-App/TermEmulator/blob/main/Manual/TermEmulator操作説明書.Md) ／ [← マクロスクリプト取扱説明書（共通）](../../マクロスクリプト取扱説明書.Md)

---

本書は、 **TermAddIn_LxiSync** （`TermAnalysis.LxiSync.dll`：IEEE 1588-2008 PTPv2 時刻同期監視・Timestamped Data 整列・Wired Trigger Bus［WTB］制御エクステンション）の **取扱説明書 兼 機能解説書** です。PTP / WTB 同期の仕組み解説、プロパティ設定画面の **「LXI Sync」タブ** 、 **TermEmulator の `[LXI Sync]` 仮想 PTP/WTB タブ** 、および全 6 コマンドのリファレンスを 1 冊にまとめています。

* **必須拡張ライセンス**: **`TermAddIn_LxiSync.License`** （組み込み先: `TermAnalysis.LxiSync.dll`、`TermEmulator` と相互共用）


### 関連する公式規格・仕様書（外部リンク）
* [IEEE Standards Association：IEEE Std 1588 Precision Time Protocol（PTP）公式規格ページ](https://standards.ieee.org/standard/1588-2019.html) — IEEE 1588-2008（PTPv2）および後方互換改訂版（IEEE 1588-2019）の一次公式規格ページです。
* [IVI Foundation 公式仕様ポータル（計測器制御関連規格）](https://www.ivifoundation.org/specifications/default.aspx) — 関連する計測器制御規格を参照できます（本アドインは LXI Consortium 策定の *LXI Clock Synchronization* / *Timestamped Data* / *Wired Trigger Bus［WTB］* Extended Functions に準拠）。
---

## 目次

- [1. 機能概要と基礎知識（はじめての方へ）](#1-機能概要と基礎知識はじめての方へ)
- [2. プロパティ設定画面：「LXI Sync」タブの詳細](#2-プロパティ設定画面lxi-syncタブの詳細)
- [3. TermEmulator 仮想スレーブ設定：「[LXI Sync]」タブの詳細](#3-termemulator-仮想スレーブ設定lxi-sync-タブの詳細)
- [4. マクロコマンド一覧（全 6 コマンド）](#4-マクロコマンド一覧全-6-コマンド)

---

## 1. 機能概要と基礎知識（はじめての方へ）

### 対応する機能の概要
**LxiSync（IEEE 1588 PTPv2 時刻同期 & WTB）** アドインは、LXI 拡張規格の **Clock Synchronization（IEEE 1588-2008 PTPv2）** ・ **タイムスタンプ補正** ・ **Wired Trigger Bus（WTB）** に対応し、LAN 上の PTPv2 マルチキャスト状態監視・ロック収束待機・未来時刻タイムスタンプ算出・単一タイムスタンプのナノ秒オフセット加算整列・WTB 8 チャネル（`LXI0`〜`LXI7`）構成およびトリガ発火を行う同期制御機能です。

### 機能の実現方法
* **PTPv2 マルチキャスト監視の安全設計**: マルチキャスト `224.0.1.129`（IPv6 `ff0e::181`、UDP `319` Event / `320` General 同時監視）の PTPv2 パケット受信観測により、汎用 Windows PC 自身を PTP マスタにせず専用グランドマスタ同期を監視・活用する実用的な設計を採用しています。
* **未来時刻算出＆ナノ秒精度タイムスタンプ補正**: `LxiSync_CalcFutureTime` で現在 UTC 時刻＋オフセット（ms）の未来タイムスタンプを生成し、`LxiSync_AlignTimestamp` で単一タイムスタンプ文字列（`sec.nsec` または ISO-8601）へナノ秒オフセット（正負可）を加算して桁上げ・桁下げを正確に処理します。
* **仮想スレーブによるテスト連携**: `TermEmulator` の `[LXI Sync]` タブ（`LxiSyncSlaveSimulator`）により、基本 SCPI 応答・LXI WTB 標準 SCPI 命令（`LXI:TRIG:WTB:<CH>:DIR/MODE/SLOP/SOUR/TERM/IMM/STAT?`）・自動応答ルールの検証ができます。

### このアドインを選択することの利点
* **ネットワーク遅延に左右されない時刻同期監視**: PTPv2 同期状態（`LOCKED` / `SLAVE` / `UNLOCKED`）および推定オフセットをシーケンス内で自動確認し、同期確立後に次工程へ進めます。
* **ナノ秒精度の時刻計算をマクロ 1 行で完結**: `LxiSync_CalcFutureTime` および `LxiSync_AlignTimestamp` により、秒とナノ秒の繰り上がり・繰り下がり計算を丸め誤差なく自動化できます。
* **WTB チャネル構成・トリガ発火も実機制御までマクロへ統合**: 8 チャネル（`LXI0`〜`LXI7`）の入出力方向・駆動モード（Driven / Wired-OR）・極性・ソース割当・終端設定およびトリガ駆動を TCP/SCPI または `LxiSessionRegistry` 経由で実機制御できます。

### 主要な専門用語の解説
* **PTP（IEEE 1588 時刻同期）**: LAN に繋がった全計測器の時計を、基準時計（グランドマスタ）に合わせて高精度に揃える仕組みです。
* **タイムスタンプ整列（`LxiSync_AlignTimestamp`）**: 計測器から取得したタイムスタンプ（`<sec>.<nsec>` または ISO-8601）に対し、既知のナノ秒オフセット（ケーブル遅延・クロック偏差等）を加算補正して共通の `<sec>.<9桁nsec>` 形式へ揃える処理です。
* **WTB（Wired Trigger Bus）**: LXI 計測器の 8 本の信号線（`LXI0`〜`LXI7`）を用いたトリガバス仕様です。

### 設定の妥当性を判断するためのチェックポイント
| 確認項目 | 項目の意味 | 設定値の目安・確認方法 |
| :--- | :--- | :--- |
| **ホスト / IP アドレス** | グランドマスタの時刻同期信号が配信されるマルチキャストアドレス | IEEE 1588 規格の既定は IPv4 **`224.0.1.129`** （IPv6 は `ff0e::181`）です。 |
| **ポート番号** | PTPv2 の UDP ポート番号 | 既定値は **`319`** （Event ポート。`GetPtpStatus` / `WaitPtpLock` は **UDP `319`（Event）および `320`（General）の 2 ポートを同時監視** します）です。 |
| **サブアドレス / ドメイン** | 同期対象とする PTP ドメイン番号（`0`〜`127`） | 通常の標準構成は **`0`** （既定値）です。 |
| **WTB チャネル構成（`LXI0`〜`LXI7`）** | 8 チャネルの入出力・駆動モード・極性・ソース・終端・実機送信先 | `LxiSync_WtbConfig` の第 2〜第 7 引数（`Mode`, `Polarity`, `DestKey`, `Source`, `Termination`, `Target`）で指定します。`Target` 指定時は実機へ `LXI:TRIG:WTB:<CH>:*` を送信します。 |

### 通信の仕組み解説（時刻同期の原理と代表的なトラブル事例・対処法）
PTP 時刻同期監視とタイムスタンプ算出・補正を組み合わせることで、再現性の高い同期計測フローを構築できます。

```text
① 同期確認: LxiSync_GetPtpStatus / LxiSync_WaitPtpLock でマルチキャスト (UDP 319 / 320) を同時監視
② 未来時刻算出: LxiSync_CalcFutureTime で「現在 UTC 時刻 + 500ms」を算出
③ タイムスタンプ補正: LxiSync_AlignTimestamp で取得タイムスタンプへオフセット (ns) を加算整列
```

* **事例①：`LxiSync_WaitPtpLock` がタイムアウトする** ➔ LAN 内に PTP グランドマスタが存在しない、または許容オフセットが厳しすぎるケースです。まず `LxiSync_GetPtpStatus` で実測状態（`State` / `offsetNs`）を確認してから閾値を決めてください。
* **事例②：`LxiSync_AlignTimestamp` でエラー停止する** ➔ 第 2 引数には数値のオフセット［ナノ秒］（例: `250000000` や `0`）を指定する必要があります。第 1 引数は `<sec>.<nsec>` または ISO-8601 形式のタイムスタンプ文字列を指定してください。
* **事例③：`LxiSync_WtbConfig` でチャネルエラーになる** ➔ 第 1 引数には IP アドレスではなく WTB チャネル名（`LXI0`〜`LXI7`）を指定してください。

---

## 2. プロパティ設定画面：「LXI Sync」タブの詳細

![図1: 「LXI Sync」タブの構成イメージ](./images/term_properties_lxisync.svg)

メイン画面で **`LXI Sync`** モードを選択しているときに表示されます。LXI 6 拡張共通の `UcLxiProperties` により構成されています。

| 項目名 | 設定値・範囲（既定値） | 詳しい意味と設定のポイント |
| :--- | :--- | :--- |
| **`ホスト / IP アドレス:`** | IPv4 / IPv6 アドレスまたはホスト名（既定 `224.0.1.129`） | IEEE 1588 PTPv2 マルチキャストアドレス（IPv4 `224.0.1.129` / IPv6 `ff0e::181`）を指定します。 |
| **`ポート番号:`** | `1`〜`65535`（既定 `319`） | PTPv2 標準ポート番号です。 |
| **`IP 優先モード:`** | `Auto`（既定） / `IPv4` / `IPv6` | ホスト名解決時のアドレスファミリ優先順を指定します。 |
| **`サブアドレス / ドメイン:`** | `0`〜`127`（既定 `0`） | 監視対象の PTP ドメイン番号を指定します。 |
| **`タイムアウト (ms):`** | `100`〜`300000`（既定 `5000`） | 同期監視の既定タイムアウト時間です。 |
| **下部操作ボタン（3 種）** | **`[LAN 機器スキャン (mDNS)]`** / **`[接続テスト]`** / **`[Web UI を開く]`** | LAN 内の LXI 計測器を mDNS で自動検出・選択するスキャン機能、現在の接続設定での疎通確認、および計測器の Web UI（`http://<Host>/`）を既定ブラウザで開く機能を提供します。 |

> [!IMPORTANT]
> **Windows 標準環境における精度制約**:
> 汎用 Windows PC（ハードウェア PTP タイムスタンプ非対応 NIC）を PTP マスタとする構成はサブマイクロ秒精度を保証できないため、本拡張は **「専用 PTP グランドマスタ／計測器間 PTP 同期の監視・未来時刻算出・タイムスタンプ補正・WTB チャネル管理」** を主責務とする安全設計です。

---

## 3. TermEmulator 仮想スレーブ設定：`[LXI Sync]` タブの詳細

![図2: LXI Sync 仮想スレーブ専用設定タブ](./images/term_emulator_tab_lxisync.svg)

LXI 6 拡張共通の `UcLxiSlaveConfig` タブおよび `LxiSyncSlaveSimulator` エンジンにより、仮想スレーブを構成します。

| 設定項目 | 既定値 | 説明 |
| :--- | :--- | :--- |
| **`模擬 *IDN? 応答:`** | `Monaca,LXI-PTP-GM,SN0005,0.9.0` | `*IDN?` クエリに対して返す機器識別文字列です。 |
| **`既定 STB (0-255):`** | `16` | `*STB?` クエリに対して返すステータスバイト値（`0`〜`255`）です。 |
| **`サブアドレス / マルチキャスト:`** | `0` | PTP ドメイン番号表記です。 |
| **`基準応答遅延 (ms):`** | `5` | 応答ディレイ（`0`〜`10000` ms）です。 |
| **`IPv4 / IPv6 デュアルスタック待受を有効にする`** | ON（チェック済み） | IPv4 / IPv6 デュアルスタック待受の有効／無効を切り替えます。 |
| **`仮想 LXI アドバタイザを有効にする（mDNS / HTTP 識別）`** | OFF（未チェック） | 仮想 LXI 機器の mDNS 自動発見応答および HTTP 識別 XML（`/lxi/identification`・`/lxi/eventlog`・Web UI）配信を有効化します。 |
| **`アドバタイザ HTTP ポート:`** | `1`〜`65535`（既定 `80`） | 仮想 LXI アドバタイザが HTTP 識別 XML・Web UI を待ち受けるポート番号です。 |

* **既定 SCPI 応答命令（`LxiSyncSlaveSimulator`）**: `*IDN?`, `*STB?`, `*OPC?`, `SYST:ERR?`, `MEAS:VOLT:DC?`, `*RST`, `*CLS` に加え、LXI WTB 標準 SCPI（`LXI:TRIG:WTB:<CH>:DIR` / `MODE` / `SLOP` / `SOUR` / `TERM` / `IMM` / `STAT?`）へ実機互換応答します（未一致時は基本タブ「自動応答ルール」へ連携）。

---

## 4. マクロコマンド一覧（全 6 コマンド）

| コマンド名 | 構文概要 | 主な役割・用途 |
| :--- | :--- | :--- |
| **[LxiSync_GetPtpStatus](./LxiSync_GetPtpStatus.Md)** | `,SEQUENCE, [ステップ], LxiSync_GetPtpStatus, "[Multicast(任意: 224.0.1.129)]", "[DestKey(任意)]", [TimeoutMs(任意: 1000)]` | PTPv2 マルチキャストを観測し、`{State},domain=...,offsetNs=...,master=...,ts=...` 形式で取得 |
| **[LxiSync_WaitPtpLock](./LxiSync_WaitPtpLock.Md)** | `,SEQUENCE, [ステップ], LxiSync_WaitPtpLock, [TimeoutMs(任意: 5000)], [MaxOffsetNs(任意: 1000000)], "[DestKey(任意)]", "[Multicast(任意: 224.0.1.129)]"` | PTPv2 が `LOCKED` かつ許容オフセット以内になるまで待機（タイムアウト時は `"ERROR_TIMEOUT"`） |
| **[LxiSync_CalcFutureTime](./LxiSync_CalcFutureTime.Md)** | `,SEQUENCE, [ステップ], LxiSync_CalcFutureTime, [OffsetMs], "[DestKey(任意)]"` | 現在 UTC 時刻＋指定オフセット（ms）から未来タイムスタンプ（`sec.nnnnnnnnn`）を算出 |
| **[LxiSync_AlignTimestamp](./LxiSync_AlignTimestamp.Md)** | `,SEQUENCE, [ステップ], LxiSync_AlignTimestamp, "[TimestampSpec]", [OffsetNs], "[DestKey(任意)]"` | 単一タイムスタンプ（`sec.nsec` / ISO-8601）へナノ秒オフセットを加算補正して整列 |
| **[LxiSync_WtbConfig](./LxiSync_WtbConfig.Md)** | `,SEQUENCE, [ステップ], LxiSync_WtbConfig, "[LXI0〜LXI7]", "[Mode]", "[Polarity(任意)]", "[DestKey(任意)]", "[Source(任意)]", "[Termination(任意)]", "[Target(任意)]"` | WTB チャネル（`LXI0`〜`LXI7`）の入出力・駆動・極性・ソース・終端を構成（`Target` 指定時は実機へ SCPI 送信） |
| **[LxiSync_WtbTrigger](./LxiSync_WtbTrigger.Md)** | `,SEQUENCE, [ステップ], LxiSync_WtbTrigger, "[LXI0〜LXI7]", "[DestKey(任意)]", "[Target(任意)]"` | 指定した WTB チャネルへトリガを発火し発火時刻を取得（`Target` 解決時は実機へ `LXI:TRIG:WTB:<CH>:IMM` を送信） |
