# コマンドリファレンス：LxiEvent_Wait

👉 [← LxiEvent アドイン取扱説明書に戻る](./LxiEvent取扱説明書.Md)

## 概要

**LxiEvent_Wait** は、LXI 計測器から UDP / TCP 経由で送出される指定 `EventID`（`LAN0`〜`LAN7` やカスタムイベント）の到着をタイムアウト付きで待機し、受信したイベント情報を変数へ格納する同期制御コマンドです。`LxiEventClient.Shared.WaitEvent(evId, timeoutMs)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiEvent_Wait, "[EventID]", "[TimeoutMs(任意)]", "[DestKey(任意)]"
```

※ 引数は 1〜3 個です（4 個以上を指定すると `ValidateParamRange(1, 3)` エラーになります）。タイムアウト時は変数へ `"ERROR_TIMEOUT"` を格納し、`IsCommandGo = false` となります。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `EventID` | 必須 | 待機対象の LXI イベント識別子（例: `"LAN1"`, `"MEAS_DONE"`、大文字小文字不問）。 **空文字 `""` を指定した場合のみ任意イベントを受信** します（`"*"` ワイルドカードは未対応）。 |
| 第 2 引数 | `TimeoutMs` | 任意 | イベント到着の最大待機時間［ミリ秒］（省略時は `5000`、内部下限 `100` ms）。 |
| 第 3 引数 | `DestKey` | 任意 | 受信イベント情報（`"<EventID>,<TimestampSeconds>.<TimestampNanoseconds:D9>,<SourceEndpoint>,<Data>"` 形式）を格納する `PARAM` 変数キー名。省略時はワークバッファ（`RecData`）のみへ格納。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1〜第 2 引数で `$PARAMキー$` による動的置換に対応します（第 3 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用（タイムアウト時のラベル分岐引数はありません）。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiEvent_Wait`, `Sqn_LxiEvent_Wait`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIEVENT_WAIT", "EVT_DATA"
,PARAM, "EVT_DATA", Work, "受信イベント", ""
,SEQUENCE, 010, LxiEvent_Open, "224.0.23.159", 5044, 0
,SEQUENCE, 020, LxiEvent_Send, "LAN0"
; LAN1 完了イベントを最大 10 秒待機し EVT_DATA へ格納
,SEQUENCE, 030, LxiEvent_Wait, "LAN1", 10000, "EVT_DATA"
,SEQUENCE, 040, LxiEvent_Close
,SEQUENCE, 050, Exit, "$EVT_DATA$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: UDP / TCP イベントリスナーまたは接続が稼働し、`"EVT_DATA"` が空文字の状態。
* **実行後の状態**: 対象 `EventID` を受信すると `"LAN1,1735689600.123456789,192.168.0.10:5044,OK"` の形式（`EventID,Timestamp,SourceEndpoint,Data`）で `"EVT_DATA"` およびワークバッファへ格納されます。タイムアウト時は `"ERROR_TIMEOUT"` が格納され、`IsCommandGo = false` となります。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiEvent_WaitCommand"
    participant Client as "LxiEventClient.Shared"
    participant Net as "LAN LXI 計測器 (UDP/TCP)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiEvent") ＆ ValidateParamRange(1, 3)
    Cmd->>Client: WaitEvent(evId, timeoutMs)
    alt 制限時間内に一致イベントを受信
        Net-->>Client: LXI Event パケット到着
        Client-->>Cmd: LxiEventPacket
        Cmd->>Cmd: "EventID,Sec.Nsec,SourceEndpoint,Data" を DestKey へ格納
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else タイムアウトまたは未オープン
        Client-->>Cmd: null
        Cmd->>Cmd: StoreResult(destKey, "ERROR_TIMEOUT")
        Cmd-->>Driver: タイムアウト終了 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiEvent` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(1, 3)` 違反）時は停止します。
2. **タイムアウト保護**: `TimeoutMs` 超過またはイベントソケット（UDP / TCP）未オープン時は `"ERROR_TIMEOUT"` を格納し、`IsCommandGo = false` で安全終了します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiEventCommands.cs` 内 `LxiEvent_WaitCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiEvent_Wait"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |
