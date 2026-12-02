# コマンドリファレンス：LxiHiSlip_Trigger

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_Trigger** は、GPIB の Group Execute Trigger（GET）に相当する **プロトコルレベルの計測トリガ** を送出する制御系コマンドです。
`LxiSessionRegistry.Shared` を介して同期チャネルへ HiSLIP `Trigger` メッセージ（MessageType=`Trigger`）を送出し、プロトコルレベルの計測トリガを実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_Trigger, "[Alias(任意)]"
```

### パラメータ（引数）一覧

本コマンドは引数を省略できます（`ValidateParamRange(0, 1)`）。

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Alias` | 任意 | トリガ送出対象のセッションエイリアス名。省略時は現在のアクティブセッションを対象とします。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_Trigger`, `Sqn_LxiHiSlip_Trigger`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIHISLIP_TRIG", "VAL"
,PARAM, "VAL", Work, "トリガ測定値", ""
,SEQUENCE, 010, LxiHiSlip_Open, "192.168.0.10", 4880, "hislip0"
,SEQUENCE, 020, LxiHiSlip_Send, "TRIG:SOUR BUS"
,SEQUENCE, 030, LxiHiSlip_Send, "INIT"
; プロトコルレベルの計測トリガを送出
,SEQUENCE, 040, LxiHiSlip_Trigger
,SEQUENCE, 050, LxiHiSlip_Query, "FETC?", "VAL", 5000
,SEQUENCE, 060, LxiHiSlip_Close
,SEQUENCE, 070, Exit, "$VAL$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: 計測器がバストリガ待機状態（`TRIG:SOUR BUS` + `INIT`）にある状態。
* **実行後の状態**: トリガが発火して測定が開始され、続く `FETC?` で測定結果を取得できます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_TriggerCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 (HiSLIP 1.1 / 2.0)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiHiSlip") ＆ ValidateParamRange(0, 1)
    Cmd->>Trans: Trigger() (HiSLIP Trigger メッセージ送出)
    Trans->>Dev: プロトコルトリガ送出
    alt 送出成功 (または IsSimulationMode == true)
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
2. **未接続・通信エラー時の安全停止**:
   - セッション未接続または送信失敗時は `SetErrorAndHalt(-1, failMsg)` で停止します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiHiSlipCommands.cs` 内の `LxiHiSlip_TriggerCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiHiSlip_Trigger"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |