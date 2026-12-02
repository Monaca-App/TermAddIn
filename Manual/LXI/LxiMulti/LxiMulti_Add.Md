# コマンドリファレンス：LxiMulti_Add

👉 [← LxiMulti アドイン取扱説明書に戻る](./LxiMulti取扱説明書.Md)

## 概要

**LxiMulti_Add** は、複数台の LXI 計測器を 1 タスク内で同時統括するための管理テーブル（`LxiMultiManager.Shared`）へ、任意の **エイリアス名** と接続先情報（通信方式・IP・ポート・サブアドレス・タイムアウト）を動的登録する構成管理コマンドです。登録された接続定義に基づき、後続の `LxiMulti_OpenAll` 実行時に対象基本通信拡張（`LxiRaw` / `LxiVxi11` / `LxiHiSlip`）の `ILxiTransportClient` ファクトリからクライアントを生成・接続します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiMulti_Add, "[Alias]", "[Mode: LxiRaw/LxiVxi11/LxiHiSlip]", "[IP]", "[Port(任意)]", "[SubAddress(任意)]", "[TimeoutMs(任意)]"
```

※ 同一エイリアス名で再登録した場合は、既存エントリの接続定義を上書き更新します（既存セッションの自動切断は行わないため、再接続前に切断したい場合は `LxiMulti_Remove` または `LxiMulti_CloseAll` を実行してください）。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Alias` | 必須 | 計測器を識別する任意のエイリアス名（英数字・`_`・`-`、例: `"PSU1"`, `"DMM1"`, `"OSC1"`）。 |
| 第 2 引数 | `Mode` | 必須 | 使用する LXI 基本通信拡張名（`"LxiRaw"`, `"LxiVxi11"`, `"LxiHiSlip"` のいずれか。大文字小文字不問）。`LxiMulti_OpenAll` 実行時に対象拡張のファクトリが登録済みである必要があります。 |
| 第 3 引数 | `IP` | 必須 | 接続先計測器の IPv4 / IPv6 アドレスまたはホスト名（IPv6 は `"::1"`, `"[::1]"`, `"fe80::1%12"` 等に対応。IPv4 機器と IPv6 機器の混在登録が可能）。 |
| 第 4 引数 | `Port` | 任意 | 接続先 TCP ポート番号（省略時は既定 `0` として通信方式ごとの標準ポートを適用。例: Raw=`5025`, VXI-11=`111`, HiSLIP=`4880`）。 |
| 第 5 引数 | `SubAddress` | 任意 | VXI-11 / HiSLIP 使用時の論理サブアドレス（例: `"inst0"`, `"gpib0,22"`, `"hislip0"`）。`LxiRaw` では省略可能。 |
| 第 6 引数 | `TimeoutMs` | 任意 | 送受信タイムアウト時間［ミリ秒］（省略時は既定 `5000` ms）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **カンマのエスケープ**: `SubAddress` にカンマを含む場合（例: `"gpib0,22"`）は必ず `"..."` で囲んで記述します。
* **エイリアス（別名）**: `Analysis_LxiMulti_Add`, `Sqn_LxiMulti_Add`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIMULTI_ADD", "MEAS_ALL"
,PARAM, "MEAS_ALL", Work, "並列測定結果", ""
; 電源(Raw)・DMM(VXI-11)・オシロ(HiSLIP) の 3 台を異種プロトコル混在で登録
,SEQUENCE, 010, LxiMulti_Add, "PSU1", "LxiRaw", "192.168.0.10", 5025
,SEQUENCE, 020, LxiMulti_Add, "DMM1", "LxiVxi11", "192.168.0.11", 111, "inst0"
,SEQUENCE, 030, LxiMulti_Add, "OSC1", "LxiHiSlip", "192.168.0.12", 4880, "hislip0"
,SEQUENCE, 040, LxiMulti_OpenAll
,SEQUENCE, 050, LxiMulti_ParallelQuery, "PSU1;DMM1;OSC1", "*IDN?", "MEAS_ALL"
,SEQUENCE, 060, LxiMulti_CloseAll
,SEQUENCE, 070, Exit, "$MEAS_ALL$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: 対象エイリアスが `LxiMultiManager.Shared` に未登録の状態。
* **実行後の状態**: エイリアスと接続定義（`LxiMultiEntry`）が管理テーブルへ登録され、後続の `LxiMulti_OpenAll` でクライアント生成・接続および個別・並列送受信コマンドの対象となります。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiMulti_AddCommand"
    participant Mgr as "LxiMultiManager.Shared"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiMulti") ＆ ValidateParamRange(3, 6)
    Cmd->>Mgr: Add(alias, mode, ip, port, subAddress, timeoutMs)
    alt 登録成功
        Mgr-->>Cmd: 接続定義 (LxiMultiEntry) 登録完了
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else ライセンス未認証・引数不正 (空エイリアス / 空 Mode / 空 IP 等)
        Cmd->>Cmd: SetErrorAndHalt(-1 / -100, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証**: `LxiMulti` 自体のライセンスを検証し、未認証時は `-100` で停止します（※指定 `Mode` に対応する `ILxiTransportClient` ファクトリ未登録・未導入エラーの検出は後続の `LxiMulti_OpenAll` 実行時に行われます）。
2. **引数範囲・妥当性検証**: 引数 2 個以下または 7 個以上（`ValidateParamRange(3, 6)` 違反）、空エイリアス、空 `Mode`、空 `IP` は `SetErrorAndHalt(-1, failMsg)` で拒否します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiMultiCommands.cs` 内の `LxiMulti_AddCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiMulti_Add"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |