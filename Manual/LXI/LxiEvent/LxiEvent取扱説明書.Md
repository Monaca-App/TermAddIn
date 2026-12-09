# LxiEvent（LXI Event Messaging & Event Logs）アドイン取扱説明書

👉 [← TermAddIn_LxiEvent 製品トップに戻る](https://github.com/Monaca-App/TermAddIn_LxiEvent)  
👉 [← プロパティ設定画面取扱説明書（共通）](../../プロパティ設定画面取扱説明書.Md) ／ [← TermEmulator 操作説明書（共通）](https://github.com/Monaca-App/TermEmulator/blob/main/Manual/TermEmulator操作説明書.Md) ／ [← マクロスクリプト取扱説明書（共通）](../../マクロスクリプト取扱説明書.Md)

---

本書は、 **TermAddIn_LxiEvent** （`TermAnalysis.LxiEvent.dll`：LXI Event Messaging & Event Logs 拡張エクステンション）の **取扱説明書 兼 機能解説書** です。ハードウェアのトリガ配線なしで、LAN（UDP マルチキャスト `224.0.23.159:5044`・UDP ユニキャストおよび TCP）上のイベント同期トリガ送受信と LXI Event Logs（生 XML）取得を自動化します。LXI Event の仕組み解説、プロパティ設定画面の **「LXI Event」タブ** 、 **TermEmulator の `[LXI Event]` 仮想ノードタブ** 、および全 5 コマンドのリファレンスを 1 冊にまとめています。

* **必須拡張ライセンス**: **`TermAddIn_LxiEvent.License`** （組み込み先: `TermAnalysis.LxiEvent.dll`、`TermEmulator` と相互共用）


### 関連する公式規格・仕様書（外部リンク）
* [IVI Foundation 公式仕様ポータル（計測器制御・LXI 連携関連規格）](https://www.ivifoundation.org/specifications/default.aspx) — 計測器制御プロトコル仕様を参照できます（本アドインは LXI Consortium 策定の *LXI Event Messaging Extended Function*［マルチキャスト `224.0.23.159:5044`・ドメイン・EventID・タイムスタンプ］および *LXI Event Logs Extended Function*［`/lxi/eventlog` XML］に準拠）。
---

## 目次

- [1. 機能概要と基礎知識（はじめての方へ）](#1-機能概要と基礎知識はじめての方へ)
- [2. プロパティ設定画面：「LXI Event」タブの詳細](#2-プロパティ設定画面lxi-eventタブの詳細)
- [3. TermEmulator 仮想スレーブ設定：「[LXI Event]」タブの詳細](#3-termemulator-仮想スレーブ設定lxi-event-タブの詳細)
- [4. マクロコマンド一覧（全 5 コマンド）](#4-マクロコマンド一覧全-5-コマンド)

---

## 1. 機能概要と基礎知識（はじめての方へ）

### 対応する機能の概要
**LxiEvent（LXI Event Messaging & Event Logs）** アドインは、LXI 拡張規格の **Event Messaging** および **Event Logs** に対応し、LAN ケーブル経由で複数台の計測器へ一斉トリガイベント（`LAN0`〜`LAN7` やカスタムイベント）を UDP / TCP で送出・受信待機し、さらに計測器内蔵のイベント履歴（`/lxi/eventlog` の生 XML）を取得するイベント連携機能です。

### 機能の実現方法
* **LXI 標準イベントパケットの Pure C# UDP / TCP 実装**: `UdpClient`（標準 IPv4 マルチキャスト `224.0.23.159:5044`、IPv6 マルチキャスト、および UDP ユニキャスト、`ReuseAddress` 対応）を用い、LXI 規格のバイナリパケット（マジック `"LXI"`・Domain・EventID・SequenceNumber・Timestamp・Flags・Data）を UDP（マルチキャスト／ユニキャスト）または TCP（第 4 引数 `"TCP"` または `"tcp://"` 指定時）で直接送受信します。
* **タイムアウト付き受信待機 ＆ HTTP/HTTPS 生 XML ログ取得**: `LxiEvent_Wait` で特定イベント（または空文字指定で任意イベント）の到着を待機し、`LxiEvent_GetLog` で `http(s)://<Host>/lxi/eventlog` から生 XML 文字列を取得して変数・ワークバッファへ格納します。
* **仮想計測器によるテスト連携**: `TermEmulator` の `[LXI Event]` タブ（`LxiEventSlaveSimulator`）により、LXI Event パケット応答・基本 SCPI 応答・自動応答ルールの検証ができます。

### このアドインを選択することの利点
* **トリガ用同軸ケーブル（BNC）の配線コスト・手間を削減**: 複数台の計測器に個別のトリガ配線を引き回す必要がなく、既存の LAN ケーブル 1 本で一斉開始・完了通知を実現できます。
* **ポーリング監視の無駄を省きタクトタイム短縮**: 「終わったか？」を何度も問い合わせる代わりに、計測器からの完了イベント到着で即座に次工程へ進めるため、検査時間を短縮できます。
* **トラブル時の原因切り分けが容易**: `LxiEvent_GetLog` で計測器のイベント履歴（生 XML）を回収でき、「どの機器のトリガが抜けたか」を追跡できます。

### どんな場面で役立つのか（具体例）
* **一斉スタート**: パソコンから「`LAN0`（スタートの合図）」を 1 回送るだけで、同じ LAN に繋がっている電源・DMM・オシロスコープが同時に動き出します。
* **完了待ちの自動化**: 計測器が測定を終えた瞬間に「`LAN1`（完了の合図）」を自動発信し、パソコン側が `LxiEvent_Wait` でそれを受け取って次の工程へ進みます。
* **イベント履歴の調査**: `LxiEvent_GetLog` で計測器内部に残っている「いつ何の合図が起きたか」の生 XML ログを取り出し、トラブル解析に使えます。

### 設定の妥当性を判断するためのチェックポイント
| 確認項目 | 項目の意味 | 設定値の目安・確認方法 |
| :--- | :--- | :--- |
| **ホスト / IP アドレス** | イベント配信用のマルチキャストまたはユニキャストアドレス | LXI 規格の既定は IPv4 マルチキャスト **`224.0.23.159`** です。特定機器宛ての UDP ユニキャストや TCP 接続も可能です。 |
| **ポート番号** | LXI Event 用の UDP / TCP ポート番号 | LXI 規格で **`5044`** と決まっています。特別な理由がない限り **既定値のまま変更しません** 。 |
| **サブアドレス / ドメイン** | 隣の検査ラインと合図が混ざらないようにする LXI ドメイン番号（`0`〜`255`） | 1 つのラインだけなら既定の **`0`** で問題ありません。複数ラインが混在する場合はラインごとに番号を分けます。 |
| **タイムアウト (ms)** | 待機タイムアウトの目安時間 | 既定の **`5000` ms（5 秒）** を基準に、必要に応じてコマンド引数で調整します。 |

### 通信の仕組み解説（LXI Event パケット構造と代表的なトラブル事例・対処法）
LXI Event Messaging では、以下の固定バイナリ形式のパケットが UDP / TCP（既定 UDP `224.0.23.159:5044`）で送受信されます。

```text
["LXI" 3B] + [Domain 1B (0〜255)] + [EventID 16B ("LAN0"〜"LAN7"等)] + [SeqNo 4B] + [Timestamp 8B] + [Flags 2B] + [DataLen 2B] + [任意Data]
```

* **事例①：`LxiEvent_Send` を送っても計測器が反応しない** ➔ 計測器側で「トリガソース ＝ LAN Event（例: `LAN0`）」が有効化されていない、または PC と計測器の **Domain 番号** が食い違っているケースがほとんどです。
* **事例②：ルータ越しの計測器へイベントが届かない** ➔ UDP マルチキャストは原則同じ LAN（同一サブネット）内のみに届きます。ルータ越しに送りたい場合は対象機器の IP アドレスを指定した UDP ユニキャストを使用してください。
* **事例③：`LxiEvent_Wait` が毎回タイムアウトする** ➔ 計測器が発信している `EventID` の名称（例: `LAN1` vs `MEAS_DONE`）を確認してください。任意イベントを受け取る場合は `EventID` に空文字 `""` を指定します（`"*"` は未対応）。

---

## 2. プロパティ設定画面：「LXI Event」タブの詳細

![図1: 「LXI Event」タブの構成イメージ](./images/term_properties_lxievent.svg)

メイン画面で **`LXI Event`** モードを選択しているときに表示されます。LXI 6 拡張共通の `UcLxiProperties` により構成されています。

| 項目名 | 設定値・範囲（既定値） | 詳しい意味と設定のポイント |
| :--- | :--- | :--- |
| **`ホスト / IP アドレス:`** | IPv4 / IPv6 アドレスまたはホスト名（既定 `224.0.23.159`） | LXI Event Messaging の標準マルチキャストアドレスまたは UDP ユニキャスト / TCP 接続先を指定します。 |
| **`ポート番号:`** | `1`〜`65535`（既定 `5044`） | LXI Event Messaging の標準 UDP / TCP ポート番号です。 |
| **`IP 優先モード:`** | `Auto`（既定） / `IPv4` / `IPv6` | ホスト名解決時のアドレスファミリ優先順を指定します。 |
| **`サブアドレス / ドメイン:`** | `0`〜`255`（既定 `0`） | 同一 LAN 内で複数ラインのイベントを分離するためのドメイン番号を指定します。 |
| **`タイムアウト (ms):`** | `100`〜`300000`（既定 `5000`） | イベント通信の既定タイムアウト時間です。 |
| **下部操作ボタン（3 種）** | **`[LAN 機器スキャン (mDNS)]`** / **`[接続テスト]`** / **`[Web UI を開く]`** | LAN 内の LXI 計測器を mDNS で自動検出・選択するスキャン機能、現在の接続設定での疎通確認、および計測器の Web UI（`http://<Host>/`）を既定ブラウザで開く機能を提供します。 |

---

## 3. TermEmulator 仮想スレーブ設定：`[LXI Event]` タブの詳細

![図2: LXI Event 仮想スレーブ専用設定タブ](./images/term_emulator_tab_lxievent.svg)

LXI 6 拡張共通の `UcLxiSlaveConfig` タブおよび `LxiEventSlaveSimulator` エンジンにより、仮想スレーブを構成します。

| 設定項目 | 既定値 | 説明 |
| :--- | :--- | :--- |
| **`模擬 *IDN? 応答:`** | `Monaca,LXI-Event-Node,SN0004,0.9.0` | `*IDN?` クエリに対して返す機器識別文字列です。 |
| **`既定 STB (0-255):`** | `16` | `*STB?` クエリに対して返すステータスバイト値（`0`〜`255`）です。 |
| **`サブアドレス / マルチキャスト:`** | `0` | ドメイン番号またはマルチキャスト表記です。 |
| **`基準応答遅延 (ms):`** | `5` | 応答ディレイ（`0`〜`10000` ms）です。 |
| **`IPv4 / IPv6 デュアルスタック待受を有効にする`** | ON（チェック済み） | IPv4 / IPv6 デュアルスタック待受の有効／無効を切り替えます。 |
| **`仮想 LXI アドバタイザを有効にする（mDNS / HTTP 識別）`** | OFF（未チェック） | 仮想 LXI 機器の mDNS 自動発見応答および HTTP 識別 XML（`/lxi/identification`・`/lxi/eventlog`・Web UI）配信を有効化します。 |
| **`アドバタイザ HTTP ポート:`** | `1`〜`65535`（既定 `80`） | 仮想 LXI アドバタイザが HTTP 識別 XML・Web UI を待ち受けるポート番号です。 |

* **既定 SCPI 応答命令（`LxiEventSlaveSimulator`）**: `*IDN?`, `*STB?`, `*OPC?`, `SYST:ERR?`, `MEAS:VOLT:DC?`, `*RST`, `*CLS`（未一致時は基本タブ「自動応答ルール」へ連携）。

---

## 4. マクロコマンド一覧（全 5 コマンド）

| コマンド名 | 構文概要 | 主な役割・用途 |
| :--- | :--- | :--- |
| **[LxiEvent_Open](./LxiEvent_Open.Md)** | `,SEQUENCE, [ステップ], LxiEvent_Open, "[MulticastOrIp(任意: 224.0.23.159)]", [Port(任意: 5044)], [Domain(任意: 0)], "[Transport(任意: UDP|TCP)]"` | 指定アドレス（`tcp://` 指定可）・ポート・ドメイン・トランスポート（UDP/TCP）でイベントソケットを開設 |
| **[LxiEvent_Close](./LxiEvent_Close.Md)** | `,SEQUENCE, [ステップ], LxiEvent_Close` | UDP / TCP イベントソケットをクローズし、マルチキャストグループから離脱 |
| **[LxiEvent_Send](./LxiEvent_Send.Md)** | `,SEQUENCE, [ステップ], LxiEvent_Send, "[EventID]", "[Data(任意)]", [Flags(任意: 0)], "[TimestampUtc(任意: ISO-8601/+ms)]"` | 指定 `EventID`（`LAN0`〜`LAN7` やカスタム名）、任意 UTF-8 データ、フラグ、および任意タイムスタンプ（ISO-8601 または `+ms`）を送出 |
| **[LxiEvent_Wait](./LxiEvent_Wait.Md)** | `,SEQUENCE, [ステップ], LxiEvent_Wait, "[EventID(空文字で任意)]", [TimeoutMs(任意: 5000)], "[DestKey(任意)]"` | 指定 `EventID` の受信を待機し、`EventID,Timestamp,SourceEndpoint,Data` 形式で格納（タイムアウト時は `"ERROR_TIMEOUT"`） |
| **[LxiEvent_GetLog](./LxiEvent_GetLog.Md)** | `,SEQUENCE, [ステップ], LxiEvent_GetLog, "[Host]", "[DestKey(任意)]", "[HTTP/HTTPS(任意)]"` | 指定ホストの `/lxi/eventlog` から LXI Event Log の生 XML 文字列を取得して格納 |
