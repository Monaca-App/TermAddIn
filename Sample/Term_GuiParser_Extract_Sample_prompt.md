# Term_GuiParser_Extract_Sample AI 自動生成指示書 兼 サンプルガイド

> **生成AI**: Antigravity (Gemini 3.1 Pro (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、Monaca TermAddIn の **GUI 応答パーサ・ルールビルダー（T-2）** で自動生成した `Get_Line` / `Set_Data` 抽出ステップを用いて、カンマ区切り複数値・固定長・ヘッダ付き応答電文から測定値を正確に抽出するサンプルです。

### 同梱ファイル一覧

* `Term_GuiParser_Extract_Sample.csv`: 応答電文パース抽出マクロスクリプト（Shift-JIS / CRLF）
* `Term_GuiParser_Extract_Sample.xlsx`: 応答抽出シーケンス実行用 Excel ワークブック
* `Term_GuiParser_Extract_Sample_prompt.md`: 本サンプルガイド兼 AI 自動生成指示書（UTF-8 with BOM / CRLF）
* `Term_GuiParser_ResponseLog.txt`: GUI 応答パーサ・ルールビルダー用 模擬応答ログサンプル（カンマ区切り・固定長・ヘッダ付き応答、UTF-8 with BOM / CRLF）

### 参照ドキュメント

* `Manual/Apr/TermAddIn/マクロスクリプト取扱説明書.Md`
* `Manual/Apr/TermAddIn/General/Comm/Com_Send.Md`
* `Manual/Apr/TermAddIn/General/Comm/Com_WaitPrompt.Md`

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語を標準とし、`.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` は **UTF-8 with BOM ＋ CRLF** で保存する。
* `PARAM` 6 大鉄則、`PARAM` と `SEQUENCE` 間の空行 1 行区切り、独立行コメント原則、正式コマンド名厳守（`Com_*` および共通 `Core` コマンドのみ）を遵守する。
* ローカル絶対パスおよび機密情報の記載を禁止する。

## 3. 対象仕様および `TITLE`・接続条件定義

* `TITLE`: `"Term_GuiParser_Extract_Sample - GUI応答パーサ抽出"`
* 対象プロトコル: 汎用シリアル（COM10 / 9600,N,8,1 / CRLF）
* 対象応答例:
  * カンマ区切り: `OK,CH1,+1.23456E+00,V,PASS`
  * 固定長（重量計）: `ST,GS,+0012.345g`

## 4. 実装すべき `COMMAND` ブロックと設計仕様

1. `PARSER_COM_OPEN`: 通信条件を設定して COM ポートを開く。
2. `PARSER_EXTRACT_CSV`: `MEAS:ALL?` 応答のカンマ区切り電文から 3 列目（インデックス 2）の数値を `Get_Line` + `Set_Data` で抽出する。
3. `PARSER_EXTRACT_FIXED`: 固定長応答からプレフィックス指定 `Set_Data` で数値部のみを抽出する。
4. `PARSER_COM_CLOSE`: COM ポートを閉じる。

## 5. 実機レス実行・再現手順（エミュレータ／模擬モード連携）

1. `TermMainForm` のメニュー［支援ツール］→［GUI 応答パーサ・ルールビルダー...］（またはコマンド編集画面のテンプレートメニュー）を開きます。
2. サンプル電文を貼り付け、抽出したい箇所をマウス選択またはカンマ区切りインデックス指定してプレビューを確認します。
3. `TermEmulator.exe` で仮想 COM チャネルを開始し、`Term_GuiParser_Extract_Sample.csv` を読み込んで `PARSER_COM_OPEN` → `PARSER_EXTRACT_CSV` → `PARSER_EXTRACT_FIXED` → `PARSER_COM_CLOSE` を実行します。

## 6. 出力チェックリスト・検証要件

* `.csv` が Shift-JIS（BOM なし）＋ CRLF であること。
* `Get_Line` および `Set_Data` の引数順が公式マクロスクリプト仕様に一致すること。
* すべての `COMMAND` 名が `PARSER_*` プレフィックスで一意であること。
