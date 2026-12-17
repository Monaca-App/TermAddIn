# Term_ProfileLaunch_Sample AI 自動生成指示書 兼 サンプルガイド

> **生成AI**: Antigravity (Gemini 3.1 Pro (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、Monaca TermAddIn の **通信プロファイル XML 外部化 ＆ `--profile=` 起動対応（T-1）** を体験するための公式サンプルです。Excel シート上の環境起動ボタンまたは `Term.exe` コマンドラインから `--profile=DMM_LxiRaw` を指定することで、LXI Raw Socket（`127.0.0.1:5025`）設定と自動再接続設定を自動適用し、即座に計測シーケンスを実行できます。

### 同梱ファイル一覧

* `Term_ProfileLaunch_Sample.csv`: LXI Raw Socket DMM 向けマクロスクリプト（Shift-JIS / CRLF）
* `Term_ProfileLaunch_Sample.xlsx`: 環境起動ボタン・計測シーケンス実行用 Excel ワークブック
* `Term_ProfileLaunch_Sample_prompt.md`: 本サンプルガイド兼 AI 自動生成指示書（UTF-8 with BOM / CRLF）
* `DMM_LxiRaw.xml`: `TermProfileStore` 準拠の通信プロファイル XML（`--profile=DMM_LxiRaw` 用、UTF-8 with BOM / CRLF）
* `TermEmu_SCPI.temu.xml`: `TermEmulator` 用 SCPI 仮想 DMM プロファイル（TCP `127.0.0.1:5025`、UTF-8 with BOM / CRLF）

### 参照ドキュメント

* `Manual/Apr/TermAddIn/マクロスクリプト取扱説明書.Md`
* `Manual/Apr/TermAddIn/LXI/LxiRaw/LxiRaw_Open.Md`
* `Manual/Apr/TermAddIn/LXI/LxiRaw/LxiRaw_Query.Md`

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語を標準とし、`.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` / `.xml` は **UTF-8 with BOM ＋ CRLF** で保存する。
* `PARAM` 6 大鉄則（6 種データ型・表示名／初期値必須・`List` 内生カンマ禁止・日本語表示名・`Work` 分離）および `PARAM` 行と `SEQUENCE` 行の空行 1 行区切りを厳守する。
* 独立行コメント原則（行頭 `;`）、正式コマンド名厳守（`LxiRaw_*` および共通 `Core` コマンドのみ）、単一ドメイン排他原則を遵守する。
* ローカル絶対パスおよび平文認証情報の記載は厳禁とする。

## 3. 対象仕様および `TITLE`・接続条件定義

* `TITLE`: `"Term_ProfileLaunch_Sample - DMM LXI Raw プロファイル起動"`
* 対象プロトコル: LXI Raw Socket（TCP 5025 / `127.0.0.1`）
* プロファイル指定例: `P1 --profile=DMM_LxiRaw` または `P1 --profile=.\DMM_LxiRaw.xml`

## 4. 実装すべき `COMMAND` ブロックと設計仕様

1. `PROF_DMM_OPEN`: `LxiRaw_Open` で接続し、`*IDN?` により機器 ID を確認する。
2. `PROF_DMM_MEAS_DCV`: レンジ・積分時間（NPLC）・取得回数・周期・タイムスタンプ有無を受け取り、ループで `:READ?` を実行して `RESULT_DATA` へ出力する。
3. `PROF_DMM_CLOSE`: `LxiRaw_Close` でセッションを安全に切断する。

## 5. 実機レス実行・再現手順（エミュレータ／模擬モード連携）

1. `DMM_LxiRaw.xml` を `%USERPROFILE%\Desktop\Monaca\Term\DMM_LxiRaw.xml` へ配置（または CSV と同フォルダに配置）します。
2. `TermEmulator.exe` を起動し、LXI Raw（TCP `127.0.0.1:5025` / SCPI 応答ルール）のチャネルを開始します。
3. `Term.exe --profile=DMM_LxiRaw --file=Term_ProfileLaunch_Sample.csv` で起動するか、Excel シートの環境起動ボタン（オプション欄に `P1 --profile=DMM_LxiRaw`）をクリックします。
4. `PROF_DMM_OPEN` → `PROF_DMM_MEAS_DCV` → `PROF_DMM_CLOSE` を順に実行し、DC 電圧測定値が正常取得されることを確認します。

## 6. 出力チェックリスト・検証要件

* `.csv` が Shift-JIS（BOM なし）＋ CRLF であること。
* `DMM_LxiRaw.xml` が UTF-8 with BOM ＋ CRLF であり、`TermProfileStore.LoadProfileFromPath` で XXE 防御付き読込に成功すること。
* すべての `COMMAND` 名が `PROF_DMM_*` プレフィックスで一意であること。
