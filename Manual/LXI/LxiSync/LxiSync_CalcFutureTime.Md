# コマンドリファレンス：LxiSync_CalcFutureTime

👉 [← LxiSync アドイン取扱説明書に戻る](./LxiSync取扱説明書.Md)

## 概要

**LxiSync_CalcFutureTime** は、現在の UTC エポック時刻に指定されたオフセット［ミリ秒］を加算し、複数 LXI 計測器への時刻指定等に利用できる **未来時刻タイムスタンプ（`<Seconds>.<9桁Nanoseconds>` 形式）** を算出して変数へ格納する時刻計算コマンドです。`LxiSyncService.CalcFutureTime(offsetMs)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiSync_CalcFutureTime, "[OffsetMs]", "[DestKey(任意)]"
```

※ 引数は 1〜2 個です。算出したタイムスタンプ変数は SCPI 時刻トリガコマンドや `LxiSync_AlignTimestamp` 等へ `$変数名$` で渡せます。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `OffsetMs` | 必須 | 現在 UTC 時刻へ加算するオフセット時間［ミリ秒］（浮動小数点数値、例: `500`＝500 ms 後）。数値変換できない場合はエラー停止します。 |
| 第 2 引数 | `DestKey` | 任意 | 算出された未来タイムスタンプ（`"<UnixSeconds>.<9桁Nanoseconds>"` 形式）を格納する `PARAM` 変数キー名。省略時はワークバッファ（`RecData`）のみへ格納。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数で `$PARAMキー$` による動的置換に対応します（第 2 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiSync_CalcFutureTime`, `Sqn_LxiSync_CalcFutureTime`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXISYNC_FUTURE", "TRIG_TS"
,PARAM, "TRIG_TS", Work, "未来トリガ時刻", ""
; 現在 UTC 時刻 + 500ms の未来タイムスタンプを算出
,SEQUENCE, 010, LxiSync_CalcFutureTime, 500, "TRIG_TS"
; 算出した時刻文字列をデータペイロードとして LXI Event で通知する例
,SEQUENCE, 020, LxiEvent_Open, "224.0.23.159", 5044, 0
,SEQUENCE, 030, LxiEvent_Send, "LAN0", "TRIG_AT=$TRIG_TS$"
,SEQUENCE, 040, LxiEvent_Close
,SEQUENCE, 050, Exit, "$TRIG_TS$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `"TRIG_TS"` が空文字の状態。
* **実行後の状態**: 現在 UTC 時刻に `OffsetMs` を加算した `"<Seconds>.<9桁Nanoseconds>"` 文字列が `"TRIG_TS"` およびワークバッファへ格納されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiSync_CalcFutureTimeCommand"
    participant Svc as "LxiSyncService"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiSync") ＆ ValidateParamRange(1, 2)
    Cmd->>Cmd: offsetMs 数値パース
    alt 数値変換成功
        Cmd->>Svc: CalcFutureTime(offsetMs)
        Svc-->>Cmd: "<Seconds>.<nnnnnnnnn>"
        Cmd->>Cmd: StoreResult(destKey, ts)
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 数値変換失敗
        Cmd->>Cmd: SetErrorAndHalt(-1, "Invalid offsetMs parameter.")
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiSync` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(1, 2)` 違反）時は停止します。
2. **不正数値ガード**: `OffsetMs` が数値として解析できない場合は `SetErrorAndHalt(-1, "Invalid offsetMs parameter.")` で停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiSyncCommands.cs` 内 `LxiSync_CalcFutureTimeCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiSync_CalcFutureTime"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiSyncService.RunUnitTest()` 側で、`CalcFutureTime(500.0)` が `<sec>.<nsec>` 形式の非空文字列を返すことを検証しています。
