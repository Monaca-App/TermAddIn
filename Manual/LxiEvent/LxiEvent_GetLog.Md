# コマンドリファレンス：LxiEvent_GetLog

👉 [← LxiEvent アドイン取扱説明書に戻る](./LxiEvent取扱説明書.Md)

## 概要

**LxiEvent_GetLog** は、LXI Event Logs Extended Function 対応計測器の HTTP / HTTPS エンドポイント（`http(s)://<Host>/lxi/eventlog`）から LXI Event Log の **生 XML 文字列** を取得し、変数およびワークバッファへ格納するログ収集コマンドです。`LxiEventClient.FetchEventLog(host, useHttps)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiEvent_GetLog, "[Host]", "[DestKey(任意)]", "[Scheme(任意): HTTP/HTTPS]"
```

※ 引数は 1〜3 個です。取得した XML はパース・整形せず、そのまま生 XML 文字列として格納されます。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Host` | 必須 | Event Log を取得する LXI 計測器の IPv4 / IPv6 アドレスまたはホスト名（例: `"192.168.1.50"`, `"::1"`）。IPv6 アドレスは自動で `[...]` 整形されます。 |
| 第 2 引数 | `DestKey` | 任意 | 取得した生 XML 文字列（失敗時は `"ERROR_TIMEOUT"`）を格納する `PARAM` 変数キー名。省略時はワークバッファ（`RecData`）のみへ格納。 |
| 第 3 引数 | `Scheme` | 任意 | `"HTTPS"`（大文字小文字不問）を指定した場合は HTTPS で取得します。省略時またはそれ以外は HTTP を使用します。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1・第 3 引数で `$PARAMキー$` による動的置換に対応します（第 2 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiEvent_GetLog`, `Sqn_LxiEvent_GetLog`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIEVENT_GETLOG", "LOG_XML"
,PARAM, "LOG_XML", Work, "取得イベントログXML", ""
; 192.168.1.50 の /lxi/eventlog から生 XML を取得
,SEQUENCE, 010, LxiEvent_GetLog, "192.168.1.50", "LOG_XML"
,SEQUENCE, 020, Exit, "$LOG_XML$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `"LOG_XML"` が空文字の状態。
* **実行後の状態**: `http://192.168.1.50/lxi/eventlog`（第 3 引数が `"HTTPS"` の場合は `https://...`）へ HTTP GET を実行し（内部タイムアウト 3000 ms）、取得された生 XML 文字列が `"LOG_XML"` およびワークバッファへ格納されます。取得失敗時は `"ERROR_TIMEOUT"` が格納され、`IsCommandGo = false` となります。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiEvent_GetLogCommand"
    participant Client as "LxiEventClient"
    participant Dev as "LXI 計測器 (/lxi/eventlog)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiEvent") ＆ ValidateParamRange(1, 3)
    Cmd->>Client: FetchEventLog(host, useHttps, timeoutMs=3000)
    Client->>Dev: HTTP/HTTPS GET /lxi/eventlog
    alt 取得成功
        Dev-->>Client: 生 XML 文字列
        Client-->>Cmd: xml
        Cmd->>Cmd: StoreResult(destKey, xml)
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else HTTP エラー・タイムアウト
        Client-->>Cmd: null
        Cmd->>Cmd: StoreResult(destKey, "ERROR_TIMEOUT")
        Cmd-->>Driver: 失敗終了 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiEvent` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(1, 3)` 違反）時は停止します。
2. **タイムアウト・通信失敗時の安全処理**: HTTP/HTTPS 取得失敗時（タイムアウト 3000 ms 含む）は `"ERROR_TIMEOUT"` を格納し、`IsCommandGo = false` で終了します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiEventCommands.cs` 内 `LxiEvent_GetLogCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiEvent_GetLog"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |
