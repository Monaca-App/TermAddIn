<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# TermAddIn - Excel シリアル・ネットワーク・PLC・LXI・USBTMC 通信制御アドイン

👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VSTO%20Add--In-orange.svg)]()
[![License](https://img.shields.io/badge/Trial-Free%20Trial%20Available-brightgreen.svg)]()

## 📖 概要

**TermAddIn** は、Microsoft Excel のワークシート上から RS-232C シリアル接続機器、TCP/IP ネットワーク機器（Telnet）、産業用 PLC（Modbus RTU/ASCII/TCP・三菱電機 MELSEC・オムロン SYSMAC・キーエンス KV）、LAN（LXI 規格）計測器、および USB（USBTMC / USB488）計測器の通信制御シーケンスを構築・実行・データ収集できる Excel VSTO アドインです（ネットワーク通信は **IPv4 / IPv6 デュアルスタック標準対応** ）。

プログラミング言語による面倒なコーディングやマクロ（VBA）の開発を行うことなく、 **使い慣れた Excel のセルにコマンドとパラメータを入力するだけ** で、機器への電文送信、プロンプト待機、レジスタ読出・書込、測定値のセル自動展開、一括シーケンス実行がすべて Excel 上で完結します。

> [!IMPORTANT]
> ### 💡 本アドイン最大の設計思想・特長
> **「VBAマクロ・ActiveX コントロールに一切依存せず、セル内ハイパーリンク立体ボタンを VSTO アドイン側から制御することで、標準のマクロ無効ブック形式（`.xlsx`）のままでシーケンスボタンを配置・保存・動作できる」**
> 
> * **セキュリティ警告・ブロックの完全回避**: 近年の Windows / Office 環境ではマクロ有効ブック（`.xlsm`）に対するセキュリティ制限（信頼できない発行元のブロック、インターネット属性・MOTW によるマクロ強制停止等）が極めて厳格化されています。本アドインはブック側に一切のマクロ（VBA）を含まないため、 **標準の `.xlsx` ファイルとして何らセキュリティ警告を受けることなく安全に作成・保存・運用・社内共有** できます。
> * **VBE・マクロ保守の手間ゼロ**: Excel のバージョン差異による VBE 参照設定エラーやマクロコード破損のリスクがなく、長期にわたる検査・計測システムの安定稼働を実現します。

> [!NOTE]
> **詳細マニュアルのご案内**  
> 各種機能の詳しい使い方やサンプル構成については、[サンプル解説書](./Manual/サンプル解説書.Md) ・ [Excelアドイン取扱説明書](./Manual/Excelアドイン取扱説明書.Md) をご参照ください。

---

## ✨ 主な機能・特徴

### 1. VBAマクロ完全非依存 ＆ 標準 `.xlsx` での完全動作
* 本アドイン最大の強みとして、Excel シート上に動的配置されるコマンド実行ボタン（ActiveX 非依存のセル内ハイパーリンク立体ボタン）の制御・イベントハンドリングはすべてアドイン（VSTO / .NET）側から制御されます（旧版 ActiveX ブックもリボンの「スタイル適用 / ボタン整列」からワンクリック移行可能）。
* そのため、ブックをマクロ有効形式（`.xlsm`）に変換することなく、 **普段使いの標準的な `.xlsx` 形式のままシーケンスボタンの配置・保存・実行がすべて完結** します。マクロの実行許可設定やセキュリティポリシーに縛られない、極めて高い利便性と安全性を両立しています。

### 2. プラグイン型エクステンション拡張アーキテクチャ（全 14 種通信プロトコル公開中 ＆ 今後も拡張予定）
* **機能ドメイン単一 DLL（ExtAnalysis）構造**: TermAddIn は各通信機能が独立したエクステンション（DLL）として分離されており、必要な機能のみをロードして安全かつ軽量に稼働します。
* **公開中の汎用通信・PLC エクステンション（7 種）**:
  * **[RS-232C / UART シリアル通信（`Comm`）](https://github.com/Monaca-App/TermAddIn_Comm)**: ボーレート、パリティ、データ長、ストップビット、フロー制御（RTS/CTS, XON/XOFF）、終端デリミタ（CR / CRLF）、ASCII / バイナリ透過モードを柔軟に制御し、組込基板や計測器との対話通信を実現します。
  * **[TCP/IP Telnet ソケット通信（`Telnet`）](https://github.com/Monaca-App/TermAddIn_Telnet)**: ネットワーク機器や産業用コントローラに対して IP アドレス・ポート番号指定でソケット接続し、NVT（IAC コマンド）自動ネゴシエーションやプロンプト待機を行えます。
  * **[Modbus 通信制御（`Modbus`）](https://github.com/Monaca-App/TermAddIn_Modbus)**: **Modbus RTU** 、 **Modbus ASCII** 、および **Modbus TCP** の全3モードに対応。CRC-16 / LRC チェックサムや MBAP ヘッダを自動生成・検証し、保持レジスタ（FC03）・入力レジスタ（FC04）の読出および単一・複数レジスタ書込をコマンド1行で実行できます。
  * **[三菱電機 MELSEC 計算機リンク（`Melco`）](https://github.com/Monaca-App/TermAddIn_Melco)**: 形式 1 〜 形式 5 の全プロトコルフレームを完全網羅。要求・応答フレーム送受信、ENQ / ACK / NAK 制御、サムチェック自動算出・照合に加え、直感的なデバイス名（D100, M0 等）でアクセス可能な高水準コマンド群を提供します。
  * **[三菱電機 MELSEC MCプロトコル通信（`MelcoMC`）](https://github.com/Monaca-App/TermAddIn_MelcoMC)**: イーサネット経由の業界標準 **MC プロトコル（QnA 互換 3E/4E フレーム・TCP/IP バイナリ交信）** に完全対応。シーケンサ CPU や Ethernet ユニット直結でワード・ビットデバイスの高速一括読出・書込を実行できます。
  * **[オムロン FINS / Sysmac 通信（`Omron`）](https://github.com/Monaca-App/TermAddIn_Omron)**: **FINS/UDP（ポート 9600）** 、 **FINS/TCP（自動ノード通知ハンドシェイク付き）** 、および **シリアル HostLink（FCS 自動計算）** の全3方式に対応。SYSMAC CS/CJ/CP/NJ/NX シリーズの各メモリエリア（DM, CIO, WR, HR, AR, EM 等）をコマンド1行で制御できます。
  * **[キーエンス KV 上位リンク通信（`Keyence`）](https://github.com/Monaca-App/TermAddIn_Keyence)**: **Ethernet TCP/UDP 上位リンク（標準ポート 8501）** および **RS-232C シリアル上位リンク（自動 `CR`/`CQ` 対応）** に対応。KV-8000〜KV-Nano の DM/EM/W/MR/R 等をデータ形式サフィックス（`.U`/`.S`/`.H`/`.D`/`.L`）付きで高速制御できます。
* **公開中の LAN（LXI 規格）計測器制御エクステンション群（6 種・選択購入方式）**:
  * **[LAN 計測器・基本通信 ①：`LxiRaw`（SCPI Raw Socket）](https://github.com/Monaca-App/TermAddIn_LxiRaw)**: 外部 VISA ドライバ不要で TCP 5025 等による SCPI 自動計測・IEEE 488.2 バイナリブロック取得を実現（mDNS 自動発見・LXI XML 識別・計測器仕様書 PDF からのコマンド定義 CSV 自動生成 AI プロンプト対応）。
  * **[LAN 計測器・基本通信 ②：`LxiVxi11`（VXI-11 / ONC RPC）](https://github.com/Monaca-App/TermAddIn_LxiVxi11)**: Portmapper 111 / XDR による LXI Core 準拠通信、帯域外 STB・Clear・Trigger・Lock 制御を VISA レスで実現。
  * **[LAN 計測器・基本通信 ③：`LxiHiSlip`（HiSLIP / TCP 4880）](https://github.com/Monaca-App/TermAddIn_LxiHiSlip)**: 同期・非同期 2 チャネルおよび LXI 1.6 TLS 2.0 暗号化対応の高速大容量波形転送・厳格ロック制御。
  * **[LAN 計測器・LXI 拡張 ④：`LxiEvent`（LAN Event & Event Logs）](https://github.com/Monaca-App/TermAddIn_LxiEvent)**: UDP マルチキャスト `224.0.23.159:5044` / TCP による配線レス同期トリガおよびイベントログ取得。
  * **[LAN 計測器・LXI 拡張 ⑤：`LxiSync`（IEEE 1588 PTPv2 & WTB）](https://github.com/Monaca-App/TermAddIn_LxiSync)**: PTP 同期状態監視・未来時刻指定一斉トリガ・タイムスタンプ整列・Wired Trigger Bus（`LXI0`〜`LXI7`）制御。
  * **[LAN 計測器・運用拡張 ⑥：`LxiMulti`（マルチ機器並列制御）](https://github.com/Monaca-App/TermAddIn_LxiMulti)**: 電源・DMM・オシロ等の複数 LXI 計測器の同時セッション保持・一斉トリガ・並列クエリ統括。
* **公開中の USB（USBTMC / USB488）計測器制御エクステンション（1 種・選択購入方式）**:
  * **[USB 計測器通信：`USBTMC`（WinUSB 直接制御・VISA 不要）](https://github.com/Monaca-App/TermAddIn_USBTMC)**: NI-VISA 不要で Windows 標準 WinUSB から USB 接続 DMM・オシロ・電源を制御。VISA リソーススキャン・IEEE 488.2 バイナリブロック波形取得・SRQ/STB・オフライン模擬、および `GpibAddIn` からの `USB0::...::INSTR` 透過連携に対応。
* **将来拡張予定のエクステンション（順次拡張予定）**:
  * **無線・IoT 計測エクステンション（`BLE` / `Wireless`）**: Bluetooth Low Energy / SPP による無線センサロギング。

### 3. プロンプト自動待機・受信データ抽出（sscanf / sprintf 2次元展開）
* 相手機器から特定の応答プロンプト（例: `"OK"`, `">"`, `"login:"` 等）が返るまで非同期で待機し、タイムアウト時には指定ラベルへ自動分岐する堅牢な対話制御が可能です。
* 受信した電文は共通受信ワークバッファへ自動格納され、`Set_Data` コマンドの書式指定によって必要な数値やステータスだけを抽出し、Excel セルへ直接展開できます。

### 4. セル単位でテストシーケンスを簡単構築
* リボンメニューの「シーケンス配置」をクリックするだけで、コマンド実行ボタン・ウェイト・コマンド名・結果セル・パラメータ枠がシート上に自動生成されます。
* リスト型のパラメータには Excel の入力規則（ドロップダウンリスト）が自動適用され、入力ミスを防ぎます。

### 5. 単発実行 ＆ 4列制御ブロックによる一括・ステップ実行
* **個別実行**: 各コマンド行の左端にある「実行」ボタン（セル内ハイパーリンク立体ボタン）をクリックすれば、その行のコマンドだけを単体テストできます。
* **一括連続実行（Start）／ 1ステップ実行（Step）**: 「Startボタン配置」で生成される **4 列制御ブロック（`Start` ボタン・`Step` ボタン・`開始位置`・`現在位置`）** により、指定した開始位置からの連続自動実行、1 行ずつのステップデバッグ実行、および中断箇所（`現在位置`）からの途中再開を行えます。

### 6. 取得データのリアルタイム・自動セル展開
* 機器からの取得データやレジスタ読出値は、シーケンス行の結果セル（Result列）へリアルタイムに書き込まれます。
* 複数データや二次元配列データ（連続レジスタ読出値やタイムスタンプ付きログデータなど）は、指定セルを起点として縦横のセル範囲へ自動的に展開されます。

### 7. セル装飾・スタイルの自動保存＆テンプレート化
* セルの背景色、罫線（太さ・線種・色）、フォント、列幅、配置などを好みにデザインしたあと、「スタイル保存」ボタンを押すだけでテンプレートとして設定ファイルへ保存されます。
* 次回以降の「シーケンス配置」時には、保存されたスタイルが自動適用されます。

### 8. 完全なファイル互換性（ライセンス無PC作成Excelのシームレス動作）
* ライセンスの無いPC（評価版環境や出張先・テレワーク用ノートPC等）で作成・編集したExcelファイル（シーケンスシート）であっても、 **ライセンスの有るPC（本番検査PCや製造ライン等）で開けば、一切の制限なくそのまま問題なく動作・実機自動通信が可能** です。
* シーケンスデータは標準のExcelセル情報として保持されるため、ライセンスの有無によるファイルロックや破損等の心配がなく、「自席のノートPCでシーケンスを作成し、検査ラインのライセンスPCで本番実行する」という柔軟な分業・運用を実現できます。

### 9. 多言語UI対応（日本語 / 英語 / 自動判別）
* メイン画面のメニュー（`[設定]` ➔ `[設定...]`）から、画面表示言語を **「日本語」「英語」「自動判別（OS設定準拠）」** から自由に切り替え可能です。
* 言語を切り替えると、メイン画面・コマンド編集画面・プロパティ設定画面・Excelリボンメニューの表示ラベルがリアルタイムに即座に更新され、設定は次回起動時も保持されます。

### 10. 通常 Excel ファイルの高速オープン・オーバーヘッド防止（除外キャッシュ）
* `.csv` やテキスト形式等の非ブック形式は走査を一切行わず **0ms で即座にスキップ** します。
* 本アドインの標準対応形式である `.xlsx`（マクロ無効形式）や `.xlsm` であっても、シーケンスボタンを持たない無関係な通常ファイルは共通除外キャッシュ（`%USERPROFILE%\Desktop\Monaca\IgnoredWorkbooks.txt`）に自動登録され、2回目以降のオープン時の走査を完全に防止します（キャッシュファイルを削除すればいつでも手動リセット可能）。

### 11. 設定変更履歴の自動記録（安心設計・トレーサビリティ保証）
* 誤った通信設定の早期発見や検査ラインでの安心運用のため、COM ポート条件や IP アドレス等の環境設定を変更して保存した際、変更前後の内容が自動的に監査ログファイルへ記録されます。
* ログの保存先フォルダやファイル名は、メイン画面のメニュー（`[設定]` ➔ `[設定エラー履歴...]`）から自由に変更・確認が可能です（既定はデスクトップの `Monaca\info.log`）。

### 12. ドライバ不要の仮想通信中継 ＆ 仮想デバイス・PLC エミュレータ連携（`c2c` / `TermEmulator` 対応）
* 実機のシリアル機器や RS-232C / RS-485 変換ケーブルが手元にない環境でも、公式無償コンパニオンツール **[c2c](https://github.com/Monaca-App/c2c)** を起動するだけで、カーネルドライバの導入や管理者権限なしに仮想 COM ポートペア（例: `COM10` ⇔ `COM11`、8ピン仮想結線対応）や Ethernet 中継を利用できます。
* さらに総合エミュレータ **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** を併用すれば、SCPI 計測器や 12 種プロトコル（PLC / Telnet 6 種：Modbus / MELSEC 計算機リンク / MELSEC MC 3E/4E / Telnet / OMRON FINS・HostLink / KEYENCE KV ＋ LXI 6 種：LxiRaw / LxiVxi11 / LxiHiSlip / LxiEvent / LxiSync / LxiMulti）の仮想スレーブ自動応答、共有デバイスメモリ監視、通信ログからの自動モック再現、および遅延・無応答などの異常系テストまで PC 1 台で実行できます（お持ちの `TermAddIn_*.License` をそのまま相互共用可能）。

---

## 📊 シート上のシーケンス構成

アドインで作成されるシーケンス行は、シートの特定列（A列など）に固定されるのではなく、 **選択したセル（指定セル）を先頭として、その行に横方向へ連続配置** されます（縦2行分で1つのシーケンスコマンド行を構成）。

| セル位置 | 先頭セル（基準） | +1列 | +2列 | +3列 | +4列 | +5列以降 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **役割** | **Label (実行)** | **Wait (待機)** | **Command** | **Result (結果)** | **Param 1** | **Param 2...** |
| **上段セル**<br>*(項目名/Help)* | — | 待機時間(ms) | コマンド名 | 取得結果 | パラメータ名 | パラメータ名 |
| **下段セル**<br>*(設定値/ボタン)* | **[ 実行 ]**<br>*(立体ボタン)* | `500` | `NUM READ` | `0001` | `F90000FF00` | `04010000ZR` |

<br>

| 相対位置 | 項目 | 役割・動作 |
| :---: | :--- | :--- |
| **先頭セル（基準）** | **Label (実行ボタン)** | クリックすることで、その行に記述されたコマンドを単発実行します。 |
| **+1列** | **Wait (待機時間)** | コマンド実行後（事後）のウェイト時間（ミリ秒）を指定します。機器の応答安定待ちに利用します。 |
| **+2列** | **Command (コマンド)** | 実行対象の制御コマンド名（マクロ定義名または通信コマンド）を指定します。 |
| **+3列** | **Result (結果出力)** | 機器から返却されたレスポンスやレジスタ読出値の出力先（セル番地または名前定義）を指定します。 |
| **+4列以降** | **Parameter (パラメータ)** | コマンドに渡す設定値（送信電文、レジスタアドレス、点数等）を入力・選択します。 |

### 💡 Result（結果出力セル）の仕様と運用上の重要な注意点

コマンド実行によって機器から返却された応答データや読出値は、 **+3列目の下段セル（Result設定セル）に指定されたターゲット位置へ自動的に書き込まれます** 。運用にあたっては以下の動作仕様と注意点をご確認ください。

1. **出力先リストの自動表示（データ出力コマンド時）**:
   * コマンド定義に結果出力項目が設定されている場合、シーケンス配置時にブック内の名前定義をスキャンし、 **出力先候補となる名前付きセルの選択ダイアログ** が自動表示されます。
2. **未選択時の動作（セル番地自動設定）**:
   * ダイアログでリストから何も選択せずに [OK]（または [キャンセル]）をクリックした場合、 **そのシーケンス行の結果セル自身のアドレス（例: `D10` など）** が下段セルに自動設定されます。
3. **名前付きセルの事前準備（推奨）**:
   * Excel の標準機能（[数式] ➔ [名前の定義]）を使って測定値の記録先セルに名前（例: `レジスタ読出値_D100` 等）をあらかじめ定義しておくと、配置時のリスト上に表示され、クリックするだけで出力先として紐付けられます。
4. **後からの手動直接入力・変更も可能**:
   * シーケンスを配置した後でも、下段セル（Resultセル）の値は Excel 上で直接キーボードから編集可能です。
5. **⚠️ セル名（番地文字列）運用における注意点（名前付きセルの推奨理由）**:
   * 下段セルに `"B10"` のような通常のセル番地（文字列）を設定している場合、 **シート上で行や列の挿入・削除を行うと、セル内の文字情報自体は自動変更されず `"B10"` のまま残るため、本来意図していた出力先から位置がズレてしまう** 現象が発生します。
   * **「名前付きセル」で出力先を指定しておけば、シート上で行や列の挿入・削除・移動が行われても Excel が自動的にセルの位置を追従するため、取得データが常に正しいセルへ確実に記録されます。長期的な検査シートの保守や行追加を想定する場合は、「名前付きセル」による運用を強く推奨します。**

---

## 🛠️ リボンメニュー機能

Excel 上部に表示される専用リボンタブ（「アドイン」タブ）内の **「ツール」** および **「Term制御」** グループから、以下の機能をワンクリックで呼び出せます（`GpibAddIn` 等と同時導入時は、アドインタブ内に「ツール」「GPIB制御」「Term制御」の各グループが並んで表示されます）。

| グループ | ボタン名 | 機能説明 |
| :--- | :--- | :--- |
| **ツール (`tool`)** | **スタイル保存 (`Save_Style`)** | 現在選択されている行のセル装飾（背景色、罫線、フォント、列幅等）を読み取り、今後の新規作成時の既定テンプレートとして保存します。 |
| **ツール (`tool`)** | **Startボタン配置 (`Start`)** | シート上に **4 列制御ブロック（`Start` 一括実行ボタン・`Step` 1行実行ボタン・`開始位置` 選択セル・`現在位置` 表示セル）** を配置します。 |
| **ツール (`tool`)** | **シーケンス削除 (`Delete_Sequence`)** | 選択中のシーケンス行（2行分）または Start 制御ブロック行を、Excel内部の連携を安全に解除しながら削除します。 |
| **ツール (`tool`)** | **スタイル適用 (`Align_Buttons`)** | アクティブシート上の全シーケンス行・制御ブロック・環境起動ブロックへ保存済みスタイル（背景色・罫線・フォント・列幅・ボタンスタイル）を一括適用し、全 Monaca ボタンを現在のセルサイズへ整列・再描画します。 |
| **ツール (`tool`)** | **テレメトリ分析 (`Telemetry_Analyzer`)** | テレメトリログ（`telemetry_*.jsonl`）のコマンド別集計・棒グラフ・ウォーターフォール・構造化ログを GUI で可視化分析します。 |
| **Term制御 (`Term`)** | **ツール起動 (`ToolOpen`)** | タスク番号選択ダイアログ（`P1`〜`P10` の最大 10 タスク）で対象タスクを選び、対応するメイン操作画面を表示します。接続状態の確認や送受信ログのリアルタイム監視が可能です。 |
| **Term制御 (`Term`)** | **シーケンス配置 (`Make_Sequence`)** | タスク番号（`P1`〜`P10`）を選択後、コマンド編集画面がモーダル表示され、選択・設定したコマンドと初期パラメータをシート基準列へ自動整列生成します（既存シーケンス行では確認後に直下行へ自動挿入）。 |
| **Term制御 (`Term`)** | **環境起動配置 (`Place_EnvLauncher`)** | セットアップページ上の任意セルへ、ファイル指定付きで `TermAddIn` または `TermEmulator` を起動する 2 行×3 列の環境起動ブロックを配置します。 |
| **Term制御 (`Term`)** | **計測シート作成 (`Create_MeasureSheet`)** | 機器種別・通信条件・測定項目を対話形式で選ぶだけで、環境起動ブロック・Start 制御ブロック・計測シーケンス行・結果記録枠を備えた計測シートを自動生成します。 |

---

## 🖥️ メイン画面機能（14モード切替・ログ管理・タイムスタンプ）

Excel リボンメニューの **「ツール起動 (`ToolOpen`)」** ボタンから呼び出せるメイン画面から、対話的な通信テストやログ記録、動作モード切り替えを直接操作できます。

![Monaca Term メイン画面](./Manual/images/term_main_gui.svg)

### 1. 通信モード切替（全 14 通信モード動的連携）
* メイン画面メニューの **`[通信モード]`** から、有効ライセンスに応じた **全 14 モード（`RS-232C` / `TELNET` / `MODBUS` / `MELSEC` / `MELSEC MC` / `OMRON FINS / Sysmac` / `KEYENCE KV 上位リンク` / `LXI Raw` / `LXI VXI-11` / `LXI HiSLIP` / `LXI Event` / `LXI Sync` / `LXI Multi` / `USBTMC`）** をワンクリックで切り替えられます。
* マクロスクリプト実行時は、スクリプト内のオープンコマンド（`Com_Open`, `Telnet_Open`, `Modbus_Open`, `Melsec_Open`, `Mc_Open`, `Fins_Open`, `Kv_Open`, `LxiRaw_Open`, `LxiVxi11_Open`, `LxiHiSlip_Open`, `LxiEvent_Open`, `LxiMulti_OpenAll`, `Usb_Open` 等）によって該当プロトコルでの通信セッションが開始されます。

### 2. 接続時刻表示（通信ログ タイムスタンプ付加）
* メニューの **[時刻表示] ➔ [時刻有効] / [時刻無効]** から、送受信データログの各行の先頭にミリ秒精度のタイムスタンプ（`yyyy/MM/dd HH:mm:ss.fff`）を付加してリアルタイム表示・記録するかどうかを切り替えることができます。

### 3. バージョン情報確認（オフライン完全対応）
* メニューの **[ヘルプ] ➔ [バージョン情報...]** を開くことで、現在稼働しているアプリケーションの正式バージョン番号、著作権情報、および動作環境（.NET Framework / OS 情報）をダイアログで確認できます。外部インターネット接続を一切行わないため、工場や検査ラインのオフラインPCでも安心してご利用いただけます。

---

## 💻 動作環境・システム要件

| 項目 | 要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **ランタイム** | .NET Framework 4.8<br>Visual Studio 2010 Tools for Office Runtime (VSTO ランタイム) |
| **対応インターフェース** | ・RS-232C / RS-422 / RS-485 シリアルポート（オンボード COM ポートおよび USB-シリアル変換器）<br>・Ethernet (TCP/IP・UDP) ネットワークインターフェース（Telnet / Modbus TCP / MELSEC MC / OMRON FINS / KEYENCE KV / LXI 6 拡張、IPv4・IPv6 デュアルスタック対応）<br>・仮想ヌルモデム・ブリッジポート（公式無償ツール [c2c](https://github.com/Monaca-App/c2c) によるドライバ不要の仮想 COM ペア対応） |
| **ディスプレイ** | 推奨解像度: **Full HD (1920 × 1080) 以上** （最小動作解像度: 1280 × 720）<br>対応スケーリング: **100%、125%、150%、175%、200%** （Per-Monitor DPI V2 対応） |

### ⚙️ Excel 32bit / 64bit 環境における動作対応マトリクス

本アドインは `.NET Framework 4.8` のマネージド通信基盤（`System.IO.Ports` / `System.Net.Sockets`）かつ `AnyCPU` でビルドされており、 **Excel 32bit 版および 64bit 版の双方で、すべての通信プロトコルが制限なく完全動作** します。

| 通信プロトコル / ドメイン | Excel 32bit 版 | Excel 64bit 版 | 詳細・備考 |
| :--- | :---: | :---: | :--- |
| **[COM シリアル通信（`Comm`）](https://github.com/Monaca-App/TermAddIn_Comm)** | **◯ 完全動作** | **◯ 完全動作** | OS 標準の COM ポートおよび [c2c](https://github.com/Monaca-App/c2c) 仮想ポートを介して 32bit / 64bit 問わず完全動作します。 |
| **[Telnet ソケット通信（`Telnet`）](https://github.com/Monaca-App/TermAddIn_Telnet)** | **◯ 完全動作** | **◯ 完全動作** | OS 標準の TCP/IP ソケットを介して 32bit / 64bit 問わず完全動作します。 |
| **[Modbus 通信（`Modbus`）](https://github.com/Monaca-App/TermAddIn_Modbus)** | **◯ 完全動作** | **◯ 完全動作** | Modbus RTU / ASCII（物理 COM・[c2c](https://github.com/Monaca-App/c2c) 仮想 COM）および TCP の全モードで完全動作します。 |
| **[MELSEC 計算機リンク（`Melco`）](https://github.com/Monaca-App/TermAddIn_Melco)** | **◯ 完全動作** | **◯ 完全動作** | 形式 1 〜 形式 5 ともに物理 COM・[c2c](https://github.com/Monaca-App/c2c) 仮想 COM 上で完全動作します。 |
| **[MELSEC MCプロトコル（`MelcoMC`）](https://github.com/Monaca-App/TermAddIn_MelcoMC)** | **◯ 完全動作** | **◯ 完全動作** | MC プロトコル QnA 互換 3E/4E フレーム（TCP/IP バイナリ交信）にて 32bit / 64bit 問わず完全動作します。 |
| **[OMRON FINS / Sysmac（`Omron`）](https://github.com/Monaca-App/TermAddIn_Omron)** | **◯ 完全動作** | **◯ 完全動作** | FINS/UDP・FINS/TCP およびシリアル HostLink（物理 COM・[c2c](https://github.com/Monaca-App/c2c) 仮想 COM）ともに完全動作します。 |
| **[KEYENCE KV 上位リンク（`Keyence`）](https://github.com/Monaca-App/TermAddIn_Keyence)** | **◯ 完全動作** | **◯ 完全動作** | Ethernet TCP/UDP（Port 8501）および RS-232C シリアル上位リンクともに完全動作します。 |
| **LXI 基本通信 3 拡張（[`LxiRaw`](https://github.com/Monaca-App/TermAddIn_LxiRaw) / [`LxiVxi11`](https://github.com/Monaca-App/TermAddIn_LxiVxi11) / [`LxiHiSlip`](https://github.com/Monaca-App/TermAddIn_LxiHiSlip)）** | **◯ 完全動作** | **◯ 完全動作** | VISA レス Pure C# 実装。IPv4 / IPv6 デュアルスタックおよび TLS 2.0 に対応し 32bit / 64bit 問わず完全動作します。 |
| **LXI 拡張・運用 3 拡張（[`LxiEvent`](https://github.com/Monaca-App/TermAddIn_LxiEvent) / [`LxiSync`](https://github.com/Monaca-App/TermAddIn_LxiSync) / [`LxiMulti`](https://github.com/Monaca-App/TermAddIn_LxiMulti)）** | **◯ 完全動作** | **◯ 完全動作** | LXI Event Messaging・PTPv2 時刻同期 / WTB・マルチ機器並列セッション統括（IPv4 / IPv6 混在可）ともに完全動作します。 |
| **[USB 計測器通信（`USBTMC`）](https://github.com/Monaca-App/TermAddIn_USBTMC)** | **◯ 完全動作** | **◯ 完全動作** | Windows 標準 WinUSB 直接制御（NI-VISA 不要）・オフライン模擬内蔵。32bit / 64bit 問わず完全動作します。 |

### 🖥️ 高解像度（高DPI）モニタ環境における推奨事項・制限事項

* **UIレイアウトの最小サイズ制約**:
  * メイン画面および各種設定ダイアログは、高DPIスケーリング環境下でも各操作ボタンやステータスの視認性を確保するため、最小ウィンドウ幅を **`520px × DPIスケール比率`** に制限しています。拡大率は **100%〜200%** の範囲でのご利用を強く推奨します。
* **異なる拡大率のマルチモニタ環境での注意事項**:
  * スケーリング倍率の異なる複数ディスプレイ間を跨いでウィンドウをドラッグ移動した場合、Windows および Office の再描画タイミングにより、一時的な表示のちらつきが生じる場合があります（シート上の実行ボタンは ActiveX 非依存のセル書式のためサイズ崩れは発生しません）。その場合はウィンドウを一度最大化/元に戻すか、Excel の「互換性を優先する」表示設定をご利用ください。

---

## 🚀 インストール手順

<a href="https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAddIn_Setup.zip">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、本体・Excel アドインのセットアッププログラム一式（[`TermAddIn_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAddIn_Setup.zip)：`Term/` および `TermAddIn/`）が直接ダウンロードされます。  
> また、全 14 種の通信プロトコル拡張（`Comm`〜`Keyence`・LXI 6 拡張・`USBTMC`）とサンプル資材をまとめて導入できる一括セットアップアーカイブ **[`TermAnalysis_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAnalysis_Setup.zip)** （`TermAnalysis.All/`）も同リポジトリの `Setup/` フォルダに添付しています。ダウンロードした ZIP ファイルを展開して以下の順に実行してください。

* **本体 ＋ Excel アドイン**: [`Setup/TermAddIn_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAddIn_Setup.zip)（収録内容: `Term/`・`TermAddIn/`）
* **全 14 通信プロトコル拡張 一括パック**: [`Setup/TermAnalysis_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAnalysis_Setup.zip)（収録内容: `TermAnalysis.All/setup.exe`, `TermAnalysis.All/TermAnalysis.All.Setup.msi`）

本製品は、 **① 本体（Term 通信アプリ・共通基盤・マニュアル）** と **② Excel アドイン（VSTO アドイン本体・Excel 自動登録）** の 2 つの MSI インストーラーで構成されています。  
さらに、 **③ 通信プロトコル拡張** として、全 14 拡張を一括導入できる **[`TermAnalysis_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAnalysis_Setup.zip)** （`TermAnalysis.All`）、または使用する通信プロトコル（`Comm` / `Telnet` / `Modbus` / `Melco` / `MelcoMC` / `Omron` / `Keyence`、LXI 6 拡張：`LxiRaw` / `LxiVxi11` / `LxiHiSlip` / `LxiEvent` / `LxiSync` / `LxiMulti`、および `USBTMC`）ごとの個別エクステンション インストーラーを追加導入することで機能が拡張されます。  
いずれも共通のインストール先フォルダ（`C:\Program Files (x86)\Monaca_App_Store\Monaca Common\`）へ統合導入されます。

### インストーラー構成（`TermAddIn_Setup.zip` / `TermAnalysis_Setup.zip`）

| 導入順 | 配布 ZIP / フォルダ | インストーラーファイル | 役割 |
| :---: | :--- | :--- | :--- |
| **① 先に実行** | [`TermAddIn_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAddIn_Setup.zip) 内 `Term/` | `setup.exe` / `Term.Setup.msi` | Term 本体アプリ（`Term.exe`）・共通通信基盤・HTML 取扱説明書を導入します。 |
| **② 次に実行** | [`TermAddIn_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAddIn_Setup.zip) 内 `TermAddIn/` | `setup.exe` / `TermAddIn.Setup.msi` | Excel VSTO アドイン本体（`Monaca.Term.AddIn`）を導入し、Excel へ自動登録します。 |
| **③ 一括導入（推奨）** | [`TermAnalysis_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAnalysis_Setup.zip) 内 `TermAnalysis.All/` | `setup.exe` / `TermAnalysis.All.Setup.msi` | 全 14 種の通信プロトコル拡張 DLL（`Comm` / `Telnet` / `Modbus` / `Melco` / `MelcoMC` / `Omron` / `Keyence` / `LxiRaw` / `LxiVxi11` / `LxiHiSlip` / `LxiEvent` / `LxiSync` / `LxiMulti` / `USBTMC`）および各サンプル資材を一括導入します。 |
| **③ 個別導入（任意）** | 各エクステンション ZIP (`Setup/TermAddIn_*_Setup.zip`) | `TermAnalysis.*.Setup.msi` / `setup.exe` | 必要な通信プロトコル拡張のみを個別に導入する場合に使用します（[Comm](https://github.com/Monaca-App/TermAddIn_Comm) / [Telnet](https://github.com/Monaca-App/TermAddIn_Telnet) / [Modbus](https://github.com/Monaca-App/TermAddIn_Modbus) / [Melco](https://github.com/Monaca-App/TermAddIn_Melco) / [MelcoMC](https://github.com/Monaca-App/TermAddIn_MelcoMC) / [Omron](https://github.com/Monaca-App/TermAddIn_Omron) / [Keyence](https://github.com/Monaca-App/TermAddIn_Keyence) / [LxiRaw](https://github.com/Monaca-App/TermAddIn_LxiRaw) / [LxiVxi11](https://github.com/Monaca-App/TermAddIn_LxiVxi11) / [LxiHiSlip](https://github.com/Monaca-App/TermAddIn_LxiHiSlip) / [LxiEvent](https://github.com/Monaca-App/TermAddIn_LxiEvent) / [LxiSync](https://github.com/Monaca-App/TermAddIn_LxiSync) / [LxiMulti](https://github.com/Monaca-App/TermAddIn_LxiMulti) / [USBTMC](https://github.com/Monaca-App/TermAddIn_USBTMC)）。 |

### 導入ステップ

1. **① 本体（`Term.Setup`）のインストール**:
   * ダウンロードした **`TermAddIn_Setup.zip`** を展開し、 **`Term/`** フォルダ内の **`setup.exe`** （または **`Term.Setup.msi`** ）を実行します。
   * インストールウィザードの指示に従い、インストールを完了します（既定のインストール先: `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\`）。
   * ※ 管理者権限（UAC 承認）が必要です。必要なランタイム（.NET Framework 4.8 等）が未導入の場合は、`setup.exe` から自動的に導入案内が表示されます。
2. **② Excel アドイン（`TermAddIn.Setup`）のインストール**:
   * 続いて **`TermAddIn/`** フォルダ内の **`setup.exe`** （または **`TermAddIn.Setup.msi`** ）を実行します。
   * ※ インストール時は **Microsoft Excel をすべて終了** しておいてください。
   * 完了すると、Excel VSTO アドインが自動的にレジストリ登録され、デスクトップの **`Monaca\Manual`** フォルダへ取扱説明書へのショートカットが作成されます。
3. **③ 通信プロトコル拡張のインストール（一括パックまたは個別導入）**:
   * **全 14 拡張を一括導入する場合（推奨）**: 添付の **[`TermAnalysis_Setup.zip`](https://github.com/Monaca-App/TermAddIn/raw/main/Setup/TermAnalysis_Setup.zip)** をダウンロード・展開し、 **`TermAnalysis.All/`** フォルダ内の **`setup.exe`** （または **`TermAnalysis.All.Setup.msi`** ）を実行します。
   * **必要なプロトコルのみ個別導入する場合**: 各エクステンション リポジトリから `TermAddIn_<Ext>_Setup.zip` をダウンロード・展開し、`TermAnalysis.<Ext>/` 内の **`setup.exe`** （または **`TermAnalysis.<Ext>.Setup.msi`** ）を実行します。
   * 拡張 DLL が共通フォルダ（`Monaca Common`）へ配置され、動作確認用サンプル資材が `Monaca Sample\TermAddIn\<グループ>\<Ext>\`（例: `General\Comm`, `PLC\Modbus`, `LXI\LxiRaw`）へ導入されます。
4. **動作確認**:
   * **Microsoft Excel** を起動し、上部リボンの **「アドイン」タブ** 内に **「ツール」** および **「Term制御」** グループが追加されていることを確認します。

> [!TIP]
> **スタンドアロン運用（Excel なし）について**  
> Excel アドインを使用せず、単体アプリケーション（`Term.exe`）のみを利用する場合は、 **① `Term/`** と必要な **③ 通信プロトコル拡張（`TermAnalysis_Setup.zip` または個別拡張）** のインストールで動作します。

### ⚠️ インストール時に認証・セキュリティメッセージが表示される場合

#### 1. 「Windows によって PC が保護されました」（Microsoft Defender SmartScreen）
* **対処方法**:
  1. 画面内の **「詳細情報」** リンクをクリックします。
  2. 画面下部に表示される **「実行」** ボタンをクリックすると、インストーラーが起動します。

#### 2. ダウンロードしたファイルがブロックされている場合
* **対処方法**:
  1. ダウンロードしたファイル（`setup.exe` / `*.msi` / ZIP 等）を右クリックして **「プロパティ」** を開きます。
  2. 「全般」タブ下部のセキュリティ欄にある **「許可する」** （または「ブロックの解除」）にチェックを入れます。
  3. **「適用」** ➔ **「OK」** をクリック後、改めてインストーラーを実行してください。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」（または「コントロールパネル」の「プログラムと機能」）を開き、一覧から不要になったコンポーネントをアンインストールしてください。
  1. 通信プロトコル拡張一括パック（ **`Monaca TermAnalysis.All`** ）または各通信プロトコル個別拡張（ **`Monaca TermAnalysis.<Ext>`** ）
  2. **`Monaca TermAddIn`** （Excel アドインの登録解除・削除）
  3. **`Monaca Term`** （Term 本体アプリ・共通基盤の削除）
* ※ 他の Monaca アプリ工房製品（`GPIB` / `GpibAddIn` / `c2c` / `TermEmulator` 等）を併用している場合、共通基盤（`Monaca Common`）の共有ファイルは Windows Installer の参照カウント機能により自動的に保護されます。

---

## 🔰 クイックスタート (使い方)

> [!TIP]
> **サンプルスクリプトおよび実機なし折り返し・仮想機器テストで確認する場合**  
> * 各通信プロトコル拡張のインストーラーを実行すると、全 14 通信プロトコル拡張の動作確認用サンプル一式（マクロスクリプト `.csv`・AIプロンプト `*_prompt.md`・実行用 Excel ワークブック `.xlsx`・仮想機器プロファイル `.temu.xml` 等。例: [COM シリアル通信 `Comm`](https://github.com/Monaca-App/TermAddIn_Comm) の `Comm.csv`、[Telnet 通信 `Telnet`](https://github.com/Monaca-App/TermAddIn_Telnet) の `Telnet.csv`、[Modbus 通信 `Modbus`](https://github.com/Monaca-App/TermAddIn_Modbus) の `Modbus_RTU.csv`・`Modbus_ASCII.csv`・`Modbus_TCP.csv`、[MELSEC 計算機リンク `Melco`](https://github.com/Monaca-App/TermAddIn_Melco) の `Melco_P1.csv`〜`Melco_P5.csv`、[MELSEC MC プロトコル `MelcoMC`](https://github.com/Monaca-App/TermAddIn_MelcoMC) の `MelcoMC.csv`、[オムロン FINS `Omron`](https://github.com/Monaca-App/TermAddIn_Omron) の `Omron_FINS.csv`、[キーエンス KV `Keyence`](https://github.com/Monaca-App/TermAddIn_Keyence) の `Keyence_KV.csv`、LXI 6 拡張サンプル一式、および [USBTMC](https://github.com/Monaca-App/TermAddIn_USBTMC) サンプル）が **`C:\Program Files (x86)\Monaca_App_Store\Monaca Sample\TermAddIn\<グループ>\<Ext>\`** （`General` / `PLC` / `LXI` / `USB` 階層）配下に配置され、デスクトップの `Monaca\Sample` ショートカットから参照できます。また、共通基盤コマンドの動作確認用サンプル（`Core_Param` / `Core_Array` / `Core_Sequence` / `Core_Excel` / `Core_File` / `Core_Work` の 6 ドメイン・計 12 ファイル：`.csv` ＆ `.xlsx`）も本リポジトリの **`Sample/Core/`** （MSI 導入時は `Monaca Sample\Core\`）に同梱されています。プロパティ画面から CSV を読み込ませるか、同梱の `.xlsx` ワークブックを開くことで、コマンド選択やシーケンス配置の動作イメージをすぐに確認できます。  
> * また、`Term.Setup` 本体インストーラーには、次期改善機能（`T-1`〜`T-4`）を単体・エミュレータ連携で体験できる **新規サンプル 4 セット（全 17 ファイル：`Monaca Sample\TermAddIn\` 配下）** も同梱しています：  
>   * **`Term_ProfileLaunch_Sample`**（`.csv` / `.xlsx` / `_prompt.md` ＋ `DMM_LxiRaw.xml`, `TermEmu_SCPI.temu.xml`）：`--profile=DMM_LxiRaw` 自動適用起動による LXI Raw DMM 計測フロー  
>   * **`Term_GuiParser_Extract_Sample`**（`.csv` / `.xlsx` / `_prompt.md` ＋ `Term_GuiParser_ResponseLog.txt`）：GUI 応答パーサ・ルールビルダーによるカンマ区切り・固定長・正規表現抽出フロー  
>   * **`Term_PlcHandshake_Watch_Sample`**（`.csv` / `.xlsx` / `_prompt.md` ＋ `PLC_MC3E.xml`, `MC3E_Handshake.temu.xml`）：PLC ライブウォッチ ＆ 開始ビット ON 待ち ➔ `D100` 読出 ➔ 完了ビット書込ハンドシェイク  
>   * **`Term_AutoReconnect_Endurance_Sample`**（`.csv` / `.xlsx` / `_prompt.md` ＋ `DMM_LxiRaw.xml`, `TermEmu_SCPI.temu.xml`）：自動再接続（指数バックオフ）＆ ハートビート監視の長時間耐久検証  
> * 実機シリアル機器や PLC が手元にない場合は、公式無償ツール **[c2c（仮想ヌルモデム＆通信モニター）](https://github.com/Monaca-App/c2c)** や仮想デバイス・PLC スレーブエミュレータ **[TermEmulator](https://github.com/Monaca-App/TermEmulator)** （同梱の `.temu.xml` をインポート）を併用するだけで、ドライバ導入不要で PC 単体通信テストを行えます。

### ステップ 1: Termマクロスクリプトの登録と通信設定
1. **メイン画面とプロパティ画面の起動**: Excel リボンメニューの **「ツール起動 (ToolOpen)」** をクリックし、操作対象のタスク番号（`P1`〜`P10`）を選択してメイン画面を開きます。続いてツールバーの **`[プロパティ]`** （またはメニュー）からプロパティ設定画面を開きます。
2. **スクリプトの登録**: **`コマンド集` タブ** （コマンド定義ファイル管理）にて、使用する機器の Term マクロスクリプト（CSV 定義ファイル。MSI 導入先の例: `Monaca Sample\TermAddIn\General\Comm\Comm.csv`、`Monaca Sample\TermAddIn\General\Telnet\Telnet.csv`、`Monaca Sample\TermAddIn\PLC\Modbus\Modbus_RTU.csv`、`Monaca Sample\TermAddIn\PLC\Melco\Melco_P4.csv`、`Monaca Sample\TermAddIn\PLC\MelcoMC\MelcoMC.csv`、`Monaca Sample\TermAddIn\PLC\Omron\Omron_FINS.csv`、`Monaca Sample\TermAddIn\PLC\Keyence\Keyence_KV.csv`、および `Monaca Sample\TermAddIn\LXI\LxiRaw\Keysight_34461A.csv` 等、各拡張の単独リポジトリ上では `Sample/Comm/Comm.csv` 等の形式。共通基盤サンプルは `Sample/Core/Core_*.csv`）を登録・選択します。
3. **通信条件の設定**: 現在選択中の通信モード（全 14 モード）に応じて動的表示される専用設定タブ（ **`通信ポート` タブ ／ `TELNET` タブ ／ `Modbus RTU`・`Modbus TCP` タブ ／ `MELSEC` タブ ／ `MELSEC MC` タブ ／ `OMRON FINS` タブ ／ `KEYENCE KV` タブ ／ `LXI Raw`〜`LXI Multi` タブ ／ `USBTMC` タブ** ）を開き、COM ポート番号・ボーレートや接続先 IP アドレス・ポート番号・USB リソースを設定して **`[OK]`** をクリックします。

### ステップ 2: シーケンス行の追加
1. 新規または既存の Excel ワークシートを開きます。
2. シーケンスを配置したい開始セル（例: `A5` や任意のセル）を選択します。
3. リボンメニューの **「シーケンス配置 (Make_Sequence)」** をクリックします。
4. タスク番号（`P1`〜`P10`）を選択したのち **コマンド編集画面** がモーダル表示されます。実行したいコマンドと初期パラメータを選択して閉じると、選択したセルを先頭として「実行」ボタン（タスク識別子付き）、待機時間、コマンド名、結果、各パラメータ設定セルがその行に自動配置されます。

### ステップ 3: コマンドとパラメータの設定
1. **コマンドセル**: 実行したい通信コマンドを選択または入力します。
2. **パラメータセル**: 送信文字列やレジスタアドレス、点数などの設定値を入力またはドロップダウンから選択します。
3. **待機時間セル**: コマンド実行後（事後）にウェイトをかけたい場合は、数値をミリ秒（例: `500`）で指定します。

### ステップ 4: 単発実行テスト
* 行頭の **[ 実行 ]** ボタンをクリックします。
* コマンドが機器へ送信され、応答結果が **結果セル（Result）** に表示されます。

### ステップ 5: 一括・ステップ実行制御ブロックの配置と自動通信
1. シーケンスの上部など任意のセル（例: `A2` 付近）を選択し、リボンの **「Startボタン配置 (Start)」** をクリックします。
2. 選択セルを起点に **4 列制御ブロック（`Start` ボタン・`Step` ボタン・`開始位置` ドロップダウン・`現在位置` 表示セル）** が自動配置されます。`開始位置` セルで実行を開始したい行のボタン位置（例: `A5`）を選択します。
3. **`Start`** ボタンをクリックすると上から順に連続自動実行され、 **`Step`** ボタンをクリックすると 1 行ずつステップ実行して取得結果がシート上に記録されます。

---

## 📜 Termマクロスクリプト (CSV定義ファイル)

TermAddIn で実行される制御コマンドや通信シーケンスは、独自の階層構造を持つ **CSV 形式ファイル（Shift-JIS）** によって定義されています。  
新しい通信機器の追加や独自プロトコルシーケンスの作成も、CSV ファイルを記述・登録するだけでプログラムの再ビルドなしに Excel から利用可能になります。

### 1. 階層構造と構文ルール
解析エンジンは行頭（第1フィールド）の記述状態によって、親ブロックと子要素（サブコマンド）を自動判別します。

* **親ブロック（行頭から記述）**:
  * `TITLE, "[タイトル名称]"`: 対象システム・機器の名称宣言
  * `COMMAND, "[コマンド名]", "[結果格納先キー]"`: マクロコマンドの定義宣言
* **子要素・サブコマンド（行頭カンマ `,` から記述）**:
  * `,PARAM, [キー], [データ型], [表示名], [初期値/選択肢...]`: コマンド引数の定義（第5フィールドの表示名、第6フィールドの初期値は省略不可）
  * `,SEQUENCE, [ステップ], [コマンド名], [引数...]`: 実行する処理手順（`Com_Send`, `Com_WaitPrompt`, `Modbus_Read`, `Melsec_P4s_S`, `Set_Data`, `Judge` 等）

### 2. PARAM（パラメータ）のデータ型と Excel 連携
`PARAM` で指定されたデータ型に応じて、Excel シート上での UI 動作が自動連動します。

| データ型 | 挙動・Excel上の動作 |
| :--- | :--- |
| **`Text`** | 汎用テキスト入力。自由な文字列や送信電文を入力できます。 |
| **`List`** | ドロップダウンリスト。定義された選択肢が Excel の「データの入力規則」としてセルへ自動適用されます。 |
| **`Range`** | 結果展開用。取得したカンマ・改行区切りの配列データを、Excel セルへ縦横 2次元自動展開します。 |
| **`Number`** | 数値・16進文字列検証付きの入力スタイル。 |
| **`Label`** | 結果出力先またはジャンプ先ラベルを指定するスタイル。 |
| **`Work`** | マクロ内部の一時メモリ・バッファとして利用される領域（Excel 上では入力セル非生成）。 |

### 3. 全 193 コマンド体系（Term 固有 14 ドメイン 129 コマンド ＋ 共通基盤 7 ドメイン 64 コマンド）
* **[COM ポート通信（6 コマンド）](https://github.com/Monaca-App/TermAddIn_Comm)**: `Com_Open`, `Com_Close`, `Com_Send`, `Com_SendFile`, `Com_WaitPrompt`, `Com_Mode`
* **[Telnet 通信（6 コマンド）](https://github.com/Monaca-App/TermAddIn_Telnet)**: `Telnet_Open`, `Telnet_Close`, `Telnet_Send`, `Telnet_SendFile`, `Telnet_WaitPrompt`, `Telnet_Mode`
* **[Modbus 通信（6 コマンド）](https://github.com/Monaca-App/TermAddIn_Modbus)**: `Modbus_Open`, `Modbus_Close`, `Modbus_SetChannel`, `Modbus_Read`, `Modbus_Write`, `Modbus_Mode`
* **[MELSEC 計算機リンク（23 コマンド）](https://github.com/Monaca-App/TermAddIn_Melco)**: `Melsec_ReadWord`, `Melsec_WriteWord`, `Melsec_ReadBit`, `Melsec_WriteBit`, `Melsec_Loopback`, `Melsec_Open`, `Melsec_Close`, `Melsec_Mode`, `Melsec_P1s_R`, `Melsec_P1s_S`, `Melsec_P2s_R`, `Melsec_P2s_S`, `Melsec_P3s_R`, `Melsec_P3s_S`, `Melsec_P4s_R`, `Melsec_P4s_S`, `Melsec_P5s_R`, `Melsec_P5s_S`, `Melsec_Res_P1s_R`, `Melsec_Res_P2s_R`, `Melsec_Res_P3s_R`, `Melsec_Res_P4s_R`, `Melsec_Res_P5s_R`
* **[MELSEC MCプロトコル通信（9 コマンド）](https://github.com/Monaca-App/TermAddIn_MelcoMC)**: `Mc_Open`, `Mc_Close`, `Mc_Mode`, `Mc_ReadWord`, `Mc_WriteWord`, `Mc_ReadBit`, `Mc_WriteBit`, `Mc_Send`, `Mc_Receive`
* **[オムロン FINS / Sysmac 通信（9 コマンド）](https://github.com/Monaca-App/TermAddIn_Omron)**: `Fins_Open`, `Fins_Close`, `Fins_Mode`, `Fins_ReadWord`, `Fins_WriteWord`, `Fins_ReadBit`, `Fins_WriteBit`, `Fins_Send`, `Fins_Receive`
* **[キーエンス KV 上位リンク通信（9 コマンド）](https://github.com/Monaca-App/TermAddIn_Keyence)**: `Kv_Open`, `Kv_Close`, `Kv_Mode`, `Kv_ReadWord`, `Kv_WriteWord`, `Kv_ReadBit`, `Kv_WriteBit`, `Kv_Send`, `Kv_Receive`
* **[LXI Raw Socket（8 コマンド）](https://github.com/Monaca-App/TermAddIn_LxiRaw)**: `LxiRaw_Open`, `LxiRaw_Close`, `LxiRaw_Mode`, `LxiRaw_Send`, `LxiRaw_Receive`, `LxiRaw_Query`, `LxiRaw_ReadBlock`, `LxiRaw_Clear`
* **[LXI VXI-11（11 コマンド）](https://github.com/Monaca-App/TermAddIn_LxiVxi11)**: `LxiVxi11_Open`, `LxiVxi11_Close`, `LxiVxi11_Mode`, `LxiVxi11_Send`, `LxiVxi11_Receive`, `LxiVxi11_Query`, `LxiVxi11_ReadBlock`, `LxiVxi11_Clear`, `LxiVxi11_ReadStb`, `LxiVxi11_Trigger`, `LxiVxi11_Lock`
* **[LXI HiSLIP（11 コマンド）](https://github.com/Monaca-App/TermAddIn_LxiHiSlip)**: `LxiHiSlip_Open`, `LxiHiSlip_Close`, `LxiHiSlip_Mode`, `LxiHiSlip_Send`, `LxiHiSlip_Receive`, `LxiHiSlip_Query`, `LxiHiSlip_ReadBlock`, `LxiHiSlip_Clear`, `LxiHiSlip_ReadStb`, `LxiHiSlip_Trigger`, `LxiHiSlip_Lock`
* **[LXI Event（5 コマンド）](https://github.com/Monaca-App/TermAddIn_LxiEvent)**: `LxiEvent_Open`, `LxiEvent_Close`, `LxiEvent_Send`, `LxiEvent_Wait`, `LxiEvent_GetLog`
* **[LXI Sync（6 コマンド）](https://github.com/Monaca-App/TermAddIn_LxiSync)**: `LxiSync_GetPtpStatus`, `LxiSync_WaitPtpLock`, `LxiSync_CalcFutureTime`, `LxiSync_AlignTimestamp`, `LxiSync_WtbConfig`, `LxiSync_WtbTrigger`
* **[LXI Multi（8 コマンド）](https://github.com/Monaca-App/TermAddIn_LxiMulti)**: `LxiMulti_Add`, `LxiMulti_OpenAll`, `LxiMulti_CloseAll`, `LxiMulti_Send`, `LxiMulti_Query`, `LxiMulti_Broadcast`, `LxiMulti_ParallelQuery`, `LxiMulti_Remove`
* **[USBTMC（12 コマンド）](https://github.com/Monaca-App/TermAddIn_USBTMC)**: `Usb_Scan`, `Usb_Open`, `Usb_Close`, `Usb_Send`, `Usb_Receive`, `Usb_Query`, `Usb_ReadBlock`, `Usb_ReadStb`, `Usb_WaitSrq`, `Usb_Clear`, `Usb_Trigger`, `Usb_Local`
* **共通基盤 Core（全 64 コマンド / 7 ドメイン）**: パラメータ・変数演算（`Param`：17 件）、配列操作（`Array`：7 件）、シーケンス・呼出・ループ・フロー・エラートラップ制御（`Sequence`：17 件）、Excel シート順序制御（`Excel`：9 件）、ファイル入出力（`File`：5 件）、受信ワークバッファ抽出・タイムスタンプ（`Work`：5 件）、透過ポート通信制御（`Port`：4 件）

各コマンドの詳細仕様は、[マクロスクリプト取扱説明書](./Manual/マクロスクリプト取扱説明書.Md) および [Excelアドイン取扱説明書](./Manual/Excelアドイン取扱説明書.Md) をご参照ください。

---

## ⚙️ 設定ファイル (`Setting.xml`)

アドインのスタイル設定や通信設定は、以下の設定ファイルにて一元管理されています。

* **設定ファイルパス**: `%USERPROFILE%\Desktop\Monaca\Setting.xml`（`<USER_DIR>\Desktop\Monaca\Setting.xml`）
  * ※ デスクトップ上の `Monaca` フォルダがデフォルトの配置先となります。
  * ※ 購入後にメール（送信元: `sales@monaca-app-store.com`）で届く各エクステンションのライセンスファイル（`TermAddIn_Comm.License` 等）は、推奨配置先である **`%USERPROFILE%\Desktop\Monaca\License\`** （従来の `%USERPROFILE%\Desktop\Monaca\` 直下でも互換認識）に配置します。
* **主な設定項目**:
  * `Common` テーブル `Styles` セクション: 各セルの背景色、罫線スタイル、文字配置、列幅等の共通装飾テンプレート情報（全アドイン共通）
  * `Common` テーブル `System` (`Language`): UI 表示言語コード（`""` = 自動判別、`"ja-JP"` = 日本語、`"en-US"` = 英語）
  * `Properties` / `ModeSetting` / `Command`: 登録されたマクロスクリプト（CSV）と現在選択中の通信モード構成情報
  * `Comm` / `Telnet` / `ModbusRTU` / `ModbusSocket` / `MELSEC` / `MELSEC_MC` / `OMRON_FINS` / `KEYENCE_KV` / `LXI_RAW`〜`LXI_MULTI`: 各プロトコル専用タブの COM ポート番号・ボーレート、接続先 IP アドレス・ポート番号、伝送モード・局番等の通信パラメータ
  * `Log`: 通信ログ・監査ログの出力先ディレクトリおよびログレベル（`Save`, `Info`, `Error` 等）
* **共通除外キャッシュファイル (`IgnoredWorkbooks.txt`)**:
  * `Setting.xml` と同じディレクトリに全アドイン共通で自動生成され、シーケンスボタンを持たない通常 Excel ファイルのパスを保持して起動オーバーヘッドを防止します（ファイルを削除することで手動キャッシュクリアが可能）。

---

## 💳 ライセンス・購入プラン（エクステンション別個別ライセンス）

> [!NOTE]
> **試用動作およびエクステンション毎の個別ライセンス体系について**  
> ライセンスファイルがない場合、または無効な場合は以下の試用モードで全通信プロトコルを動作確認できます。  
> * **Excel アドイン（TermAddIn）**: アドイン起動から **10 分間の期間限定版** として動作し、10 分超過後は未保有機能のコマンド実行をスルー（結果セルへ `"NOP"` 転記・初回のみ案内通知）します。  
> * **スタンドアロン起動（Term.exe）**: **10 分間の期間限定版** として動作し、10 分経過後に通知を表示して通信を停止・操作をロックします。  
> TermAddIn では、必要な通信プロトコル（機能ドメイン）のみを柔軟に選択してご利用いただけるよう、 **エクステンション毎に個別のライセンスを設ける体系** を採用しております。

用途や利用期間に合わせて、必要なエクステンション毎に一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。  
メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

### 📦 対象エクステンションおよびライセンスファイル一覧（全 14 拡張）

| グループ | エクステンション名 | 対象通信プロトコル | 対応ライセンスファイル | 価格プラン（一括 / 月額 / 週額・税別） | お申込み |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **汎用** | **[TermAddIn_Comm](https://github.com/Monaca-App/TermAddIn_Comm)** | COM ポート・シリアル通信 (RS-232C / RS-422 / RS-485 / UART) | `TermAddIn_Comm.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=comm) |
| **汎用** | **[TermAddIn_Telnet](https://github.com/Monaca-App/TermAddIn_Telnet)** | TCP/IP Telnet 端末通信 (ネットワーク機器・Linux 対話) | `TermAddIn_Telnet.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=telnet) |
| **PLC** | **[TermAddIn_Modbus](https://github.com/Monaca-App/TermAddIn_Modbus)** | 産業用 Modbus 通信 (Modbus RTU / Modbus ASCII / Modbus TCP) | `TermAddIn_Modbus.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=modbus) |
| **PLC** | **[TermAddIn_Melco](https://github.com/Monaca-App/TermAddIn_Melco)** | 三菱電機 PLC（MELSEC）計算機リンク通信 (シリアル専用 形式1〜5) | `TermAddIn_Melco.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=melco) |
| **PLC** | **[TermAddIn_MelcoMC](https://github.com/Monaca-App/TermAddIn_MelcoMC)** | 三菱電機 PLC（MELSEC）MC プロトコル通信 (Ethernet 3E/4E フレーム) | `TermAddIn_MelcoMC.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=melcomc) |
| **PLC** | **[TermAddIn_Omron](https://github.com/Monaca-App/TermAddIn_Omron)** | オムロン PLC（SYSMAC）FINS / HostLink 通信 (UDP / TCP / Serial) | `TermAddIn_Omron.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=omron) |
| **PLC** | **[TermAddIn_Keyence](https://github.com/Monaca-App/TermAddIn_Keyence)** | キーエンス PLC（KV シリーズ）上位リンク通信 (Ethernet / Serial) | `TermAddIn_Keyence.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=keyence) |
| **LXI** | **[TermAddIn_LxiRaw](https://github.com/Monaca-App/TermAddIn_LxiRaw)** | LXI SCPI Raw Socket 通信 (TCP 5025・IEEE 488.2 ブロック) | `TermAddIn_LxiRaw.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxiraw) |
| **LXI** | **[TermAddIn_LxiVxi11](https://github.com/Monaca-App/TermAddIn_LxiVxi11)** | LXI VXI-11 / ONC RPC 通信 (Portmapper 111・STB・Lock) | `TermAddIn_LxiVxi11.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxivxi11) |
| **LXI** | **[TermAddIn_LxiHiSlip](https://github.com/Monaca-App/TermAddIn_LxiHiSlip)** | LXI HiSLIP 通信 (TCP 4880・2 チャネル・TLS 2.0) | `TermAddIn_LxiHiSlip.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxihislip) |
| **LXI** | **[TermAddIn_LxiEvent](https://github.com/Monaca-App/TermAddIn_LxiEvent)** | LXI LAN Event Messaging & Event Logs (UDP 5044 / TCP) | `TermAddIn_LxiEvent.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxievent) |
| **LXI** | **[TermAddIn_LxiSync](https://github.com/Monaca-App/TermAddIn_LxiSync)** | LXI IEEE 1588 PTPv2 同期・未来時刻トリガ・WTB 制御 | `TermAddIn_LxiSync.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lxisync) |
| **LXI** | **[TermAddIn_LxiMulti](https://github.com/Monaca-App/TermAddIn_LxiMulti)** | LXI マルチ計測器 同時セッション・並列クエリ統括 | `TermAddIn_LxiMulti.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=lximulti) |
| **USB** | **[TermAddIn_USBTMC](https://github.com/Monaca-App/TermAddIn_USBTMC)** | USB 計測器 USBTMC / USB488 直接制御（WinUSB・NI-VISA 不要） | `TermAddIn_Usbtmc.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=usbtmc) |

### 📋 ご購入・ライセンス発行の流れ
1. **メールアドレス確認**: 各エクステンションのリンクから、ライセンスファイルを受信するメールアドレスを入力して送信します。
2. **決済案内メールの受信**: 入力したアドレス宛てに、送信用メールアドレス **「sales@monaca-app-store.com」** より決済リンクのご案内メールが即時届きます。
3. **Stripe 決済**: 届いたメール内のご希望プランのボタンをクリックし、カード情報とともに、ご利用PCの **「PC名」** および **「ユーザー名」** を入力して決済を完了します。
4. **ライセンス自動配信**: 決済完了後、暗号署名入りのエクステンション別ライセンスファイル（例: `TermAddIn_Comm.License` 等）が即時メール添付配信されます。
5. **ライセンス配置**: 届いたライセンスファイルを `%USERPROFILE%\Desktop\Monaca\License\`（または `%USERPROFILE%\Desktop\Monaca\`）に配置することで、該当エクステンションの制限が解除されます。

* ※ **【迷惑メールに関するご注意】**: 送信用メールアドレス（`sales@monaca-app-store.com`）からのご案内メールが届かない場合は、迷惑メールフォルダやゴミ箱をご確認いただくか、事前に受信許可（ホワイトリスト登録等）していただくようお願いいたします。
* ※ サブスクリプションプランは自動更新しません。更新時は再度申し込んでください。
* ※ **ライセンスの無いPC（試用モード環境）での動作**: アドイン起動または `Term.exe` 起動から **10 分間の期間限定版** として動作し、10 分超過後は未保有エクステンションのコマンド実行のみスルー（結果セルへ `"NOP"` 転記・`Term.exe` は通信停止／操作ロック）されます。
* ※ **ライセンスの有るPCでの動作およびファイル互換性**: 正式ライセンスがあるPCでは、時間制限なく即座に全自動実行できます。また、ライセンスの無いPC（評価版環境やノートPC等）で作成したExcelファイルであっても、ライセンスの有るPC（本番運用PC）で開けば何ら問題なくそのまま自動通信・測定を実行できます。

### ⚠️ ライセンス形態とご購入時（お支払い画面）の必須入力事項

> [!IMPORTANT]
> **1 ユーザー / 1 PC（ノードロック）ライセンスです**  
> 本アドインのライセンスは、購入時に登録された **「PC名（PC_Name）」** および **「ログインユーザー名（User_Name）」** と暗号署名によって厳密に紐づけられます。  
> 決済画面で入力した **`PC_Name` や `User_Name` を間違えると、発行されたライセンスファイルが実際の PC 環境と一致せず認証（アクティベーション）できません** 。必ず実際にご利用になる PC の正確な情報を確認の上、お支払い手続きを行ってください。

#### 🔍 PC_Name および User_Name の確認方法

お支払い画面（Stripe）のカスタムフィールドに入力する `PC_Name` と `User_Name` は、以下の手順でご確認いただけます。 **大文字・小文字やスペルミスを防ぐため、コマンドによる確認を推奨いたします。**

##### 方法1：コマンドプロンプト / PowerShell で確認（推奨・最も確実）
1. キーボードの `Windows キー` を押し、`cmd`（または `powershell`）と入力して起動します。
2. 以下のコマンドを入力して `Enter` キーを押します：
   ```cmd
   whoami
   ```
3. 画面に **`PC名\ユーザー名`** （例: `DESKTOP-ABC1234\taro`）の形式で出力されます：
   * **`\` の手前** ➔ **`PC_Name`** （例: `DESKTOP-ABC1234`）
   * **`\` の後ろ** ➔ **`User_Name`** （例: `taro`）

> [!TIP]
> 個別に確認・コピーしたい場合は、以下のコマンドも利用可能です：
> * PC名のみ確認: `echo %COMPUTERNAME%`（または `hostname`）
> * ユーザー名のみ確認: `echo %USERNAME%`

##### 方法2：Windows の「設定」画面から確認
* **`PC_Name`**: 「スタート」ボタンを右クリック ➔「システム」を選択（または「設定」➔「システム」➔「バージョン情報」）し、画面に表示される **「デバイス名」** をご確認ください。
* **`User_Name`**: 「スタート」メニューを開いたときに表示される現在のアカウント名です。  
  *(※ Microsoft アカウントと連携している場合、表示名と Windows 内部の実際のログインユーザー名が異なる場合があります。そのため方法1の `whoami` による確認を強く推奨します)*

### 🔑 各エクステンション用ライセンスファイル（`TermAddIn_<Ext>.License`）の配置・適用手順

ご購入手続き完了後、送信元 **「sales@monaca-app-store.com」** より対象エクステンションのライセンスファイル（例: `TermAddIn_Comm.License` 等）が添付されたメールが届きます。

> [!WARNING]
> **迷惑メールフォルダへの振り分けにご注意ください**  
> メールシステムやセキュリティ対策ソフトの判定により、ライセンス配信メールが「迷惑メール」として分類されたりブロックされたりするケースがございます。  
> 決済完了後すぐにメールが届かない場合は、 **必ず「迷惑メールフォルダ」や「ごみ箱」をご確認ください** 。また、確実な受信のために、あらかじめ **`sales@monaca-app-store.com`** を受信許可アドレス（セーフリスト・ホワイトリスト）に追加いただくようお願いいたします。

届いたライセンスファイルを、本アドインの **ライセンス推奨配置先（`%USERPROFILE%\Desktop\Monaca\License\`）** に配置してください。

1. **ライセンスファイルの配置先**:
   * **推奨配置パス**: `%USERPROFILE%\Desktop\Monaca\License\TermAddIn_<Ext>.License`（`%USERPROFILE%\Desktop\Monaca\TermAddIn_<Ext>.License` でも認識されます）  
     （例: `TermAddIn_Comm.License`, `TermAddIn_Modbus.License`, `TermAddIn_Melco.License`, `TermAddIn_LxiRaw.License`, `TermAddIn_Usbtmc.License` 等、全 14 拡張共通形式）  
     （エクスプローラーのアドレスバーに `%USERPROFILE%\Desktop\Monaca\License` と入力して開きます）
   * ※ インストール時に配置パスを変更した場合は、そちらに配置してください。
2. **ライセンスの有効化（アクティベーション）**:
   * ライセンスファイルを配置後、Excel を起動（または対象のワークブックを開き直す）すると、該当エクステンションのライセンスが自動的に認識・認証され、メニューやプロパティタブ、コマンドの制限が解除されます。
   * 有効期限内であれば制限なく対象エクステンションの全シーケンス機能をご利用いただけます。

---

## ❓ よくある質問（Q&A）

### Q1. 通信モードが 14 種類もあって、どれを選べばよいか分かりません。
**A.** プロパティ画面上部のカテゴリバーで、接続相手に合わせて 4 系統から選ぶだけです。
* **汎用（2 種）**: RS-232C / USB-シリアル（`Comm`）、TCP/Telnet（`Telnet`）
* **PLC（5 種）**: 三菱 MC プロトコル（`MelcoMC`）、三菱計算機リンク（`Melco`）、Modbus（`Modbus`）、OMRON FINS（`Omron`）、KEYENCE KV（`Keyence`）
* **LXI 計測器（6 種）**: `LxiRaw`（TCP 5025 等）、`LxiVxi11`、`LxiHiSlip`、`LxiMulti`、`LxiSync`、`LxiEvent`
* **USB 計測器（1 種）**: `USBTMC`（WinUSB 直接制御・NI-VISA 不要）

迷ったときは `TermEmulator` や `c2c` を起動しておくと稼働中の接続先が自動検出されます。

### Q2. 接続はできたのに応答が返ってこない、または文字化けします。
**A.** まずは **「1 クリック疎通テスト」** と **`ASCII / HEX / 両方` 色分けログ** を確認してください。よくある原因は ①改行コード（CR / LF / CRLF）の不一致、②ボーレート・パリティ設定の不一致、③バイナリ電文の ASCII 表示（`HEX` 切替で確認可能）です。エラー時は日本語診断ヒントも表示されます。

### Q3. 計測器から返ってきたカンマ区切りや固定長の応答から、欲しい数値だけ取り出すのが難しいです。
**A.** **GUI 応答パーサ・ルールビルダー（`TermResponseParserBuilderDialog`）** を使ってください。サンプル応答を貼り付け、取り出したい部分をマウス選択（または区切り文字・正規表現指定）するだけで、リアルタイムに抽出結果をプレビューしながら `Get_Line` / `Set_Data` ステップを自動生成・コピーできます。

### Q4. PLC と「開始ビット ON 待ち → 測定値読出 → 完了ビット書込」の連携を簡単に作れますか？
**A.** はい。メニュー［支援ツール］の **PLC レジスタ・ライブウォッチ（`TermPlcWatchDialog`）** を使うと、`D100`・`M10`・`4x0001` 等のレジスタ値をリアルタイム監視しながら、ハンドシェイク用シーケンス雛形をワンクリックで生成できます。

### Q5. 夜間の長時間試験中に TCP や USB-シリアルが一瞬切れると試験が止まってしまいます。
**A.** プロパティの詳細設定にある **自動再接続 ＆ ハートビート監視（`TermAutoReconnectPolicy`）** を ON にしてください。指定したリトライ間隔（指数バックオフ対応）・最大リトライ回数で自動的に再接続を試み、通信プロファイル XML（`Desktop\Monaca\Term\*.xml`）にも設定を保存できます。

### Q6. 複数の機器（DMM・PLC・温調計など）の設定を簡単に切り替える方法は？
**A.** プロパティ画面上部のプロファイルバーから機器ごとに `Desktop\Monaca\Term\<機器名>.xml` として保存し、Excel シートの起動ボタンに `--profile=<機器名>` を指定してください（例：`--profile=DMM_LxiRaw`）。

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **関連コンパニオン・シミュレータツール**: [c2c - ドライバ不要の仮想ヌルモデム＆通信モニター](https://github.com/Monaca-App/c2c) ／ [TermEmulator - 汎用仮想デバイス＆PLCスレーブ・エミュレータ](https://github.com/Monaca-App/TermEmulator)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ・不具合報告**: GitHub の Issue までご連絡ください。

