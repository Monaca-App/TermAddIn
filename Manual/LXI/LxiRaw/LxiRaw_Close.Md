# コマンドリファレンス：LxiRaw_Close

👉 [← LxiRaw アドイン取扱説明書に戻る](./LxiRaw取扱説明書.Md)

## 概要

**LxiRaw_Close** は、現在接続中の **SCPI Raw Socket 通信セッション** を正常切断し、通信リソースを解放する通信制御系コマンドです。
有通基底クラス `LxiCloseCommandBase`（`TermAnalysis.Lxi.Core`）を継承し、`RawScpiTransportClient.Shared` を介して TCP ソケットを正常切断し、内部ストリームおよびバッファリソースを解放します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiRaw_Close, "[Alias: カレントセッション / ALL]"
```

### パラメータ（引数）一覧

引数は任意です（`ValidateParamRange(0, 1)`）。

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Alias` | 任意 | 切断対象のセッションエイリアス名（例: `"PSU1"`）。省略時は現在のアクティブセッションを切断し、`"ALL"` を指定すると拡拡張の全セッションを一括切断します。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数（`Alias`）で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **有通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiRaw_Close`, `Sqn_LxiRaw_Close`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIRAW_CLOSE", "VAL"
,PARAM, "VAL", Work, "測定値", ""
,SEQUENCE, 010, LxiRaw_Open, "192.168.0.10", 5025, 5000
,SEQUENCE, 020, LxiRaw_Query, "MEAS:VOLT?", "VAL", 5000
; 測定完了後にセッションを正常切断
,SEQUENCE, 030, LxiRaw_Close
,SEQUENCE, 040, Exit, "$VAL$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `LxiRaw_Open` により計測器とのセッションが確立されている状態。
* **実行後の状態**: `RawScpiTransportClient.Shared.Disconnect()` が実行され、セッションが切断・解放されます。未接続状態で呼び出された場合も例外を投げず安全に正常終了（冪等動作）します。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiRaw_CloseCommand"
    participant Trans as "RawScpiTransportClient.Shared"
    participant Dev as "LXI 計測器 (SCPI Raw Socket)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiRaw") ＆ ValidateParamRange(0, 1)
    Cmd->>Trans: Disconnect() (TCP FIN / ソケット破棄)
    Trans->>Dev: 切断通知 / クローズ処理
    Trans-->>Cmd: 切断完了
    Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証および引数ガード**:
   - `LxiRaw` ライセンス未認証時は `-100`、引数が 2 個以上指定された場合は `ValidateParamRange(0, 1)` 違反で安全停止します。
2. **冪等なリソース解放**:
   - すでに切断済みの状態やエラー分岐（`#NG_PROC#`）からの呼び出しでも二重解放エラーを起こさず安全に終了します。

---

## 🧪 ユニットテスト仕様

拡コマンドクラス（`LxiRaw_CloseCommand.cs`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test`
* **検証結果出力**: `_log.LogTest` へ出力。`finally` ブロックで `IsSimulationMode` を復元。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | `IsSimulationMode = true` でオープン後に引数なしで実行 | `!param.HasError`、`IsCommandGo == true`、`IsConnected == false` となる | 正常切断および接続状態フラグ更新の検証 |
| **2** | 異常系 | 余剰引数（`"PSU1"`, `"EXTRA"`）を 2 個指定して実行 | `ValidateParamRange(0, 1)` 違反で `HasError == true` かつ `!IsCommandGo` となる | 余剰引数拒否の検証 |