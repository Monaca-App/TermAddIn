# コマンドリファレンス：LxiHiSlip_Open

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_Open** は、指定された接続先情報に基づき、LXI 計測器との **HiSLIP / TLS 2.0 通信セッション** を開設する通信制御系コマンドです。
共通基底クラス `LxiOpenCommandBase`（`TermAnalysis.Lxi.Core`）を継承し、`HiSlipTransportClient` を生成して IVI-6.1 仕様に基づき、同一 TCP ポート（既定 `4880`）に対して同期・非同期チャネルを確立し、`LxiSessionRegistry.Shared` へ登録・アクティブ化します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_Open, "[IP: 127.0.0.1]", "[Port: 4880]", "[SubAddr または TimeoutMs]", "[Alias: default]"
```

※ 引数を省略した場合は、各既定値（`127.0.0.1`、ポート `4880`、サブアドレス `"hislip0"`、タイムアウト `5000` ms、エイリアス `"default"`）が適用されます。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `IP` | 任意 | 接続先 HiSLIP 対応計測器の IPv4 / IPv6 アドレスまたはホスト名（省略時の既定値: **`"127.0.0.1"`** 。IPv6 は `"::1"`, `"[::1]"`, `"fe80::1%12"`, `"[::1]:4880"` に対応）。 |
| 第 2 引数 | `Port` | 任意 | HiSLIP サーバーの TCP ポート番号（`1`〜`65535`、既定: `"4880"`）。 |
| 第 3 引数 | `SubAddrOrTimeoutMs` | 任意 | `100` 以上の整数を指定した場合はタイムアウト［ミリ秒］、それ以外の文字列を指定した場合は HiSLIP 論理サブアドレス（既定: `"hislip0"`）として解釈されます。 |
| 第 4 引数 | `Alias` | 任意 | セッション識別用エイリアス名（例: `"OSC1"`, `"SPEC1"`）。省略時は既定セッション（`"default"`）として単一接続を管理します。 |

---

## 🔄 特殊置換規約・分岐規約の適用

本コマンドの引数における特殊記法および解釈ルールです。
* **動的置換（`$`）**: 引数内で `$PARAMキー$` のように記述すると、実行時に変数プール（PARAM）の値へ動的置換されます。（適用可能な引数: 全引数対応）
* **ジャンプ先指定（`#`）**: 本コマンドはジャンプ制御を行わないため適用されません。（適用可能な引数: 非適用）
* **共通コマンド指定（`@`）**: 本コマンドは外部マクロを呼び出さないため、共通コマンド呼び出し記法は適用されません。（適用可能な引数: 非適用）
* **カンマのエスケープ**: カンマを含むサブアドレス（例: `"gpib0,22"`）を指定する場合は、必ず `"..."` と二重引用符で囲んで記述します。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_Open`, `Sqn_LxiHiSlip_Open`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIHISLIP_OPEN", "IDN_STR"
,PARAM, "IDN_STR", Work, "機器識別情報", ""
; 1. LXI 計測器へ接続
,SEQUENCE, 010, LxiHiSlip_Open, "192.168.0.10", 4880, "hislip0"
; 2. *IDN? を問い合わせて IDN_STR へ格納
,SEQUENCE, 020, LxiHiSlip_Query, "*IDN?", "IDN_STR", 5000
; 3. 接続を安全にクローズして正常終了
,SEQUENCE, 030, LxiHiSlip_Close
,SEQUENCE, 040, Exit, "$IDN_STR$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: Term 通信エンジンが初期化され、変数プール（`PARAM`）に `"IDN_STR"` が定義されている状態。
* **実行後の状態**: `LxiHiSlip_Open` により `LxiSessionRegistry.Shared` の接続が確立され、続く `LxiHiSlip_Query` で取得された計測器識別応答が `"IDN_STR"` に格納されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_OpenCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 (HiSLIP 1.1 / 2.0)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiHiSlip") ＆ ValidateParamRange(0, 4) ＆ 引数解析
    Cmd->>Trans: Connect(ip, port, subAddr, timeoutMs) (Sync/Async 2ch 確立 ＆ StartTLS)
    Trans->>Dev: 接続ハンドシェイク送出
    Dev-->>Trans: 接続確立応答
    alt オープン成功 (または IsSimulationMode == true)
        Trans-->>Cmd: true
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else ライセンス未認証・引数超過・接続失敗
        Trans-->>Cmd: false
        Cmd->>Cmd: SetErrorAndHalt(-1 / -100, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証および引数範囲ガード**:
   - `LxiHiSlip` 拡張ライセンスが未認証の場合はエラーコード `-100` で停止し、引数が 5 個以上指定された場合（`ValidateParamRange(0, 4)` 違反）は `_log.LogError` に記録して `SetErrorAndHalt` で停止します。
2. **既存セッションの安全解放と接続失敗停止**:
   - 再オープン時は既存セッションを先に切断してから新規接続します。ネットワーク到達不可・タイムアウト・ポート拒否時は `SetErrorAndHalt(-1, failMsg)` で安全停止します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiHiSlipCommands.cs` 内の `LxiHiSlip_OpenCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiHiSlip_Open"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |