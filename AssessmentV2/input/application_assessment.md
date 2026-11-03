# Repository Assessment — Oracle依存・移行影響分析

> db_inventory.mdおよびhearing_sheet.mdの構成・要件を前提としたApplicationのOracle依存・移行影響分析です。参照位置・コード断片、外部Input、推論・要検証事項を区別します。変換・接続・性能試験の結果を示すものではありません。

## 1. 対象・Coverage

| 項目 | 内容 |
| --- | --- |
| System／Application | Sales Management System／Sales Management Application |
| Database | PRODDB、Oracle 19c EE RU 19.23、3 PDB・52 Schema |
| Application構成 | Java Application、WebLogic Server、JDBC、DAO層経由のDBアクセス |
| Repository／Commit | 未提供。参照位置は本資料の記載に基づく |
| 解析対象 | ApplicationのDB接続、SQL、PL/SQL呼出し、35 Batch、4 DB Link、6外部Interface |
| 解析対象件数 | 静的SQL 240箇所、動的SQL生成12箇所、PL/SQL呼出し18箇所 |
| 未確認 | 実ソースとの一致、Runtime分岐、実行頻度、性能、Transaction挙動、外部システム側の実装 |

## 2. Oracle依存・改修評価

### 2.1 解析方法・Evidenceの区別

解析観点：依存ライブラリ・接続設定の確認、Oracle固有SQL・Package呼出しの検索、呼出し元・Transaction境界・Batch定義の追跡、関連テストの確認。検索語の例は `jdbc:oracle`、`ojdbc`、`NVL`、`DECODE`、`ROWNUM`、`NEXTVAL`、`CallableStatement`、`DBMS_SCHEDULER`、`UTL_FILE`、DB Link参照です。検索一致だけで非互換を確定せず、使用箇所を確認します。本資料には検索実行ログ・Commit IDは含まれていません。

- **コード参照**：下記の参照位置・コード断片に対応する指摘。Repositoryとの照合は未実施。
- **外部Input**：`db_inventory.md`、`hearing_sheet.md`、`ora2pg_result.json`からの情報。Repositoryから検出した結果と区別する。
- **推論・要検証**：候補DB上の挙動・性能・Driver適合性等。静的解析だけで実証しない。

Application内で確認できる範囲と、3 PDB・52 Schema全体のDB Inventoryを区別します。Application解析だけで全Objectの解析完了とはしません。

### 2.2 Finding一覧

| ID | 参照位置・対象 | 依存・影響 | 他DB化時の対応案 | 区分 |
| --- | --- | --- | --- | --- |
| APP-001 | OracleConfig.java、WebLogic Datasource | Oracle JDBC Driver、接続URL、Pool設定 | 候補DBに対応するDriver・接続設定へ変更。WebLogic適合性・Pool・Transaction試験 | 必須確認 |
| APP-002 | OrderDao.java等、静的SQL 42/240箇所 | NVL・DECODE・ROWNUM・日付処理等の固有構文 | 候補DB用SQLへ変換し、結果・型・NULL・ソート・境界値を比較 | 改修必要 |
| APP-003 | SearchSqlBuilder.java等、動的SQL 12箇所 | 実行時条件でSQLが変化。うち7箇所に固有構文の記載あり | 生成パターンを取得して解析・回帰テスト | 未検証 |
| APP-004 | OrderServiceDao.java等、PL/SQL呼出し18箇所 | Package・Procedureの引数・戻り値・例外に依存 | DB側変換を基本に呼出しを修正。Transaction境界・例外を確認 | 改修必要 |
| APP-005 | MasterSyncBatch等、DB Link 4本 | 外部Masterの読取り参照。分散更新なしという前提 | 3本は日次取込、1本はAPI参照等を検討。鮮度・外部契約の合意が必要 | 方式未確定 |
| APP-006 | Batch実行基盤、35ジョブ | 27ジョブは外部Scheduler、8ジョブはDB内Scheduler利用という前提 | DB内8ジョブの実行方式を見直し、依存順・リトライ・監視を確認 | 改修必要 |
| APP-007 | 外部Interface 6本 | SFTP 4本、HTTPS 2本という前提。外部契約は維持 | データ型・文字コード・日時・ファイル内容の回帰確認 | 未検証 |
| APP-008 | ExportBatch等 | DB側ファイル出力処理への依存 | Application側のSFTP処理等へ変更。再実行・重複防止を確認 | 改修必要 |
| APP-009 | 受注・在庫・売上確定処理 | ロック・同時更新・採番・例外時Rollback | 二重登録、Lost Update、採番欠番、異常系を候補DB上で確認 | 重要な未検証事項 |
| APP-010 | DNS・接続Pool | DNS変更だけでは既存接続が切り替わらない可能性 | TTL、Pool再接続、切替・復帰手順、書込み停止を検証 | 重要な未検証事項 |

