# コマンドリファレンス：LxiSync_AlignTimestamp

👉 [← LxiSync アドイン取扱説明書に戻る](./LxiSync取扱説明書.Md)

## 概要

**LxiSync_AlignTimestamp** は、単一のタイムスタンプ文字列（`<Seconds>.<Nanoseconds>` 形式、整数秒、または ISO-8601 形式）に対して指定されたナノ秒オフセット（正数・負数）を加算補正し、秒の繰り上がり・繰り下がりを正確に反映した `<Seconds>.<9桁ナノ秒>` 形式のタイムスタンプ文字列へ整列するコマンドです。`LxiSyncService.AlignTimestamp(tsSpec, offsetNs)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiSync_AlignTimestamp, "[TimestampSpec]", "[OffsetNs]", "[DestKey(任意)]"
```

※ 引数は 2〜3 個です。第 2 引数 `OffsetNs` は数値（必須）を指定します。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `TimestampSpec` | 必須 | 補正対象のタイムスタンプ文字列（`<sec>.<nsec>` 形式、整数 Unix 秒、または ISO-8601 文字列、例: `"1735689600.900000000"`, `"2026-01-01T00:00:00Z"`）。 |
| 第 2 引数 | `OffsetNs` | 必須 | 加算する時刻補正オフセット［ナノ秒］（浮動小数点数値、正負可。例: `250000000`＝+250 ms、`-250000000`＝-250 ms）。 |
| 第 3 引数 | `DestKey` | 任意 | 補正後のタイムスタンプ文字列（`"<sec>.<nnnnnnnnn>"` 形式）を格納する `PARAM` 変数キー名。省略時はワークバッファ（`RecData`）のみへ格納。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1・第 2 引数で `$PARAMキー$` による動的置換に対応します（第 3 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiSync_AlignTimestamp`, `Sqn_LxiSync_AlignTimestamp`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXISYNC_ALIGN", "ALIGNED"
,PARAM, "RAW_TS", Input, "元タイムスタンプ", "1735689600.900000000"
,PARAM, "ALIGNED", Work, "補正後タイムスタンプ", ""
; タイムスタンプへ +250,000,000 ns (+250 ms) を加算して整列（結果: 1735689601.150000000）
,SEQUENCE, 010, LxiSync_AlignTimestamp, "$RAW_TS$", 250000000, "ALIGNED"
,SEQUENCE, 020, Exit, "$ALIGNED$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `"RAW_TS"` に `"1735689600.900000000"` が入っている状態。
* **実行後の状態**: `+250,000,000 ns` 加算に伴う秒の繰り上がり処理が行われ、`"1735689601.150000000"` が `"ALIGNED"` およびワークバッファへ格納されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiSync_AlignTimestampCommand"
    participant Svc as "LxiSyncService"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiSync") ＆ ValidateParamRange(2, 3)
    Cmd->>Cmd: offsetNs 数値パース
    Cmd->>Svc: AlignTimestamp(tsSpec, offsetNs)
    Svc->>Svc: sec.nsec / ISO-8601 解析 ＆ ナノ秒加減算（桁上げ・桁下げ処理）
    alt 解析・補正成功
        Svc-->>Cmd: "<sec>.<nnnnnnnnn>"
        Cmd->>Cmd: StoreResult(destKey, aligned)
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 書式不正・数値不正
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiSync` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(2, 3)` 違反）時は停止します。
2. **書式・数値エラー停止**: `OffsetNs` が数値として解析できない場合、または `TimestampSpec` が `sec.nsec` / ISO-8601 のいずれでも解析できない場合は `SetErrorAndHalt(-1, ...)` で停止します。
3. **ナノ秒精度保持**: 秒部（`long`）とナノ秒部（`long`）を分離した整数演算により桁上げ・桁下げを正確に計算します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiSyncCommands.cs` 内 `LxiSync_AlignTimestampCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiSync_AlignTimestamp"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiSyncService.RunUnitTest()` 側で、`AlignTimestamp("1000.900000000", 250000000)` → `"1001.150000000"`、`AlignTimestamp("1000.100000000", -250000000)` → `"999.850000000"`、空文字入力時の `null` 返却を検証しています。
