# LxiMulti（マルチ LXI 計測器 並列・同時セッション統括）アドイン取扱説明書

👉 [← TermAddIn_LxiMulti 製品トップに戻る](https://github.com/Monaca-App/TermAddIn_LxiMulti)  
👉 [← プロパティ設定画面取扱説明書（共通）](../../プロパティ設定画面取扱説明書.Md) ／ [← TermEmulator 操作説明書（共通）](https://github.com/Monaca-App/TermEmulator/blob/main/Manual/TermEmulator操作説明書.Md) ／ [← マクロスクリプト取扱説明書（共通）](../../マクロスクリプト取扱説明書.Md)

---

本書は、 **TermAddIn_LxiMulti** （`TermAnalysis.LxiMulti.dll`：複数 LXI 計測器の同時セッション保持・エイリアス管理・一斉送信・並列クエリ統括エクステンション）の **取扱説明書 兼 機能解説書** です。導入済みの LXI 基本通信拡張（[LxiRaw](../LxiRaw/LxiRaw取扱説明書.Md) / [LxiVxi11](../LxiVxi11/LxiVxi11取扱説明書.Md) / [LxiHiSlip](../LxiHiSlip/LxiHiSlip取扱説明書.Md) のいずれか 1 つ以上）と組み合わせて動作します。並列統括の仕組み解説、プロパティ設定画面の **「LXI Multi」タブ** 、 **TermEmulator マルチ LXI プリセット構成** 、および全 8 コマンドのリファレンスを 1 冊にまとめています。

* **必須拡張ライセンス**: **`TermAddIn_LxiMulti.License`** （組み込み先: `TermAnalysis.LxiMulti.dll`）


### 関連する公式規格・仕様書（外部リンク・連携アドイン）
* [IVI Foundation 公式仕様ポータル（IVI-6.1 HiSLIP / VXI-11 / SCPI 規格）](https://www.ivifoundation.org/specifications/default.aspx) — 統括対象となる LXI / HiSLIP / VXI-11 / SCPI 関連の一次公式規格ポータルです。
* **連携する基本通信アドインの取扱説明書**: [LxiRaw](../LxiRaw/LxiRaw取扱説明書.Md) ／ [LxiVxi11](../LxiVxi11/LxiVxi11取扱説明書.Md) ／ [LxiHiSlip](../LxiHiSlip/LxiHiSlip取扱説明書.Md)
---

## 目次

- [1. 機能概要と基礎知識（はじめての方へ）](#1-機能概要と基礎知識はじめての方へ)
- [2. プロパティ設定画面：「LXI Multi」タブの詳細](#2-プロパティ設定画面lxi-multiタブの詳細)
- [3. 既存の Term.exe 複数起動（P1〜P10）との違いと使い分け](#3-既存の-termexe-複数起動p1p10との違いと使い分け)
- [4. TermEmulator 仮想スレーブ設定：`[LXI Multi]` タブの詳細](#4-termemulator-仮想スレーブ設定lxi-multi-タブの詳細)
- [5. マクロコマンド一覧（全 8 コマンド）](#5-マクロコマンド一覧全-8-コマンド)

---

## 1. 機能概要と基礎知識（はじめての方へ）

### 対応する機能の概要
**LxiMulti（マルチ LXI 計測器 並列・同時セッション統括）** アドインは、電源・DMM・オシロスコープなどの **複数台の LAN（LXI）計測器を 1 つの画面・1 つのマクロ内で同時に接続保持** し、エイリアス名（`PSU1`, `DMM1`, `OSC1` 等）による一括接続／切断、個別送受信、一斉送信（`Broadcast`）、および複数台同時並列クエリ（`ParallelQuery`）を行う統括運用機能です。

### 機能の実現方法
* **共通契約 `ILxiTransportClient` による異種プロトコル混在統括**: `TermAnalysis.Lxi.Core` の `LxiClientFactoryRegistry` 経由で、導入済みの基本通信拡張（`LxiRaw` / `LxiVxi11` / `LxiHiSlip`）のセッションを機器ごとに動的生成してエイリアス単位で一元管理します。
* **安全な一括接続と `Task.WhenAll` による並列実行**: `LxiMulti_OpenAll` で登録済み全機器を順次接続（1 台でも失敗時は開いたセッションを全ロールバック切断）し、`LxiMulti_Broadcast` と `LxiMulti_ParallelQuery` を `Task.WhenAll` で並列実行します。`ParallelQuery` は応答の到着順に関係なく指定したエイリアス順で決定的に結果（`alias=response;...`）を集約します。
* **TermEmulator 複数チャネルとのテスト連携**: `TermEmulator` で複数チャネルを別ポートで起動し、`LxiMulti_Add` で各チャネルを登録することで実機なしの並列測定フロー検証ができます。

### このアドインを選択することの利点
* **検査ラインのタクトタイムを大幅短縮**: 1 台ずつ順番に測る直列処理と異なり、複数台の計測器へ同時にクエリを投げて結果を一括回収できるため、台数が増えるほど時短効果が大きくなります。
* **10 台上限（`P1`〜`P10`）の制約なく 1 画面で一元管理**: ウィンドウを何枚も並べる必要がなく、1 つの Excel シートだけで多チャネル検査システムを保守できます。
* **メーカー・プロトコル混在でも統一操作**: 古い VXI-11 機器と最新の HiSLIP / Raw Socket 機器が混在する現場でも、エイリアス名を指定するだけで同じコマンドから統一的に操縦できます。

### 通常の単体アドイン（`LxiRaw` 等）との違い
* 単体アドイン（`LxiRaw` / `LxiVxi11` / `LxiHiSlip`）は、基本は「1 つの画面 ＝ 1 台の計測器」を順番に操作します。
* **`LxiMulti`** を導入すると、それぞれの計測器に **`PSU1`（電源 1 号機）、`DMM1`（マルチメータ 1 号機）** のような分かりやすい **任意の識別名（エイリアス）** を `LxiMulti_Add` で登録し、以下の操作が 1 行のコマンドでできるようになります。
  * 全台を一括接続・切断（`LxiMulti_OpenAll` / `LxiMulti_CloseAll`）
  * 指定エイリアス群（または `"ALL"`）へ同時にスタート合図を送る（`LxiMulti_Broadcast`）
  * 指定エイリアス群から **同時並列で測定値を回収** し、検査時間を大幅短縮（`LxiMulti_ParallelQuery`）

### 設定の妥当性を判断するためのチェックポイント
| 確認項目 | 項目の意味 | 設定値の目安・確認方法 |
| :--- | :--- | :--- |
| **前提となる基本通信アドイン** | 実際のプロトコル通信を担う下位の通信機能 | `LxiMulti` は束ねる役割のため、対象機器で使う **[LxiRaw](../LxiRaw/LxiRaw取扱説明書.Md) / [LxiVxi11](../LxiVxi11/LxiVxi11取扱説明書.Md) / [LxiHiSlip](../LxiHiSlip/LxiHiSlip取扱説明書.Md)** のいずれか 1 つ以上が導入・ライセンス認証されている必要があります。 |
| **エイリアス名** | 機器ごとの任意の識別名 | 用途や機器種別を判別しやすい英数字（例: `PSU1`, `DMM1`, `OSC1`）にします。既存名を再登録すると上書きされます。 |
| **通信方式（プロトコル混在可）** | 各機器ごとにどの通信方式で繋ぐか | 1 台目は `LxiRaw`、2 台目は `LxiVxi11`、3 台目は `LxiHiSlip` のように **異なる方式の機器を混ぜて登録できます** 。 |
| **エイリアス一覧指定** | 一斉送信・並列クエリの対象指定 | セミコロンまたはカンマ区切り（例: `"DMM1;DMM2;OSC1"`）または全対象の `"ALL"` を指定します（※グループ名指定機能はありません）。 |

### 通信の仕組み解説（並列セッション統括と代表的なトラブル事例・対処法）
`LxiMulti` は、1 つの管理テーブル内に複数台の通信クライアントを同時接続を維持したまま、`Task.WhenAll` で一斉に並列通信を行います。

```text
[LxiMulti 管理テーブル]
  ├─ "PSU1" ➔ LxiRaw    (192.168.0.10:5025)  ┐
  ├─ "DMM1" ➔ LxiVxi11  (192.168.0.11:111)   ├─ Task.WhenAll で同時並列クエリ ➔ 指定順に結合出力
  └─ "OSC1" ➔ LxiHiSlip ([::1]:4880 等 IPv6 混在可) ┘
```

* **事例①：`LxiMulti_Add` でライセンスエラー（`-100`）、または `LxiMulti_OpenAll` でファクトリ未登録エラーが出る** ➔ `LxiMulti_Add` 実行時は `LxiMulti` 自体のライセンスを検証し、`LxiMulti_OpenAll` 実行時に指定方式（例: `LxiVxi11`）の基本通信アドインのファクトリ登録・接続を行います。対象の基本通信アドインが導入・認証済みか確認してください。
* **事例②：`LxiMulti_OpenAll` で 1 台だけ失敗して全体が止まる** ➔ 安全設計として、1 台でも接続できない場合は全セッションをクローズして停止します。ログに出力された失敗エイリアス名の IP・電源・ポートを確認してください。
* **事例③：並列クエリの結果の並び順が分からなくなる** ➔ 応答の到着が早い機器から並ぶのではなく、必ず第 1 引数 `AliasList` に書いた順（例: `"DMM1;DMM2;OSC1"`）で固定整列されるため安心して列割り当てできます。

---

## 2. プロパティ設定画面：「LXI Multi」タブの詳細

![図1: 「LXI Multi」タブの構成イメージ](./images/term_properties_lximulti.svg)

メイン画面で **`LXI Multi`** モードを選択しているときに表示されます。LXI 6 拡張共通の `UcLxiProperties` により既定接続条件を設定します（※複数台の個別エイリアス登録はシーケンスの `LxiMulti_Add` で行います）。

| 項目名 | 設定値・範囲（既定値） | 詳しい意味と設定のポイント |
| :--- | :--- | :--- |
| **`ホスト / IP アドレス:`** | IPv4 / IPv6 アドレスまたはホスト名（既定 `192.168.1.51`） | 既定の代表接続先ホスト / IP アドレスです。 |
| **`ポート番号:`** | `1`〜`65535`（既定 `5025`） | 既定の接続ポート番号です。 |
| **`IP 優先モード:`** | `Auto`（既定） / `IPv4` / `IPv6` | ホスト名解決時のアドレスファミリ優先順を指定します。 |
| **`サブアドレス / ドメイン:`** | 文字列（既定 `inst0`） | 既定のサブアドレス表記です。 |
| **`タイムアウト (ms):`** | `100`〜`300000`（既定 `5000`） | 既定の通信タイムアウト時間です。 |
| **下部操作ボタン（3 種）** | **`[LAN 機器スキャン (mDNS)]`** / **`[接続テスト]`** / **`[Web UI を開く]`** | LAN 内の LXI 計測器を mDNS で自動検出・選択するスキャン機能、現在の接続設定での疎通確認、および計測器の Web UI（`http://<Host>/`）を既定ブラウザで開く機能を提供します。 |

---

## 3. 既存の `Term.exe` 複数起動（`P1`〜`P10`）との違いと使い分け

| 比較項目 | `Term.exe` 複数起動（`P1`〜`P10`） | マルチ機器管理（`LxiMulti`） |
| :--- | :--- | :--- |
| **基本モデル** | **1 タスク ＝ 1 機器** を独立したプロセス／画面で並べる | **1 タスク内で複数機器** をエイリアス名で同時保持 |
| **並列実行・一斉同期** | **不可（逐次実行）** （Excel 上でも 1 行ずつ直列実行） | **可能（真の並列実行）** （`Broadcast` / `Task.WhenAll` 並列クエリ） |
| **接続台数の上限** | **最大 10 台** （`P1`〜`P10` 固定） | **10 タスク上限の制約なし** （エイリアス動的登録） |
| **一括管理・画面数** | 台数分のウィンドウ・設定が分散 | 1 画面・1 ワーク空間で完結（一括開閉・一括結果結合） |
| **対象プロトコル** | **全通信モード対応** （PLC・シリアル・LXI 混在可） | **LXI 計測器専用** （`LxiRaw` / `LxiVxi11` / `LxiHiSlip`） |

---

## 4. TermEmulator 仮想スレーブ設定：`[LXI Multi]` タブの詳細

![図2: LXI Multi 仮想スレーブ専用設定タブ](./images/term_emulator_tab_lximulti.svg)

LXI 6 拡張共通の `UcLxiSlaveConfig` タブおよび `LxiSlaveSimulatorBase` エンジンにより、仮想スレーブを構成します。

| 設定項目 | 既定値 | 説明 |
| :--- | :--- | :--- |
| **`模擬 *IDN? 応答:`** | `Monaca,LXI-Multi-Hub,SN0006,0.9.0` | `*IDN?` クエリに対して返す機器識別文字列です。 |
| **`既定 STB (0-255):`** | `16` | `*STB?` クエリに対して返すステータスバイト値（`0`〜`255`）です。 |
| **`サブアドレス / マルチキャスト:`** | `inst0` | 論理サブアドレス設定です。 |
| **`基準応答遅延 (ms):`** | `5` | 応答ディレイ（`0`〜`10000` ms）です。 |
| **`IPv4 / IPv6 デュアルスタック待受を有効にする`** | ON（チェック済み） | IPv4 / IPv6 デュアルスタック待受の有効／無効を切り替えます。 |
| **`仮想 LXI アドバタイザを有効にする（mDNS / HTTP 識別）`** | OFF（未チェック） | 仮想 LXI 機器の mDNS 自動発見応答および HTTP 識別 XML（`/lxi/identification`・`/lxi/eventlog`・Web UI）配信を有効化します。 |
| **`アドバタイザ HTTP ポート:`** | `1`〜`65535`（既定 `80`） | 仮想 LXI アドバタイザが HTTP 識別 XML・Web UI を待ち受けるポート番号です。 |

* **複数台同時テストの運用方法**: **[TermEmulator](https://github.com/Monaca-App/TermEmulator/blob/main/Manual/TermEmulator操作説明書.Md)** 上で複数チャネルを個別作成し（例: ポート `5025`, `5026`, `5027`）、それぞれ起動した上で `LxiMulti_Add` ➔ `LxiMulti_OpenAll` ➔ `LxiMulti_Broadcast` ➔ `LxiMulti_ParallelQuery` の一連の動作を検証できます。

---

## 5. マクロコマンド一覧（全 8 コマンド）

| コマンド名 | 構文概要 | 主な役割・用途 |
| :--- | :--- | :--- |
| **[LxiMulti_Add](./LxiMulti_Add.Md)** | `,SEQUENCE, [ステップ], LxiMulti_Add, "[Alias]", "[Protocol]", "[Host]", [Port(任意)], "[SubAddr(任意)]", [TimeoutMs(任意: 5000)]` | エイリアス名と接続先（ホスト・通信方式・ポート等）を動的登録（既存名は上書き） |
| **[LxiMulti_Remove](./LxiMulti_Remove.Md)** | `,SEQUENCE, [ステップ], LxiMulti_Remove, "[Alias]"` | 指定エイリアスの登録を解除（接続中は安全切断） |
| **[LxiMulti_OpenAll](./LxiMulti_OpenAll.Md)** | `,SEQUENCE, [ステップ], LxiMulti_OpenAll, [OverrideTimeoutMs(任意)]` | 登録済みの全 LXI 計測器を順次一括オープン（1 台失敗時は全ロールバック切断） |
| **[LxiMulti_CloseAll](./LxiMulti_CloseAll.Md)** | `,SEQUENCE, [ステップ], LxiMulti_CloseAll` | 接続中の全 LXI 計測器を一括クローズ・リソース解放 |
| **[LxiMulti_Send](./LxiMulti_Send.Md)** | `,SEQUENCE, [ステップ], LxiMulti_Send, "[Alias]", "[送信文字列]"` | 指定エイリアスの機器へ個別送信 |
| **[LxiMulti_Query](./LxiMulti_Query.Md)** | `,SEQUENCE, [ステップ], LxiMulti_Query, "[Alias]", "[送信文字列]", "[格納先キー(任意)]", [TimeoutMs(任意)]` | 指定エイリアスの機器へ個別送信＋応答取得 |
| **[LxiMulti_Broadcast](./LxiMulti_Broadcast.Md)** | `,SEQUENCE, [ステップ], LxiMulti_Broadcast, "[エイリアス一覧 / ALL]", "[送信文字列]"` | 指定エイリアス群（または `"ALL"`）へ同一コマンドを `Task.WhenAll` で並列一斉送出 |
| **[LxiMulti_ParallelQuery](./LxiMulti_ParallelQuery.Md)** | `,SEQUENCE, [ステップ], LxiMulti_ParallelQuery, "[エイリアス一覧 / ALL]", "[クエリ文字列]", "[格納先キー(任意)]", [TimeoutMs(任意)]` | 指定エイリアス群へ並列クエリ（`Task.WhenAll`）を発行し、指定順固定の `alias=response;...` 形式で返却 |
