# コマンドリファレンス：LxiMulti_Query

👉 [← LxiMulti アドイン取扱説明書に戻る](./LxiMulti取扱説明書.Md)

## 概要

**LxiMulti_Query** は、指定した単一エイリアスの LXI 計測器へ問い合わせコマンドを送信し、応答文字列を取得して結果セル・共通受信ワークバッファ・指定変数へ格納する個別送受信コマンドです。`LxiMultiManager.Shared.Query(alias, command, timeoutMs)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiMulti_Query, "[Alias]", "[CommandText]", "[DestKey(任意)]", "[TimeoutMs(任意)]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Alias` | 必須 | 問い合わせ先計測器のエイリアス名（例: `"DMM1"`）。 |
| 第 2 引数 | `CommandText` | 必須 | 送信するクエリ文字列（例: `"MEAS:VOLT:DC?"`）。変数展開対応。 |
| 第 3 引数 | `DestKey` | 任意 | 応答文字列を格納する `PARAM` 変数キー名。省略時は結果セルおよび共通受信ワークバッファのみへ格納。 |
| 第 4 引数 | `TimeoutMs` | 任意 | 応答待機タイムアウト時間［ミリ秒］（省略時は `0` としてクライアント既定値を使用）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiMulti_Query`, `Sqn_LxiMulti_Query`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIMULTI_QUERY", "V_OUT"
,PARAM, "V_OUT", Work, "DMM1電圧値", ""
,SEQUENCE, 010, LxiMulti_Add, "DMM1", "LxiVxi11", "192.168.0.11", 111, "inst0"
,SEQUENCE, 020, LxiMulti_OpenAll
; DMM1 から電圧値を個別取得
,SEQUENCE, 030, LxiMulti_Query, "DMM1", "MEAS:VOLT:DC?", "V_OUT"
,SEQUENCE, 040, LxiMulti_CloseAll
,SEQUENCE, 050, Exit, "$V_OUT$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `"DMM1"` がオープン済みで、`"V_OUT"` が空文字の状態。
* **実行後の状態**: `"DMM1"` からの応答文字列が `"V_OUT"`、結果セル、共通受信ワークバッファへ格納されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiMulti_QueryCommand"
    participant Mgr as "LxiMultiManager.Shared"
    participant Dev as "対象エイリアス機器 (例: DMM1)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiMulti") ＆ ValidateParamRange(2, 4)
    Cmd->>Mgr: Query(alias, command, timeoutMs)
    Mgr->>Dev: ILxiTransportClient.Query(command, timeoutMs)
    Dev-->>Mgr: 応答文字列
    alt 取得成功 (または IsSimulationMode == true)
        Mgr-->>Cmd: response
        Cmd->>Cmd: DestKey ＆ 結果セル ＆ ワークバッファへ格納
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 未登録・タイムアウト・通信失敗
        Mgr-->>Cmd: null / 例外
        Cmd->>Cmd: StoreResult(destKey, "ERROR_TIMEOUT") ＆ IsCommandGo = false
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiMulti` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(2, 4)` 違反）時は停止します。
2. **セッション別排他制御**: 同一エイリアスへの同時アクセスをチャネル単位ロックで直列化し、他エイリアスとは並列性を維持します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiMultiCommands.cs` 内の `LxiMulti_QueryCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiMulti_Query"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |