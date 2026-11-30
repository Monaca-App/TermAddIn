# コマンドリファレンス：LxiSync_WtbConfig

👉 [← LxiSync アドイン取扱説明書に戻る](./LxiSync取扱説明書.Md)

## 概要

**LxiSync_WtbConfig** は、LXI Wired Trigger Bus（WTB）の 8 チャネル（`LXI0`〜`LXI7`）について、動作モードおよび極性を構成するコマンドです。`LxiSyncService.Shared.ConfigureWtb(channel, mode, polarity, out cfg)` を実行し、更新されたチャネル構成を `LxiSyncService` 内で管理します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiSync_WtbConfig, "[Channel: LXI0〜LXI7]", "[Mode]", "[Polarity(任意)]", "[DestKey(任意)]"
```

※ 引数は 2〜4 個です。第 1 引数は IP アドレスではなく WTB チャネル名（`LXI0`〜`LXI7`）を指定します。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Channel` | 必須 | 対象 WTB チャネル名（`"LXI0"`〜`"LXI7"`、大文字小文字不問）。範囲外はエラー停止します。 |
| 第 2 引数 | `Mode` | 必須 | 動作モード（`"DRIVE"` / `"RECEIVE"` / `"WIREOR"` / `"DISABLED"`、大文字小文字不問。空文字時は `"DRIVE"`）。 |
| 第 3 引数 | `Polarity` | 任意 | トリガ極性（`"RISING"` / `"FALLING"` / `"BOTH"`、大文字小文字不問。省略時・空文字時は `"RISING"`）。 |
| 第 4 引数 | `DestKey` | 任意 | 構成結果文字列（`"<Channel>,<Mode>,<Polarity>"` 形式、例: `"LXI0,DRIVE,RISING"`）を格納する `PARAM` 変数キー名。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1〜第 3 引数で `$PARAMキー$` による動的置換に対応します（第 4 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiSync_WtbConfig`, `Sqn_LxiSync_WtbConfig`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXISYNC_WTBCFG", "RES"
,PARAM, "RES", Work, "設定結果", ""
; WTB チャネル LXI0 を DRIVE モード・RISING 極性に構成
,SEQUENCE, 010, LxiSync_WtbConfig, "LXI0", "DRIVE", "RISING", "RES"
,SEQUENCE, 020, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: WTB チャネル `LXI0` が既定（`DISABLED` / `RISING`）状態。
* **実行後の状態**: `LxiSyncService.Shared` の `LXI0` 構成が `DRIVE,RISING` へ更新され、`"LXI0,DRIVE,RISING"` が `"RES"` およびワークバッファへ格納されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiSync_WtbConfigCommand"
    participant Svc as "LxiSyncService.Shared"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiSync") ＆ ValidateParamRange(2, 4)
    Cmd->>Svc: ConfigureWtb(channel, mode, polarity, out cfg)
    alt 有効なチャネル (LXI0〜LXI7)
        Svc-->>Cmd: true (cfg)
        Cmd->>Cmd: StoreResult(destKey, "Channel,Mode,Polarity")
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 範囲外チャネル
        Svc-->>Cmd: false
        Cmd->>Cmd: SetErrorAndHalt(-1, "Invalid WTB channel...")
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数範囲ガード**: `LxiSync` 未認証時は `-100`、引数不足・超過時は `ValidateParamRange(2, 4)` で停止します。
2. **チャネル範囲検証**: `LXI0`〜`LXI7` 以外のチャネル名（例: `LXI8`, `LXI9`）が指定された場合は `SetErrorAndHalt(-1, ...)` で拒否します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiSyncCommands.cs` 内 `LxiSync_WtbConfigCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiSync_WtbConfig"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiSyncService.RunUnitTest()` 側で、`ConfigureWtb("LXI0", "DRIVE", "RISING", ...)` の成功および `ConfigureWtb("LXI9", ...)` の拒否を検証しています。
