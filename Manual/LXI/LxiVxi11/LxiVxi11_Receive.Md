# コマンドリファレンス：LxiVxi11_Receive

👉 [← LxiVxi11 アドイン取扱説明書に戻る](./LxiVxi11取扱説明書.Md)

## 概要

**LxiVxi11_Receive** は、コマンド送信を伴わず計測器から 1 メッセージを単独受信し、結果セル・共通受信ワークバッファ（`Set_Data` 連携対象）・指定変数へ格納する受信系コマンドです。
共通基底クラス `LxiReceiveCommandBase`（`TermAnalysis.Lxi.Core`）を継承し、`LxiSessionRegistry.Shared` を介してONC RPC `device_read` を発行し、END フラグ（`0x04`）または終端文字を受信するまでチャンクを結合して 1 メッセージを取得します。非 SCPI 計測器（例: `gpib0,22` 経由の `3458A`）の単独読取にも対応します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiVxi11_Receive, "[DestKey(任意)]", "[TimeoutMs(任意)]", "[Alias(任意)]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `DestKey` | 任意 | 受信文字列を格納する `PARAM` 変数キー名。省略時は結果セルおよび共通受信ワークバッファのみへ格納されます。 |
| 第 2 引数 | `TimeoutMs` | 任意 | 今回の受信のみに適用するタイムアウト時間［ミリ秒］（`100`〜`300000`）。省略時は現在のモード設定値が適用されます。 |
| 第 3 引数 | `Alias` | 任意 | 受信対象のセッションエイリアス名。省略時は現在のアクティブセッションを対象とします。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数（第 1〜第 3 引数）で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiVxi11_Receive`, `Sqn_LxiVxi11_Receive`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIVXI11_RECV", "MEAS_VAL"
,PARAM, "MEAS_VAL", Work, "単独受信値", ""
,SEQUENCE, 010, LxiVxi11_Open, "192.168.0.10", "inst0", 5000
; トリガ送出後に計測器から送られてくる測定結果を単独受信
,SEQUENCE, 020, LxiVxi11_Send, "TRIG SGL"
,SEQUENCE, 030, LxiVxi11_Receive, "MEAS_VAL", 10000
,SEQUENCE, 040, LxiVxi11_Close
,SEQUENCE, 050, Exit, "$MEAS_VAL$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `"MEAS_VAL"` が空文字で、計測器から応答データが送出される待機状態。
* **実行後の状態**: 受信文字列（末尾の CR/LF は正規化除去）が結果セル・共通受信ワークバッファおよび `"MEAS_VAL"` へ格納され、後続の `Set_Data` や `Judge` からそのまま参照可能となります。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiVxi11_ReceiveCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 / LAN-GPIB GW (VXI-11)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiVxi11") ＆ ValidateParamRange(0, 3)
    Cmd->>Trans: ReadString(timeoutMs) (RPC device_read / END 終端まで結合)
    Dev-->>Trans: 応答メッセージ送信
    alt 受信成功 (または IsSimulationMode == true)
        Trans-->>Cmd: 受信文字列
        Cmd->>Cmd: 結果セル ＆ 共通ワークバッファ ＆ DestKey へ格納
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 未接続 (セッション未確立)
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    else タイムアウト・受信エラー
        Trans-->>Cmd: null / TimeoutException / IOException
        Cmd->>Cmd: StoreResult(destKey, "ERROR_TIMEOUT") & IsCommandGo = false
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証および引数範囲ガード**:
   - `LxiVxi11` 未認証時は `-100`、引数 4 個以上は `ValidateParamRange(0, 3)` 違反で停止します。
2. **タイムアウト安全停止**:
   - 指定時間内に応答終端が得られない場合は `"ERROR_TIMEOUT"` を格納し `IsCommandGo = false` で返却し、ハングアップを防止します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiVxi11Commands.cs` 内の `LxiVxi11_ReceiveCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiVxi11_Receive"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |