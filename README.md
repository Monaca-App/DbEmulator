<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# DbEmulator - データベース・インタフェース変換＆仮想 DB エミュレータ

👉 [← DBAddIn 統合本体に戻る](https://github.com/Monaca-App/DBAddIn)  
👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Protocol](https://img.shields.io/badge/Protocol-PG%20%2F%20MySQL%20%2F%20TDS%20%2F%20HTTP%20%2F%20Pipe-green.svg)]()
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-7--Window%20GUI%20%2F%20CLI-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v1.0)-brightgreen.svg)]()

## 📖 概要

**DbEmulator** は、本番・基幹データベースサーバ（SQL Server・PostgreSQL・MySQL・Oracle・InfluxDB 等）へ開発 PC から直接接続できない環境や、Docker・商用 DB の構築・保守コストを抑えたい現場において、PC 1 台で **外部 DB サーバ不要の内蔵仮想 DB エミュレーション** 、 **異種 DB 間のプロトコル／SQL 方言リアルタイム変換（インタフェース変換ゲートウェイ）** 、 **Microsoft Access（`.accdb` / `.mdb`）との双方向ブリッジ（32/64bit 自動吸収）** 、 **実機では再現困難な DB 障害注入（遅延・タイムアウト・強制瞬断・デッドロック・制約違反）** 、および **実機 SQL トレースログからの 1 クリック自動モック＆スキーマ生成** を実現する独立型ツールです。