静的SQLの42箇所、動的SQLの7箇所、PL/SQL呼出し18箇所は異なる母数であり、DB Object数に加算しません。DB側課題とApplication側の同じ依存関係は関連付けて管理します。

### 2.3 代表Findingのコード参照

以下は各Findingの代表箇所です。全42箇所等を列挙した完全な検出ログではありません。Tool実行ログ・全件の検索明細・Commit IDは未提供です。

**APP-001 — JDBC接続のOracle依存**  
参照例：`pom.xml:45-50`、`src/main/java/com/example/sales/config/OracleConfig.java:24-30`

```xml
<dependency>
  <groupId>com.oracle.database.jdbc</groupId>
  <artifactId>ojdbc8</artifactId>
</dependency>
```

```java
dataSource.setDriverClassName("oracle.jdbc.OracleDriver");
dataSource.setUrl(databaseUrl); // 設定値は jdbc:oracle:thin: 形式を想定
```

根拠：Oracle Driverへの直接依存。影響：候補DB対応Driver・URL・WebLogic DataSource設定の変更。確認事項：採用Versionでの正式サポート、Pool再接続、XA利用有無。コードだけからサポート可とは判定しない。

**APP-002 — SQL構文・返却値の依存**  
参照例：`src/main/java/com/example/sales/dao/OrderDao.java:68-73`

```sql
SELECT ORDER_ID, NVL(DISCOUNT_AMOUNT, 0) AS DISCOUNT_AMOUNT
FROM SALES.ORDERS
WHERE CUSTOMER_ID = ? AND ROWNUM <= ?
```

根拠：NVL・ROWNUM。対応案：候補DBの式・件数制限構文へ変換。NULLと型、取得順序、件数・ページングの要件を確認する。単純な構文置換後も業務結果の比較が必要。

**APP-003 — 動的SQLの網羅性不足**  
参照例：`src/main/java/com/example/sales/dao/SearchSqlBuilder.java:82-90`

```java
if (searchByMonth) {
    sql.append(" AND TO_CHAR(ORDER_DATE, 'YYYYMM') = ?");
}
```

根拠：Runtime条件で追加される固有表現。影響：検索条件・Index利用・性能。対応案：生成されるSQLパターンを列挙し、候補DB上で結果と実行計画を確認。未到達分岐や設定依存は未確認として残す。

**APP-004 — DB内業務ロジックへの依存**  
参照例：`src/main/java/com/example/sales/dao/OrderServiceDao.java:112-120`

```java
CallableStatement statement = connection.prepareCall(
    "{call SALES.PKG_ORDER.CONFIRM_ORDER(?, ?)}");
```

根拠：Package内Procedureの直接呼出し。DB側の対応箇所例：`db/packages/PKG_ORDER.pkb:41-98`。影響：引数、戻り値、例外、Transaction境界。DB側に変換して維持する案とApplication側へ分離する案を比較する。Package名だけから分離必須とは判断しない。

**APP-005 — DB Link参照の代替**  
参照例：`src/main/resources/sql/customer_master.sql:1-4`

```sql
SELECT CUSTOMER_ID, CUSTOMER_NAME
FROM MASTER.CUSTOMERS@CRM_LINK
```

根拠：Oracle DB Link参照。4本という総数と分散更新なしという前提はヒアリング／DB情報に基づく。Repositoryのこの1箇所だけでは全4本の用途を実証できない。取込・API・FDW等の候補は鮮度、権限、サービス制約、障害時の挙動を比較して選定する。

