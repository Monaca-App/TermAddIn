# コマンドリファレンス：Usb_ReadBlock

## 1. 概要

`Usb_ReadBlock` は、`TermAnalysis.Usbtmc`（USBTMC / USB488 通信拡張）が提供する、IEEE 488.2 Definite-Length Block 波形・バイナリデータを抽出するマクロコマンドです。別名として `Analysis_Usb_ReadBlock` / `Sqn_Usb_ReadBlock` が登録されています。

---

## 2. 書式・パラメータ仕様

```csv
,SEQUENCE, [ステップキー], Usb_ReadBlock, <波形クエリ>, [出力変数], [TimeoutMs], [エイリアス]
```

| 引数位置 | パラメータ名 | 型 | 説明 |
| :---: | :--- | :--- | :--- |
| 1 | 波形クエリ（必須） | 文字列 | バイナリブロックを返す SCPI クエリ（例：`CURVE?`） |
| 2 | 出力変数（省略可） | 文字列（キー名） | 抽出済みデータ（CSV バイト列）の格納先パラメータ名 |
| 3 | TimeoutMs（省略可） | 整数 | タイムアウト ms（既定 `5000`） |
| 4 | エイリアス（省略可） | 文字列 | 対象セッションエイリアス |

---

## 3. 特殊置換規約

* **動的変数展開（`$`）**: 入力引数内の `$` は実行時にパラメータ辞書から動的置換されます。
* **格納先キー指定**: 出力変数引数には `$` を付けない生のパラメータキー名を指定します。

---

## 4. 動作例

```csv
,SEQUENCE, STEP4, Usb_ReadBlock, CURVE?, WAVE_DATA, 5000, OSC1
```

* **実行前の状態**: USBTMC セッションが利用可能（または `Usb_Scan` / `Usb_Open` 開始前）な状態です。
* **実行後の状態**: IEEE 488.2 ヘッダ（`#nXXXX...`）を除去したデータ列が `WAVE_DATA` へ格納されます。

---

## 5. 動作フロー

```mermaid
sequenceDiagram
    autonumber
    participant Seq as "SequenceEngine"
    participant Cmd as "Usb_ReadBlock"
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