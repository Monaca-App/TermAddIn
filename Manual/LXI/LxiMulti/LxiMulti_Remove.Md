# コマンドリファレンス：LxiMulti_Remove

👉 [← LxiMulti アドイン取扱説明書に戻る](./LxiMulti取扱説明書.Md)

## 概要

**LxiMulti_Remove** は、`LxiMultiManager.Shared` に登録されている指定エイリアスの計測器を管理テーブルから解除する構成管理コマンドです。対象エイリアスが接続中の場合は先に安全切断（`Disconnect()`）を行ってから破棄します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, [ステップキー], LxiMulti_Remove, "[Alias]"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 必須/任意 | 説明・制約 |
| :--- | :--- | :---: | :--- |
| 第 1 引数 | `Alias` | 必須 | 登録解除する計測器のエイリアス名（例: `"PSU1"`）。 |

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 第 1 引数で `$PARAMキー$` による動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用。
* **エイリアス（別名）**: `Analysis_LxiMulti_Remove`, `Sqn_LxiMulti_Remove`

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

※COMMAND ブロック配下の子要素行（PARAM, SEQUENCE）は必ず行頭カンマから開始し、スペースインデントや行末コメント（`;`）は記述しないでください。

```csv
COMMAND, "SAMPLE_LXIMULTI_REMOVE", "RES"
,PARAM, "RES", Work, "結果", "OK"
,SEQUENCE, 010, LxiMulti_Add, "TMP_DMM", "LxiRaw", "192.168.0.20", 5025
; 不要になったエイリアスを安全切断＆登録解除
,SEQUENCE, 020, LxiMulti_Remove, "TMP_DMM"
,SEQUENCE, 030, Exit, "$RES$", 0
```

### 実行時の挙動・変数変化

* **実行前の状態**: `"TMP_DMM"` が `LxiMultiManager.Shared` に登録されている状態。
* **実行後の状態**: 接続中セッションが切断され、`"TMP_DMM"` が管理テーブルから削除されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Driver as "TermSequenceDriver (実行エンジン)"
    participant Cmd as "LxiMulti_RemoveCommand"
    participant Mgr as "LxiMultiManager.Shared"

    Driver->>Driver: ライセンス検証 (ValidateStep)
    Driver->>Cmd: Func(parent, param)
    activate Cmd
    Cmd->>Cmd: IsExtensionLicensed("LxiMulti") ＆ ValidateParamRange(1, 1)
    Cmd->>Mgr: Remove(alias)
    Mgr->>Mgr: 接続中なら Disconnect() 実行後にテーブルから削除
    Mgr-->>Cmd: 解除完了
    Cmd-->>Driver: 正常完了 (IsCommandGo = true)
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **ライセンス・引数検証**: `LxiMulti` 未認証時は `-100`、引数不足・超過（`ValidateParamRange(1, 1)` 違反）時は停止します。
2. **未登録エイリアスの安全処理**: 既に削除済み・未登録のエイリアスを指定しても例外クラッシュさせず安全に終了します。

---

## 🧪 ユニットテスト仕様

コマンド実装クラス（`LxiMultiCommands.cs` 内の `LxiMulti_RemoveCommand`）に定義された `RunUnitTest()` により、以下の自己診断テストを実施します。

| テスト項目 | 検証内容 | 期待結果 |
| :--- | :--- | :--- |
| **コマンド名定義検証** | `!string.IsNullOrEmpty(cmd.Name)` を検証 | 正規コマンド名 `"LxiMulti_Remove"` が非空であること |
| **null 防御呼び出し検証** | `cmd.Func(null, null)` を実行 | 例外を送出せず安全にリターンすること |