**APP-006 — DB内Schedulerへの依存**  
参照例：`db/jobs/create_daily_jobs.sql:18-26`

```sql
BEGIN
  DBMS_SCHEDULER.CREATE_JOB(
    job_name => 'SALES.DAILY_CLOSE',
    job_type => 'STORED_PROCEDURE',
    job_action => 'SALES.PKG_CLOSE.RUN',
    enabled => FALSE);
END;
```

根拠：Oracle Schedulerへの依存。35ジョブ中DB内8ジョブという内訳は評価前提。外部Scheduler等への移設時に実行順序、異常終了、再実行、監視、Batch Windowを確認する。

**APP-008 — DB側ファイル出力の依存**  
参照例：`db/packages/PKG_EXPORT.pkb:56-62`

```sql
v_file := UTL_FILE.FOPEN('EXPORT_DIR', 'sales.csv', 'W');
UTL_FILE.PUT_LINE(v_file, v_line);
UTL_FILE.FCLOSE(v_file);
```

根拠：DB側ファイルアクセス。Application側出力と既存SFTPを使う代替案を検討する。文字コード、ファイル契約、処理途中の障害、重複出力を確認する。前提の「2処理」は全解析済みの意味ではない。

**APP-009 — ロック・Transaction挙動の検証**  
参照例：`src/main/java/com/example/sales/service/OrderService.java:145-168`

```java
connection.setAutoCommit(false);
// 在庫参照SQL例: SELECT QUANTITY FROM STOCK WHERE ITEM_ID = ? FOR UPDATE
confirmOrder(connection, orderId);
connection.commit();
```

`FOR UPDATE`自体をOracle専用構文とは判定しない。候補DBでのロック待ち・同時更新・例外時Rollback・DB内コミットとの組合せは静的解析だけでは未確定。業務整合性に関わる重点テスト項目とする。

**APP-007・APP-010 — Repositoryだけで確定できない事項**

6 Interface、DNS切替、SFTP、監視基盤は外部Inputとして扱う。設定参照例は `config/interfaces.yml`、`config/weblogic/datasource.xml`。実際のDNS TTL、稼働中Poolの挙動、監視連携・外部システム契約は未確認。

## 3. PostgreSQL向け変換の机上所見（候補別評価の一例）

- 本資料の記載範囲では、Oracle依存が主にDAO・Batch・DB内処理に集約され、Application全体の作り直しが必要であると判断する根拠は提示されていない。
- ora2pg_result.jsonに定義したDB側の手動変換課題と合わせ、SQL・呼出し・接続・ジョブを改修対象として評価する。
- Package呼出し、日時・NULLの扱い、ロック、DB Link代替は、変換できるという仮説と業務上の同等性を分けて評価する。
- PostgreSQLでの接続・動作・性能・CDC・切替試験は未実施。本資料には移行不可と確定した課題はないが、実現性確認済みとは扱わない。
- Oracle継続時は製品固有SQLの変換を基本的に回避できる一方、候補サービスの制約・接続・性能・運用適合性は別途評価する。
- SQL Server等の他候補に対する変換評価は未実施。同じ工数・判定を流用しない。

## 4. Modernization

| 対象 | 方針 | 時期・条件 |
| --- | --- | --- |
| DAO内の固有SQL | 必須変換に合わせてSQLと接続設定を整理 | 移行時。共通化の範囲を限定 |
| DB内のデータ中心の処理 | 候補DB側に変換して維持する案を優先評価 | Transaction・性能を確認 |
| DB側ファイル出力・外部連携 | Application／外部実行基盤への分離を検討 | 移行に必須となる範囲を先行 |
| 業務PL/SQLの全面的な分離 | 今回の必須範囲にしない | 移行後に効果・性能・費用を評価 |
| WebLogic刷新・Microservices化 | 今回対象外 | 後続案件 |

## 5. 概算工数（1人日＝8時間）

