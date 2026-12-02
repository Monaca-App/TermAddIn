# コマンドリファレンス：LxiHiSlip_Clear

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_Clear** は、接続中の LXI 計測器に対してデバイスクリアを実行し、計測器の入出力バッファ・実行中コマンド・エラー状態を初期化する制御系コマンドです。
共通基底クラス `LxiClearCommandBase`（`TermAnalysis.Lxi.Core`）を継承し、`LxiSessionRegistry.Shared` を介して非同期チャネル経由で `AsyncDeviceClear` を送出し、`DeviceClearComplete` / `DeviceClearAcknowledge` ハンドシェイクにより入出力バッファと未完了処理を即座にクリアします。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_Clear, "[Alias(任意)]"
```

### パラメータ（引数）一覧

本コマンドは引数を省略できます（`ValidateParamRange(0, 1)`）。

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Alias` | 任意 | デバイスクリア対象のセッションエイリアス名。省略時は現在のアクティブセッションを対象とします。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_Clear`, `Sqn_LxiHiSlip_Clear`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIHISLIP_CLEAR", "RES"
,PARAM, "RES", Work, "識別情報", ""
,SEQUENCE, 010, LxiHiSlip_Open, "192.168.0.10", 4880, "hislip0"
; 通信開始前に計測器の残留バッファ・エラー状態をクリア
,SEQUENCE, 020, LxiHiSlip_Clear
,SEQUENCE, 030, LxiHiSlip_Query, "*IDN?", "RES", 5000
,SEQUENCE, 040, LxiHiSlip_Close
,SEQUENCE, 050, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: セッションがオープンされ、前回測定の残留データやエラーキューが残っている可能性がある状態。
* **実行後の状態**: デバイスクリアが完了し、計測器の入出力バッファが初期化されたクリーンな状態で後続コマンドを実行できます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_ClearCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 (HiSLIP 1.1 / 2.0)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiHiSlip") ＆ ValidateParamRange(0, 1)
    Cmd->>Trans: DeviceClear() (Async チャネル AsyncDeviceClear)
    Trans->>Dev: デバイスクリア送出
    alt クリア成功 (または IsSimulationMode == true)
        Trans-->>Cmd: 完了
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 未接続・通信失敗
        Trans-->>Cmd: 例外
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証・引数ガード**:
   - `LxiHiSlip` 未認証時は `-100`、引数 2 個以上指定時は `ValidateParamRange(0, 1)` 違反で停止します。
2. **未接続・クリア失敗時の安全停止**:
   - セッション未接続またはタイムアウト時は `SetErrorAndHalt(-1, failMsg)` で停止します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiHiSlipCommands.cs` 内の `LxiHiSlip_ClearCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiHiSlip_Clear"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |