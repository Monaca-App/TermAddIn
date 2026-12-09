# コマンドリファレンス：LxiSync_WaitPtpLock

👉 [← LxiSync アドイン取扱説明書に戻る](./LxiSync取扱説明書.Md)

## 概要

**LxiSync_WaitPtpLock** は、指定された PTPv2 マルチキャストアドレス（UDP `319` Event / `320` General 同時監視）から受信する PTPv2 同期状態が `LOCKED` かつ許容オフセット値［ナノ秒］以内に収束するまでポーリング待機する同期保証コマンドです。`LxiSyncService.Shared.WaitPtpLock(timeoutMs, maxOffsetNs, mcast, out status)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiSync_WaitPtpLock, "[TimeoutMs(任意)]", "[MaxOffsetNs(任意)]", "[DestKey(任意)]", "[MulticastAddress(任意)]"
```

※ 引数は 0〜4 個（すべて任意）です。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `TimeoutMs` | 任意 | PTP ロック収束を待機する最大時間［ミリ秒］（既定 `5000`）。 |
| 第 2 引数 | `MaxOffsetNs` | 任意 | 同期確立とみなす許容絶対オフセット閾値［ナノ秒］（浮動小数点、既定 `1000000.0`＝1 ms）。 |
| 第 3 引数 | `DestKey` | 任意 | 待機結果サマリ文字列（成功時は `"{State},domain={Domain},offsetNs={Offset:F1},master={Master},ts={Ts}"`、タイムアウト時は `"ERROR_TIMEOUT"`）を格納する `PARAM` 変数キー名。 |
| 第 4 引数 | `MulticastAddress` | 任意 | 監視対象の単一 PTPv2 マルチキャストアドレス（省略時は IPv4 既定 `"224.0.1.129"`。IPv6 例: `"ff0e::181"`）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1・第 2・第 4 引数で `$PARAMキー$` による動的置換に対応します（第 3 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiSync_WaitPtpLock`, `Sqn_LxiSync_WaitPtpLock`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXISYNC_WAITLOCK", "RES"
,PARAM, "RES", Work, "同期結果", ""
; 最大 30 秒待機し、オフセット ±500 ns 以内で PTP ロック確立を確認
,SEQUENCE, 010, LxiSync_WaitPtpLock, 30000, 500, "RES", "224.0.1.129"
,SEQUENCE, 020, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: PTPv2 同期収束中または未確認の状態。
* **実行後の状態**: `State == "LOCKED"` かつ `|OffsetNanoseconds| <= MaxOffsetNs` を満たした時点で、サマリ文字列が `DestKey` へ格納され正常終了（`IsCommandGo = true`）します。タイムアウト時は `"ERROR_TIMEOUT"` が格納され、`IsCommandGo = false` となります。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiSync_WaitPtpLockCommand"
    participant Svc as "LxiSyncService.Shared"
    participant Net as "PTPv2 マルチキャスト (UDP 319 / 320)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiSync") ＆ ValidateParamRange(0, 4)
    loop TimeoutMs 以内で収束までポーリング
        Cmd->>Svc: GetPtpStatus(mcast, sliceMs)
        Svc->>Net: PTPv2 パケット受信観測
        Net-->>Svc: LxiPtpStatus
    end
    alt LOCKED かつ |OffsetNs| <= MaxOffsetNs
        Svc-->>Cmd: true (status)
        Cmd->>Cmd: StoreResult(destKey, status.ToSummaryString())
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else タイムアウト
        Svc-->>Cmd: false
        Cmd->>Cmd: StoreResult(destKey, "ERROR_TIMEOUT")
        Cmd-->>Driver: タイムアウト終了 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiSync` 未認証時は `-100`、引数超過（5 個以上）時は `ValidateParamRange(0, 4)` で停止します。
2. **タイムアウト安全停止**: 制限時間内にロック確立しない場合は `"ERROR_TIMEOUT"` を記録し、`IsCommandGo = false` で後続ステップの誤実行を防ぎます。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiSyncCommands.cs` 内 `LxiSync_WaitPtpLockCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiSync_WaitPtpLock"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiSyncService.RunUnitTest()` 側で、シミュレーションモード下の `WaitPtpLock`（IPv6 マルチキャスト `ff0e::181` 含む）を検証しています。