| 区分 | 工数範囲 | 包含範囲・算定仮定 |
| --- | --- | --- |
| DB Schema・PL/SQL変換 | 25～40人日 | ora2pg_result.jsonの参考値を含む補正を含む概算値。二重加算しない |
| Application・Batch・Interface改修 | 25～40人日 | 上記APP-001～010の必須改修・単体確認。DB変換は除外 |
| 統合・回帰・性能・整合性テスト | 25～35人日 | 下記主要試験。改修側の単体確認は除外 |
| 任意Modernization | 未算定 | 全面的なPL/SQL分離等。必須移行工数に含めない |
| 基盤・Network・Security・運用 | 未算定 | Target構成が未決定 |
| 同期・移行設計・Rehearsal・本番切替 | 未算定 | Tool・帯域・ピーク更新量の検証が必要 |
| PM・調整・教育・予備 | 未算定 | 体制・リスク対応方針の確認が必要 |

Ora2Pg相当の1920単位×5分は160時間で、v25.0の表示ロジック（7時間／日・切上げ）では23人日。本節の8時間／日の見積単位に単純加算しない。本節の工数は概算値であり、GHCPが自動計測した生産性や確定見積ではない。

算定済み区分の小計は75～115人日。総移行工数ではない。並行作業により計画期間以内に収まる可能性を検討するが、未算定作業・要員稼働率・依存関係があるため、期限達成は未確認とする。

## 6. 必須検証・不足情報

1. 受注・在庫引当・売上確定・取消の正常系／異常系／同時更新、主要SQLの結果比較。
2. 現行Baseline取得と候補DB上の代表性能試験。35 Batchが01:00～04:00内で完了すること。
3. 3 PDB・52 Schema全体の依存関係、4 DB Link代替、8 DB内ジョブ・6 Interfaceの回帰試験。
4. 1.2 TB初期ロード、ピーク更新時の差分同期・追随性、データ内容・業務整合性確認。
5. 最大許容停止時間内の最終同期・DNS／Pool切替・業務確認と、Target書込み後を含むRollback。
6. WebLogic／Driverの正式な適合条件、HA・Backup／Recovery・DR・Security・運用連携。
7. 現行契約・候補見積・未算定工数を含むTCO比較。

本ファイルは候補比較のEvidenceの一部であり、推奨DBの結論を事前指定しない。

## 7. 候補別のApplication影響比較

本比較は既存Findingに基づく机上評価である。
実Repository・Commit・実行ログとの照合は未実施。
Oracle継続時もTargetサービスの適合を確認するまで改修不要と確定しない。

| Finding | Oracle継続候補 T-01 | PostgreSQL候補 T-02 | 共通の検証 |
| --- | --- | --- | --- |
| APP-001 接続 | 接続先・設定・Driver適合を確認。業務コード変更は原則不要の初期前提 | Driver・URL・DataSource設定を変更 | Pool、再接続、Transaction、正式サポート |
| APP-002 静的SQL | 原則継続。Version・サービス制約を確認 | 42箇所の指摘を照合し変換 | 結果、型、NULL、順序、境界値、性能 |
| APP-003 動的SQL | 原則継続。生成パターンとTarget適合を確認 | 12箇所の生成パターンを確認し、必要箇所を変換 | Runtime分岐、実行計画、性能 |
| APP-004 PL/SQL呼出し | 原則継続。権限・配置・呼出し条件を確認 | DB側変換と18箇所の呼出し調整 | 引数、戻り値、例外、Transaction |
| APP-005 DB Link | Targetでの接続・認証・Network・サービス制約を確認 | 4本の代替方式を設計 | 鮮度、外部契約、権限、障害時挙動 |
| APP-006 Batch | Job継続可否、停止・再開、二重実行防止を確認 | DB内Jobの代替実行方式を設計 | 依存順、再試行、監視、実行Window |
| APP-007 Interface | 外部契約を維持し回帰確認 | 外部契約を維持し型・日時等の差異を確認 | 6 Interfaceの形式・内容・再送 |
| APP-008 ファイル処理 | TargetのDIRECTORY・UTL_FILE制約を確認 | Application側等への代替を検討 | 文字コード、障害時、重複防止 |
| APP-009 Transaction | 同時更新・例外時復帰を回帰確認 | 候補DBで挙動差を重点確認 | 二重登録、Lost Update、採番、Rollback |
| APP-010 DNS・Pool | 接続先変更とPool再接続を検証 | 接続先変更とPool再接続を検証 | TTL、残存接続、停止・復帰手順 |

## 8. 候補間で統一する工数区分