Excel データベース連携アドイン **[DBAddIn](https://github.com/Monaca-App/DBAddIn)** や `DB.exe` のオフライン開発・Store & Forward 退避キュー検証はもちろん、Microsoft Access（ODBC リンクテーブル）・Python（`psycopg2` / `pymysql` / `pyodbc` / `requests`）・C#/.NET・DBeaver・Grafana・レガシー業務アプリなど、 **あらゆる外部クライアントの対向 DB 検証・移行基盤** として単体で活用できます。

> [!NOTE]
> **公開ステータスおよび詳細マニュアルのご案内**  
> 本ツールは **Active (v1.0)** 製品です。全 7 画面の詳細操作・インタフェース変換ルール・障害注入・Access 相互ブリッジ・CLI 実行手順については **[DbEmulator 操作説明書](./Manual/DbEmulator操作説明書.Md)** 、内部仕様の詳細は **DbEmulator設計仕様書.Md** をご参照ください。

> [!IMPORTANT]
> ### 💡 本製品最大の設計思想・特長
> **「本番 DB 不在での 100% オフライン開発・異常系検証 ＆ レガシー資産無改修の異種 DB インタフェース透過変換」**
>
> * **1 画面詰め込みを排した単機能 7 画面マルチウィンドウ設計**: メインダッシュボード・チャネル設定（第 1 プロパティ）・エンドポイント詳細設定（第 2 プロパティ）・SQL 変換モニター・対話変換コンソール・仮想テーブルライブ編集・自動モック生成を用途別の独立画面へ分離。各画面の位置・サイズはマルチモニター環境に合わせて自動記憶されます。
> * **Access / ODBC の 32bit・64bit 壁を完全解消（Out-of-Process ワーカー分離）**: `DbEmulator.exe` 本体は 64bit で稼働させつつ、Access（ACE）や 32bit 専用レガシー ODBC 接続時のみ適合ビット数の軽量ワーカー（`DbAccessWorker32.exe` / `DbAccessWorker64.exe`）へ自動委譲します。32bit Office 環境でも 64bit 専用プロバイダ（DuckDB 等）と同時ブリッジ可能です。
> * **無駄のない 2 段階ライセンス ＆ `DBAddIn` ライセンス完全共用**: 本体ライセンス（`DbEmulator.License`）のみで内蔵仮想 DB・方言変換・障害注入・自動モックがすべて利用でき、さらに既存の **`DBAddIn_*.License`（全 9 種）を配置するだけで追加費用なしに実 DB バックエンド接続と専用設定タブが自動解放** されます（未認証時は 10 分間の期間限定版として全機能を試用可能）。

```mermaid
flowchart LR
    subgraph Clients ["対向クライアント・上位システム"]
        ExtApp["Python / C# / DBeaver / BI ／ レガシー業務アプリ / Access リンクテーブル"]
        MonacaDb["DBAddIn (Excel VSTO) / DB.exe ／ Store & Forward 退避キュー検証"]
    end

    subgraph EmuCore ["Monaca DbEmulator 統合変換・エミュレーション基盤"]
        Front["フロントエンド仮想リスナー ／ PG Wire / MySQL / TDS / HTTP REST / Pipe"]
        Trans["SQL方言・インタフェース変換 ／ クォート・プレースホルダ・LIMIT・UPSERT・LineProtocol"]
        Vdb["内蔵仮想 DB ＆ 4種プリセット ／ サーバ不要・ライブテーブル編集・トランザクション"]
        Fault["6大 DB 障害注入 ＆ 自動モック ／ 遅延・タイムアウト・瞬断・デッドロック・制約違反"]
    end

    subgraph Backends ["バックエンド実 DB (DbAnalysis.*.dll 全9種)"]
        RealDb["SQLite / Access(32・64bit自動) / ODBC ／ SqlServer / PG / MySQL / Oracle / DuckDB / InfluxDB"]
    end

    ExtApp <-->|TCP / HTTP / Pipe| Front
    MonacaDb <-->|TCP / HTTP / Pipe| Front
    Front <--> Trans
    Trans <--> Fault
    Fault <--> Vdb
    Fault -.->|変換先実DB / 透過プロキシ| RealDb
```

---

## ✨ 主な機能・特徴

### 1. あらゆる DB 構成をつなぐ全 8 種類の動作モード
* **サーバ不要の仮想 DB（2 モード）**: メモリ完結で超高速に動作する `VirtualInMemory` と、再起動後もデータを保持するローカルファイル永続 `VirtualFileBacked` を搭載。外部 DB サーバや Docker を一切入れずに開発・自動テストを始められます。
* **異種 DB インタフェース変換 ＆ 透過プロキシ（6 モード）**: 同一 DB 間でクエリ監視・障害注入を行う `TransparentProxy` に加え、SQL Server TDS 受付 ➔ SQLite 保存、PostgreSQL 受付 ➔ DuckDB 保存、InfluxDB Line Protocol 受付 ➔ RDB 保存といった **プロトコルと SQL 方言を跨いだリアルタイム透過変換** を実現します。

### 2. SQL 方言・プロトコル透過変換エンジン（`SqlDialectTranslator`）
* **識別子・プレースホルダ正規化**: `[dbo].[qc_log]`（SQL Server / Access）・`` `qc_log` ``（MySQL）・`"qc_log"`（PostgreSQL / SQLite / Oracle / DuckDB）の識別子クォート、および `@p1`・`$1`・`:p1`・`?` のパラメータプレースホルダを相互変換します。文字列リテラル内（`'...'`）はトークナイザで厳格保護するため誤変換しません。
* **構文・関数・時系列変換**: `SELECT TOP N` ⇔ `LIMIT N` ⇔ `FETCH FIRST N ROWS ONLY` の行数制限、`MERGE INTO` ⇔ `ON CONFLICT DO UPDATE` ⇔ `ON DUPLICATE KEY UPDATE`（Access 向けは 2 段階 `UPDATE` ➔ `INSERT` 自動分解）、`GETDATE()` / `SYSDATE` / `ISNULL()` / `NVL()`、さらに InfluxDB Line Protocol（`sensor,line=L1 temp=25.4`）⇔ RDB `INSERT` の相互変換に対応します。
* **セキュリティ構造保証**: 変換後もパラメータ値は絶対に SQL 文字列へ埋め込まず `DbParameter` のままバインドを維持するため、SQL インジェクションを構造的に遮断します。

### 3. Microsoft Access（`.accdb` / `.mdb`）双方向ブリッジ ＆ 32/64bit 自動吸収
* **外部クライアント ➔ Access**: Out-of-Process ワーカー（`DbAccessWorker32.exe` / `DbAccessWorker64.exe`）が PC に導入済みの ACE ドライバのビット数を自動検出し委譲します（`--access-arch auto|x86|x64` で明示指定も可能）。ファイルロック競合を防ぐ書き込み直列化キューも標準装備しています。
* **Access（ODBC リンクテーブル）➔ 仮想 DB / 他 DB**: Access がリンクテーブル登録時に自動発行するシステムカタログ照会（`pg_catalog` / `information_schema` / `sp_tables` 等）へ仮想応答するため、既存の Access フォームやクエリをそのまま活かしつつ裏側を仮想 DB や DuckDB へ切り替えられます。

### 4. 実機では再現困難な 6 大 DB 障害・遅延注入（Fault Injection）
* **応答遅延・ジッター**、**無応答タイムアウト**、**クエリ／コミット直前の接続強制瞬断**、**各 DB ネイティブコードでのデッドロック模擬（SQL Server `1205` / PostgreSQL `40P01` / MySQL `1213` / SQLite `SQLITE_BUSY`）**、**一意制約違反模擬（`2627` / `23505` / `1062`）**、および **結果セット異常（行数打ち切り・NULL 化）** を確率または N 回周期で注入できます。
* これにより、**[DBAddIn](https://github.com/Monaca-App/DBAddIn)** のオフライン退避キュー（Store & Forward）・冪等キー二重登録防止・Dead Letter 隔離の動作を、本番 DB に一切影響を与えず机上で 100% 検証できます。

### 5. 4 種標準プリセット ＆ 実機 SQL ログからの 1 クリック自動モック生成
* 製造検査トレーサビリティ（`Factory_QC`）、時系列センサーロギング（`IoT_Telemetry`）、ロット・工程管理（`MES_LotTracking`）、汎用受注（`General_Orders`）の 4 プリセットをワンクリック展開できます。
* 透過プロキシで採取した SQL 通信履歴や外部トレースログ（CSV）を読み込むだけで、5 列構成の SQL モック応答ルール候補を自動抽出し、オフライン模擬環境（`*.demu.xml`）および新規仮想 DB チャネルを即座に生成します（※推定 DDL・初期データ・実測レイテンシ分布の自動生成は将来拡張スコープ）。

---

## 🔀 全 8 種類の動作モード詳細

| モード識別子 | モード名称 | 受付 (Frontend) | 変換先 (Backend) | 主な用途・動作イメージ |
| :--- | :--- | :--- | :--- | :--- |
| `VirtualInMemory` | **仮想 DB 単体（インメモリ）** | PG / MySQL / TDS / HTTP / Pipe | 内蔵インメモリ仮想 DB | 外部 DB サーバ不要。単体テスト・CI・オフライン開発に最適な超高速仮想 DB。 |
| `VirtualFileBacked` | **仮想 DB 単体（ファイル永続）** | PG / MySQL / TDS / HTTP / Pipe | ローカル JSON / SQLite | ツール再起動後もテストデータを保持したいローカル模擬環境。 |
| `TransparentProxy` | **透過プロキシ** | 同一プロトコル | 実 DB サーバ（`DbAnalysis.*`） | 実機 SQL のリアルタイム監視・トレース採取・条件付き障害注入。 |
| `DialectTranslateBridge` | **異種 DB 変換ブリッジ** | 任意プロトコル A | 異種実 DB B（全 9 種） | SQL Server 向けアプリをローカル SQLite へ、あるいは PG を DuckDB へ無改修ブリッジ。 |
| `HttpJsonToDbGateway` | **HTTP JSON-SQL ゲートウェイ** | HTTP REST（JSON-SQL） | 仮想 DB または実 DB | Python・Web・組込機器から軽量 HTTP API で安全に DB 読み書き。 |
| `InfluxToRdbBridge` | **InfluxDB ➔ RDB 変換** | InfluxDB HTTP v2（Line / Flux） | SQLite / PG / DuckDB / 仮想 DB | 時系列計測データを既存 RDB や Parquet 分析基盤へ自動変換保存。 |
| `RdbToInfluxBridge` | **RDB ➔ InfluxDB 変換** | RDB `INSERT` / `SELECT` | InfluxDB（Line / Flux） | 既存 RDB 向け計測クライアントから InfluxDB へ透過的に時系列書込。 |
| `NamedPipeLocalBridge` | **ローカル Named Pipe ブリッジ** | `\\.\pipe\MonacaDbEmu_*` | 仮想 DB または実 DB | ファイアウォールやポート競合を完全に回避した高速ローカル IPC 連携。 |

---

## 🔌 バックエンド実 DB 拡張（全 9 種）と 2 段階ライセンス相互共用

各 DB に対応する **[DBAddIn エクステンション](https://github.com/Monaca-App/DBAddIn)** のライセンスファイルが有効な環境（または 10 分間の期間限定版動作中）では、実 DB への透過プロキシ・異種変換先接続および DB 専用設定タブが自動解放されます。

| グループ | 対象 DB アドオン | 共用可能な拡張ライセンス | 主な特徴・制約事項 |
| :---: | :--- | :--- | :--- |
| **Local** | **[DBAddIn_SQLite](https://github.com/Monaca-App/DBAddIn_SQLite)** | `DBAddIn_SQLite.License` | サーバ不要・WAL 標準有効・x86/x64 両対応。単一ライター制約。 |
| **Local** | **[DBAddIn_Access](https://github.com/Monaca-App/DBAddIn_Access)** | `DBAddIn_Access.License` | Out-of-Process ワーカーで 32/64bit ACE を自動吸収。書き込み直列化・2 段階 Upsert 分解対応。 |
| **Local** | **[DBAddIn_ODBC](https://github.com/Monaca-App/DBAddIn_ODBC)** | `DBAddIn_ODBC.License` | IBM Db2 / SAP HANA / 独自 DB 連携。32bit 専用 ODBC は 32bit 共用ワーカー経由で委譲可能。 |
| **RDB** | **[DBAddIn_SqlServer](https://github.com/Monaca-App/DBAddIn_SqlServer)** | `DBAddIn_SqlServer.License` | SSPI 統合認証・SQL 認証両対応。T-SQL ⇔ 他方言相互変換。 |
| **RDB** | **[DBAddIn_PostgreSQL](https://github.com/Monaca-App/DBAddIn_PostgreSQL)** | `DBAddIn_PostgreSQL.License` | PostgreSQL / TimescaleDB 対応。`$1` プレースホルダ・`ON CONFLICT` 変換対応。 |
| **RDB** | **[DBAddIn_MySQL](https://github.com/Monaca-App/DBAddIn_MySQL)** | `DBAddIn_MySQL.License` | MySQL / MariaDB 両対応。`` `col` `` クォート・`ON DUPLICATE KEY` 変換対応。 |
| **RDB** | **[DBAddIn_Oracle](https://github.com/Monaca-App/DBAddIn_Oracle)** | `DBAddIn_Oracle.License` | Managed Driver 単体（Oracle Client 不要）。`:p1`・`FETCH FIRST`・`NUMBER(1)` 変換対応。 |
| **Analytics** | **[DBAddIn_DuckDB](https://github.com/Monaca-App/DBAddIn_DuckDB)** | `DBAddIn_DuckDB.License` | 64bit 専用・CSV/Parquet 高速分析。1 ライター制約のため書き込み直列化推奨。 |
| **Analytics** | **[DBAddIn_InfluxDB](https://github.com/Monaca-App/DBAddIn_InfluxDB)** | `DBAddIn_InfluxDB.License` | HTTP/REST（Line Protocol / Flux）。トランザクション・JOIN・任意行更新は非対応。 |

---

## 🖥️ 7 画面分割 GUI の構成と操作方法

> [!TIP]
> **📘 全 7 画面の詳細操作マニュアル**  
> 各ウィンドウのボタン操作・変換ルール詳細・障害注入設定・Access 連携チュートリアルについては、 **[DbEmulator 操作説明書](./Manual/DbEmulator操作説明書.Md)** をご覧ください。

### 画面 ① メイン画面（`DbEmulatorMainForm`）

**目的**：登録済みの仮想 DB および異種 DB インタフェース変換チャネルの一覧管理・一括稼働制御・各独立ツール画面の起動を行うダッシュボードです。

![DbEmulator メイン画面イメージ](./Manual/images/db_emulator_main_gui.svg)

| 操作項目（ツールバーは 32×32 機能別専用アイコン＋ツールポップアップ） | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **追加 / 編集 / 削除** | 上部ツールバー左 | 新規の仮想 DB・変換ブリッジチャネルを作成、選択中チャネルの設定編集ダイアログを開く、または確認後に削除します。 |
| **全開始 / 全停止** | 上部ツールバー中央左 | 「有効」チェックが ON の全チャネルを一括で待受開始・一括停止します。 |
| **SQL モニター** | 上部ツールバー中央 | 独立モードレスの SQL トラフィック＆変換モニター画面（画面 ④）を開き前面表示します。 |
| **変換コンソール** | 上部ツールバー中央右 | 独立モードレスの SQL 対話・方言変換検証コンソール画面（画面 ⑤）を開きます。 |
| **仮想テーブル** | 上部ツールバー右 | 独立モードレスの仮想テーブルデータ監視・ライブ編集画面（画面 ⑥）を開きます。 |
| **自動モック** | 上部ツールバー右端 | SQL ログ自動学習・モック＆スキーマ自動生成画面（画面 ⑦）を開きます。 |
| **`有効` チェックボックス / 行ダブルクリック** | チャネル一覧グリッド | チェックで一括起動対象を切替、任意のチャネル行をダブルクリックして設定画面を開きます。 |
| **`設定(S)` ➔ `設定(S)...` / `設定エラー履歴(H)...`** | 上部メニューバー | シリーズ共通設定ダイアログ（UI 言語の日本語／English 切替・共通環境設定）およびエラー履歴ダイアログを表示します。 |

### 画面 ②・③ チャネル・インタフェース変換設定（画面 ② 第 1 プロパティ `DbChannelConfigDialog` ＋ 画面 ③ 第 2 プロパティ `DbEndpointPropertiesDialog`）

**目的**：第 1 プロパティ画面でフロントエンド受付種別・バックエンド実行先種別（動作モードと双方向連動）を選択し、各ブロックから別ウィンドウの第 2 プロパティ画面を開いて、選択中モード専用の接続設定・差異吸収ステージング・選択中 DB 拡張タブ（SQL 変換パイプライン／Access・ODBC ワーカー設定）を整理して設定する画面です。

![第 1 プロパティ画面イメージ](./Manual/images/db_emulator_channel_dialog.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`チャネル名` / `✓ 自動起動を有効`** | 第 1 画面 上部ヘッダ | チャネル表示名の指定および起動時一括開始の対象 ON/OFF を設定します（フロントエンド／バックエンドの種別選択に応じて動作モードが自動連動し、詳細設定は第 2 画面 `DbEndpointPropertiesDialog` で編集します）。 |
| **`受付種別 ▾` / `実行先種別 ▾`** | ① フロントエンド / ② バックエンド | 受付プロトコル（TCP / HTTP / Influx / Named Pipe）と実行先（仮想 DB / ファイル / 実 DB / Influx）を独立して選択します。 |
| **`詳細プロパティを開く（第 2 画面）...`** | 各ブロック下部 | 選択中モード専用の **第 2 プロパティ画面（`DbEndpointPropertiesDialog`）** を別モーダルウィンドウで開きます。選択した DB 拡張 1 件分の拡張タブ（SQL 変換パイプライン・ワーカー設定）も第 2 画面内へ動的表示されます。 |
| **`差異吸収ステージング` / `キャッシュ鮮度 TTL`** | 第 2 画面（バックエンド側） | 内蔵インメモリ仮想 DB の中間介在を有効化し、疑似トランザクション（`BEGIN`/`COMMIT`/`ROLLBACK`）・書込直列化バッファ・名前付きストアドマクロ展開（`EXEC`/`CALL`）を提供します。 |
| **`接続テスト`** | 第 1 画面 バックエンド下部 | 現在の動作モード・エンドポイント・DPAPI プロファイル設定の構文整合性を即時確認します。 |
| **`OK (設定反映)` / `キャンセル`** | 画面右下フッタ | 変更内容を確定して自動永続化（`channels.demu.xml`）するか、第 2 画面の一時変更を含め破棄して閉じます。 |

### 画面 ④ SQL トラフィック＆変換モニター（`SqlTrafficMonitorForm`）

**目的**：通過する SQL クエリの履歴をリアルタイムに色分け監視し、変換前 SQL・変換後 SQL・結果詳細を下部詳細ペインで検証・トレース保存する画面です。

![SQL トラフィック＆変換モニター画面イメージ](./Manual/images/db_emulator_traffic_monitor.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`チャネル ▾` / `種別 ▾` / キーワード検索** | 上部フィルタバー左 | 表示対象チャネル、操作区分（`ALL`/`SELECT`/`INSERT`/`UPDATE`/`DELETE`/`UPSERT`/`ERR/FAULT`）、SQL キーワードでリアルタイム絞り込みを行います。 |
| **`⏸ 一時停止` / `✓ 自動追従`** | 上部フィルタバー中央 | 一覧のスクロール更新を一時停止して詳細調査するか、最新クエリへ自動追従するかを切り替えます。 |
| **`💾 CSV/JSON保存` / `🗑 消去`** | 上部フィルタバー右 | 採取した SQL トレース履歴をファイル保存（自動モック生成の入力に利用可）または画面表示をクリアします。 |
| **SQL 一覧行クリック** | 上段 8 列グリッド | 選択した 1 クエリの **変換前 SQL・適用ルール（左ペイン）** と **変換後 SQL・結果要約・所要時間（右ペイン）** を下部の左右 2 分割詳細ペインへ並列表示します。 |

### 画面 ⑤ SQL 対話・方言変換検証コンソール（`SqlInteractiveConsoleForm`）

**目的**：任意の SQL を入力して異種 DB 方言間の変換結果をリアルタイムにプレビューし、稼働チャネルや仮想 DB へテスト送信して結果セットを確認する画面です。

![SQL 対話・方言変換検証コンソール画面イメージ](./Manual/images/db_emulator_interactive_console.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`変換元方言 ▾` / `変換先方言 ▾` / `実行先 ▾`** | 上部方言バー | 変換前・変換後の DB 方言とテスト実行対象のチャネルを選択します。 |
| **`▶ 変換＆実行`** | 上部方言バー右 | 入力 SQL をターゲット方言へ変換したうえで実行先へ送信し、下部グリッドへ結果セットを表示します。 |
| **`⇄ 変換のみ`** | 上部方言バー右端 | DB へ送信せずに変換結果 SQL とパラメータバインド結果のみを右ペインへ即時プレビューします。 |
| **`F1` 〜 `F8` / `Ctrl+F1` 〜 `Ctrl+F8` クイックスロット** | 中央スロットバー | よく使う検証 SQL（規格 Lookup・実績 INSERT・UPSERT・Line Protocol 等）を `F1`〜`F8`（呼出）／`Ctrl+F1`〜`Ctrl+F8`（現在 SQL の登録）で操作できます。 |

### 画面 ⑥ 仮想テーブルデータ監視・ライブ編集（`VirtualTableInspectorForm`）

**目的**：内蔵仮想 DB のテーブル構造とレコードをリアルタイムに監視し、セル直接編集や CSV 入出力でテストデータを即座に準備・変更する画面です。

![仮想テーブルデータ監視・ライブ編集画面イメージ](./Manual/images/db_emulator_table_inspector.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`📦 プリセット初期化`** | 上部ツールバー左 | 選択中の仮想 DB を標準 4 プリセット（`Factory_QC` 等）の初期スキーマ・サンプルデータへリセットします。 |
| **`＋ 行追加` / `🗑 行削除`** | 上部ツールバー中央左 | 表示中テーブルへテストレコードを 1 行追加、または選択行を削除します。 |
| **`📥 CSVインポート` / `📤 CSVエクスポート`** | 上部ツールバー中央 | テーブルデータを外部 CSV ファイルから一括読込、または CSV ファイルへ書き出します。 |
| **`● ライブ同期 ON`** | 上部ツールバー右端 | クライアントからの `INSERT`/`UPDATE` 発生時にグリッドを自動リフレッシュするライブ同期を切り替えます。 |
| **セル直接ダブルクリック編集** | 右データグリッド | 任意のセル値を直接書き換えると、稼働中の仮想 DB 応答へ即座に反映されます。 |

### 画面 ⑦ SQL ログ自動学習・モック＆スキーマ自動生成（`AutoMockSchemaGeneratorForm`）

**目的**：採取した SQL トレース履歴または外部 CSV ログから 5 列構成のモック応答ルール候補を自動抽出し、オフライン模擬環境を 1 クリック生成する画面です。

![SQL ログ自動学習・モック＆スキーマ自動生成画面イメージ](./Manual/images/db_emulator_automock_wizard.svg)

| 操作項目 | 配置場所 | 機能説明 |
| :--- | :---: | :--- |
| **`📂 ファイル選択`** | Step 1 バー | 採取履歴または外部 SQL トレース CSV ログを選択します。 |
| **`✨ 自動解析・モック抽出`** | Step 1 バー右端 | CSV / 採取履歴から 5 列構成の SQL モック応答ルール候補（有効・ルール名・一致方式・パターン・応答）を自動抽出します（※推定 DDL・初期データ・実測レイテンシ P50/P95 の自動生成は将来拡張スコープ）。 |
| **有効チェックボックス（`☑`）** | Step 2（5 列グリッド） | 自動抽出されたモックルールのうち、新規チャネルへ組み込むルールを個別に取捨選択します。 |
| **`💾 *.demu.xml へ保存` / `▶ 新規仮想チャネル生成`** | 画面右下フッタ | 抽出結果を共有用定義ファイルへ保存するか、メイン画面へ新規仮想チャネルとして即時登録します。 |

---

## ⌨️ コマンドライン（CLI）モードの使い方

バッチスクリプトや CI/CD パイプラインから方言変換検証・自動モック生成・ヘッドレス稼働を行う場合は、`DbEmulator.exe` にサブコマンドを指定して実行します。

| サブコマンド | 役割・動作内容 | 実行例 |
| :--- | :--- | :--- |
| `list` | 登録済みチャネルおよび導入済み `DbAnalysis.*` プラグイン一覧を表示 | `DbEmulator.exe list` |
| `add` | 仮想 DB またはインタフェース変換チャネルを追加・保存 | `DbEmulator.exe add --name PgToSqlite --mode DialectTranslateBridge --frontend pg:15432 --backend sqlite:test.db` |
| `translate` | 単発 SQL 方言変換を実行し、変換後 SQL／JSON を標準出力 | `DbEmulator.exe translate --from sqlserver --to postgresql --sql "SELECT TOP 10 [id] FROM [qc_log] WHERE [lot]=@p1"` |
| `preset` | 標準 4 プリセット（`Factory_QC` 等）を指定チャネルへ展開 | `DbEmulator.exe preset --name Factory_QC --channel MockQc` |
| `automock` | SQL トレースログからモック定義（`*.demu.xml`）を自動生成 | `DbEmulator.exe automock --log trace.csv --out mock.demu.xml` |
| `import` / `export` | チャネル構成・ルール定義ファイル（`*.demu.xml`）の入出力 | `DbEmulator.exe import --file env.demu.xml` |
| `run` | 指定構成で全有効チャネルをヘッドレス稼働（`--access-arch` 対応） | `DbEmulator.exe run --config env.demu.xml --access-arch auto --timeout-ms 60000` |
| `test` | 方言変換・仮想 DB CRUD・障害注入・折り返しの内蔵 E2E 自己診断 | `DbEmulator.exe test` |

### CLI 実行例（PowerShell / コマンドプロンプト）

```powershell
# 1. SQL Server TDS 受付 -> ローカル SQLite 変換ブリッジチャネルを追加
DbEmulator.exe add --name TdsToSqlite --mode DialectTranslateBridge --frontend tds:11433 --backend sqlite:qc_local.db

# 2. 単発 SQL 方言変換の動作確認（T-SQL -> PostgreSQL）
DbEmulator.exe translate --from sqlserver --to postgresql --sql "SELECT TOP 50 [serial_no], ISNULL([volt],0) FROM [qc_log] WHERE [lot]=@p1"

# 3. 実機プロキシログ (CSV) から仮想 DB モック定義を自動生成してインポート
DbEmulator.exe automock --log factory_mes_trace.csv --out factory_mock.demu.xml
DbEmulator.exe import --file factory_mock.demu.xml

# 4. 自己診断テストを実行し、合格 (終了コード 0) なら 60 秒間ヘッドレス稼働（Access 32/64bit 自動判定）
DbEmulator.exe test
DbEmulator.exe run --config factory_mock.demu.xml --access-arch auto --timeout-ms 60000
```

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11（64bit 推奨） |
| **ランタイム** | .NET Framework 4.8（Windows 10 / 11 標準搭載） |
| **必要権限** | **標準ユーザー権限で動作**（管理者権限不要、Docker・外部 DB サーバ・カーネルドライバ不要） |
| **対向接続可能ソフト** | ・ **[DBAddIn](https://github.com/Monaca-App/DBAddIn)**（Excel 32bit / 64bit 全 9 DB 拡張対応）・ **DB.exe** ・ **[TermAddIn](https://github.com/Monaca-App/TermAddIn)**<br>・Microsoft Access（ODBC リンクテーブル）、DBeaver、pgAdmin、SSMS、Python（`psycopg2` / `pymysql` / `pyodbc` / `requests`）、C# / .NET、Grafana |
| **ディスプレイ** | 推奨解像度：**Full HD (1920 × 1080) 以上**（Per-Monitor v2 高 DPI スケーリング完全対応） |

---

## 🚀 セットアップ・起動手順

<a href="https://github.com/Monaca-App/DbEmulator/raw/main/Setup/DbEmulator_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`DbEmulator_Setup.zip`](https://github.com/Monaca-App/DbEmulator/raw/main/Setup/DbEmulator_Setup.zip)）が直接ダウンロードされます。展開後、`DbEmulator\setup.exe`（または `DbEmulator.Setup.msi`）を実行してください。

### インストール・起動ステップ
1. 配布アーカイブ **[`DbEmulator_Setup.zip`](https://github.com/Monaca-App/DbEmulator/raw/main/Setup/DbEmulator_Setup.zip)** を展開し、 **`DbEmulator/`** フォルダ内の **`setup.exe`** （または **`DbEmulator.Setup.msi`** ）を実行します。
   * ※ インストール時は管理者権限（UAC 承認）が必要です（OS カーネルドライバ導入や再起動は不要）。
   * ※ 既定のインストール先は `C:\Program Files (x86)\Monaca_App_Store\Monaca DbEmulator\`（`DbEmulator.exe` ＋ `DbAccessWorker32.exe` / `DbAccessWorker64.exe` 同梱）です。
2. 10 分間の試用制限を解除して継続利用する場合は、`DbEmulator.License`（および実 DB 連携時は対応する `DBAddIn_<Db>.License`）をライセンスフォルダ（推奨：`%USERPROFILE%\Desktop\Monaca\License\`）へ配置します。
3. スタートメニューまたはインストールフォルダ内の **`DbEmulator.exe`** を起動します（通常運用は標準ユーザー権限で動作します）。

### ⚠️ インストール・初回起動時にセキュリティ確認が表示される場合
* **Microsoft Defender SmartScreen（「Windows によって PC が保護されました」）が表示された場合**:
  画面内の **「詳細情報」** をクリックし、右下に表示される **「実行」** ボタンを押して起動してください。
* **ダウンロードしたファイルがブロックされている場合**:
  実行前にファイル（`setup.exe` / `DbEmulator.Setup.msi` / ZIP 等）を右クリックして **「プロパティ」** を開き、「全般」タブ下部の **「許可する」**（または「ブロックの解除」）にチェックを入れて **「OK」** を押してから実行してください。

### アンインストール手順
* 稼働中の `DbEmulator.exe` を終了した上で、Windows の「設定」>「アプリ」>「インストールされているアプリ」から **`Monaca DbEmulator`** を選択してアンインストールしてください。

---

## 🔰 クイックスタート（本番 DB なしで変換ブリッジ＆障害検証を試す 4 ステップ）

### ステップ 1：変換ブリッジまたは仮想 DB チャネルを作成して開始する
1. **`DbEmulator.exe`** を起動し、上部ツールバーの **[＋ 追加]** をクリックします。
2. 異種 DB 変換を試す場合はモード `DialectTranslateBridge`（Frontend：`TDS :11433`、Backend：`DbAnalysis.SQLite`）、サーバ不要の仮想 DB を試す場合はモード `VirtualInMemory`（Frontend：`PG Wire :15432`、プリセット：`Factory_QC`）を設定して保存します。
3. **[▶ 全開始]** ボタンを押して待受状態にします。

### ステップ 2：仮想テーブルの初期データを確認・編集する
1. 上部ツールバーの **[🗂 仮想テーブル]** を開き、`spec_master`（規格マスタ）や `qc_inspections`（検査実績）の初期レコードを確認します。テスト用の規格値やシリアルを直接セル編集することも可能です。

### ステップ 3：`DBAddIn` や外部クライアントから接続・SQL 実行する
1. **[DBAddIn](https://github.com/Monaca-App/DBAddIn)** や Python / DBeaver / Access リンクテーブルから `127.0.0.1:11433`（または `15432`）へ接続し、`SELECT` / `INSERT` / `UPSERT` を実行します。
2. **[📊 SQLモニター]** で、受信した元 SQL がバックエンド方言へ変換され、`DbParameter` が安全にバインドされている様子を左右並列で確認できます。

### ステップ 4：障害注入で退避キュー・リトライ耐性を検証する
1. チャネル設定の **[障害注入]** タブで「接続強制瞬断」や「デッドロック模擬（`1205` / `40P01`）」を有効化します。
2. Excel から `Db_InsertRow` を実行して `QUEUED:<id>`（オフライン退避）へ遷移することを確認し、障害注入を OFF に戻して `Db_SyncQueue` を実行すると、仮想テーブルへ重複なく自動再送登録されます。

---

## ⚙️ 設定ファイル・プロファイル管理

* **共通設定ファイル**: `%USERPROFILE%\Desktop\Monaca\Setting.xml`（`<Table_Collection Table="DbEmulator" Comment="--">`）
  * チャネル一覧、対話コンソールのクイックスロット（`F1`〜`F8`）、および全 7 画面のウィンドウ位置・サイズ・DPI 情報が自動保存されます。
* **チャネル自動永続化ファイル**: `%LOCALAPPDATA%\Monaca\DbEmulator\channels.demu.xml`（任意の外部共有ファイル `*.demu.xml` へのエクスポート／インポートにも対応）
  * チャネル構成・SQL 変換ルール・モック応答・障害注入・拡張 `ProviderOptions` が原子的保存されます（ライセンス未配置環境で保存し直しても既存 DB 拡張設定が消えない非破壊保全設計）。
* **認証シークレット保護（DPAPI）**: バックエンド実 DB のパスワードは `%APPDATA%\MonacaApp\DBAddIn\profiles.xml` に Windows DPAPI（`CurrentUser`）で暗号化保存され、`Setting.xml` や `*.demu.xml` にはプロファイル名参照のみを保持します。

---

## 💳 ライセンス・購入プラン（DbEmulator）

> [!NOTE]
> **試用動作およびオンライン決済について**  
> ライセンス未配置・無効時でも、起動から **10 分間の期間限定版** として全機能を動作確認できます。  
> 用途や利用期間に合わせて、一括購入（買い切り）またはサブスクリプション（月額・週額）からお選びいただけます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

### 1. 本体ライセンス（`DbEmulator.License`）料金プラン

| プラン | 価格（税別） | お支払い・お申込み |
| :--- | :---: | :---: |
| **一括購入（買い切りライセンス）**<br>無期限で永続利用できるライセンスです。 | **¥88,000** | [👉 一括購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_emulator) |
| **月額サブスクリプション**<br>月単位で利用できる定期プランです。中長期のプロジェクトにおすすめです。 | **¥8,000** / 月 | [👉 月額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_emulator) |
| **週額サブスクリプション**<br>週単位で手軽に利用できるプランです。短期評価や単発テストにおすすめです。 | **¥2,700** / 週 | [👉 週額プランに申し込む](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_emulator) |

### 2. バックエンド実 DB 拡張ライセンス（`DBAddIn` と完全共用）

以下の全 9 種の DB プロバイダ拡張は、 **[DBAddIn](https://github.com/Monaca-App/DBAddIn)** 用の各エクステンションライセンスを **追加購入なしでそのまま共用** できます。

| 対象データベース（エクステンション） | 対応ライセンスファイル | 価格プラン（一括 / 月額 / 週額・税別） | お申込み |
| :--- | :--- | :---: | :---: |
| **[DBAddIn_SQLite](https://github.com/Monaca-App/DBAddIn_SQLite)** | `DBAddIn_SQLite.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_sqlite) |
| **[DBAddIn_Access](https://github.com/Monaca-App/DBAddIn_Access)** | `DBAddIn_Access.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_access) |
| **[DBAddIn_ODBC](https://github.com/Monaca-App/DBAddIn_ODBC)** | `DBAddIn_ODBC.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_odbc) |
| **[DBAddIn_SqlServer](https://github.com/Monaca-App/DBAddIn_SqlServer)** | `DBAddIn_SqlServer.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_sqlserver) |
| **[DBAddIn_PostgreSQL](https://github.com/Monaca-App/DBAddIn_PostgreSQL)** | `DBAddIn_PostgreSQL.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_postgresql) |
| **[DBAddIn_MySQL](https://github.com/Monaca-App/DBAddIn_MySQL)** | `DBAddIn_MySQL.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_mysql) |
| **[DBAddIn_Oracle](https://github.com/Monaca-App/DBAddIn_Oracle)** | `DBAddIn_Oracle.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_oracle) |
| **[DBAddIn_DuckDB](https://github.com/Monaca-App/DBAddIn_DuckDB)** | `DBAddIn_DuckDB.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_duckdb) |
| **[DBAddIn_InfluxDB](https://github.com/Monaca-App/DBAddIn_InfluxDB)** | `DBAddIn_InfluxDB.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=db_influxdb) |

### 📋 ご購入・ライセンス発行の流れ
1. **メールアドレス確認**: お申込みリンクから、ライセンスファイルを受信するメールアドレスを入力して送信します。
2. **決済案内メールの受信**: 送信用メールアドレス **「sales@monaca-app-store.com」** より決済リンクのご案内メールが即時届きます。
3. **Stripe 決済**: ご希望プランのボタンをクリックし、カード情報とともにご利用 PC の **「PC名」** および **「ユーザー名」** を入力して決済を完了します。
4. **ライセンス自動配信・配置**: 届いた暗号署名入りライセンスファイル（`DbEmulator.License` 等）を `%USERPROFILE%\Desktop\Monaca\License\` へ配置して起動すると制限が解除されます。

* ※ サブスクリプションプランは自動更新しません。更新時は再度申し込んでください。

> [!IMPORTANT]
> **1 ユーザー（OS ユーザー名判定・PC 間移動可）ライセンス ＆ `DBAddIn` 拡張との完全共用**  
> 本ツールは **本体ライセンス（`DbEmulator.License`）** と **DB プロバイダ別拡張ライセンス（`DBAddIn_<Db>.License` 全 9 種）** の 2 段階ライセンスを採用します。`DbEmulator` 実行時は「ログインユーザー名（`User_Name`）」のみで判定し、`PC_Name` による端末ロックを行わないため同一ユーザーでの PC 間移動が可能です（未認証・期限切れ時は **10 分間の期間限定版** として全機能を試用可能）。

### 🔍 `PC_Name` および `User_Name` の確認方法
ライセンス発行時に必要となる `PC_Name` と `User_Name` は、コマンドプロンプトまたは PowerShell で以下を実行して確認できます。

```cmd
whoami
```

* **`\` の手前** ➔ **`PC_Name`**（例：`DESKTOP-ABC1234`）
* **`\` の後ろ** ➔ **`User_Name`**（例：`taro`）

### 🔑 ライセンスファイルの配置先（探索優先順位）
発行された `DbEmulator.License`（および実 DB 連携用の `DBAddIn_<Db>.License`）は、以下のいずれかへ配置するだけで自動認識されます（推奨：`%USERPROFILE%\Desktop\Monaca\License\`）。

1. カレントディレクトリ
2. デスクトップ `Monaca\License\`（または `Monaca\` 直下）
3. `Setting.xml` 配置ディレクトリ
4. `DbEmulator.exe` 実行ディレクトリ

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **連携製品・姉妹ツール**: [DBAddIn](https://github.com/Monaca-App/DBAddIn) ／ [TermAddIn](https://github.com/Monaca-App/TermAddIn) ／ [SeqAnalyzer](https://github.com/Monaca-App/SeqAnalyzer)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: 不具合報告や機能要望は、GitHub の Issue までお気軽にお寄せください。
