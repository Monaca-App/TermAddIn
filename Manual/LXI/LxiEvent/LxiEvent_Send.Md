# コマンドリファレンス：LxiEvent_Send

👉 [← LxiEvent アドイン取扱説明書に戻る](./LxiEvent取扱説明書.Md)

## 概要

**LxiEvent_Send** は、LXI Event Messaging 規格のバイナリパケット（マジック `"LXI"` 3B ＋ Domain 1B ＋ EventID 16B ＋ SequenceNumber 4B ＋ TimestampSeconds 4B ＋ TimestampNanoseconds 4B ＋ Flags 2B ＋ DataLength 2B ＋ 任意データ）を構築し、オープン済みの UDP / TCP ソケット経由で送出するイベント送信コマンドです。`LxiEventClient.Shared.SendEvent(evId, data, flags, scheduledUtc)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiEvent_Send, "[EventID]", "[Data(任意)]", "[Flags(任意)]", "[TimestampUtc(任意)]"
```

※ 第 4 引数を省略した場合は送信時の UTC 現在時刻が自動付与されます。未来時刻スケジュール送出を行う場合は ISO-8601 UTC 日時（例: `"2026-12-09T12:00:00Z"`）または相対ミリ秒オフセット（例: `"+500"` / `"+1000ms"`）を指定できます。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `EventID` | 必須 | 送出する LXI イベント識別子（最大 16 バイト ASCII。例: `"LAN0"`〜`"LAN7"`、`"TRIG_START"`。16 バイト超過時は先頭 16 バイトを切り出し）。 |
| 第 2 引数 | `Data` | 任意 | イベントパケットのデータフィールドへ添付する任意 UTF-8 文字列。省略時は空文字（データ長 0）。 |
| 第 3 引数 | `Flags` | 任意 | 16 ビット符号なし整数（`ushort`: `0`〜`65535`）のイベントフラグ値。省略時または非数値時は `0`。 |
| 第 4 引数 | `TimestampUtc` | 任意 | 未来タイムスタンプ指定（ISO-8601 UTC 文字列、または `"+500"` / `"+1000ms"` 等の相対ミリ秒オフセット）。省略時は送信時 UTC 現在時刻を自動付与。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiEvent_Send`, `Sqn_LxiEvent_Send`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIEVENT_SEND", "RES"
,PARAM, "PAYLOAD", Work, "付加データ", "CH1_START"
,PARAM, "RES", Work, "結果", "OK"
,SEQUENCE, 010, LxiEvent_Open, "224.0.23.159", 5044, 0
; LAN0 イベントを付加データおよびフラグ 1 付きで送出
,SEQUENCE, 020, LxiEvent_Send, "LAN0", "$PAYLOAD$", 1
,SEQUENCE, 030, LxiEvent_Close
,SEQUENCE, 040, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `LxiEvent_Open` で UDP または TCP ソケットが開設され、送信先アドレス・ポート・ドメインが設定されている状態。
* **実行後の状態**: シーケンス番号とタイムスタンプ（第 4 引数 `TimestampUtc` に ISO-8601 時刻または `+ms` オフセットを指定した場合はその値、省略時は送信時の UTC 時刻）が設定された LXI Event パケットが UDP または TCP で送出され、ターミナルログへ `S:<EventID> <Data>` が記録されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiEvent_SendCommand"
    participant Client as "LxiEventClient.Shared"
    participant Net as "LAN LXI 計測器群 (UDP/TCP)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiEvent") ＆ ValidateParamRange(1, 4)
    Cmd->>Client: SendEvent(evId, data, flags, timestampUtc)
    alt ソケットがオープン済み (UDP / TCP)
        Client->>Client: LXI バイナリパケット構築 (Magic="LXI", Domain, EventID, Seq, TimestampUtc, Flags, Data)
        Client->>Net: UDP / TCP パケット送出
        Client-->>Cmd: true
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else ソケット未オープン
        Client-->>Cmd: false
        Cmd->>Cmd: SetErrorAndHalt(-1, "LXI Event socket is not open.")
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数範囲ガード**: `LxiEvent` 未認証時は `-100`、引数不足・超過時は `ValidateParamRange(1, 4)` で停止します。
2. **未オープン検知**: `LxiEvent_Open` 実行前に呼び出した場合は `SetErrorAndHalt(-1, "LXI Event socket is not open.")` で停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiEventCommands.cs` 内 `LxiEvent_SendCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiEvent_Send"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |
