# コマンドリファレンス：LxiVxi11_Trigger

👉 [← LxiVxi11 アドイン取扱説明書に戻る](./LxiVxi11取扱説明書.Md)

## 概要

**LxiVxi11_Trigger** は、GPIB の Group Execute Trigger（GET）に相当する **プロトコルレベルの計測トリガ** を送出する制御系コマンドです。
`Vxi11TransportClient.Shared` を介して 帯域外 RPC `device_trigger` を送出し、GPIB の Group Execute Trigger（GET）相当のプロトコルレベル計測トリガを実行します。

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
    participant Trans as "Vxi11TransportClient.Shared"
    participant Dev as "LXI 計測器 / LAN-GPIB GW (VXI-11)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiVxi11") ＆ ValidateParamRange(0, 1)
    Cmd->>Trans: TriggerAsync() (RPC device_trigger)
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

本コマンドクラス（`LxiVxi11_TriggerCommand.cs`）の `RunUnitTest()` 検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test`
* **検証結果出力**: `_log.LogTest` へ出力。`finally` で `IsSimulationMode` を復元。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | `IsSimulationMode = true` 下で引数なしで実行 | `!param.HasError` かつ `IsCommandGo == true` となる | プロトコルトリガ送出の正常完了検証 |
| **2** | 異常系 | 余剰引数 2 個以上（例: `"ALIAS1"`, `"EXTRA"`）を指定して実行 | `ValidateParamRange(0, 1)` 違反で `HasError == true` かつ `!IsCommandGo` となる | 引数上限超過の拒否検証 |