# コマンドリファレンス：LxiMulti_Broadcast

👉 [← LxiMulti アドイン取扱説明書に戻る](./LxiMulti取扱説明書.Md)

## 概要

**LxiMulti_Broadcast** は、指定されたエイリアス一覧（または全登録セッション `"ALL"`）に該当する複数台の LXI 計測器に対して、同一コマンド（`*TRG`、`OUTP ON`、`OUTP OFF` 等）を `Task.WhenAll` で **一斉並列送信** するコマンドです。`LxiMultiManager.Shared.Broadcast(aliasList, cmd)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiMulti_Broadcast, "[AliasList]", "[CommandText]"
```

※ `AliasList` にはセミコロンまたはカンマ区切りのエイリアス一覧（例: `"PSU1;DMM1;OSC1"`）、あるいは全接続中セッション対象の `"ALL"`（空文字でも全対象）を指定します（※グループ名指定機能はありません）。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `AliasList` | 必須 | 送信対象とするセミコロン／カンマ区切りエイリアス一覧、または `"ALL"`（空文字時は全セッション対象）。 |
| 第 2 引数 | `CommandText` | 必須 | 対象全機器へ一斉送出するコマンド文字列（例: `"*TRG"`, `"OUTP OFF"`）。変数展開対応。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiMulti_Broadcast`, `Sqn_LxiMulti_Broadcast`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIMULTI_BCAST", "RES"
,PARAM, "RES", Work, "結果", "OK"
,SEQUENCE, 010, LxiMulti_Add, "DMM1", "LxiRaw", "192.168.1.51", 5025
,SEQUENCE, 020, LxiMulti_Add, "DMM2", "LxiRaw", "192.168.1.52", 5025
,SEQUENCE, 030, LxiMulti_OpenAll
; DMM1 と DMM2 へ *TRG を一斉並列送出
,SEQUENCE, 040, LxiMulti_Broadcast, "DMM1;DMM2", "*TRG"
,SEQUENCE, 050, LxiMulti_CloseAll
,SEQUENCE, 060, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: 対象全エイリアスのセッションがオープンされている状態。
* **実行後の状態**: 対象全機器へ並列にコマンドが送出され、全台の送信タスク完了後に次ステップへ進みます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiMulti_BroadcastCommand"
    participant Mgr as "LxiMultiManager.Shared"
    participant Devs as "対象複数 LXI 計測器"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiMulti") ＆ ValidateParamRange(2, 2)
    Cmd->>Mgr: Broadcast(aliasList, cmd) (Task.WhenAll)
    Mgr->>Devs: 対象全台へ同時 Write(cmd)
    alt 全台送信成功
        Mgr-->>Cmd: true
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 対象 0 台・一部送信失敗
        Mgr-->>Cmd: false (LastErrorMessage)
        Cmd->>Cmd: SetErrorAndHalt(-1, LastErrorMessage)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **対象 0 件ガード**: 指定エイリアスに一致する接続済みセッションが 0 台の場合は `SetErrorAndHalt(-1, "No target sessions found for broadcast.")` で停止します。
2. **部分失敗の安全停止**: 1 台でも未接続または送信失敗した場合は、全タスク完了後に `SetErrorAndHalt(-1, ...)` で停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiMultiCommands.cs` 内 `LxiMulti_BroadcastCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiMulti_Broadcast"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiMultiManager.RunUnitTest()` 側で、3 台オープン後の `Broadcast("ALL", "*TRG")` を検証しています。
