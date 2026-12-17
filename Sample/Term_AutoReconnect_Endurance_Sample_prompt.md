# Term_AutoReconnect_Endurance_Sample AI 自動生成指示書 兼 サンプルガイド

> **生成AI**: Antigravity (Gemini 3.1 Pro (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、Monaca TermAddIn の **長時間試験向け自動再接続 ＆ ハートビート監視（T-4）** と組み合わせ、耐久・エージング試験中の瞬断や一時的な応答タイムアウト発生時にもリトライ・再接続によってシーケンスを停止させず完走させることを検証するサンプルです。

### 同梱ファイル一覧

* `Term_AutoReconnect_Endurance_Sample.csv`: 自動再接続・耐久試験マクロスクリプト（Shift-JIS / CRLF）
* `Term_AutoReconnect_Endurance_Sample.xlsx`: 自動再接続・耐久試験実行用 Excel ワークブック
* `Term_AutoReconnect_Endurance_Sample_prompt.md`: 本サンプルガイド兼 AI 自動生成指示書（UTF-8 with BOM / CRLF）
* `DMM_LxiRaw.xml`: 自動再接続（指数バックオフ）・ハートビート監視設定付き通信プロファイル XML（UTF-8 with BOM / CRLF）
* `TermEmu_SCPI.temu.xml`: `TermEmulator` 用 SCPI 仮想 DMM プロファイル（TCP `127.0.0.1:5025`・障害注入テスト用、UTF-8 with BOM / CRLF）

### 参照ドキュメント

* `Manual/Apr/TermAddIn/マクロスクリプト取扱説明書.Md`
* `Manual/Apr/TermAddIn/LXI/LxiRaw/LxiRaw_Open.Md`
* `Manual/Apr/TermAddIn/LXI/LxiRaw/LxiRaw_Query.Md`

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語を標準とし、`.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` は **UTF-8 with BOM ＋ CRLF** で保存する。
* `PARAM` 6 大鉄則、`PARAM` と `SEQUENCE` 間の空行 1 行区切り、独立行コメント原則、正式コマンド名厳守（`LxiRaw_*` および共通 `Core` コマンドのみ）を遵守する。
* ローカル絶対パスおよび機密情報の記載を禁止する。

## 3. 対象仕様および `TITLE`・接続条件定義

* `TITLE`: `"Term_AutoReconnect_Endurance_Sample - 長時間耐久試験・自動再接続"`
* 対象プロトコル: LXI Raw Socket（TCP `127.0.0.1:5025`）
* 推奨ポリシー設定（`TermPropertiesForm` 詳細設定またはプロファイル XML）:
  * 自動再接続: ON / リトライ間隔 `2000ms` / 最大リトライ回数 `5` / 指数バックオフ ON（上限 `30000ms`）
  * ハートビート監視: ON / 間隔 `10000ms` / 確認コマンド `*IDN?`

## 4. 実装すべき `COMMAND` ブロックと設計仕様

1. `ENDUR_LXI_OPEN`: `LxiRaw_Open` で接続し、初期疎通（`*IDN?`）を確認する。
2. `ENDUR_RUN_CYCLE`: 指定サイクル数（`COUNT`）だけ `:READ?` を実行し、異常・タイムアウト時は指定リトライ回数まで `LxiRaw_Close` → `Wait` → `LxiRaw_Open` で自動再接続して測定を継続する。
3. `ENDUR_LXI_CLOSE`: 試験終了後に `LxiRaw_Close` で切断する。

## 5. 実機レス実行・再現手順（エミュレータ／模擬モード連携）

1. `TermPropertiesForm` の「▶ 詳細設定（有識者向け）」を展開し、「長時間試験向け 自動再接続 ＆ ハートビート監視」を有効化します（または `DMM_LxiRaw.xml` を読み込みます）。
2. `TermEmulator.exe` で LXI Raw（`127.0.0.1:5025`）を開始し、障害注入（一時切断／3 回目成功）を有効にします。
3. `Term_AutoReconnect_Endurance_Sample.csv` を読み込み、`ENDUR_LXI_OPEN` → `ENDUR_RUN_CYCLE` → `ENDUR_LXI_CLOSE` を実行して、一時障害後も自動再接続で全サイクルが完走することを確認します。

## 6. 出力チェックリスト・検証要件

* `.csv` が Shift-JIS（BOM なし）＋ CRLF であること。
* リトライ回数上限（`MAX_RETRY`）による安全な終了分岐を備えていること。
* すべての `COMMAND` 名が `ENDUR_*` プレフィックスで一意であること。