1人日＝8時間で比較する。
Oracle側の概算はToolの自動算出値ではなく、作業量と前提に基づく見積とする。

| 工数区分 | T-01 Oracle継続 | T-02 PostgreSQL | 算定上の注意 |
| --- | --- | --- | --- |
| DB互換対応・調整 | 未算定 | 25～40人日 | T-01はCPAT/DMS明細とTarget制約から算定。T-02はOra2Pg参考値を包含 |
| Application・Batch・Interface対応 | 未算定 | 25～40人日 | T-01は業務コード改修原則不要の初期前提。接続・設定・必要な代替対応は評価する |
| 統合・回帰・性能・整合性試験 | 未算定 | 25～35人日 | T-01も必要。試験ケース・環境・回数から算定する |
| 算定済み小計 | 未算定 | 75～115人日 | 総移行工数ではない |
| 基盤・Network・Security・運用 | 未算定 | 未算定 | 候補構成と既存資産の利用可否が必要 |
| 移行設計・初期ロード・同期・Rehearsal・本番切替 | 未算定 | 未算定 | 方式・Tool・帯域・変更量・回数が必要 |
| PM・調整・教育・予備 | 未算定 | 未算定 | 体制・稼働率・責任分界が必要 |
| 総移行工数 | 未算定 | 未算定 | 未算定工程を含むため確定できない |
| 任意Modernization | 未算定 | 未算定 | 必須移行工数と分離する |

Ora2Pgの160時間は、7時間／日・切上げで23人日、
8時間／日では参考20人日に相当する。
DB補正概算25～40人日はこの参考値を包含し、追加加算しない。
第5章と本章は同じ概算を示すため、両章の工数を加算しない。

## 9. Oracle継続候補の概算に必要な作業量

| 作業 | 必要な数量・前提 | 現在の状態 |
| --- | --- | --- |
| 権限確認・再作成 | 対象ユーザー、Grant明細、既存手順 | USR-001～016、GRT-001～006に全件明細。既存手順は未定義 |
| Timezone確認・対応 | Source/Target Version、対象データ、対応方式 | TZ-001の仮Version32→42。実候補仕様・対応方式は未検証 |
| 接続設定変更 | DataSource数、環境数、Driver変更要否 | 未取得 |
| DB Link対応 | 4本の接続条件、Target制約 | 詳細未確認 |
| Job移行対応 | Job一覧、依存順、停止・再開方式 | 共通明細JOB-001～008で8件に統一。実機未検証 |
| ファイル処理対応 | 対象処理、DIRECTORY、Target制約 | 詳細未確認 |
| 回帰・性能・整合性試験 | ケース数、代表業務、環境数、試験回数 | 未取得 |

各作業は対象件数だけで固定工数を割り当てず、
共通設計、個別対応、レビュー、試験を分けて算定する。

## 10. 全件対応・検証の完了条件

代表PoCの合格だけで全件の互換性対応完了とはしない。

- 対象PDB・Schema・Object・Application依存の全件一覧が確定している。
- 必須変更と変更不要の判断に根拠がある。
- 必須DB/Application改修と必要な単体・回帰・性能・整合性試験が完了している。
- 35 Batchの業務上の対応関係とDB内Job一覧が確定している。
- 機能、性能、HA、Backup/Recovery、Security、切替・Rollbackの必要な検証が完了している。
- 未確認事項・残存リスクと本番移行判断への影響が記録されている。
## 11. 明細との対応

- APP-005：LNK-001～004のDB Link4本。APP-006：JOB-001～008、BATCH-001～035。
- APP-008：DIR-001～002。APP-004のPackage呼出しとDB変換は同一依存として関連づける。
- CPAT・DMSのDB内Jobも8件であり、シナリオ上の件数差はない。
- 明細一致は比較検証用の整合であり、動作・性能・移行成功の確認ではない。

## 12. Ora2Pg結果の補足注記（Tool出力外）

`ora2pg_result.json`／`ora2pg_report.txt`（Ora2Pg v25.0）はTool出力のみとし、評価用の注記・Finding ID・他資料との対応は本章で管理する。Ora2Pgを再実行して両ファイルを差し替えた場合は、本章の件数・名称・costを新しい出力と照合して更新する。

