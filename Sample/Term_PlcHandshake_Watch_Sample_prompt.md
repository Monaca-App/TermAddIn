# Term_PlcHandshake_Watch_Sample AI 自動生成指示書 兼 サンプルガイド

> **生成AI**: Antigravity (Gemini 3.1 Pro (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、Monaca TermAddIn の **PLC レジスタ・ライブウォッチ ＆ ビット待機支援（T-3）** と連携し、三菱 MELSEC MC プロトコル（3E フレーム）で「開始ビット（`M10`）ON 待ち → 測定値レジスタ（`D100`）読出 → 完了ビット（`M11`）ON 書込」のハンドシェイクシーケンスを実行するサンプルです。

### 同梱ファイル一覧

* `Term_PlcHandshake_Watch_Sample.csv`: MC プロトコル 3E ハンドシェイクマクロスクリプト（Shift-JIS / CRLF）
* `Term_PlcHandshake_Watch_Sample.xlsx`: PLC ハンドシェイク実行用 Excel ワークブック
* `Term_PlcHandshake_Watch_Sample_prompt.md`: 本サンプルガイド兼 AI 自動生成指示書（UTF-8 with BOM / CRLF）
* `PLC_MC3E.xml`: `TermProfileStore` 準拠の MELSEC MC 3E 通信プロファイル XML（TCP `127.0.0.1:5002`、`--profile=PLC_MC3E` 用、UTF-8 with BOM / CRLF）
* `MC3E_Handshake.temu.xml`: `TermEmulator` 用 MELSEC MC 3E 仮想 PLC プロファイル（TCP `127.0.0.1:5002`、UTF-8 with BOM / CRLF）

### 参照ドキュメント

* `Manual/Apr/TermAddIn/マクロスクリプト取扱説明書.Md`
* `Manual/Apr/TermAddIn/PLC/MelcoMC/Mc_ReadBit.Md`
* `Manual/Apr/TermAddIn/PLC/MelcoMC/Mc_ReadWord.Md`
* `Manual/Apr/TermAddIn/PLC/MelcoMC/Mc_WriteBit.Md`

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語を標準とし、`.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` は **UTF-8 with BOM ＋ CRLF** で保存する。
* `PARAM` 6 大鉄則、`PARAM` と `SEQUENCE` 間の空行 1 行区切り、独立行コメント原則、正式コマンド名厳守（`Mc_*` および共通 `Core` コマンドのみ）を遵守する。
* ローカル絶対パスおよび機密情報の記載を禁止する。

## 3. 対象仕様および `TITLE`・接続条件定義

* `TITLE`: `"Term_PlcHandshake_Watch_Sample - PLC ハンドシェイク監視"`
* 対象プロトコル: 三菱 MELSEC MC プロトコル 3E（TCP `127.0.0.1:5002` / Binary）
* デバイス割り当て: 開始ビット `M10`、測定値レジスタ `D100`、完了ビット `M11`

## 4. 実装すべき `COMMAND` ブロックと設計仕様

1. `PLCHS_MC_OPEN`: `Mc_Mode` / `Mc_Open` で PLC へ接続する。
2. `PLCHS_HANDSHAKE_RUN`: `M10` が `1` になるまでポーリング待機し（最大リトライ上限付き）、ON 検知後に `D100` を読み出して `RESULT_DATA` へ出力し、完了ビット `M11` へ `1` を書き込む。
3. `PLCHS_MC_CLOSE`: `Mc_Close` で接続を終了する。

## 5. 実機レス実行・再現手順（エミュレータ／模擬モード連携）

1. `TermEmulator.exe` を起動し、MC プロトコル 3E（TCP `127.0.0.1:5002`）チャネルを開始して `M10=1`、`D100=1234` を設定します。
2. `TermMainForm` のメニュー［支援ツール］→［PLC レジスタ・ライブウォッチ ＆ ビット待機支援...］を開き、`M10` / `D100` / `M11` の監視リストとハンドシェイク雛形を確認します。
3. `Term_PlcHandshake_Watch_Sample.csv` を読み込み、`PLCHS_MC_OPEN` → `PLCHS_HANDSHAKE_RUN` → `PLCHS_MC_CLOSE` を実行して `D100` の値が取得され `M11` が ON になることを確認します。

## 6. 出力チェックリスト・検証要件

* `.csv` が Shift-JIS（BOM なし）＋ CRLF であること。
* ポーリング待機ループにタイムアウト／最大回数ガードがあり無限ループにならないこと。
* すべての `COMMAND` 名が `PLCHS_*` プレフィックスで一意であること。
