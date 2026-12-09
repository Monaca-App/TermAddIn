# コマンドリファレンス：LxiSync_WtbTrigger

👉 [← LxiSync アドイン取扱説明書に戻る](./LxiSync取扱説明書.Md)

## 概要

**LxiSync_WtbTrigger** は、指定された LXI Wired Trigger Bus（WTB）チャネル（`LXI0`〜`LXI7`）に対してトリガを発火し、発火チャネル名と発火時刻（UTC 秒.ナノ秒）を記録・返却する同期トリガコマンドです。`LxiSyncService.Shared.TriggerWtb(channel, target, out ts, out err)` を実行し、`Target` 指定時（またはチャネル構成時に設定済みの `TargetEndpoint` / `DefaultWtbTarget` が存在し非シミュレーション時）には実機（または `LxiSyncSlaveSimulator`）へ `LXI:TRIG:WTB:<CH>:IMM` および `*OPC?` を TCP/SCPI または `LxiSessionRegistry` セッション経由で実送信します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiSync_WtbTrigger, "[Channel: LXI0〜LXI7]", "[DestKey(任意)]", "[Target(任意)]"
```

※ 引数は 1〜3 個です。第 1 引数は IP アドレスではなく WTB チャネル名（`LXI0`〜`LXI7`）を指定します。第 3 引数は省略可能です（既存 1〜2 引数書式との後方互換あり）。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Channel` | 必須 | 駆動対象の WTB チャネル名（`"LXI0"`〜`"LXI7"`、大文字小文字不問）。範囲外はエラー停止します。 |
| 第 2 引数 | `DestKey` | 任意 | トリガ発火結果（`"<CHANNEL>,<sec>.<nnnnnnnnn>"` 形式、例: `"LXI0,1735689600.123456789"`）を格納する `PARAM` 変数キー名。 |
| 第 3 引数 | `Target` | 任意 | 実機送信先（`host[:port]` 形式［ポート省略時は `5025`］または `LxiSessionRegistry` 登録済みセッションエイリアス）。省略時は当該チャネルの `LxiSync_WtbConfig` で設定した `TargetEndpoint` → `LxiSyncService.Shared.DefaultWtbTarget` の順にフォールバックし、いずれも空の場合はローカル発火のみ記録します。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数および第 3 引数で `$PARAMキー$` による動的置換に対応します（第 2 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiSync_WtbTrigger`, `Sqn_LxiSync_WtbTrigger`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXISYNC_WTBTRIG", "TRIG_INFO"
,PARAM, "TRIG_INFO", Work, "発火時刻", ""
,SEQUENCE, 010, LxiSync_WtbConfig, "LXI0", "DRIVE", "RISING", "", "IMM", "ON", "192.168.1.50:5025"
; WTB チャネル LXI0 へ実機トリガ（LXI:TRIG:WTB:LXI0:IMM）を発火し、発火時刻を取得
,SEQUENCE, 020, LxiSync_WtbTrigger, "LXI0", "TRIG_INFO"
,SEQUENCE, 030, Exit, "$TRIG_INFO$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: WTB チャネル `LXI0` が `192.168.1.50:5025` 向けに構成されている状態。
* **実行後の状態**: 対象機器へ `LXI:TRIG:WTB:LXI0:IMM` + `*OPC?` が実送信され、指定チャネルのトリガ発火カウントおよび最終発火時刻が更新されます。`"LXI0,<sec>.<nnnnnnnnn>"` が `"TRIG_INFO"` およびワークバッファへ格納されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiSync_WtbTriggerCommand"
    participant Svc as "LxiSyncService.Shared"
    participant Dev as "LXI 実機 / 仮想スレーブ (TCP 5025)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiSync") ＆ ValidateParamRange(1, 3)
    Cmd->>Svc: TriggerWtb(channel, target, out ts, out err)
    alt Target 解決あり（非シミュレーション）
        Svc->>Dev: LXI:TRIG:WTB:CH:IMM + *OPC?
        Dev-->>Svc: 1
    end
    alt 正常完了（有効チャネル LXI0〜LXI7 ＆ 通信成功）
        Svc-->>Cmd: true (ts)
        Cmd->>Cmd: StoreResult(destKey, "CHANNEL,ts")
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 範囲外チャネル / 実機通信失敗
        Svc-->>Cmd: false (err)
        Cmd->>Cmd: SetErrorAndHalt(-1, err)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数範囲ガード**: `LxiSync` 未認証時は `-100`、引数不足・超過時は `ValidateParamRange(1, 3)` で停止します。
2. **チャネル範囲検証**: `LXI0`〜`LXI7` 以外のチャネル指定時は `SetErrorAndHalt(-1, ...)` で停止します。
3. **実機通信異常時の安全停止**: 送信先が解決された状態で TCP 接続・SCPI 送信・`*OPC?` 応答確認に失敗した場合は、発火カウントを更新せず `SetErrorAndHalt(-1, err)` で停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiSyncCommands.cs` 内 `LxiSync_WtbTriggerCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiSync_WtbTrigger"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiSyncService.RunUnitTest()` 側で、ローカル `TriggerWtb("LXI0", out trigTs)` の発火成功に加え、ローカルループバック TCP 経由の `LxiSyncSlaveSimulator` 対向で `LXI:TRIG:WTB:LXI2:IMM` 実送信後の発火カウント加算（`STAT?` 応答 `"LXI2,OUTP,WIOR,NEG,LAN0,OFF,1"`）を検証しています。
