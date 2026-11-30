# コマンドリファレンス：LxiHiSlip_ReadBlock

👉 [← LxiHiSlip アドイン取扱説明書に戻る](./LxiHiSlip取扱説明書.Md)

## 概要

**LxiHiSlip_ReadBlock** は、オシロスコープ波形データや画面キャプチャ画像などの **IEEE 488.2 バイナリブロック（Arbitrary Block Data）** を受信・解析し、指定ファイルへ保存または変数キーへ HEX 文字列として格納するバイナリ受信系コマンドです。
共通基底クラス `LxiReadBlockCommandBase`（`TermAnalysis.Lxi.Core`）を継承し、`HiSlipTransportClient.Shared` および `Ieee4882BlockParser` を介して 同期チャネルで高速転送される大容量バイナリフレーム（`Data` / `DataEnd`）を受信し、`Ieee4882BlockParser` で IEEE 488.2 バイナリブロックを抽出して第 1 引数にパス記号（`\`, `/`, `.`）が含まれる場合はファイル保存、含まれない場合はスペース区切り HEX 文字列として変数格納します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiHiSlip_ReadBlock, "[SaveFilePathOrDestKey]", "[TimeoutMs(任意)]", "[Alias(任意)]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `SaveFilePathOrDestKey` | 必須 | `\`, `/`, `.` のいずれかを含む場合はバイナリ保存先ファイルパス（親ディレクトリ自動作成・結果セルへ受信バイト数を出力）。これらを含まない場合は `PARAM` 変数キー名として扱い、受信データをスペース区切り HEX 文字列（例: `"41 42 43 44"`）として格納します。 |
| 第 2 引数 | `TimeoutMs` | 任意 | 大容量ブロック受信のタイムアウト時間［ミリ秒］（`100`〜`300000`）。省略時は現在のモード設定値を使用。 |
| 第 3 引数 | `Alias` | 任意 | 受信対象のセッションエイリアス名。省略時は現在のアクティブセッションを対象とします。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数の保存ファイルパス／変数キー（例: `"./out/wave_$SERIAL$.bin"`）および第 2・第 3 引数で `$PARAMキー$` の動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiHiSlip_ReadBlock`, `Sqn_LxiHiSlip_ReadBlock`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "SAMPLE_LXIHISLIP_READBLOCK", "BYTES"
,PARAM, "FILE_PATH", Input, "保存先パス", "./output/ch1_wave.bin"
,PARAM, "BYTES", Work, "受信バイト数", ""
,SEQUENCE, 010, LxiHiSlip_Open, "192.168.0.10", 4880, "hislip0"
; 波形データ送出を要求
,SEQUENCE, 020, LxiHiSlip_Send, ":WAV:DATA?"
; IEEE 488.2 バイナリブロックを受信してファイル保存
,SEQUENCE, 030, LxiHiSlip_ReadBlock, "$FILE_PATH$", 15000
,SEQUENCE, 040, LxiHiSlip_Close
,SEQUENCE, 050, Exit, "OK", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: 計測器へバイナリ返却コマンド（`:WAV:DATA?` や `:DISP:DATA? PNG` 等）を送信済みの状態。
* **実行後の状態**: ヘッダ（`#<d><len>` または `#0`）および末尾終端 LF を取り除いた純粋なバイナリペイロードを処理します。第 1 引数に `\`, `/`, `.` が含まれる場合は指定ファイルへ書き出して結果セルに受信バイト数（例: `"1048576"`）を格納し、含まれない場合はスペース区切り HEX 文字列として対象変数キーおよび結果セルへ格納します。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiHiSlip_ReadBlockCommand"
    participant Trans as "HiSlipTransportClient.Shared"
    participant Parser as "Ieee4882BlockParser"
    participant Dev as "LXI 計測器 (HiSLIP 1.1 / 2.0)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiHiSlip") ＆ ValidateParamRange(1, 3)
    Cmd->>Trans: ReadBinaryBlockAsync(timeoutMs) (Data/DataEnd 受信 ➔ IEEE 488.2 解析)
    Dev-->>Trans: #<d><len><binary payload> + LF
    Trans->>Parser: Definite / Indefinite ヘッダ解析 ＆ ペイロード抽出
    alt 受信・解析成功
        Parser-->>Trans: byte[] ペイロード
        Trans-->>Cmd: byte[]
        Cmd->>Cmd: パス記号含むならファイル保存＆バイト数出力 / 含まないなら変数キーへ HEX 格納
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else ヘッダ不正・タイムアウト・書込失敗
        Cmd->>Cmd: SetErrorAndHalt(-1, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証・引数検証**:
   - `LxiHiSlip` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(1, 3)` 違反）時は停止します。
2. **IEEE 488.2 ヘッダ検証とファイル I/O 保護**:
   - 先頭文字が `#` でない、あるいは桁数・データ長が仕様外の場合は `FormatException` を捕捉して `SetErrorAndHalt(-1, failMsg)` で停止します。書込権限不足時も例外を捕捉し安全停止します。

---

## 🧪 ユニットテスト仕様

本コマンドクラス（`LxiHiSlip_ReadBlockCommand.cs`）の `RunUnitTest()` 検証仕様です。

### テスト実行前提条件

* **実行トリガー**: `RunUnitTest()` メソッドの呼び出し
* **有効化条件**: `ErrorLogger.MinimumLevel == LogLevel.Test`
* **検証結果出力**: `_log.LogTest` へ出力。`finally` でテスト生成一時ファイルを完全削除し、`IsSimulationMode` を復元します。

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | `IsSimulationMode = true`（模擬ブロック `#14ABCD\n`）下で一時ファイルパスを指定して実行 | `!param.HasError`、`IsCommandGo == true`、保存ファイル内容が `ABCD`（4 バイト）と一致する | Definite Block 解析およびファイル保存の検証 |
| **2** | 異常系 | 引数 0 個または 4 個以上を指定して実行 | `ValidateParamRange(1, 3)` 違反で `HasError == true` かつ `!IsCommandGo` となる | 引数範囲違反の拒否検証 |