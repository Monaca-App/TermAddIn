# コマンドリファレンス：LxiHiSlip_Mode

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_Mode** は、 **HiSLIP / TLS 2.0 通信** における動作パラメータをシーケンス実行中に動的に切り替える設定変更コマンドです。
`LxiModeCommandBase` を継承し、`LxiSessionRegistry.Shared.GetCurrent("LxiHiSlip")` で取得した現在の HiSLIP セッションに対し、送受信終端記号（`Terminator`）、通信タイムアウト時間（`TimeoutMs`）、および TLS 2.0 暗号化フラグ（`UseTls`）を変更します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_Mode, "[Terminator または TimeoutMs(任意)]", "[TimeoutMs(任意)]", "[UseTls(任意)]"
```

※ 引数は 0〜3 個（すべて任意）です。セッション未接続時も設定値を拡張単位で事前保持し、後続の `Open` 接続時に自動適用して正常完了します。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `TerminatorOrTimeoutMs` | 任意 | `100` 以上の整数を指定した場合は `TimeoutMs`［ミリ秒］を更新します。それ以外の文字列を指定した場合は `Terminator`（`"LF"` / `"CRLF"` / `"CR"` / `"NONE"`、大文字小文字不問、該当外は `"\n"`）を更新します。空文字でスキップ。 |
| 第 2 引数 | `TimeoutMs` | 任意 | 送受信のタイムアウト時間［ミリ秒］（`100` 以上の整数を指定した場合に `TimeoutMs` を更新。空文字・省略時は現在値を維持）。 |
| 第 3 引数 | `UseTls` | 任意 | HiSLIP 2.0 TLS 暗号化フラグ（`"TLS"` / `"ON"` / `"TRUE"`、大文字小文字不問で `true`、それ以外の非空文字列で `false`）。省略時は現在値を維持。 |

> [!IMPORTANT]
> 第 1 引数に `"ON"` を指定しても `UseTls` には反映されません（終端記号引数として解釈されます）。TLS 2.0 暗号化を有効にする場合は、 **`LxiHiSlip_Open` 実行前** に第 3 引数へ `"ON"` / `"TLS"` / `"TRUE"` を指定してください（例: `LxiHiSlip_Mode, "LF", 15000, "ON"` または `LxiHiSlip_Mode, "", "", "ON"`）。設定値は拡張単位で事前保持され、後続の `LxiHiSlip_Open` 接続時に自動適用されます。

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_Mode`, `Sqn_LxiHiSlip_Mode`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIHISLIP_MODE", "RES"
,PARAM, "RES", Work, "応答結果", ""
; 1. 接続前に終端記号=LF、タイムアウト=15000ms、TLS=ON を事前設定
,SEQUENCE, 010, LxiHiSlip_Mode, "LF", 15000, "ON"
; 2. 事前設定を引き継いで HiSLIP (TLS 2.0) 接続を確立
,SEQUENCE, 020, LxiHiSlip_Open, "192.168.1.70", 4880, "hislip0"
; 3. 確立済みセッションで問い合わせを実行
,SEQUENCE, 030, LxiHiSlip_Query, "*IDN?", "RES"
,SEQUENCE, 040, LxiHiSlip_Close
,SEQUENCE, 050, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: 接続前（または既定設定で接続中）の状態。
* **実行後の状態**: 指定された `Terminator` / `TimeoutMs` / `UseTls` が事前設定として保持され、後続の `LxiHiSlip_Open` 接続時に自動適用されます（既に接続済みのセッションがある場合は、その `Terminator` / `TimeoutMs` も即時更新されます）。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_ModeCommand"
    participant Reg as "LxiSessionRegistry.Shared"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiHiSlip") ＆ ValidateParamRange(0, 3)
    Cmd->>Reg: GetCurrent("LxiHiSlip")
    Note over Cmd,Reg: 事前設定へ保持し、接続済みセッションがあれば即時反映
    Cmd->>Reg: arg1 / arg2 / arg3 に応じて Terminator / TimeoutMs / UseTls 更新
    Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証および引数範囲ガード**:
   - `LxiHiSlip` 未認証時は `-100`、引数超過（4 個以上）時は `ValidateParamRange(0, 3)` で停止します。
2. **未接続・空引数の安全スキップ**:
   - 空文字引数や `100` 未満の `TimeoutMs` はスキップし、有効な引数はセッション未接続時でも事前保持（接続済み時は即時更新）して正常終了します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiHiSlipCommands.cs` 内 `LxiHiSlip_ModeCommand`）の `RunUnitTest()` 検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test`
* **検証結果出力**: `_testLog.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiHiSlip_Mode"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |
