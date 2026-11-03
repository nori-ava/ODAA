# Oracle Database Migration Service Assessment


## 1. 評価前提

| 項目 | 評価前提 |
| --- | --- |
| Evidence／候補 | E-DMS-001／T-01 Oracle継続候補 |
| Overall Status | Review Required |
| Source／スコープ | PRODDB、SALES_PDB・MASTER_PDB・AUDIT_PDB、52 Schema |
| Targetサービス／Version／移行方式 | 未確定。候補仕様・適用条件は未検証 |
| Coverage | 以下の4指摘を掲載 |

## 2. 共通対象と対応

| ID | Check | 判定 | 件数・対象ID | 関連 |
| --- | --- | --- | --- | --- |
| DMS-001 | Non-Exported Object Grants | Review Required | 6 Grant：GRT-001～006 | CPAT-002。同一作業として一度だけ計上 |
| DMS-002 | Duplicate Indexes | Review Suggested | 2組：IDX-DUP-001～002、計4 Index | Ora2Pgの6300 Indexの内数 |
| DMS-003 | Enabled Scheduler Jobs | Review Suggested | 8 Job：JOB-001～008 | CPAT-004、Ora2Pg JOB、APP-006と同じ対象 |
| DMS-004 | Resource Manager Plan | Review Suggested | 1 Plan：RMP-001 | SALES_RESOURCE_PLAN |

## 3. 指摘の意味・対応・完了条件

### DMS-001 Grants

Export外Grant6件を再作成する評価前提。
対象のowner・Object・Grantee・privilege・PDBは共通明細に全件記載。
対応：権限棚卸し、再作成手順、必要なアクセス試験。
完了条件：6件の必要権限と代表業務のアクセスがTargetで検証済み。
現状：対応・実機試験未実施。CPATと二重計上しない。

### DMS-002 Indexes

SALES.IDX_CUSTOMER_UPPER_NAMEと同名末尾_DUPのIndex、
SALES.IDX_ORDER_MONTHと同名末尾_DUPのIndexをの重複レビュー対象とする。
対応：定義、利用状況、制約、性能影響を確認する。
完了条件：継続・削除・後続対応の判断と検証結果が記録されている。
現状：削除承認なし、性能未検証。移行Blocker・必須削除としない。

### DMS-003 Jobs

DB内8件を停止・再開し、二重実行を防止する評価前提。
業務Batch全体35件のうち残る27件は外部Schedulerであり、この指摘の対象外。
対応：Job依存、Source停止、Target再開、異常時の再実行を設計する。
完了条件：8件の切替・再実行・監視・Batch Windowを実機確認。
現状：明細の整合のみ確認。実行試験未実施。

### DMS-004 Resource Manager

SALES_PDBのSALES_RESOURCE_PLAN、consumer group SALES_OLTP／SALES_BATCHを対象とする。
対応：Targetでの制御継続・代替方法とサービス制約を評価する。
完了条件：設定方針と通常・ピーク性能の確認結果が記録されている。
現状：候補仕様・性能未検証。

## 4. 工数評価

共通明細から作業量を読み取り、設計・設定・レビュー・試験を区分して条件付き概算を行う。
件数だけに根拠のない固定人日を乗じない。Toolの自動算出工数と表記しない。
基盤・移行方式・Network・リハーサル回数等の未確定前提は残す。

## 5. 対象明細

### Export外Grant全6件（CPATと同一）

| ID | PDB | Owner | Object | Privilege | Grantee |
| --- | --- | --- | --- | --- | --- |
| GRT-001 | SALES_PDB | SALES | ORDERS | SELECT | APP_USER_01 |
| GRT-002 | SALES_PDB | SALES | STOCK | SELECT | APP_USER_02 |
| GRT-003 | SALES_PDB | SALES | PKG_ORDER | EXECUTE | APP_USER_03 |
| GRT-004 | SALES_PDB | SALES | PKG_CLOSE | EXECUTE | APP_USER_04 |
| GRT-005 | MASTER_PDB | MASTER | CUSTOMERS | SELECT | APP_USER_09 |
| GRT-006 | AUDIT_PDB | AUDIT | STOCK_AUDIT | SELECT | APP_USER_13 |

### Enabled DB Job全8件（CPAT・Ora2Pgと同一）

| ID | PDB | Job | Batch ID | Action | 依存Job |
| --- | --- | --- | --- | --- | --- |
| JOB-001 | SALES_PDB | SALES.DAILY_CLOSE | BATCH-001 | SALES.PKG_CLOSE.RUN | なし |
| JOB-002 | SALES_PDB | SALES.EXPORT_SALES | BATCH-002 | SALES.PKG_EXPORT.EXPORT_SALES | JOB-001 |
| JOB-003 | SALES_PDB | SALES.SYNC_CUSTOMER_MASTER | BATCH-003 | SALES.SYNC_CUSTOMER_MASTER | なし |
| JOB-004 | SALES_PDB | SALES.REBUILD_SALES_SUMMARY | BATCH-004 | SALES.REBUILD_SALES_SUMMARY | なし |
| JOB-005 | SALES_PDB | SALES.REFRESH_DAILY_SALES | BATCH-005 | SALES.MV_DAILY_SALES | なし |
| JOB-006 | SALES_PDB | SALES.REFRESH_CUSTOMER_BALANCE | BATCH-006 | SALES.MV_CUSTOMER_BALANCE | なし |
| JOB-007 | SALES_PDB | SALES.IMPORT_MASTER | BATCH-007 | SALES.IMPORT_MASTER | なし |
| JOB-008 | SALES_PDB | SALES.ARCHIVE_EXPORT_HISTORY | BATCH-008 | SALES.ARCHIVE_EXPORT_HISTORY | なし |

### 重複Indexレビュー全2組

| ID | PDB | Table | 継続候補Index | レビュー対象Index | 式 |
| --- | --- | --- | --- | --- | --- |
| IDX-DUP-001 | SALES_PDB | SALES.CUSTOMERS | SALES.IDX_CUSTOMER_UPPER_NAME | SALES.IDX_CUSTOMER_UPPER_NAME_DUP | UPPER(CUSTOMER_NAME) |
| IDX-DUP-002 | SALES_PDB | SALES.ORDERS | SALES.IDX_ORDER_MONTH | SALES.IDX_ORDER_MONTH_DUP | TO_CHAR(ORDER_DATE, 'YYYYMM') |

### Resource Manager Plan全1件

- RMP-001：SALES_PDB／SALES_RESOURCE_PLAN。
- Consumer groups：SALES_OLTP、SALES_BATCH。
- 設定・性能・Target適合は未検証。
