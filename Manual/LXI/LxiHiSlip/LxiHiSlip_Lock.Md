# コマンドリファレンス：LxiHiSlip_Lock

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_Lock** は、複数の PC やテストシステムから同一 LXI 計測器へ同時アクセスされる環境において、シーケンス実行中の割り込みを防ぐ **ロック取得・解放** を制御するコマンドです。
`LxiSessionRegistry.Shared` を介して非同期チャネル経由で `AsyncLock` を送出し、排他ロック（`EXCLUSIVE`）、共有ロック（`SHARED`）、またはロック解放（`UNLOCK`）を制御します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_Lock, "[Action(任意): LOCK/EXCLUSIVE/SHARED/UNLOCK]", "[TimeoutMs(任意): 5000]", "[Alias(任意)]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Action` | 任意 | ロック操作種別（`"UNLOCK"` でロック解放、`"SHARED"` で共有ロック取得、`"LOCK"` / `"EXCLUSIVE"` または省略時は既定 `"LOCK"` として排他ロック取得。大文字小文字不問）。 |
| 第 2 引数 | `TimeoutMs` | 任意 | ロック取得待機タイムアウト時間［ミリ秒］（`100` 以上の整数、省略時または `100` 未満時は既定 `5000` ms）。`UNLOCK` 時は無視されます。 |
| 第 3 引数 | `Alias` | 任意 | ロック制御対象のセッションエイリアス名。省略時は現在のアクティブセッションを対象とします。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_Lock`, `Sqn_LxiHiSlip_Lock`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIHISLIP_LOCK", "VAL"
,PARAM, "VAL", Work, "排他測定値", ""
,SEQUENCE, 010, LxiHiSlip_Open, "192.168.0.10", 4880, "hislip0"
; 排他ロックを取得して他クライアントの割り込みを防止
,SEQUENCE, 020, LxiHiSlip_Lock, "EXCLUSIVE", 5000
,SEQUENCE, 030, LxiHiSlip_Query, "MEAS:VOLT?", "VAL", 5000
; 測定完了後にロックを解放
,SEQUENCE, 040, LxiHiSlip_Lock, "UNLOCK"
,SEQUENCE, 050, LxiHiSlip_Close
,SEQUENCE, 060, Exit, "$VAL$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: セッションがオープンされ、他クライアントと共有アクセス可能な状態。
* **実行後の状態**: ロック取得中は自セッションのみが制御権を保持し、`"UNLOCK"` 実行（またはセッション切断）でロックが解放されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_LockCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 (HiSLIP 1.1 / 2.0)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiHiSlip") ＆ ValidateParamRange(0, 3)
    Cmd->>Trans: Lock / Unlock (Async チャネル AsyncLock)
    Trans->>Dev: ロック制御要求送出
    Dev-->>Trans: 結果ステータス応答
    alt 成功 (または IsSimulationMode == true)
        Trans-->>Cmd: true
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 未接続・ロック競合タイムアウト
        Trans-->>Cmd: false / 例外
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証および引数ガード**:
   - `LxiHiSlip` 未認証時は `-100`、引数 4 個以上指定時は `ValidateParamRange(0, 3)` 違反で停止します。
2. **ロック競合タイムアウト制御**:
   - 他クライアントがロック保持中のまま `TimeoutMs` を超過した場合は `SetErrorAndHalt(-1, client.LastErrorMessage ?? Resources.Err_LockFailed)` で安全停止します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiHiSlipCommands.cs` 内の `LxiHiSlip_LockCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiHiSlip_Lock"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |