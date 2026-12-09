# コマンドリファレンス：LxiEvent_Open

👉 [← LxiEvent アドイン取扱説明書に戻る](./LxiEvent取扱説明書.Md)

## 概要

**LxiEvent_Open** は、LXI Event Messaging 規格に基づき、指定されたマルチキャストグループ（既定 `224.0.23.159`）または TCP/UDP 接続先・ポート・LXI ドメイン番号でイベント送受信リスナー／クライアントを開始する通信制御系コマンドです。`LxiEventClient.Shared.Open(address, port, domain, useTcp, connectTimeoutMs)` を介して UDP（マルチキャスト／ユニキャスト）または TCP（第 4 引数 `"TCP"` または `"tcp://host"` 指定時）トランスポートを初期化します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiEvent_Open, "[MulticastOrIp: 224.0.23.159]", "[Port: 5044]", "[Domain: 0]", "[Transport: UDP|TCP]"
```

※ 引数を省略した場合は、既定定数（マルチキャスト `224.0.23.159` / ポート `5044` / ドメイン `0` / トランスポート `UDP`）が使用されます。

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `MulticastOrIp` | 任意 | マルチキャストアドレス（LXI 標準既定: `"224.0.23.159"`、IPv6 マルチキャスト対応）または接続先 IPv4 / IPv6 アドレス（例: `"::1"`, `"[::1]"`, `"fe80::1%12"`）。`"tcp://<host>"` プレフィックスを付与すると TCP トランスポートを自動選択します。 |
| 第 2 引数 | `Port` | 任意 | LXI Event 通信ポート番号（`1`〜`65535`、LXI 標準既定: `"5044"`）。 |
| 第 3 引数 | `Domain` | 任意 | LXI イベントドメイン番号（`0`〜`255`、既定: `"0"`）。同一 LAN 内で複数ラインのイベントを分離するために使用します。 |
| 第 4 引数 | `Transport` | 任意 | トランスポート種別（`"UDP"` または `"TCP"`、省略時は `"UDP"`。第 1 引数が `"tcp://"` で始まる場合は `"TCP"` が優先）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiEvent_Open`, `Sqn_LxiEvent_Open`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIEVENT_OPEN", "EVT_INFO"
,PARAM, "EVT_INFO", Work, "受信イベント情報", ""
; 1. LXI 標準マルチキャスト・ドメイン 0 でイベントリスナー開始
,SEQUENCE, 010, LxiEvent_Open, "224.0.23.159", 5044, 0
; 2. LAN0 トリガイベントを送出
,SEQUENCE, 020, LxiEvent_Send, "LAN0"
; 3. 計測器からの完了イベント LAN1 を最大 5 秒待機
,SEQUENCE, 030, LxiEvent_Wait, "LAN1", 5000, "EVT_INFO"
,SEQUENCE, 040, LxiEvent_Close
,SEQUENCE, 050, Exit, "$EVT_INFO$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: イベントリスナーが未起動の状態。
* **実行後の状態**: `LxiEventClient.Shared` がマルチキャストグループ `224.0.23.159:5044`（Domain `0`）への参加または TCP 接続を確立し、UDP / TCP 受信（`LxiEvent_Wait` 実行時）で LXI イベントパケットの監視を開始します。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiEvent_OpenCommand"
    participant Client as "LxiEventClient.Shared"
    participant Net as "LAN (UDP/TCP 224.0.23.159:5044)"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiEvent") ＆ ValidateParamRange(0, 4)
    Cmd->>Client: Open(address, port, domain, useTcp, connectTimeoutMs)
    Client->>Net: JoinMulticastGroup / リスナーまたは TCP 接続開始
    alt 開始成功
        Client-->>Cmd: true
        Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    else ライセンス未認証・引数範囲外・ソケットバインド失敗 (ドメイン範囲外時は既定 0 へフォールバック)
        Client-->>Cmd: false
        Cmd->>Cmd: SetErrorAndHalt(-1 / -100, failMsg)
        Cmd-->>Driver: 異常停止 (IsCommandGo = false)
    end
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス検証および引数範囲ガード**: `LxiEvent` 未認証時は `-100`、引数 5 個以上は `ValidateParamRange(0, 4)` 違反、ドメイン番号が `0`〜`255` 範囲外（`byte.TryParse` 失敗）の場合は既定ドメイン `0` へフォールバックして続行します。
2. **ReuseAddress によるポート共有**: 同一 PC 上で `TermEmulator` や他プロセスとマルチキャスト受信を併用できるよう `SocketOptionName.ReuseAddress` を有効化してバインドします。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiEventCommands.cs` 内の `LxiEvent_OpenCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiEvent_Open"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |