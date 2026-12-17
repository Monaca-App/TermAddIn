# コマンドリファレンス：Modbus_SetChannel

## 概要

**Modbus_SetChannel** は、通信ポートのプロパティ画面（「Modbus RTU」タブ / 「Modbus TCP」タブ）で管理されている **32 点の登録チャネル（`CH01`〜`CH32`、または `ALL` 一括）** に対し、COM ポート名・シリアル通信条件・IP アドレス・TCP ポート番号・スレーブアドレス / Unit ID・各種タイムアウト・リトライ回数・制御信号（DTR/RTS/KeepAlive）をマクロシーケンスから設定・永続化するコマンドです。

> 💡 **補足** : 空文字（`""`）または省略した引数は既存のチャネル設定値をそのまま維持します。設定後はプロパティ画面へ即座に反映され、設定ファイルへも自動保存されます。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
; 1. Modbus RTU / ASCII 登録チャネル設定構文（2〜11 引数）
,SEQUENCE, [ステップキー], Modbus_SetChannel, "RTU", "<Channel>", "[ComPort]", "[CommProperty]", "[Handshake]", "[SlaveAddr]", "[ReadTimeoutMs]", "[WriteTimeoutMs]", "[RetryCount]", "[DtrEnable]", "[RtsEnable]"

; 2. Modbus TCP 登録チャネル設定構文（2〜10 引数）
,SEQUENCE, [ステップキー], Modbus_SetChannel, "TCP", "<Channel>", "[HostOrIp]", "[TcpPort]", "[UnitId]", "[ConnectTimeoutMs]", "[ReadTimeoutMs]", "[WriteTimeoutMs]", "[RetryCount]", "[KeepAlive]"
```

※ 本コマンドは最低 2 引数（`Mode` と `Channel`）の指定が必須です（2〜11 引数）。

### パラメータ（引数）一覧

#### RTU / ASCII モード指定時

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Mode` | **必須** | 伝送モード（`"RTU"` または `"ASCII"`）。 |
| 第 2 引数 | `Channel` | **必須** | 設定対象の登録チャネル（`"CH1"`〜`"CH32"` / `"1"`〜`"32"`、または全 32 点へ一括設定する `"ALL"`）。 |
| 第 3 引数 | `PortOrHost` | 任意 | COM ポート名（例: `"COM10"`）。省略時は現在値維持。 |
| 第 4 引数 | `CommPropertyOrPort` | 任意 | シリアル通信条件（例: `"9600,E,8,1"` またはボーレート単体 `"19200"`）。 |
| 第 5 引数 | `HandshakeOrUnitId` | 任意 | フロー制御（`"NONE"` / `"RTSCTS"` / `"XONXOFF"` / `"RTSXON"`）。 |
| 第 6 引数 | `SlaveOrConnectTimeout` | 任意 | スレーブアドレス（`1`〜`247`）。 |
| 第 7 引数 | `ReadTimeoutMs` | 任意 | 受信タイムアウト時間（ms、例: `3000`）。 |
| 第 8 引数 | `WriteTimeoutMs` | 任意 | 送信タイムアウト時間（ms、例: `3000`）。 |
| 第 9 引数 | `RetryCount` | 任意 | 通信リトライ回数（`0`〜`10`）。 |
| 第 10 引数 | `DtrOrKeepAlive` | 任意 | DTR 信号有効フラグ（`"true"` / `"false"` / `"1"` / `"0"` / `"ON"` / `"OFF"`）。 |
| 第 11 引数 | `RtsEnable` | 任意 | RTS 信号有効フラグ（`"true"` / `"false"` / `"1"` / `"0"` / `"ON"` / `"OFF"`）。 |

#### TCP モード指定時

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Mode` | **必須** | 伝送モード（`"TCP"` または `"SOCKET"`）。 |
| 第 2 引数 | `Channel` | **必須** | 設定対象の登録チャネル（`"CH1"`〜`"CH32"` / `"1"`〜`"32"`、または全 32 点へ一括設定する `"ALL"`）。 |
| 第 3 引数 | `PortOrHost` | 任意 | 接続先ホスト名または IP アドレス（例: `"127.0.0.1"`, `"192.168.0.10"`）。 |
| 第 4 引数 | `CommPropertyOrPort` | 任意 | TCP ポート番号（`1`〜`65535`、既定: `502`）。 |
| 第 5 引数 | `HandshakeOrUnitId` | 任意 | Modbus Unit ID（`0`〜`255`、既定: `1`）。 |
| 第 6 引数 | `SlaveOrConnectTimeout` | 任意 | 接続タイムアウト時間（ms、例: `3000`）。 |
| 第 7 引数 | `ReadTimeoutMs` | 任意 | 受信タイムアウト時間（ms、例: `3000`）。 |
| 第 8 引数 | `WriteTimeoutMs` | 任意 | 送信タイムアウト時間（ms、例: `3000`）。 |
| 第 9 引数 | `RetryCount` | 任意 | 通信リトライ回数（`0`〜`10`）。 |
| 第 10 引数 | `DtrOrKeepAlive` | 任意 | TCP KeepAlive 有効フラグ（`"true"` / `"false"` / `"1"` / `"0"` / `"ON"` / `"OFF"`）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）** : 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）** : 非適用。
* **共通コマンド指定（`@`）** : 非適用。
* **カンマのエスケープ** : `"9600,E,8,1"` のようにカンマを含む通信条件文字列は必ず `"..."` で囲んで指定します。
* **エイリアス（別名）** : `Analysis_ModBus_SetChannel`

---

## 💡 動作例（正しい構文での記述例）

```csv
COMMAND, "MB_CH_SETUP_AND_OPEN"
,PARAM, CHANNEL, List, "登録チャネル", "CH1", "CH2", "CH3", "ALL"
,PARAM, COM_PORT, Text, "COMポート", "COM10"
,PARAM, SLAVE_ID, Text, "スレーブ局番", "1"

; 1. RTU 登録チャネル CH1 へ COM10 / 9600,E,8,1 / NONE / Slave=1 / TO=3000ms を設定して保存
,SEQUENCE, 10, Modbus_SetChannel, "RTU", "$CHANNEL$", "$COM_PORT$", "9600,E,8,1", "NONE", "$SLAVE_ID$", 3000, 3000, 3, "true", "true"
; 2. 設定した登録チャネルを開いて通信開始
,SEQUENCE, 20, Modbus_Open, "RTU", "$CHANNEL$"
,SEQUENCE, 30, Exit
```

```csv
COMMAND, "MB_TCP_CH_SETUP"
; TCP 登録チャネル CH2 へ 192.168.0.20:502 / Unit=2 / TO=3000ms / KeepAlive=true を設定
,SEQUENCE, 10, Modbus_SetChannel, "TCP", "CH2", "192.168.0.20", 502, 2, 3000, 3000, 3000, 3, "true"
,SEQUENCE, 20, Modbus_Open, "TCP", "CH2"
,SEQUENCE, 30, Exit
```

---

## 🔗 関連コマンド

* [Modbus_Mode](./Modbus_Mode.Md) — 伝送プロトコルモード・一時通信条件設定
* [Modbus_Open](./Modbus_Open.Md) — 登録チャネルまたは直接指定での通信回線オープン
* [Modbus_Read](./Modbus_Read.Md) / [Modbus_Write](./Modbus_Write.Md) — レジスタ・コイル読出／書込
* [Modbus_Close](./Modbus_Close.Md) — 通信回線クローズ
