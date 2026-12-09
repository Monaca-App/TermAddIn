# コマンドリファレンス：LxiSync_GetPtpStatus

👉 [← LxiSync アドイン取扱説明書に戻る](./LxiSync取扱説明書.Md)

## 概要

**LxiSync_GetPtpStatus** は、LAN 上の IEEE 1588-2008 PTPv2 マルチキャスト（既定 IPv4 `224.0.1.129` / IPv6 `ff0e::181`、UDP ポート `319`［Event］および `320`［General］の同時監視）から受信した PTPv2 パケットを解析し、同期状態・ドメイン番号・推定オフセット［ナノ秒］・マスターエンドポイント・観測時刻を取得する監視コマンドです。`LxiSyncService.Shared.GetPtpStatus(mcast, timeoutMs)` を実行します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiSync_GetPtpStatus, "[MulticastAddress(任意)]", "[DestKey(任意)]", "[TimeoutMs(任意)]"
```

※ 引数は 0〜3 個（すべて任意）です。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `MulticastAddress` | 任意 | 監視対象の PTPv2 マルチキャストアドレス（省略時は IPv4 既定 `"224.0.1.129"`。IPv6 例: `"ff0e::181"`）。 |
| 第 2 引数 | `DestKey` | 任意 | 取得結果サマリ文字列を格納する `PARAM` 変数キー名。格納形式: `"{State},domain={DomainNumber},offsetNs={OffsetNanoseconds:F1},master={MasterEndpoint},ts={ObservedTimestamp}"`。省略時はワークバッファ（`RecData`）のみへ格納。 |
| 第 3 引数 | `TimeoutMs` | 任意 | パケット観測タイムアウト時間［ミリ秒］（省略時は `1000`）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1・第 3 引数で `$PARAMキー$` による動的置換に対応します（第 2 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiSync_GetPtpStatus`, `Sqn_LxiSync_GetPtpStatus`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXISYNC_PTPSTATUS", "PTP_ST"
,PARAM, "PTP_ST", Work, "PTP同期状態", ""
; IPv4 マルチキャスト 224.0.1.129 の PTP 同期状態を 1500ms 観測して取得
,SEQUENCE, 010, LxiSync_GetPtpStatus, "224.0.1.129", "PTP_ST", 1500
,SEQUENCE, 020, Exit, "$PTP_ST$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `"PTP_ST"` が空文字の状態。
* **実行後の状態**: `"LOCKED,domain=0,offsetNs=12.5,master=192.168.1.10:320,ts=1735689600.123456700"` の形式（未受信時は `UNLOCKED,domain=0,offsetNs=0.0,master=,ts=...`）が `"PTP_ST"` およびワークバッファへ格納され、正常終了（`IsCommandGo = true`）します。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiSync_GetPtpStatusCommand"
    participant Svc as "LxiSyncService.Shared"
    participant Net as "PTPv2 マルチキャスト (UDP 319 / 320)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiSync") ＆ ValidateParamRange(0, 3)
    Cmd->>Svc: GetPtpStatus(mcast, timeoutMs)
    Svc->>Net: UDP 319 / 320 マルチキャスト同時受信・PTPv2 ヘッダ解析
    Net-->>Svc: LxiPtpStatus (LOCKED / SLAVE / UNLOCKED)
    Svc-->>Cmd: status.ToSummaryString()
    Cmd->>Cmd: StoreResult(destKey, summary)
    Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiSync` 未認証時は `-100`、引数超過（4 個以上）時は `ValidateParamRange(0, 3)` で停止します。
2. **タイムアウト時の非停止スナップショット**: 観測時間内に PTP パケットが到着しない場合は例外停止せず、`State = "UNLOCKED"` のスナップショット文字列を返却します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiSyncCommands.cs` 内 `LxiSync_GetPtpStatusCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiSync_GetPtpStatus"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiSyncService.RunUnitTest()` 側で、既定監視ポート `{319, 320}` の定義およびループバック実 UDP 2 ポート同時監視（Event 側 `Sync` / General 側 `Announce` 両受信・解析）を検証しています。
