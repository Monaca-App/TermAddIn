# コマンドリファレンス：LxiHiSlip_Send

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_Send** は、接続中の LXI 計測器に対して SCPI コマンドまたは機器固有コマンド文字列を送信（応答待機なし）する送信系コマンドです。
共通基底クラス `LxiSendCommandBase`（`TermAnalysis.Lxi.Core`）を継承し、`LxiSessionRegistry.Shared` を介して同期チャネル上へ IVI-6.1 固定 16 バイトヘッダ（`"HS"` + MessageType=`DataEnd`）を付与してコマンド文字列を送信します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_Send, "[CommandText]", "[Alias(任意)]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `CommandText` | 必須 | 計測器へ送信するコマンド文字列（例: `"OUTP ON"`, `"VOLT 5.0"`, `"*TRG"`）。接続済みで空文字を指定した場合は終端記号のみを送信（未接続時はエラー停止）。変数展開（`$KEY$`）に対応します。 |
| 第 2 引数 | `Alias` | 任意 | 送信対象のセッションエイリアス名。省略時は現在のアクティブセッションを対象とします。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1・第 2 引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **カンマのエスケープ**: 送信文字列内にカンマ（例: `"SOUR:LIST:VOLT 1.0,2.0,3.0"`）が含まれる場合は、必ず `"..."` で囲んで記述します。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_Send`, `Sqn_LxiHiSlip_Send`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIHISLIP_SEND", "RESULT"
,PARAM, "TARGET_VOLT", Input, "設定電圧(V)", "5.0"
,PARAM, "RESULT", Work, "実行結果", "OK"
,SEQUENCE, 010, LxiHiSlip_Open, "192.168.0.10", 4880, "hislip0"
; 変数展開を用いて電圧設定および出力 ON コマンドを送信
,SEQUENCE, 020, LxiHiSlip_Send, "VOLT $TARGET_VOLT$"
,SEQUENCE, 030, LxiHiSlip_Send, "OUTP ON"
,SEQUENCE, 040, LxiHiSlip_Close
,SEQUENCE, 050, Exit, "$RESULT$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `"TARGET_VOLT"` に `"5.0"` が設定され、計測器セッションがオープンされている状態。
* **実行後の状態**: `"VOLT 5.0"` および `"OUTP ON"` が計測器へ送信され、応答待機を行わずに次ステップへ遷移します。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_SendCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 (HiSLIP 1.1 / 2.0)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiHiSlip") ＆ ValidateParamRange(1, 2) ＆ 変数展開
    Cmd->>Trans: Write(command) (Sync チャネル DataEnd 送信)
    Trans->>Dev: コマンド文字列送信
    alt 送信成功 (または IsSimulationMode == true)
        Trans-->>Cmd: 送信完了
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 未接続・送信エラー
        Trans-->>Cmd: 例外 / false
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証・引数検証**:
   - `LxiHiSlip` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(1, 2)` 違反）時はエラー停止します。なお、接続済み状態で第 1 引数に空文字を指定した場合は終端記号のみを送信して正常完了します。
2. **未接続ガード**:
   - セッション未接続（`!IsConnected` かつ `!IsSimulationMode`）のまま呼び出された場合は通信エラーとして安全停止します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiHiSlipCommands.cs` 内の `LxiHiSlip_SendCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiHiSlip_Send"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |