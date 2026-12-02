# コマンドリファレンス：LxiVxi11_Trigger

👉 [← LxiVxi11 アドイン取扱説明書に戻る](./LxiVxi11取扱説明書.Md)

## 概要

**LxiVxi11_Trigger** は、GPIB の Group Execute Trigger（GET）に相当する **プロトコルレベルの計測トリガ** を送出する制御系コマンドです。
`LxiSessionRegistry.Shared` を介して帯域外 RPC `device_trigger` を送出し、GPIB の Group Execute Trigger（GET）相当のプロトコルレベル計測トリガを実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiVxi11_Trigger, "[Alias(任意)]"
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
* **エイリアス（別名）**: `Analysis_LxiVxi11_Trigger`, `Sqn_LxiVxi11_Trigger`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIVXI11_TRIG", "VAL"
,PARAM, "VAL", Work, "トリガ測定値", ""
,SEQUENCE, 010, LxiVxi11_Open, "192.168.0.10", "inst0", 5000
,SEQUENCE, 020, LxiVxi11_Send, "TRIG:SOUR BUS"
,SEQUENCE, 030, LxiVxi11_Send, "INIT"
; プロトコルレベルの計測トリガを送出
,SEQUENCE, 040, LxiVxi11_Trigger
,SEQUENCE, 050, LxiVxi11_Query, "FETC?", "VAL", 5000
,SEQUENCE, 060, LxiVxi11_Close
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
    participant Cmd as "LxiVxi11_TriggerCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 / LAN-GPIB GW (VXI-11)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiVxi11") ＆ ValidateParamRange(0, 1)
    Cmd->>Trans: Trigger() (RPC device_trigger)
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
   - `LxiVxi11` 未認証時は `-100`、引数 2 個以上指定時は `ValidateParamRange(0, 1)` 違反で停止します。
2. **未接続・通信エラー時の安全停止**:
   - セッション未接続または送信失敗時は `SetErrorAndHalt(-1, failMsg)` で停止します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiVxi11Commands.cs` 内の `LxiVxi11_TriggerCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiVxi11_Trigger"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |