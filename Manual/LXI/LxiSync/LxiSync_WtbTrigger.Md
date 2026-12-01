# コマンドリファレンス：LxiSync_WtbTrigger

👉 [← LxiSync アドイン取扱説明書に戻る](./LxiSync取扱説明書.Md)

## 概要

**LxiSync_WtbTrigger** は、指定された LXI Wired Trigger Bus（WTB）チャネル（`LXI0`〜`LXI7`）に対してソフトウェアトリガを発火し、発火チャネル名と発火時刻（UTC 秒.ナノ秒）を記録・返却する同期トリガコマンドです。`LxiSyncService.Shared.TriggerWtb(channel, out ts)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiSync_WtbTrigger, "[Channel: LXI0〜LXI7]", "[DestKey(任意)]"
```

※ 引数は 1〜2 個です。第 1 引数は IP アドレスではなく WTB チャネル名（`LXI0`〜`LXI7`）を指定します。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Channel` | 必須 | 駆動対象の WTB チャネル名（`"LXI0"`〜`"LXI7"`、大文字小文字不問）。範囲外はエラー停止します。 |
| 第 2 引数 | `DestKey` | 任意 | トリガ発火結果（`"<CHANNEL>,<sec>.<nnnnnnnnn>"` 形式、例: `"LXI0,1735689600.123456789"`）を格納する `PARAM` 変数キー名。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数で `$PARAMキー$` による動的置換に対応します（第 2 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiSync_WtbTrigger`, `Sqn_LxiSync_WtbTrigger`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXISYNC_WTBTRIG", "TRIG_INFO"
,PARAM, "TRIG_INFO", Work, "発火時刻", ""
,SEQUENCE, 010, LxiSync_WtbConfig, "LXI0", "DRIVE", "RISING"
; WTB チャネル LXI0 へトリガを発火し、発火時刻を取得
,SEQUENCE, 020, LxiSync_WtbTrigger, "LXI0", "TRIG_INFO"
,SEQUENCE, 030, Exit, "$TRIG_INFO$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: WTB チャネル `LXI0` が構成されている状態。
* **実行後の状態**: 指定チャネルのトリガ発火カウントおよび最終発火時刻が更新され、`"LXI0,<sec>.<nnnnnnnnn>"` が `"TRIG_INFO"` およびワークバッファへ格納されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiSync_WtbTriggerCommand"
    participant Svc as "LxiSyncService.Shared"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiSync") ＆ ValidateParamRange(1, 2)
    Cmd->>Svc: TriggerWtb(channel, out ts)
    alt 有効なチャネル (LXI0〜LXI7)
        Svc-->>Cmd: true (ts)
        Cmd->>Cmd: StoreResult(destKey, "CHANNEL,ts")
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

1. **ライセンス・引数範囲ガード**: `LxiSync` 未認証時は `-100`、引数不足・超過時は `ValidateParamRange(1, 2)` で停止します。
2. **チャネル範囲検証**: `LXI0`〜`LXI7` 以外のチャネル指定時は `SetErrorAndHalt(-1, ...)` で停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiSyncCommands.cs` 内 `LxiSync_WtbTriggerCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiSync_WtbTrigger"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiSyncService.RunUnitTest()` 側で、`TriggerWtb("LXI0", out trigTs)` の発火成功およびタイムスタンプ生成を検証しています。