### 12.1 解釈上の注意

- JSONとテキストは同一評価の別形式である。Finding・costを二重計上しない。
- `cost value`・`total cost`は評価単位であり、通貨ではない。migration unitは5分で、1,920 units＝9,600分＝160時間となる。Tool表示は7時間／日・切上げで23人日、8時間／日で換算すると参考20人日となる。両者は同じ量の別表示であり、加算しない。
- Routine別明細のSIZE／TEST／キーワード値は、合計の検証済みの内訳ではない。合計の再計算に使用しない。
- キーワードの検出だけでは、変換できないことを意味しない。変換後のコード・意味・実行時の挙動を確認する。
- Invalid＝0はOracle上のObject有効性であり、PostgreSQL互換性を示すものではない。
- Schema変換、データロード、業務意味の検証、性能試験は未実施である。DB内部の課題は確認の入力であり、すべての非互換を検出した証明ではない。
- Migration level C-5はTool設定上の分類であり、プロジェクト全体の工数やReadinessの判定ではない。
- Application側の呼出し元の改修は、本資料の第2～8章で扱う。

### 12.2 Finding IDとの対応

| Finding ID | Ora2Pg Object | 件数 | cost | 関連Finding・明細 |
| --- | --- | --- | --- | --- |
| O2P-DATABASE_LINK | DATABASE LINK | 4 | 12 | APP-005、LNK-001～004（12.3） |
| O2P-DIRECTORY | DIRECTORY | 2 | 4 | APP-008、DIR-001～002（12.4） |
| O2P-FUNCTION | FUNCTION | 40 | 100 | — |
| O2P-INDEX | INDEX | 6,300 | 400 | DMS-002、IDX-DUP-001～002（12.5） |
| O2P-JOB | JOB | 8 | 40 | CPAT-004、DMS-003、APP-006、JOB-001～008（12.6） |
| O2P-MATERIALIZED_VIEW | MATERIALIZED VIEW | 6 | 30 | JOB-005、JOB-006 |
| O2P-PACKAGE_BODY | PACKAGE BODY | 12 | 500 | APP-004、APP-008 |
| O2P-PROCEDURE | PROCEDURE | 60 | 220 | — |
| O2P-SEQUENCE | SEQUENCE | 120 | 12 | — |
| O2P-TABLE | TABLE | 4,820 | 482 | — |
| O2P-TRIGGER | TRIGGER | 50 | 100 | — |
| O2P-VIEW | VIEW | 180 | 20 | — |
| 合計 | — | 11,602 | 1,920 | — |

### 12.3 DB Link明細（LNK）

いずれもSALES_PDB／SALES Schemaにある。参照専用で、分散更新はない（評価前提）。代替方式は仮案であり、鮮度は未合意、実機試験は未実施である。

| ID | 名称 | 用途 | 代替方式の候補（T-02） |
| --- | --- | --- | --- |
| LNK-001 | CRM_LINK | 顧客Master参照 | API参照 |
| LNK-002 | PRODUCT_LINK | 商品Master参照 | 日次取込 |
| LNK-003 | PRICE_LINK | 価格Master参照 | 日次取込 |
| LNK-004 | ORG_LINK | 組織Master参照 | 日次取込 |

### 12.4 DIRECTORY明細（DIR）

| ID | PDB／Schema | 名称 | 用途 |
| --- | --- | --- | --- |
| DIR-001 | SALES_PDB／SALES | EXPORT_DIR | DB側ファイル出力 |
| DIR-002 | SALES_PDB／SALES | IMPORT_DIR | DB側ファイル入力 |

### 12.5 他Toolとの重複対象（Index）

DMS-002の重複Index 2組（IDX-DUP-001～002）は、Ora2PgのINDEX 6,300件の内数である。追加のIndexではなく、自動削除もcostの加算もしない。明細は`dms_assessment.md`を参照する。

### 12.6 DB Job

Ora2PgのJOB 8件は、`db_inventory.md`・`cpat_result.json`・`dms_assessment.md`のJOB-001～008と同一である。業務Batch 35件（外部27件＋DB内8件）に含まれる。明細は`db_inventory.md`と`dms_assessment.md`を参照する。