# コマンドリファレンス：LxiMulti_ParallelQuery

👉 [← LxiMulti アドイン取扱説明書に戻る](./LxiMulti取扱説明書.Md)

## 概要

**LxiMulti_ParallelQuery** は、指定された複数台の LXI 計測器に対して `Task.WhenAll` による **同時並列クエリ** を発行し、全台の応答を一括回収して指定順序通りに結合・変数格納（および Excel 隣接セル範囲への展開対応）を行う高速並列測定コマンドです。`LxiMultiSessionManager.Shared.ParallelQueryAsync()` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiMulti_ParallelQuery, "[AliasList]", "[QueryText]", "[DestKey(任意)]", "[TimeoutMs(任意)]"
```

※ 返却結果は指定した `AliasList` の記述順を維持した `エイリアス=応答` のセミコロン区切り（例: `"DMM1=5.001;DMM2=4.998;OSC1=12.03"`、異常時は `DMM2=ERROR_TIMEOUT` 等）で格納されるため、並列実行しても結果列の順序は常に決定的です。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `AliasList` | 必須 | 並列クエリ対象のエイリアス一覧（セミコロン区切り、例: `"DMM1;DMM2;OSC1"`）または `"ALL"`。 |
| 第 2 引数 | `QueryText` | 必須 | 各機器へ同時送信するクエリ文字列（例: `"FETC?"`, `"MEAS:VOLT?"`）。変数展開対応。 |
| 第 3 引数 | `DestKey` | 任意 | 全台の応答を指定順に結合した文字列を格納する `PARAM` 変数キー名（省略時は結果セルおよび共通受信ワークバッファのみへ格納。`TermAddIn` 実行時は結果セル範囲へ横展開可能）。 |
| 第 4 引数 | `TimeoutMs` | 任意 | 応答待機タイムアウト時間［ミリ秒］（省略時は `0` として各クライアント既定値を使用）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiMulti_ParallelQuery`, `Sqn_LxiMulti_ParallelQuery`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIMULTI_PQUERY", "ALL_VOLTS"
,PARAM, "ALL_VOLTS", Work, "全台並列測定結果", ""
,SEQUENCE, 010, LxiMulti_Add, "DMM1", "LxiRaw", "192.168.0.11", 5025
,SEQUENCE, 020, LxiMulti_Add, "DMM2", "LxiRaw", "192.168.0.12", 5025
,SEQUENCE, 030, LxiMulti_OpenAll
,SEQUENCE, 040, LxiMulti_Broadcast, "DMM1;DMM2", "*TRG"
; DMM1・DMM2 から同時並列で測定値を回収し ALL_VOLTS へ格納
,SEQUENCE, 050, LxiMulti_ParallelQuery, "DMM1;DMM2", "FETC?", "ALL_VOLTS"
,SEQUENCE, 060, LxiMulti_CloseAll
,SEQUENCE, 070, Exit, "$ALL_VOLTS$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: 対象全エイリアスがオープンされ、`"ALL_VOLTS"` が空文字の状態。
* **実行後の状態**: 全機器へのクエリが並列完了し、指定エイリアス順に並んだ応答一覧が `"ALL_VOLTS"`、結果セル、共通受信ワークバッファへ格納されます。直列実行と比較して測定タクトタイムを大幅に短縮できます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiMulti_ParallelQueryCommand"
    participant Mgr as "LxiMultiSessionManager.Shared"
    participant Devs as "対象複数 LXI 計測器"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiMulti") ＆ ValidateParamRange(2, 4)
    Cmd->>Mgr: ParallelQuery(aliasList, queryText, timeoutMs, out allOk)
    Mgr->>Devs: 全対象へ同時 Query(queryText, timeoutMs)
    Devs-->>Mgr: 各機器の応答 (非同期到着)
    Mgr->>Mgr: 指定 AliasList 順に結果を整列・結合
    alt 全台取得成功 (または IsSimulationMode == true)
        Mgr-->>Cmd: 結合応答文字列 (allOk = true)
        Cmd->>Cmd: DestKey ＆ 結果セル ＆ ワークバッファへ格納
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 一部タイムアウト・通信失敗
        Mgr-->>Cmd: 結合応答文字列 (allOk = false)
        Cmd->>Cmd: DestKey ＆ 結果セルへ格納 (IsCommandGo = false)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiMulti` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(2, 4)` 違反）時は停止します。
2. **決定的順序保証と部分失敗の検出**: 非同期応答の到着順序に依存せず引数 `AliasList` の記述順で結果を結合し、1 台でもタイムアウトまたは通信エラーが発生した場合は `IsCommandGo = false` として安全停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiMulti_ParallelQueryCommand.cs`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。`finally` で `IsSimulationMode` 復元および登録クリア。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | `IsSimulationMode = true` で 2 台オープン後、`"DMM1;DMM2"`, `"FETC?"`, `"ALL_VOLTS"` を実行 | `!HasError`、`IsCommandGo == true`、`ALL_VOLTS` に 2 台分の応答が指定順で格納される | 同時並列クエリおよび順序保証の検証 |
| **2** | 異常系 | 引数 1 個以下または 5 個以上を指定して実行 | `ValidateParamRange(2, 4)` 違反で `HasError == true` かつ `!IsCommandGo` となる | 引数範囲違反の拒否検証 |