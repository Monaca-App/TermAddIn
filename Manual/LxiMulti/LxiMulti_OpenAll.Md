# コマンドリファレンス：LxiMulti_OpenAll

👉 [← LxiMulti アドイン取扱説明書に戻る](./LxiMulti取扱説明書.Md)

## 概要

**LxiMulti_OpenAll** は、`LxiMulti_Add` で登録済みの全 LXI 計測器に対して、登録順に **一括逐次接続オープン** を実行する統括制御コマンドです。`LxiMultiManager.Shared.OpenAll(timeoutMs)` を呼び出し、1 台でも接続に失敗した場合は既に開いたセッションをすべて安全にロールバック切断します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiMulti_OpenAll, "[OverrideTimeoutMs(任意)]"
```

※ 引数は 0〜1 個です。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `OverrideTimeoutMs` | 任意 | `1` 以上の整数を指定した場合、全登録機器の接続タイムアウト［ミリ秒］を一括上書きします。省略時（または `0` 以下）は各機器の `LxiMulti_Add` 登録時タイムアウトを使用します。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiMulti_OpenAll`, `Sqn_LxiMulti_OpenAll`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIMULTI_OPENALL", "RES"
,PARAM, "RES", Work, "結果", "OK"
,SEQUENCE, 010, LxiMulti_Add, "PSU1", "LxiRaw", "192.168.1.51", 5025
,SEQUENCE, 020, LxiMulti_Add, "DMM1", "LxiRaw", "192.168.1.52", 5025
; 登録済み全計測器をタイムアウト 3000ms で一括オープン
,SEQUENCE, 030, LxiMulti_OpenAll, 3000
,SEQUENCE, 040, LxiMulti_CloseAll
,SEQUENCE, 050, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: 複数台の LXI 計測器が `LxiMulti_Add` で登録され、未接続の状態。
* **実行後の状態**: 全登録計測器のセッションが順に確立されて `LxiSessionRegistry.Shared` へ登録され、個別送受信・一斉送信・並列クエリが実行可能な状態となります。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiMulti_OpenAllCommand"
    participant Mgr as "LxiMultiManager.Shared"
    participant Devs as "登録済み全 LXI 計測器"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiMulti") ＆ ValidateParamRange(0, 1)
    Cmd->>Mgr: OpenAll(overrideTimeoutMs)
    loop 登録済み各エントリを順次接続
        Mgr->>Devs: Connect(host, port, subAddress, timeout)
        Devs-->>Mgr: 接続結果
    end
    alt 全台オープン成功
        Mgr-->>Cmd: true
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 1 台以上接続失敗・登録台数 0
        Mgr->>Mgr: 開済セッションをすべてロールバック切断
        Mgr-->>Cmd: false (LastErrorMessage)
        Cmd->>Cmd: SetErrorAndHalt(-1, LastErrorMessage)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **一部失敗時のロールバック保護**: 途中で 1 台でも接続失敗またはファクトリ未登録が発生した場合は、既に開いた他セッションをすべてロールバック切断した上で `SetErrorAndHalt(-1, LastErrorMessage)` で停止します。
2. **0 台登録ガード**: 登録済みエイリアスが 0 件のまま呼び出された場合はエラー停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiMultiCommands.cs` 内 `LxiMulti_OpenAllCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiMulti_OpenAll"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiMultiManager.RunUnitTest()` 側で、3 台一括接続および 2 台目失敗時のロールバック解放（`reg.Count == 0`）を検証しています。
