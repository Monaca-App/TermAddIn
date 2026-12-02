# コマンドリファレンス：LxiRaw_Close

👉 [← LxiRaw アドイン取扱説明書に戻る](./LxiRaw取扱説明書.Md)

## 概要

**LxiRaw_Close** は、現在接続中の **SCPI Raw Socket 通信セッション** を正常切断し、通信リソースを解放する通信制御系コマンドです。
共通基底クラス `LxiCloseCommandBase`（`TermAnalysis.Lxi.Core`）を継承し、`LxiSessionRegistry.Shared` を介してTCP ソケットを正常切断し、内部ストリームおよびバッファリソースを解放します。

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
| 第 1 引数 | `Alias` | 任意 | 切断対象のセッションエイリアス名（例: `"PSU1"`）。省略時は現在のアクティブセッションを切断し、`"ALL"` を指定すると共有レジストリ（`LxiSessionRegistry.Shared`）内の全 LXI セッションを一括切断します。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数（`Alias`）で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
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
* **実行後の状態**: `LxiSessionRegistry.Shared.Close(alias)` が実行され、セッションが切断・解放されます。未接続状態で呼び出された場合も例外を投げず安全に正常終了（冪等動作）します。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiRaw_CloseCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 (SCPI Raw Socket)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiRaw") ＆ ValidateParamRange(0, 1)
    Cmd->>Trans: Close(alias) (TCP FIN / ソケット破棄)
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

コマンド実装クラス（`LxiRawCommands.cs` 内の `LxiRaw_CloseCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiRaw_Close"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |