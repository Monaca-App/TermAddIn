# コマンドリファレンス：LxiRaw_Mode

👉 [← LxiRaw アドイン取扱説明書に戻る](./LxiRaw取扱説明書.Md)

## 概要

**LxiRaw_Mode** は、 **SCPI Raw Socket 通信** における動作パラメータをシーケンス実行中に動的に切り替える設定変更コマンドです。
`RawScpiTransportClient.Shared` に対し、SCPI Raw Socket 通信の送信ターミネータ（`LF` / `CRLF` 等）、送受信タイムアウト時間、および TLS 通信の有効／無効を動的に変更します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiRaw_Mode, "[TerminatorOrTimeoutMs(任意)]", "[TimeoutMs(任意)]", "[UseTls(任意)]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `TerminatorOrTimeoutMs` | 任意 | 送信コマンド末尾へ自動付与する改行コード（`"LF"`, `"CRLF"`, `"CR"`, `"NONE"` 等、大文字小文字不問）。`100` 以上の整数を指定した場合は送受信タイムアウト時間［ミリ秒］として適用します。省略時は現在値を維持。 |
| 第 2 引数 | `TimeoutMs` | 任意 | 送受信タイムアウト時間［ミリ秒］（`100` 以上の整数、省略時は現在値を維持）。 |
| 第 3 引数 | `UseTls` | 任意 | TLS 通信の使用可否（`"TLS"` / `"ON"` / `"TRUE"` で有効化、それ以外の非空文字列で無効化。大文字小文字不問、省略時は現在値を維持）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiRaw_Mode`, `Sqn_LxiRaw_Mode`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIRAW_MODE", "RES"
,PARAM, "RES", Work, "応答結果", ""
; 1. 動作モード・タイムアウトを動的変更
,SEQUENCE, 010, LxiRaw_Mode, "CRLF", 10000
; 2. 変更続の条件で接続・問い合わせを実行
,SEQUENCE, 020, LxiRaw_Open, "192.168.0.10", 5025, 5000
,SEQUENCE, 030, LxiRaw_Query, "*IDN?", "RES"
,SEQUENCE, 040, LxiRaw_Close
,SEQUENCE, 050, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: プロパティ画面の既定設定が適用されている状態。
* **実行続の状態**: `RawScpiTransportClient.Shared` の対象動作パラメータが引数指定値へ即座に更新され、続続のオープン・送受信コマンドへ反映されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiRaw_ModeCommand"
    participant Trans as "RawScpiTransportClient.Shared"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiRaw") ＆ ValidateParamRange(0, 3)
    Cmd->>Cmd: 引数構文・数値範囲バリデーション
    alt 引数が妥当な場合
        Cmd->>Trans: 動作パラメータプロパティ更新 (Terminator / TimeoutMs / UseTls)
        Trans-->>Cmd: 更新完了
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 引数超過
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証および引数範囲ガード**:
   - `LxiRaw` 未認証時は `-100`、引数 4 個以上指定時は `ValidateParamRange(0, 3)` 違反で停止します。
2. **任意引数の安全適用**:
   - 各引数はすべて任意であり、省略・空文字や `100` ms 未満の数値（`TimeoutMs` 指定時）は無視して現在値を維持します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiRaw_ModeCommand.cs`）の `RunUnitTest()` 検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test`
* **検証結果出力**: `_log.LogTest` へ出力。終了時に変更したクライアント設定を元値へ復元します。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | 引数 `"CRLF"`, `"8000"` を指定して実行 | `!param.HasError` かつ `IsCommandGo == true`、`Terminator == "\r\n"`、`TimeoutMs == 8000` となる | 動作モードパラメータの正常反映検証 |
| **2** | 異常系 | 余剰引数 4 個以上（例: `"CRLF"`, `"8000"`, `"TLS"`, `"EXTRA"`）を指定して実行 | `ValidateParamRange(0, 3)` 違反で `HasError == true` かつ `!IsCommandGo` となる | 引数上限超過の拒否検証 |