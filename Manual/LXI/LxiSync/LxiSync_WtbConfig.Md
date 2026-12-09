# コマンドリファレンス：LxiSync_WtbConfig

👉 [← LxiSync アドイン取扱説明書に戻る](./LxiSync取扱説明書.Md)

## 概要

**LxiSync_WtbConfig** は、LXI Wired Trigger Bus（WTB）の 8 チャネル（`LXI0`〜`LXI7`）について、入出力方向・駆動モード（Driven / Wired-OR）・極性・ソース割当・差動バス終端設定を構成するコマンドです。`LxiSyncService.Shared.ConfigureWtb(channel, mode, polarity, source, termination, target, out cfg, out err)` を実行し、`Target` 指定時（または `DefaultWtbTarget` 設定時、非シミュレーション時）には実機（または `LxiSyncSlaveSimulator`）へ LXI WTB 標準 SCPI コマンド（`LXI:TRIG:WTB:<CH>:DIR` / `MODE` / `SLOP` / `SOUR` / `TERM` および `*OPC?`）を TCP/SCPI または `LxiSessionRegistry` セッション経由で実送信し、ローカル状態へ反映します。`Target` 省略時はオフライン／ローカル構成として動作します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiSync_WtbConfig, "[Channel: LXI0〜LXI7]", "[Mode]", "[Polarity(任意)]", "[DestKey(任意)]", "[Source(任意)]", "[Termination(任意)]", "[Target(任意)]"
```

※ 引数は 2〜7 個です。第 1 引数は IP アドレスではなく WTB チャネル名（`LXI0`〜`LXI7`）を指定します。第 5〜第 7 引数は省略可能（既存 2〜4 引数書式との後方互換あり）です。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Channel` | 必須 | 対象 WTB チャネル名（`"LXI0"`〜`"LXI7"`、大文字小文字不問）。範囲外はエラー停止します。 |
| 第 2 引数 | `Mode` | 必須 | 動作モード（`"DRIVE"` / `"RECEIVE"` / `"WIREOR"` / `"DISABLED"`、大文字小文字不問。空文字時は `"DRIVE"`）。`DRIVE`→`DIR OUTP;MODE DRIV`、`WIREOR`→`DIR OUTP;MODE WIOR`、`RECEIVE`→`DIR INP;MODE OFF`、`DISABLED`→`DIR OFF` に対応します。 |
| 第 3 引数 | `Polarity` | 任意 | トリガ極性（`"RISING"` / `"FALLING"` / `"BOTH"`、大文字小文字不問。省略時・空文字時は `"RISING"`）。SCPI `SLOP POS`/`NEG`/`EITH` へ変換されます。 |
| 第 4 引数 | `DestKey` | 任意 | 構成結果文字列を格納する `PARAM` 変数キー名。引数 2〜4 個時は `"<Channel>,<Mode>,<Polarity>"`（例: `"LXI0,DRIVE,RISING"`）、引数 5 個以上時は `"<Channel>,<Mode>,<Polarity>,<Source>,<ON|OFF>"` を格納します。 |
| 第 5 引数 | `Source` | 任意 | トリガソース割当（`"NONE"` / `"IMM"` / `"EXT"` / `"LAN0"`〜`"LAN7"` / `"LXI0"`〜`"LXI7"` 等。省略時・空文字時は `"NONE"`）。SCPI `LXI:TRIG:WTB:<CH>:SOUR` へ送信されます。 |
| 第 6 引数 | `Termination` | 任意 | 差動バス終端の有効化（`"ON"` / `"OFF"` / `"1"` / `"0"` / `"TRUE"` / `"FALSE"`。省略時は `"ON"`）。SCPI `LXI:TRIG:WTB:<CH>:TERM` へ送信されます。 |
| 第 7 引数 | `Target` | 任意 | 実機送信先（`host[:port]` 形式［ポート省略時は `5025`］または `LxiSessionRegistry` 登録済みセッションエイリアス）。省略時は `LxiSyncService.Shared.DefaultWtbTarget` を参照し、それも空の場合はローカル設定のみ更新します。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1〜第 3 引数および第 5〜第 7 引数で `$PARAMキー$` による動的置換に対応します（第 4 引数は格納先キー名として解釈されます）。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiSync_WtbConfig`, `Sqn_LxiSync_WtbConfig`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXISYNC_WTBCFG", "RES"
,PARAM, "RES", Work, "設定結果", ""
; ローカル／互換書式：WTB チャネル LXI0 を DRIVE モード・RISING 極性に構成
,SEQUENCE, 010, LxiSync_WtbConfig, "LXI0", "DRIVE", "RISING", "RES"
; 実機制御書式：WTB チャネル LXI2 を Wired-OR・立下り・LAN0 ソース・終端 OFF で 192.168.1.50:5025 へ適用
,SEQUENCE, 020, LxiSync_WtbConfig, "LXI2", "WIREOR", "FALLING", "RES", "LAN0", "OFF", "192.168.1.50:5025"
,SEQUENCE, 030, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: WTB チャネル `LXI0` / `LXI2` が既定（`DISABLED` / `RISING` / `NONE` / 終端 `ON`）状態。
* **実行後の状態**: ステップ 010 では `LxiSyncService.Shared` の `LXI0` 構成が更新され、`"LXI0,DRIVE,RISING"` が `"RES"` へ格納されます。ステップ 020 では対象機器へ `LXI:TRIG:WTB:LXI2:DIR OUTP` / `MODE WIOR` / `SLOP NEG` / `SOUR LAN0` / `TERM OFF` / `*OPC?` が実送信され、`"LXI2,WIREOR,FALLING,LAN0,OFF"` が `"RES"` へ格納されます（ターミナルログには `[REMOTE]` 付きで記録されます）。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiSync_WtbConfigCommand"
    participant Svc as "LxiSyncService.Shared"
    participant Dev as "LXI 実機 / 仮想スレーブ (TCP 5025)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: EnsureLicensed("LxiSync") ＆ ValidateParamRange(2, 7)
    Cmd->>Svc: ConfigureWtb(channel, mode, polarity, source, term, target, out cfg, out err)
    alt Target 指定あり（非シミュレーション）
        Svc->>Dev: LXI:TRIG:WTB:CH:DIR/MODE/SLOP/SOUR/TERM + *OPC?
        Dev-->>Svc: 1
    end
    alt 正常完了（有効チャネル LXI0〜LXI7 ＆ 通信成功）
        Svc-->>Cmd: true (cfg)
        Cmd->>Cmd: StoreResult(destKey, cfgText)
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

1. **ライセンス・引数範囲ガード**: `LxiSync` 未認証時は `-100`、引数不足・超過時は `ValidateParamRange(2, 7)` で停止します。
2. **チャネル範囲検証**: `LXI0`〜`LXI7` 以外のチャネル名（例: `LXI8`, `LXI9`）が指定された場合は `SetErrorAndHalt(-1, ...)` で拒否します。
3. **実機通信異常時の安全停止**: `Target` 指定時に TCP 接続・SCPI 送信・`*OPC?` 応答確認のいずれかが失敗した場合はローカル設定を更新せず、`SetErrorAndHalt(-1, err)` で停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiSyncCommands.cs` 内 `LxiSync_WtbConfigCommand`）に実装されている `RunUnitTest()` メソッドの検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test` であること（それ以外は早期リターン）
* **検証結果出力**: `_log.LogTest` へ出力。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | インスタンス生成後に `cmd.Name` を参照 | `!string.IsNullOrEmpty(cmd.Name)`（`"LxiSync_WtbConfig"`）となる | コマンド名の正常解決検証 |
| **2** | 防御系 | `cmd.Func(null, null)` を呼び出し | 例外を送出せず安全にリターンする | `null` 引数に対する防御挙動検証 |

※ `LxiSyncService.RunUnitTest()` 側で、`ConfigureWtb("LXI0", "DRIVE", "RISING", ...)` の成功、`ConfigureWtb("LXI9", ...)` の拒否、およびローカルループバック TCP 経由の `LxiSyncSlaveSimulator` 対向で `ConfigureWtb` → `TriggerWtb` → `QueryWtbStatus`（`LXI:TRIG:WTB:LXI2:STAT?` 応答 `"LXI2,OUTP,WIOR,NEG,LAN0,OFF,1"`）の一連の実機互換 E2E 動作を検証しています。
