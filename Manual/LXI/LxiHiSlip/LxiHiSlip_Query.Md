# コマンドリファレンス：LxiHiSlip_Query

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_Query** は、接続中の LXI 計測器へ問い合わせコマンド（`*IDN?`, `MEAS:VOLT?`, `SYST:ERR?` 等）を送信し、直後の応答メッセージを一括受信して結果セル・共通受信ワークバッファ・指定変数へ格納する送受信系コマンドです。
共通基底クラス `LxiQueryCommandBase`（`TermAnalysis.Lxi.Core`）を継承し、`LxiSessionRegistry.Shared` を介して同期チャネル経由で `DataEnd` 送信と応答フレーム受信を一括実行し、結果セル・共通受信ワークバッファ・指定変数へ格納します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_Query, "[CommandText]", "[DestKey(任意)]", "[TimeoutMs(任意)]", "[Alias(任意)]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `CommandText` | 必須 | 計測器へ送信するクエリ文字列（例: `"*IDN?"`, `"MEAS:VOLT:DC?"`）。変数展開（`$KEY$`）対応。 |
| 第 2 引数 | `DestKey` | 任意 | 応答文字列を格納する `PARAM` 変数キー名。省略時は結果セルおよび共通受信ワークバッファのみへ格納。 |
| 第 3 引数 | `TimeoutMs` | 任意 | 応答待機タイムアウト時間［ミリ秒］（`100`〜`300000`）。省略時は現在のモード設定値を使用。 |
| 第 4 引数 | `Alias` | 任意 | 問い合わせ対象のセッションエイリアス名。省略時は現在のアクティブセッションを対象とします。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **カンマのエスケープ**: クエリ文字列にカンマが含まれる場合は `"..."` で囲んで記述します。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_Query`, `Sqn_LxiHiSlip_Query`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIHISLIP_QUERY", "VOLT_VAL"
,PARAM, "VOLT_VAL", Work, "DC電圧測定値", ""
,SEQUENCE, 010, LxiHiSlip_Open, "192.168.0.10", 4880, "hislip0"
; DC 電圧測定クエリを実行し VOLT_VAL へ格納
,SEQUENCE, 020, LxiHiSlip_Query, "MEAS:VOLT:DC?", "VOLT_VAL", 5000
; 測定値が 4.9V 以上か判定
,SEQUENCE, 030, Judge, "GE", "$VOLT_VAL$", "4.9", "#NG_PROC#"
,SEQUENCE, 040, LxiHiSlip_Close
,SEQUENCE, 050, Exit, "$VOLT_VAL$", 0
,SEQUENCE, #NG_PROC#, LxiHiSlip_Close
,SEQUENCE, 070, Exit, "NG:$VOLT_VAL$", -1
```

### 実行時の挙動・変数変化

* **実行前の状態**: セッションがオープンされ、`"VOLT_VAL"` が空文字の状態。
* **実行後の状態**: `"MEAS:VOLT:DC?"` に対する計測器応答が `"VOLT_VAL"`、結果セル、共通受信ワークバッファへ格納され、次ステップの `Judge` で良否判定されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_QueryCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 (HiSLIP 1.1 / 2.0)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiHiSlip") ＆ ValidateParamRange(1, 4) ＆ 変数展開
    Cmd->>Trans: Query(command, timeoutMs) (DataEnd 送信 ➔ Data/DataEnd 受信)
    Trans->>Dev: クエリ文字列送信
    Dev-->>Trans: 応答メッセージ返却
    alt 送受信成功 (または IsSimulationMode == true)
        Trans-->>Cmd: 応答文字列
        Cmd->>Cmd: 結果セル ＆ 共通ワークバッファ ＆ DestKey へ格納
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 未接続 (セッション未確立)
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    else タイムアウト・通信エラー
        Trans-->>Cmd: null / 例外
        Cmd->>Cmd: StoreResult(destKey, "ERROR_TIMEOUT") & IsCommandGo = false
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証および引数範囲ガード**:
   - `LxiHiSlip` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(1, 4)` 違反）時は `SetErrorAndHalt` で停止します。
2. **アトミックな送受信排他制御**:
   - 送信（`Write`）と応答受信（`ReadString`）を連続実行し、並行呼び出しによる応答混信を防止します。タイムアウト時は格納先へ `"ERROR_TIMEOUT"` を記録し、シーケンスを安全停止します（`IsCommandGo = false`）。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiHiSlipCommands.cs` 内の `LxiHiSlip_QueryCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiHiSlip_Query"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |