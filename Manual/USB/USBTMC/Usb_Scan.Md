# コマンドリファレンス：Usb_Scan

## 1. 概要

`Usb_Scan` は、`TermAnalysis.Usbtmc`（USBTMC / USB488 通信拡張）が提供する、接続中の USBTMC 機器を自動検出し VISA リソース一覧を取得するマクロコマンドです。別名として `Analysis_Usb_Scan` / `Sqn_Usb_Scan` が登録されています。

---

## 2. 書式・パラメータ仕様

```csv
,SEQUENCE, [ステップキー], Usb_Scan, [出力変数]
```

| 引数位置 | パラメータ名 | 型 | 説明 |
| :---: | :--- | :--- | :--- |
| 1 | 出力変数（省略可） | 文字列（キー名） | 検出結果（`;` 区切り VISA リソース一覧）の格納先パラメータ名 |

---

## 3. 特殊置換規約

* **動的変数展開（`$`）**: 入力引数内の `$` は実行時にパラメータ辞書から動的置換されます。
* **格納先キー指定**: 出力変数引数には `$` を付けない生のパラメータキー名を指定します。

---

## 4. 動作例

```csv
,SEQUENCE, STEP1, Usb_Scan, DEV_LIST
```

* **実行前の状態**: USBTMC セッションが利用可能（または `Usb_Scan` / `Usb_Open` 開始前）な状態です。
* **実行後の状態**: `DEV_LIST` に `USB0::0x2A8D::0x0101::MY000001::INSTR` 等の VISA リソース文字列が格納されます。

---

## 5. 動作フロー

```mermaid
sequenceDiagram
    autonumber
    participant Seq as "SequenceEngine"
    participant Cmd as "Usb_Scan"
    participant Mgr as "UsbtmcSessionManager"
    Seq->>Cmd: Func(parent, param)
    Cmd->>Cmd: ライセンス・引数範囲検証
    alt 検証成功
        Cmd->>Mgr: USBTMC / USB488 トランスポート操作
        Mgr-->>Cmd: 実行結果 / 応答データ
        Cmd-->>Seq: パラメータ格納・正常終了
    else 検証失敗または通信例外
        Cmd-->>Seq: SetErrorAndHalt(-1, message)
    end
```

---

## 6. エラーハンドリング

| 発生条件 | 動作・戻り状態 |
| :--- | :--- |
| ライセンス未認証 | `LxiCommandHelper.EnsureLicensed` によりエラー記録しシーケンスを停止します。 |
| 引数個数範囲外・通信例外 | `ErrorLogger.LogCritical` へ例外を記録し `param.SetErrorAndHalt(-1, ex.Message)` で安全停止します。 |

---

## 7. ユニットテスト仕様

| ケース No. | テスト内容 | 期待結果 |
| :---: | :--- | :--- |
| 1 | `ErrorLogger.MinimumLevel != LogLevel.Test` ガード判定 | 副作用なく即座に `true` を返却 |
| 2 | `param == null` 異常入力に対する防御実行および `finally` セッション復元 | 例外未送出で安全終了しセッションを確実にクローズ |