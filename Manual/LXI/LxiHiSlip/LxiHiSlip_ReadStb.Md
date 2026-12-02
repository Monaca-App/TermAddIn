# コマンドリファレンス：LxiHiSlip_ReadStb

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_ReadStb** は、GPIB のシリアルポールに相当する **帯域外ステータスバイト（STB）読取** を実行する制御系コマンドです。
`LxiSessionRegistry.Shared` を介して非同期チャネル経由で `AsyncStatusQuery` を送出し、大容量転送や長時間測定中でも同期チャネルをブロックせず 8 ビットステータスバイト（STB：`0`〜`255`）を取得します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_ReadStb, "[DestKey(任意)]", "[Alias(任意)]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `DestKey` | 任意 | 取得したステータスバイト（10 進整数文字列 `"0"`〜`"255"`）を格納する `PARAM` 変数キー名。省略時は結果セルのみへ格納。 |
| 第 2 引数 | `Alias` | 任意 | 読取対象のセッションエイリアス名。省略時は現在のアクティブセッションを対象とします。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1・第 2 引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_ReadStb`, `Sqn_LxiHiSlip_ReadStb`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIHISLIP_STB", "STB_VAL"
,PARAM, "STB_VAL", Work, "ステータスバイト", ""
,SEQUENCE, 010, LxiHiSlip_Open, "192.168.0.10", 4880, "hislip0"
,SEQUENCE, 020, LxiHiSlip_Send, "INIT"
; 帯域外でステータスバイトを取得（MAV=16, RQS=64 等の確認）
,SEQUENCE, 030, LxiHiSlip_ReadStb, "STB_VAL"
,SEQUENCE, 040, LxiHiSlip_Close
,SEQUENCE, 050, Exit, "$STB_VAL$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: 計測器が測定実行中またはデータ出力準備中の状態。
* **実行後の状態**: 取得された 8 ビット整数値（例: `"16"`）が結果セルおよび `"STB_VAL"` へ格納されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_ReadStbCommand"
    participant Trans as "LxiSessionRegistry.Shared"
    participant Dev as "LXI 計測器 (HiSLIP 1.1 / 2.0)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiHiSlip") ＆ ValidateParamRange(0, 2)
    Cmd->>Trans: TryReadStatusByte() (Async チャネル AsyncStatusQuery)
    Trans->>Dev: 帯域外 STB 要求送出
    Dev-->>Trans: 8 ビット STB 応答 (0〜255)
    alt 取得成功 (または IsSimulationMode == true)
        Trans-->>Cmd: byte stb
        Cmd->>Cmd: 結果セル ＆ DestKey へ格納
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else 未接続・通信失敗
        Trans-->>Cmd: 例外
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証・引数ガード**:
   - `LxiHiSlip` 未認証時は `-100`、引数 3 個以上は `ValidateParamRange(0, 2)` 違反で停止します。
2. **帯域外チャネル障害時の安全停止**:
   - 未接続または応答タイムアウト時は `SetErrorAndHalt(-1, failMsg)` で停止します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiHiSlipCommands.cs` 内の `LxiHiSlip_ReadStbCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiHiSlip_ReadStb"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |