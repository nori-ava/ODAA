# Oracle Database 移行アセスメント報告書

## Oracle Migration Assessment Report

| 管理項目 | 内容 |
| --- | --- |
| お客様／対象システム | お客様名：Inputに記載なし（要確認）／Sales Management System（本番Database：PRODDB） |
| 報告日／評価基準日 | 2026-11-02／2026-11-02（各Inputの取得日は未記載。同日時点で`input/`に格納された最新版を基準とする） |
| 報告書Version／作成者 | v2.1（Draft・要レビュー）／Assessment Agent（AI生成。担当者レビュー前） |
| 推奨Target DB／Platform | **暫定推奨（条件付き・確度：中～低）**：Oracle Database 19c／Oracle Database@Azure（サービス種別・Region・HA構成は未確定）。代替有力候補：PostgreSQL／Azure上のマネージドPostgreSQL（サービス・Version未確定） |

> 本報告書は`input/`配下のEvidenceに基づく机上評価です。PoC、性能試験、移行・切替Rehearsalは実施されていません。推奨は暫定であり、顧客合意・検証済みの結論ではありません。
>
> v1.0（2026-10-14）からの主な変更：(1) Templateの章構成に準拠して再作成。(2) Rules第3章の比較順位（必須要件・業務継続 → 総工数・期限・TCO → Modernization）に沿って再評価した結果、暫定推奨を「PostgreSQL有力候補（選定保留）」から「Oracle継続（T-01）の条件付き暫定推奨」に変更（理由は5.3）。(3) v1.0に記載していたT-01の限定概算「12～24人日」はInputに算定根拠がなく（`application_assessment.md`第8章ではT-01は全区分「未算定」）、本版では採用しなかった。(4) v1.0で差異としていたDB内Job件数（v1.0のDIFF-002）は、現行Inputでは全資料8件で整合しているため解消とした。
>
> v2.1（2026-11-02）の変更：`rules/assessment_rules.md` 6-1の改定（作業項目ごとに単位工数を仮定する「AI概算」を許可）に従い、T-01のDB互換対応・APL接続／設定対応・試験の3区分をAI概算で算出した（6.7。分析上の仮定・未検証・確度：低）。これに伴い、5.2・5.3の工数比較、Risk、Remediation、Gapを更新した。Input・推奨候補・総合判定・総合Readinessに変更はない。

---

## 1. Assessment結果サマリー

### 1.1 本Assessmentの目的

本Assessmentは、現行Oracle Database（PRODDB）を中心に、関連するApplication、Interface、Batchおよび運用の依存関係を評価し、クラウド移行先として適切なTarget DBと移行方針を推奨することを目的とします。

Azureを基盤とする前提（E-001）で、Oracle継続利用（Oracle Database@Azure）とPostgreSQLを比較しました。SQL Server等の他DBは評価Evidenceがないため「未評価」とし、不適合とは判断していません。DB・Applicationの非互換の程度、改修・移行工数、可用性、性能、Network、許容停止時間、コストおよびModernization効果を、`rules/assessment_rules.md`に基づいて評価しました。

CPAT、Oracle DMS Assessment、Ora2Pg、Application解析、ヒアリング結果を統合し、推奨Target DBを前提とする移行方式、Readiness、Risk、RemediationおよびHigh-Level Migration Planを整理しています。

### 1.2 総合評価

| 評価項目 | 評価 | 評価概要・根拠 |
| --- | --- | --- |
| 推奨Target DB／Platform | T-01：Oracle Database 19c／Oracle Database@Azure（**暫定推奨**） | 業務継続、データ損失ゼロ、Rollback必須、最大12時間停止、6か月期限という必須要件に対し、SQL／PL/SQL変換と業務コード改修を原則伴わないため、業務同等性・スケジュール面の不確実性が相対的に小さいと評価しました。ただし、T-01の工数はAI概算（約28～58人日・確度：低）のみで、3年TCOとHA構成は未評価です（5.3） |
| 移行実現性 | Amber | 両候補ともMigration Blockerは検出されていません。Target構成、移行方式、性能、Network、Rollbackは未検証です |
| DB互換性 | Amber | T-01：CPAT／DMSでReview Required 3件（権限16 User、Export外Grant 6件、Timezone）、Review Suggested 3件（DB Job 8件、重複Index 2組、Resource Manager Plan 1件）。いずれも未対応・未検証です |
| Application互換性 | Amber | T-01：業務コード改修は原則不要という初期前提（Rules 6-1）です。ただし、接続設定、DNS／Pool切替（APP-010）、DB Link接続（APP-005）、UTL_FILE／DIRECTORY（APP-008）のTarget制約は未確認です |
| 非機能要件適合性 | 未評価 | 現行性能Baselineが未提供で、HA構成とNetworkも未確定です。Active-Standby HA、RTO／RPO 3時間、性能の現行同等性は確認できていません |
| 移行準備状況 | Amber | Blockerは未検出です。ただし必須Remediation・検証は未着手で、一部領域は未評価です（8.2） |
| 移行複雑度／業務影響 | Medium（T-01前提）／High（T-02の場合） | T-01：3 PDB・1.2 TB・TDE、HA新設、DNS切替、Target書込み後を含むRollback要件。T-02：これに加えて、Ora2Pg Migration level C-5の手動変換、Application改修（APP-002～009）、異種DB間の論理移行が必要です |
| Modernization方針 | 当面保留（移行後に段階実施） | Hearingで任意改善は移行後の段階実施が許容されています（E-001）。T-01選定時の製品依存低減は、移行後の施策（6.6）で対応します |
| 総合判定 | 再評価が必要 | Blockerは未検出です。ただし、両候補の総移行工数（T-01はAI概算のみで未検証）・3年総TCOと、両候補のHA構成、性能、Network、移行Toolが未評価のため、Target確定と移行可否はGap解消後に再評価します |

**判定基準：** Green＝評価した必須要件を満たし重大な未解決課題なし、Amber＝対応または検証を条件として適合、Red＝必須要件未達または重大課題に対する実行可能な対応策が未確立。情報不足は「未評価」とし、Greenに含めません。重大な必須要件の未達を平均点で相殺せず、未評価事項が意思決定に与える影響を明示します。

### 1.3 Assessment結果の要点

| 論点 | 結果サマリー |
| --- | --- |
| 候補DB比較と推奨理由 | T-01は同一製品の継続でSQL／PL/SQL変換が不要という前提であり、Physical方式も比較対象にできます。このため必須移行要件（データ損失ゼロ、Rollback、12時間停止）への対応手段が多く、必須作業の範囲も狭いと評価しました。T-02は提示月額が低く（40万円に対し18万円）製品依存低減の目標に合いますが、Ora2Pg C-5の手動変換とApplication改修を伴い、算定済み小計だけで75～115人日、方式はLogicalに限られます。T-03（SQL Server）は評価Evidenceがなく未評価です |
| DB・Applicationの非互換 | T-01：CPAT／DMSの統合Finding 6件、Blockerなし。T-02：Ora2Pgで11,602 Object・1,920 cost units（Package Body 12、Procedure 60、Function 40、Trigger 50〔手動10〕、View 22件の手動レビュー、85表の型レビュー、DB Link 4、Directory 2、Job 8、MV 6）。Application側は静的SQL 42／240箇所、動的SQL 12箇所（固有構文7）、PL/SQL呼出し18箇所 |
| 移行・改修工数とコスト | T-01：DB・APL・試験の3区分のAI概算は約28～58人日（分析上の仮定・確度：低。性能試験は含まない）。T-02：同じ3区分の算定済み小計は75～115人日（性能試験を含む）。両候補とも基盤・移行・PMは未算定で、総移行工数ではありません。月額提示値を36か月固定した単純累計は1,440万円と648万円（差792万円）で、3年総TCOではない参考値です |
| Modernization | 必須互換対応と任意改善を分けます。T-01選定時は、DAO共通化、固有SQL整理、DB側ファイル処理の外部化を移行後に段階実施する方針です |
| 移行要件への適合 | HA（Active-Standby）、RTO／RPO 3時間、性能同等、Batch 01:00～04:00、最大12時間停止、データ損失ゼロ、Rollbackのいずれも未検証です |
| 推奨移行方式と準備状況 | T-01前提でPhysical Online（Standby同期＋Switchover）を優先評価する有力候補とし、Logical Onlineを代替として比較します。適用条件（Target RU、TDE Wallet、Timezone、PDB構成、帯域）が未確認のため、方式は確定しません。ReadinessはAmberです |
| 次のステップ | T-01総工数と同一条件の3年TCOの算定、ODAAサービス・HA構成の確定、性能Baselineの取得、Network測定、移行方式PoC、Rollback設計、Security Review |

### 1.4 推奨方針

**推奨Target DB： Oracle Database 19c（暫定推奨。Edition・RUはTargetサービス仕様と移行方式の確認後に確定）**  
**推奨Target Platform： Oracle Database@Azure（サービス種別〔TCOComp記載の「Oracle Base DB」の該当サービスを含む〕、Region、Active-Standby HA構成は未確定）**  
**推奨移行方式： Physical Online（Standby構築・REDO同期＋Switchover）を優先評価する有力候補。Logical Online（Data Pump＋CDC）を代替として並行評価する（いずれも未確定）**

Rules第3章の比較順位に従い、まず業務継続・データ保全・必須移行要件への適合を比較しました。T-01はSQL／PL/SQLの変換と業務コード改修を原則伴わないため、受注・在庫・売上確定といった中核業務の結果同等性を確認する範囲がT-02より狭くなります。また、Physical／Logicalの両方式を比較でき、同一製品間であるため、Target書込み開始後の逆方向復帰（Rollback）にも選択肢があります。次に総工数・期限・TCOを比較しました。T-02は算定済みの3区分だけで75～115人日を要し、基盤・移行・PMは未算定です。PM・基盤担当が未確保の6か月期限に対しては、スケジュールリスクがT-02の方で相対的に大きいと評価しました。T-01の同じ3区分のAI概算は約28～58人日です（確度：低。性能試験を含まないため範囲は完全には同一でない）。月額費用はT-02が低いという提示値があります。顧客の目標であるライセンス費・製品依存の低減はT-02の方が適合します。以上から、T-01を**条件付きの暫定推奨**とし、T-02を**代替有力候補**として維持します。

| 推奨の条件・優先確認事項 | 必要な対応／検証 | 未達時の方針 |
| --- | --- | --- |
| T-01 AI概算の検証、総移行工数と3年総TCOの算定（GAP-001・GAP-003） | AI概算（約28～58人日）を担当者が単位工数の根拠付きで検証し、T-02と同一作業区分・1人日＝8時間・同一費目・36か月で比較する | 改修・試験・移行費を含めてもT-02の総TCOが優位で、6か月内のWBSが成立する場合はT-02を再評価する |
| ODAAサービス・構成の必須要件適合（GAP-004・GAP-010・GAP-011） | Active-Standby HA、RTO／RPO 3時間、閉域接続、暗号化・監査、監視連携、Backupポリシーへの適合を仕様確認する | 必須要件を満たせない場合はT-01の構成を見直すか、T-02を再評価する |
| 移行方式の適用条件（GAP-006～GAP-008） | Physical Onlineの前提（RU整合、TDE Wallet、Timezone、PDB構成、帯域・REDO量）を確認し、方式PoCを実施する | 成立しない場合はLogical Online／Offlineを再評価する |
| 性能同等性（GAP-005） | Baselineを取得し、同等条件で性能試験を行う（35 Batchが01:00～04:00内に完了することを含む） | Sizingまたは構成を見直す |
| Rollback（GAP-009） | Target書込み開始後を含む復帰方式・判断期限を設計し、Rehearsalで検証する | 方式を再設計する |

---

## 2. Assessmentの対象・前提条件

### 2.1 Assessment対象

| 項目 | 内容 |
| --- | --- |
| 対象システム／対象Database | Sales Management System／PRODDB（CDB。PDB：SALES_PDB、MASTER_PDB、AUDIT_PDB。52 Schema） |
| 対象Application／Interface／Batch | Sales Management Application（Java、WebLogic Server、JDBC、DAO層）、業務Batch 35件（DB内Scheduler 8件＋外部Scheduler 27件）、外部Interface 6本（SFTP 4本・HTTPS 2本はApplication評価上の前提）、DB Link 4本 |
| 対象環境 | Production |
| Source DB／Platform | Oracle Database 19c Enterprise Edition RU 19.23／Oracle Linux 8、8 vCPU、ASM、Single Instance |
| 移行先候補DB | T-01：Oracle継続、T-02：PostgreSQL。T-03：SQL Serverは評価Evidenceがなく未評価（GAP-027） |
| 候補Platform | Azure（E-001）。T-01：Oracle Database@Azure（サービス種別未確定）。T-02：Azure上のマネージドPostgreSQL（比較用の仮置き。サービス・Versionは未確定） |
| Assessment実施期間 | 各Inputの取得期間は未記載。本Reportは2026-11-02時点のInputで作成 |
| 対象Version・情報基準日 | Oracle 19c RU 19.23、Ora2Pg v25.0。CPAT・DMS AssessmentのVersionと全Inputの取得日は未記載（GAP-025） |
| 評価対象データ／コード範囲 | 3 PDB・52 Schema・11,602 Object（Ora2Pg集計。InventoryはObject種別総数がOra2Pgと一致と記載）。Application：静的SQL 240箇所、動的SQL 12箇所、PL/SQL呼出し18箇所（Repository・Commitは未提供で、実コードとの照合は未実施） |

### 2.2 Assessment範囲

| 評価領域 | 対象範囲 |
| --- | --- |
| 現行DB | Version・Edition・Patch、容量、PDB・Schema・Object、NLS、利用Feature（TDE、DBMS_SCHEDULER、UTL_FILE／DIRECTORY、DB Link、Materialized View、Resource Manager）、HA・Backup・運用 |
| Application | JDBC Driver・接続、Oracle固有SQL・動的SQL、PL/SQL呼出し、Transaction、DB内Job・外部Batch、DB Link、外部Interface、DNS／Pool切替 |
| Tool分析 | CPAT・Oracle DMS Assessment（T-01）、Ora2Pg（T-02）、Application Assessment（両候補） |
| 候補比較 | DB・Application非互換、改修・移行工数、可用性、性能、Network、停止・切替、同期・整合性・Rollback、Security、運用、コスト、Modernization |
| Modernization | 固有SQL・DB内処理への依存低減、PL/SQLのDB側維持とApplication側分離の比較、DB側ファイル処理・Jobの外部化 |
| 推奨先の移行方針 | 移行方式、Readiness、Risk、Remediation、Wave、High-Level Migration Plan（T-01暫定前提） |

### 2.3 対象外・後続工程で詳細化する事項

Application改修の詳細設計・実装、本番Migration作業、Detailed Migration Runbook、分単位のCutover Plan、詳細Performance Tuning、詳細HA設計、全面的な機能・回帰テスト、詳細Rollback Procedureは後続工程で具体化します。本Assessmentでは、これらの必要性、評価・検証方針、算定可能な範囲の概算を整理します。DRはHearing Sheetで「不要」とされていますが、情報区分が「既存情報／未確定」のため要件確定を待ちます（GAP-010）。

---

## 3. Assessment実施方法

### 3.1 Assessmentで利用する情報

| Input | 位置付け | Evidence ID |
| --- | --- | --- |
| `input/hearing_sheet.md` | 顧客要件・制約・比較基準 | E-001 |
| `input/db_inventory.md` | 現行DB構成・容量・Object・運用情報、共通明細（Job、Batch、PDB／Schema） | E-002 |
| `input/cpat_result.json` | T-01向け移行前Check結果 | E-003 |
| `input/dms_assessment.md` | T-01向けOracle DMS Assessment結果（E-DMS-001） | E-004 |
| `input/ora2pg_result.json` | T-02向けOra2Pg評価（JSON） | E-005 |
| `input/ora2pg_report.txt` | E-005と同一評価のテキスト版（Routine別明細の補完。重複集計しない） | E-006 |
| `input/application_assessment.md` | Application依存・改修影響、候補別比較、概算工数。第12章にOra2Pg結果の注記・Finding ID・DB Link／DIRECTORY明細 | E-007 |
| `input/TCOComp.txt` | T-01／T-02の月額提示値と3年TCOの算定方針 | E-008 |
| `input/arc.md` | 空ファイルだったため評価に使用せず、v2.1でRepositoryから削除（GAP-028：解消） | — |

### 3.2 使用するAssessment Tool

| Tool／方法 | 主な利用目的 | 適用候補・範囲 | Evidence ID |
| --- | --- | --- | --- |
| Oracle CPAT | Oracle移行の互換性・事前課題の確認 | T-01／PRODDB 3 PDB・52 Schema、掲載4 Check（Version・実行条件は未記載） | E-003 |
| Oracle Database Migration Service Assessment | 移行互換性・固有条件の確認 | T-01／同上、掲載4指摘（Targetサービス・Version・方式は未確定） | E-004 |
| Ora2Pg v25.0 | PostgreSQL向けDB Object・PL/SQLの変換課題、参考工数 | T-02／52 Schema・3 PDBの集計（Schema別内訳なし）。migration unit 5分 | E-005、E-006 |
| SQL Server向け評価・変換Tool等 | — | 未実施（T-03は未評価） | — |
| SQL／Data Dictionary Query | DB構成・Object・運用情報 | PRODDB（取得方法・取得日は未記載） | E-002 |
| Application解析 | Oracle依存箇所の抽出、改修影響 | 代表箇所のコード参照。Repository・Commit・検索ログは未提供 | E-007 |
| Additional Validation Script／変換試行・PoC | — | 未実施 | — |

CPAT／Oracle DMSの結果はT-01にのみ適用し、PostgreSQLの互換性評価には流用していません。Ora2PgはT-02にのみ適用し、SQL Serverの評価に読み替えていません。Inputに含まれるToolの種類や件数そのものは、特定候補の推奨根拠にしていません。

### 3.3 Assessmentの進め方

1. 現行環境・移行目的・必須要件・候補DBの確認（E-001、E-002）
2. Database InventoryとApplication・依存関係の整理（E-002、E-007）
3. 候補ごとのDB・Application互換性分析とTool結果の統合（E-003～E-007。重複Findingは統合）
4. Modernization方針と改修・移行・テスト工数の概算（算定済み範囲と未算定範囲を区別）
5. 可用性・性能・Network・停止時間・コスト等の比較（検証は未実施のため机上評価）
6. Target DB・Platformの暫定推奨と、条件・代替候補の整理
7. 推奨DBを前提とした移行方式・Readiness・Risk・Remediationの評価
8. High-Level Migration Plan・次のアクションの策定

### 3.4 評価Evidenceと確認範囲

| Evidence ID | 情報／Tool・Version | 取得日・実行条件 | 対象・Coverage | 制限・未確認事項 |
| --- | --- | --- | --- | --- |
| E-001 | Hearing Sheet | 取得日未記載 | 業務・移行・非機能要件、制約 | 性能Baseline、Backup詳細、Network、ピーク更新量、予算は未確認。DRは区分が未確定 |
| E-002 | Database Inventory | 取得日・取得方法未記載 | PRODDB全体、52 Schema名、Job・Batch全件対応 | 全11,602 Objectの明細は未掲載。Peak負荷・最大Table・現行RTO／RPOは未提供 |
| E-003 | CPAT（Version未記載） | 実行日・権限・設定未記載 | 52 Schema、4 Check（すべて指摘あり） | Passed Checkの掲載なし。Targetサービスは未検証（TZ-001の比較Target Version 42は仮値） |
| E-004 | Oracle DMS Assessment（Version未記載） | 実行日未記載 | 3 PDB・52 Schema、4指摘 | Targetサービス・Version・移行方式は未確定。実機試験未実施 |
| E-005／E-006 | Ora2Pg v25.0（JSON／TXT） | 実行日未記載。migration unit 5分、工数推定あり | 52 Schema集計、11,602 Object、1,920 units | 代表Routineのみ明細あり。Schema変換・データロード・性能試験は未実施 |
| E-007 | Application Assessment | 実施日未記載 | 静的SQL 240、動的SQL 12、PL/SQL呼出し18、APP-001～010 | 実Repository・Commitとの照合、Runtime分岐、性能、Transaction挙動は未確認 |
| E-008 | TCOComp | 金額はダミー値（サンプル値）。価格基準日・見積出典なし | T-01・T-02の月額提示値、3年TCOの定義 | 実際の見積りではない。構成・HA・ライセンス・運用費の包含、税・割引・為替は未確認 |

---

## 4. 現行環境の整理

### 4.1 Database構成

| 項目 | 現行環境 |
| --- | --- |
| Database Name／DB Unique Name | PRODDB／PRODDB |
| Oracle Version／Edition／RU・Patch | Oracle Database 19c／Enterprise Edition／RU 19.23 |
| OS／Version／Platform | Oracle Linux 8／8 vCPU（Memory・Storage性能は未提供） |
| Database Size／主要Schema | 1.2 TB／SALES、MASTER、AUDITおよび各AUX Schema（計52） |
| Character Set／NCHAR／NLS | AL32UTF8／AL16UTF16／その他NLS設定は未提供 |
| CDB／Non-CDB／PDB数 | CDB／3（SALES_PDB、MASTER_PDB、AUDIT_PDB） |
| Single Instance／RAC | Single Instance |
| ARCHIVELOG／FORCE LOGGING | Enabled／Enabled |
| TDE／Wallet | TDE Enabled／Wallet管理方式は未提供 |
| Data Guard／GoldenGate／ASM | No／No／Yes |
| 使用Feature・Option | DBMS_SCHEDULER（8 Job）、UTL_FILE／DIRECTORY（2件）、DB Link（4本、参照専用）、Materialized View（6件）、Resource Manager（1 Plan）、TDE（E-002～E-005） |

### 4.2 Database利用状況

| 項目 | 内容・測定条件 |
| --- | --- |
| Schema／Table／Index数 | 52／4,820／6,300 |
| View／Materialized View／Sequence数 | 180／6／120（Ora2Pg） |
| Package／Procedure／Function／Trigger数 | Package Body 12／Procedure 60／Function 40／Trigger 50（Ora2Pg）。コード行数は未提供 |
| 最大Table Size／LOB | 未提供。CLOB列あり（例：SALES.EXPORT_HISTORY.FILE_BODY） |
| Daily Data Growth／変更量 | 日次増加5 GB。更新・削除を含む変更量・ピーク更新量は未提供（GAP-007）。日次増加量は差分同期量として扱わない |
| Peak Transaction／同時接続 | 未提供（GAP-005） |
| CPU／Memory／I/O／主要SQL | CPU 8 vCPU。負荷実績・主要SQLは未提供 |
| Batch Window／Maintenance Window | Batch 01:00～04:00（35件）／日曜01:00～09:00（移行時は別途設定） |
| Backup／Recovery／HA／DR | RMAN／Single Instance（Data Guardなし）／DRは現状なし。現行RTO／RPOの実績は未提供 |

### 4.3 Application・外部依存関係

| 項目 | 内容 | Migration／他DB化への影響 |
| --- | --- | --- |
| Application／言語・Framework | Sales Management Application／Java（APL Version未提供） | T-01：業務コード改修は原則不要の初期前提。T-02：DAO・SQLの改修 |
| DB Driver／接続方式／ORM | ojdbc8、`oracle.jdbc.OracleDriver`、WebLogic DataSource（APP-001）。XA利用有無は未確認 | T-01：接続先・Driver適合の確認。T-02：Driver・URL・DataSourceの変更 |
| SQL／PL/SQL呼出し | 静的SQL 42／240箇所に固有構文、動的SQL 12箇所（固有7）、PL/SQL呼出し18箇所（APP-002～004） | T-01：原則継続。T-02：変換と結果比較 |
| Transaction | AutoCommit無効・FOR UPDATE・DB内処理の組合せ（APP-009） | 両候補で回帰確認。T-02では挙動差を重点確認 |
| Middleware／Batch／Scheduler | WebLogic（継続利用）、35 Batch（DB内8：JOB-001～008、外部27） | T-01：Job停止・再開・二重実行防止。T-02：DB内8件の実行基盤を変更 |
| DB Link／External Interface | DB Link 4本（LNK-001～004、参照専用・分散更新なし）、外部Interface 6本（契約維持） | T-01：Targetからの接続性確認。T-02：API参照・日次取込等で代替 |
| File Transfer／外部ファイル利用 | SFTP、DB側ファイル入出力（EXPORT_DIR、IMPORT_DIR、UTL_FILE） | T-01：Targetサービスのファイルアクセス制約を確認。T-02：Application側処理へ移設 |
| Monitoring／Backup／DR | 既存の企業監視基盤、RMAN、DRなし | 候補サービスとの監視連携・Backupポリシー適合を確認 |
| External Authentication／Security | TDE。16 UserにSELECT ANY TABLE（CPAT-001）。外部認証の有無は未提供 | 最小権限化、暗号化方式、監査、閉域接続をSecurity Reviewで確認 |

### 4.4 移行・非機能要件

| 要件 | 目標・制約 | 必須／希望 | 根拠・合意状況 |
| --- | --- | --- | --- |
| 可用性／HA／DR | HA必須（Active-Standby想定）。RTO 3時間・RPO 3時間（通常障害時）。DRは不要 | 必須（DRは未確定） | E-001（HA・RTO／RPOは「確定」、DRは「既存情報／未確定」） |
| 性能 | 応答時間・処理量・同時利用を現行と同レベル。35 Batchは01:00～04:00内に完了。劣化許容率は置かない | 必須 | E-001。Baselineは未提供で、判定幅はBaseline取得後に合意 |
| Network | 閉域接続要件を候補ごとに確認。実効帯域・遅延は未確認 | 必須（詳細未確認） | E-001 |
| 許容業務停止時間 | 最大12時間（書込み停止～最終同期・接続切替・データ／業務確認～業務再開） | 必須 | E-001 |
| 切替・同期／データ整合性 | 移行時のデータ損失ゼロ。稼働中の初期ロード・差分同期は許容（業務性能影響を確認）。週末切替、DNS切替あり | 必須 | E-001 |
| Rollback／Rehearsal | 復帰手順必須（Target書込み開始後を含む）。Rehearsal必須 | 必須 | E-001 |
| Security／Compliance | 暗号化、最小権限、監査、閉域接続。Security Reviewを移行前に完了。現行TDEと同じ実装方式は不要 | 必須 | E-001 |
| 運用／保守 | 既存の企業監視基盤と連携。既存Backupポリシー（保持期間・復旧粒度・監査・復旧要件）を維持（RMAN継続は必須ではない） | 必須（Backup詳細は未確認） | E-001 |
| 予算／期限／契約 | 合意・プロジェクト開始から6か月以内。予算上限・現行契約額・候補見積は未提供。体制はDB 2名、APL 2名、テスト 2名（稼働率・PM・基盤担当は未確定） | 期限は必須 | E-001 |
| Modernization目標 | ライセンス・運用費、製品固有機能への依存、保守負荷の低減。任意改善は移行後の段階実施を許容。全面刷新・Microservices化は対象外 | 希望 | E-001 |

---

## 5. 移行先候補の比較・推奨

### 5.1 候補DB・Platform概要

| 候補ID | Target DB／Version・Edition | Platform／サービス | Region・HA／DR構成案 | 検討目的・前提 |
| --- | --- | --- | --- | --- |
| T-01 | Oracle Database 19c（Edition・RUは未確定） | Oracle Database@Azure（サービス種別未確定。TCOComp記載の「Oracle Base DB」の該当サービスは要確認） | Region未確定。Active-Standby HAを想定（比較用の仮置き）。DRなし | 既存資産の継続利用、改修最小化、移行リスクの低減 |
| T-02 | PostgreSQL（Version未確定） | Azure上のマネージドPostgreSQL（比較用の仮置き。具体サービスは未確定） | Region未確定。Active-Standby HAを想定（比較用の仮置き）。DRなし | ライセンス費・製品依存の低減、Modernization |
| T-03 | SQL Server | — | — | 評価Evidenceがないため未評価。比較対象への要否は顧客確認事項（GAP-027）。不適合とは判断していない |

### 5.2 候補比較表

比較は机上評価です。T-03は評価Evidenceがないため表から除外しています。

| 比較観点 | 要件・評価基準 | T-01 Oracle継続（ODAA） | T-02 PostgreSQL |
| --- | --- | --- | --- |
| DB非互換の程度 | データ型・SQL・PL/SQL・Feature・代替可能性 | **Amber（対応量：小～中）**。CPAT／DMSでBlockerなし。Review Required：権限16 User（SELECT ANY TABLE）、Export外Grant 6件、Timezone（Source 32／比較Target 42は仮値）。Review Suggested：Job 8件、重複Index 2組、Resource Manager Plan 1件。同一製品のためSQL／PL/SQL変換は不要という前提（Targetサービス制約は未確認） | **Amber（対応量：大）**。Ora2Pg Migration level C-5、1,920 units。Package Body 12（500）、Procedure 60（220）、Function 40（100）、Trigger 50（手動10件）、View 22件の手動レビュー、85表の型・意味レビュー、式Index等180件、DB Link 4、Directory 2、Job 8、MV 6。Blockerは確定していないが、中核業務ロジックの変換・同等性検証が必要 |
| Application非互換の程度 | Driver・ORM・SQL・Transaction・Interface | **Amber（小）**。業務コード改修は原則不要という初期前提。接続先・Driver・Pool設定、DNS切替（APP-010）、DB Link（APP-005）・UTL_FILE（APP-008）のTarget制約確認が必要 | **Amber（大）**。Driver・URL変更、静的SQL 42箇所、動的SQL 12箇所、PL/SQL呼出し18箇所、DB Link代替4本、DB内Job 8件の実行基盤変更、UTL_FILE出力のAPL側移設、Transaction挙動差の重点確認（APP-001～010） |
| 改修・移行工数 | DB変換＋APL改修＋テスト＋基盤＋移行準備／実施（1人日＝8時間） | **AI概算：DB・APL・試験の3区分で約28～58人日**（DB 10.6～21.5、APL 5～10、試験12.1～26.75。分析上の仮定・確度：低。性能試験は含まない。6.7）。基盤・移行・PMは未算定で、総工数も未算定（GAP-001） | **算定済み小計75～115人日**（DB 25～40、APL 25～40、試験25～35）。基盤・移行・PMは未算定で、総工数も未算定（GAP-002）。確度は中～低 |
| 可用性／HA／DR | Active-Standby HA、RTO 3時間・RPO 3時間 | **未評価**。サービス種別・HA構成が未確定。RTO／RPOの充足は未確認 | **未評価**。サービス・HA構成が未確定。RTO／RPOの充足は未確認 |
| 性能・拡張性 | 応答・処理量・同時利用・Batch Windowが現行と同レベル | **未評価**。Baseline未提供（GAP-005） | **未評価**。Baseline未提供。加えて、SQL／PL/SQL変換後の実行計画差（式Index 180件、動的SQL等）の確認が必要 |
| Network・配置 | APLとの遅延・帯域・閉域・転送量 | **未評価**。帯域・遅延・WebLogic配置は未確認（GAP-006）。DB Link接続先への到達性の確認が必要 | **未評価**。T-01と同じ。代替連携（API・日次取込）の経路設計も必要 |
| 停止・切替時間 | 最大12時間（書込み停止～業務再開） | **未評価（方式の選択肢：多）**。Physical Online・Physical Offline・Logical Online・Logical Offlineを比較可能。所要時間は未実測 | **未評価（方式の選択肢：Logicalのみ）**。1.2 TBの初期ロード＋CDC（Tool未確定）、または停止後の全量移行。12時間内の完了は未実測 |
| データ同期・整合性・Rollback | データ損失ゼロ、Target書込み後を含むRollback | **未評価**。ARCHIVELOG／FORCE LOGGINGは有効だが、同期Toolと適用条件は未確認（GAP-008）。同一製品間のため型変換による差異は生じない前提。逆方向同期による復帰を選択肢として検討できる（成立性は未検証） | **未評価**。CDC Tool・ライセンス・対象型（CLOB等）・DDL対応が未確認。空文字・DATE時刻・数値精度の変換に伴う整合性検証が必要。Target書込み後の復帰にはPostgreSQLからOracleへの逆方向同期または差分再適用が必要で、設計・検証範囲が大きい（分析上の推論） |
| Security／Compliance | 暗号化・最小権限・監査・閉域 | **Amber**。TDEの継続方式、閉域、監査、最小権限化（CPAT-001）をSecurity Reviewで確認 | **未評価**。暗号化・監査・権限設計はToolの評価対象外（Ora2Pgは権限を評価しない） |
| 運用・サポート | 監視連携・Backupポリシー・スキル・責任分界 | **未評価**。現行運用との連続性は高い見込み（分析上の推論）。監視連携・責任分界・Backupポリシー適合は未確認 | **未評価**。PostgreSQLの運用スキル・体制、監視連携、Backupポリシー適合は未確認 |
| コスト／TCO | 3年間（36か月）の移行・改修費＋運用費・ライセンス・通信費 | **未評価**。月額提示40万円（36か月単純累計1,440万円）。初期費用は未算定 | **未評価**。月額提示18万円（36か月単純累計648万円、差792万円）。初期費用は算定済み小計75～115人日（単価未提供）＋未算定工程 |
| Modernization効果 | DB依存低減・保守性・運用負荷 | **限定的**。製品・ライセンス依存は継続。移行後にDAO共通化・固有SQL整理・ファイル処理外部化を段階実施できる | **大**。製品・ライセンス依存を低減。ただし必須改修と同時に発生し、移行期間中の負荷が増える |
| 総合評価 | 必須要件・未評価事項・利点／制約 | **暫定推奨（条件付き）** | **代替有力候補（条件付き）** |

### 5.3 推奨Target DB・選定理由

| 項目 | 内容 |
| --- | --- |
| 推奨候補 | T-01：Oracle Database 19c／Oracle Database@Azure（サービス種別・Region・Active-Standby HA構成は未確定）。**暫定推奨・確度：中～低** |
| 主な選定理由 | (1) **必須要件・業務継続（Rules 3 基本順位1）**：T-01はSQL／PL/SQL変換と業務コード改修を原則伴わず、受注・在庫・売上確定等の業務同等性を確認する範囲が狭い。T-02はPackage 12・Procedure 60等の手動変換と、APL改修（APP-002～009）に伴う同等性検証が必須となる。(2) **データ損失ゼロ・Rollback・12時間停止**：T-01はPhysical／Logicalの両方式を比較でき、同一製品間の逆方向復帰も選択肢になる。T-02はLogical方式に限られ、異種DB間の逆方向復帰の設計が必要になる（いずれも未検証）。(3) **総工数・期限（基本順位2）**：T-02は算定済み3区分だけで75～115人日、残る工程は未算定。PM・基盤担当が未確保の6か月期限に対し、スケジュールリスクはT-02の方が相対的に大きい。T-01の同じ3区分のAI概算は約28～58人日で、上限でもT-02の下限を下回る（確度：低。T-01は性能試験を含まない） |
| 許容する制約・Trade-off | 月額費用がT-02より高い提示値（36か月単純累計で792万円差の参考値）を許容する。Oracle製品・ライセンスへの依存は継続し、顧客目標（ライセンス費・製品依存の低減）とは方向が異なる。これは移行後のModernizationで段階的に緩和する |
| 推奨の前提条件 | (a) ODAAのTargetサービスがActive-Standby HA、RTO／RPO 3時間、閉域、暗号化・監査、監視連携、Backupポリシーを満たすこと。(b) T-01の総移行工数がWBS上6か月内に収まること。(c) 同一費目の3年総TCOの差を顧客が許容できること。(d) 移行方式（Physical Online等）の適用条件が成立すること |
| 未評価事項・推奨の確度 | 確度：中～低。T-01の工数はAI概算のみで未検証（GAP-001）。3年総TCO（GAP-003）、Targetサービス・HA構成（GAP-004）、性能（GAP-005）、Network（GAP-006）、移行方式（GAP-008）が未評価。これらの結果によって推奨は変わり得る |
| 代替候補／非採用理由 | **T-02（代替有力候補）**：不適合とは判断していない。次のいずれかを満たす場合は再評価する：(i) 改修・試験・移行費を含む同一費目の3年総TCOでT-02が優位であり、顧客がその差を重視する。(ii) 代表業務PoC・Transaction検証・同期PoCで、12時間停止・データ損失ゼロ・Rollbackを満たす見込みが確認され、かつ6か月内のWBS・体制が成立する。(iii) T-01のTargetサービスで必須要件を満たせない。**T-03（SQL Server）**：評価Evidenceがなく未評価 |
| 顧客合意状況 | 未合意（暫定）。評価観点の重み付けの合意もない（GAP-029）ため、定性的な比較で推奨している |

### 5.4 推奨Target Environment概要

| 項目 | 推奨構成・条件（いずれも未確定。確認事項を含む） |
| --- | --- |
| Target DB／Version／Edition | Oracle Database 19c。Edition・RUはサービス仕様と移行方式による（Physical方式の場合はSourceとのRU整合の要否を確認） |
| Platform／サービス／Region | Oracle Database@Azure。サービス種別（TCOComp記載の「Oracle Base DB」の該当サービスを含む）、Region、3 PDB構成のサポート可否は未確認（GAP-004） |
| Capacity／Storage／拡張方針 | 現行の8 vCPU・1.2 TB・日次増加5 GBを起点にSizingする。性能Baseline未提供のため未確定（GAP-005） |
| HA／Backup／DR／RTO・RPO | Active-Standby HA（E-001で確定）、RTO 3時間・RPO 3時間。DRなし（区分は未確定）。Backupは既存ポリシーを維持（詳細未確認：GAP-013） |
| Application配置／Network Connectivity | WebLogicの配置（オンプレミス継続かAzure移設か）、閉域接続、遅延・帯域は未確認（GAP-006）。DB Link 4本の接続先への経路が必要 |
| Security／認証・権限 | 暗号化（現行TDE。実装方式の指定なし）、最小権限（CPAT-001の16 Userの見直し）、監査、閉域。Security Reviewを移行前に完了（GAP-011） |
| Monitoring／Operation Model | 既存の企業監視基盤と連携。Oracle・Microsoft・顧客間の責任分界は未確認（GAP-021） |

### 5.5 Source／推奨Target差分評価

| 評価項目 | Source | 推奨Target（T-01） | 影響・Gap | 対応要否・Finding ID |
| --- | --- | --- | --- | --- |
| DB製品・Version・Edition | Oracle 19c EE RU 19.23 | Oracle 19c（Edition・RU未確定） | RU・Edition差による機能・方式への影響 | 要確認（GAP-004、GAP-008） |
| データ型・文字／日時・NULLの扱い | AL32UTF8／AL16UTF16、Timezone Version 32 | 同一製品（Character Set・Timezone Versionは未確認） | Timezone Version差による日時データへの影響（対象データの有無を含め未確認） | 要対応（COMP-003、GAP-014） |
| SQL・PL/SQL・DB Feature | DBMS_SCHEDULER、UTL_FILE／DIRECTORY、DB Link、MV、Resource Manager | 同一製品（サービス固有の制約は未確認） | Job継続、ファイルアクセス、DB Link接続、Resource Manager制御の可否 | 要確認（COMP-004～007、GAP-015～017、GAP-023） |
| Application接続・Transaction | ojdbc8、WebLogic DataSource | 接続先変更（Driver適合を確認） | DNS／Pool切替、Driver Version適合 | 要対応（APP-001、APP-010、GAP-019、GAP-020） |
| OS／Storage／Network | Oracle Linux 8、ASM、現行の設置場所はInputに明記なし | サービス依存 | 帯域・遅延・閉域、移行時の転送 | 要確認（GAP-006、GAP-007） |
| Security／Backup／HA・DR／Monitoring | TDE、RMAN、Single Instance、DRなし、企業監視基盤 | 暗号化方式、Backup方式、Active-Standby HA、監視連携 | HA新設、Backupポリシー・監視連携の適合 | 要確認（GAP-010、GAP-011、GAP-013、GAP-021） |

---

## 6. DB・Application互換性およびModernization評価

### 6.1 候補別Compatibility評価概要

| 候補 | 評価領域・Coverage | Critical | Review Required | Review Suggested | Informational | Passed | 未評価 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-01 | DB／CPAT 4 Check＋DMS 4指摘（重複統合後は6 Finding）、52 Schema | 0 | 3 | 3 | 0 | 不明（Passed Checkは未掲載） | Targetサービス固有の制約。CPAT／DMSのVersion・実行条件 |
| T-01 | Application／APP-001～010（静的SQL 240、動的SQL 12、PL/SQL呼出し18） | 0 | 4 | 6 | 0 | — | 実Repository照合、Runtime分岐 |
| T-02 | DB／Ora2Pg 12 Object種別、11,602 Object | 0 | 10 | 2 | 0 | — | Schema別内訳、変換試行、データロード |
| T-02 | Application／APP-001～010 | 0 | 10 | 0 | 0 | — | 実Repository照合、Runtime分岐、性能 |

**分類の対応ルール（本Reportでの判定）**
- CPAT／DMSの生判定「Review Required」「Review Suggested」はそのまま共通分類に対応させます。重複指摘（CPAT-002＝DMS-001、CPAT-004＝DMS-003）は1件として集計します。
- Ora2Pgには重大度の生判定がありません。手動変換・再設計・業務意味のレビューが必要とToolが記載したObject種別（DATABASE LINK、DIRECTORY、FUNCTION、JOB、MATERIALIZED VIEW、PACKAGE BODY、PROCEDURE、TABLE、TRIGGER、VIEW）はReview Required、定義・実行計画・採番の確認が主のもの（INDEX、SEQUENCE）はReview Suggestedとしました。
- Application（T-01）：Targetの制約や接続に関わり、移行前の確認が必須の項目（APP-001、005、008、010）はReview Required、回帰確認が主の項目（APP-002、003、004、006、007、009）はReview Suggestedとしました。Application（T-02）：全10件が改修または重点検証を要するためReview Requiredとしました。
- Criticalは、Migration Blockerや必須要件未達が確認された場合に限ります。現時点では該当しません。
- 件数の母数（Check数、Object種別数、Finding数）は候補ごとに異なるため、候補間で件数を単純比較しないでください。

### 6.2 主要Finding

| ID | 候補・対象 | Finding／Severity | 業務・移行への影響 | 推奨対応・概算工数 | Evidence ID |
| --- | --- | --- | --- | --- | --- |
| COMP-001 | T-01／USR-001～016（16 User、SELECT ANY TABLE） | CPAT-001：権限レビュー／Review Required | 最小権限要件（E-001）に関係。Targetで権限設計を見直す必要がある | 必要なObject Grantへの置換を検証し、代表業務のアクセス試験を行う。工数未算定 | E-003 |
| COMP-002 | T-01／GRT-001～006（Export外Grant 6件） | CPAT-002＝DMS-001／Review Required | 移行方式がExportを伴う場合、権限欠落による業務アクセス障害（PKG_ORDER、PKG_CLOSEのEXECUTE等） | 再作成手順の定義とアクセス試験。1作業として計上。工数未算定 | E-003、E-004 |
| COMP-003 | T-01／TZ-001（Timezone Version：Source 32、比較Target 42は仮値） | CPAT-003／Review Required | 日時データへの影響（対象データの有無を含め未確認） | Target VersionとSourceとの差を確認し、影響調査と対応要否を判断する。工数未算定 | E-003 |
| COMP-004 | T-01・T-02／JOB-001～008（BATCH-001～008） | T-01：CPAT-004＝DMS-003／Review Suggested。T-02：O2P-JOB／Review Required | Batch Window（01:00～04:00）、二重実行、依存順（JOB-002はJOB-001に依存） | T-01：切替時の停止・再開・二重実行防止。T-02：外部Scheduler等へ再実装（APP-006） | E-003～E-005、E-007 |
| COMP-005 | T-01／IDX-DUP-001～002 | DMS-002／Review Suggested | 容量・更新性能（Blockerではない） | 継続・削除を判断する（削除承認なし）。必須削除とはしない | E-004 |
| COMP-006 | T-01／RMP-001（SALES_RESOURCE_PLAN） | DMS-004／Review Suggested | OLTPとBatchのリソース制御 | Targetでの制御継続・代替方式を確認する | E-004 |
| COMP-007 | T-01・T-02／LNK-001～004（DB Link 4本、参照専用） | T-01：Toolの指摘なし（APL評価第7章の確認事項）／本ReportではReview Required。T-02：O2P-DATABASE_LINK／Review Required | 外部Master（顧客・商品・価格・組織）の参照 | T-01：Targetからの接続・認証・Network。T-02：API参照（LNK-001）・日次取込（LNK-002～004）等の代替と鮮度の合意（APP-005） | E-005、E-007、E-001 |
| COMP-008 | T-01・T-02／DIR-001～002、UTL_FILE（PKG_EXPORT） | T-01：Toolの指摘なし／Review Required（Target制約確認）。T-02：O2P-DIRECTORY／Review Required | DB側ファイル出力・取込（EXPORT_SALES等） | T-01：Targetサービスのファイルアクセス可否を確認。T-02：Application側のSFTP処理等へ移設（APP-008） | E-005、E-007 |
| COMP-101 | T-02／Package Body 12（PKG_ORDER、PKG_EXPORT、PKG_CLOSE等） | O2P-PACKAGE_BODY（500 units）／Review Required | 受注確定・取消・締め・出力等の中核業務 | 変換、呼出し調整（APP-004）、Transaction・例外の試験 | E-005、E-006 |
| COMP-102 | T-02／Procedure 60・Function 40 | O2P-PROCEDURE（220）・O2P-FUNCTION（100）／Review Required | 例外・Commit境界、数値精度、NULL／空文字、日付演算 | 変換と結果比較 | E-005、E-006 |
| COMP-103 | T-02／Trigger 50（手動10）・Sequence 120 | O2P-TRIGGER（100）／Review Required、O2P-SEQUENCE（12）／Review Suggested | 採番・同時Insert・副作用 | 変換と同時更新試験 | E-005、E-006 |
| COMP-104 | T-02／Table 85表（型レビュー）・View 22・Index 180（式・設計） | O2P-TABLE（482）・O2P-VIEW（20）／Review Required、O2P-INDEX（400）／Review Suggested | 空文字・DATE時刻・LOB、結果意味、実行計画 | DDL変換、データ照合、結果比較、実行計画確認 | E-005、E-006 |
| COMP-105 | T-02／Materialized View 6 | O2P-MATERIALIZED_VIEW（30）／Review Required | 鮮度とRefresh時間（JOB-005・006、Batch Window） | Refresh方式の設計と性能確認 | E-005 |
| APP-001 | 両候補／JDBC・DataSource | T-01：Review Required（接続確認）。T-02：Review Required（変更） | 接続不可・Pool再接続 | Driver適合・Pool・Transaction試験。XA利用有無を確認 | E-007 |
| APP-009 | 両候補／受注・在庫・売上確定のTransaction | T-01：Review Suggested。T-02：Review Required | 二重登録、Lost Update、採番欠番 | 同時更新・異常系の重点試験 | E-007 |
| APP-010 | 両候補／DNS・接続Pool | Review Required | 切替後の旧接続残存 | TTL、Pool再接続、切替・復帰手順の検証 | E-007 |

T-02に関するAPP-002～008の詳細は6.5、全Findingの記録形式はAppendix Bを参照してください。

### 6.3 Oracle標準Tool評価結果（適用候補のみ）

| Tool・Version | 対象候補／Check | 生Result／共通分類 | 影響・推奨対応 | Finding／Evidence ID |
| --- | --- | --- | --- | --- |
| CPAT（Version未記載） | T-01／Users Privilege（16 User） | Review Required／Review Required | 最小権限化と権限の再設計 | COMP-001／E-003 |
| CPAT（同上） | T-01／Non-Exported Object Grants（6件） | Review Required／Review Required | Grantの再作成とアクセス試験（DMS-001と統合） | COMP-002／E-003 |
| CPAT（同上） | T-01／Timezone Version（1件） | Review Required／Review Required | Target Versionの確認と日時データの影響調査 | COMP-003／E-003 |
| CPAT（同上） | T-01／Enabled Scheduler Jobs（8件） | Review Suggested／Review Suggested | 切替時の停止・再開・二重実行防止（DMS-003と統合） | COMP-004／E-003 |
| Oracle DMS Assessment（Version未記載） | T-01／Non-Exported Object Grants | Review Required／Review Required | CPAT-002と同一。重複計上しない | COMP-002／E-004 |
| Oracle DMS Assessment（同上） | T-01／Duplicate Indexes（2組・4 Index） | Review Suggested／Review Suggested | 継続・削除判断（Blockerではない） | COMP-005／E-004 |
| Oracle DMS Assessment（同上） | T-01／Enabled Scheduler Jobs | Review Suggested／Review Suggested | CPAT-004と同一 | COMP-004／E-004 |
| Oracle DMS Assessment（同上） | T-01／Resource Manager Plan（1件） | Review Suggested／Review Suggested | Targetでの制御方式の確認 | COMP-006／E-004 |

CPAT・DMSともOverall Statusは「Review Required」です。Targetサービス・Version・移行方式が未確定の状態での評価であり、Passed Checkの一覧は掲載されていません。Tool上の問題が少ないことを、Target適合や性能の確認済みとは扱いません。

### 6.4 Ora2Pg・他DB向けTool評価結果

| Tool・Version／候補 | 評価対象・実行条件 | 結果・非互換／変換課題 | 推奨対応 | Finding／Evidence ID |
| --- | --- | --- | --- | --- |
| Ora2Pg v25.0／PostgreSQL（Version未確定） | 52 Schema・3 PDBの集計（Schema別内訳なし）、Size 1,200,000 MB、migration unit 5分、工数推定あり | Migration level C-5（コード書換え、ストアドRoutine・Triggerの手動レビュー・書換え）。11,602 Object、Invalid 0、total cost 1,920 units＝160時間。Tool表示は23人日（7時間／日・切上げ）、8時間／日換算で参考20人日 | DB変換25～40人日（Ora2Pg参考値を包含）の中で変換・検証する。代表Routine（PKG_ORDER.CONFIRM_ORDER 80 units等）を先行PoC | COMP-004、007、008、101～105／E-005、E-006 |
| SQL Server向けTool／T-03 | 未実施 | — | 候補範囲に含めるかを顧客と確認する | GAP-027 |

Ora2PgのJSONとテキストは同一評価のため、Findingやcostを二重計上していません。Invalid＝0はOracle上のObject有効性であり、PostgreSQL互換性を示すものではありません。SIZE／TEST／キーワード別の明細は検証済みの内訳ではないため、合計の再計算には使用していません。Tool工数はDB内部の参考値であり、総移行工数ではありません。

### 6.5 Application評価結果

| 評価観点 | 対象候補・依存箇所 | 非互換／影響 | 対応方針・検証 | Finding／Evidence ID |
| --- | --- | --- | --- | --- |
| 接続・Driver・ORM | 両候補／`pom.xml`（ojdbc8）、`OracleConfig.java`、WebLogic DataSource | T-01：接続先変更、Driver Versionの適合。T-02：Driver・URL・DataSourceを全面変更 | 正式サポートの確認、Pool再接続・Transactionの試験、XA利用有無の確認（GAP-019） | APP-001／E-007 |
| Oracle固有SQL・動的SQL | T-02中心／`OrderDao.java`等42箇所、`SearchSqlBuilder.java`等12箇所（固有7） | T-01：原則継続。T-02：NVL・DECODE・ROWNUM・TO_CHAR等を変換し、結果・NULL・順序・境界値を比較 | 生成パターンを列挙し、結果比較と実行計画確認。全件明細は未提供（GAP-018） | APP-002、APP-003／E-007 |
| PL/SQL・Package呼出し | T-02中心／`OrderServiceDao.java`等18箇所（例：PKG_ORDER.CONFIRM_ORDER） | T-01：原則継続（権限はCOMP-002）。T-02：DB側変換と呼出し調整 | DB側変換を基本とし、Application側への分離は個別判断（6.6） | APP-004、COMP-101／E-007、E-005 |
| Transaction・ロック | 両候補／`OrderService.java`（AutoCommit無効、FOR UPDATE） | T-01：回帰確認。T-02：ロック待ち・例外時Rollback・DB内Commitの挙動差 | 同時更新・異常系の重点試験 | APP-009／E-007 |
| 型・NULL・日付／文字処理 | T-02中心／85表、Function 40 | T-02：空文字とNULL、DATEの時刻成分、数値精度、文字長の扱い。T-01：Timezone（COMP-003） | 境界値試験とデータ照合 | COMP-102、COMP-104、COMP-003／E-005、E-003 |
| Batch・Interface・外部機能 | 両候補／JOB-001～008、外部Interface 6本、DB Link 4本、UTL_FILE | T-01：Job継続、Target制約（DB Link・DIRECTORY）。T-02：Job実行基盤の変更、DB Link代替、ファイル処理の移設 | 依存順・再試行・監視、外部契約（形式・内容・再送）の回帰試験 | APP-005～008、COMP-004、007、008／E-007 |
| 切替・接続 | 両候補／DNS・Pool | DNS変更だけでは既存接続が切り替わらない可能性 | TTL・Pool再接続・書込み停止手順の検証 | APP-010／E-007 |

静的解析は代表箇所の参照にとどまり、実Repository・Commitとの照合、Runtime分岐、実行頻度は未確認です（GAP-018）。T-01でも、Targetサービスの適合を確認するまでは「Application改修不要」と確定しません。

### 6.6 Modernization評価・推奨方針

| 対象・現状課題 | 選択肢・推奨方針 | 期待効果／KPI | 追加工数・リスク | 実施時期 |
| --- | --- | --- | --- | --- |
| PL/SQL業務ロジック（Package 12、Procedure 60等） | T-01：DB側で継続。Application側への分離は一律に行わず、移行後に業務効果・性能・Transaction整合性で個別判断 | 保守性、製品依存低減 | 性能・Transaction整合性・ネットワーク呼出し増加のリスク。工数未算定 | 移行後 |
| Oracle固有SQL・接続依存（静的42、動的12） | DAOのSQL整理・データアクセス共通化（E-001の方針） | 変更容易性、将来のDB選択肢の確保 | 改修・回帰テスト。工数未算定 | 移行後（T-02を選ぶ場合は移行時に必須） |
| DB内ジョブ・ファイル処理（JOB 8、UTL_FILE） | 外部Scheduler・Application側SFTP処理への移設を検討 | 監視・運用の一元化 | 連携・再実行・重複防止の設計。工数未算定 | T-01：Target制約で必須となる範囲のみ移行時、その他は移行後 |
| 運用・基盤 | マネージドサービスの運用機能を活用 | 運用負荷の低減 | 責任分界、サービス制約 | 移行時（構成設計時） |

移行に必須の互換性対応と任意のModernizationを分け、任意施策の工数は必須移行工数に含めていません。Hearing Sheetのとおり、全面的なApplication刷新・Microservices化は対象外です。

### 6.7 改修・移行工数の概算

| 工数区分 | T-01：人日範囲 | T-02：人日範囲 | T-03：人日範囲 | 算定根拠・確度 |
| --- | --- | --- | --- | --- |
| DB Schema・データ型・SQL／PL/SQL変換 | 10.6～21.5（AI概算） | 25～40 | 未評価 | T-02：Ora2Pg参考値（8時間／日で20人日相当）を包含する補正概算（E-007）。T-01：下表の数量×仮定単位工数（確度：低） |
| Application・Interface・Batch改修 | 5～10（AI概算。業務コード改修は原則不要の初期前提） | 25～40 | 未評価 | T-02：APP-001～010の必須改修と単体確認（E-007）。T-01：接続設定・切替手順・Target制約の確認に限定（下表） |
| 機能・回帰・性能・整合性テスト | 12.1～26.75（AI概算。性能試験を除く） | 25～35 | 未評価 | T-02：主要試験（E-007）。T-01：下表。性能試験はBaseline未提供のため未算定（GAP-005、GAP-022） |
| 基盤・Network・Security・運用整備 | 未算定 | 未算定 | 未評価 | Target構成が未確定（GAP-004） |
| 移行設計・PoC・Rehearsal・本番移行 | 未算定 | 未算定 | 未評価 | 方式・Tool・帯域・変更量・回数が未確定（GAP-006～008） |
| 管理・調整・教育等 | 未算定 | 未算定 | 未評価 | 体制・稼働率が未確定（GAP-012） |
| 移行に必要な総工数 | **未算定**（3区分のAI概算は約28～58で、総工数ではない） | **未算定**（算定済み小計75～115は総工数ではない） | 未評価 | 未算定工程を含むため確定できない |
| 任意のModernization追加工数 | 未算定 | 未算定 | 未評価 | 必須移行工数とは分離 |

単位は1人日＝8時間です。Ora2Pgの160時間（7時間／日・切上げで23人日、8時間／日で20人日）はT-02のDB変換25～40人日に含まれるため、加算していません。人日は経過期間と同じではありません。体制はDB 2名、APL 2名、テスト 2名を中心に並行作業を検討できますが、稼働率とPM・基盤担当が未確定のため、6か月期限への適合はいずれの候補も未確認です（GAP-012）。T-02の数値はInput（E-007）に記載された概算、T-01の数値はRules 6-1に基づくAI概算です。いずれもTool自動算出値・確定見積・作業実績ではありません。

**T-01 AI概算の内訳（分析上の仮定・未検証・確度：低）**

単位工数はAgentが仮定した値で、実績・社内標準による裏付けはありません。担当者による検証が必要です（GAP-001）。

| 区分 | 作業項目 | 数量（出典ID） | 仮定した単位工数（人日） | 小計（人日） | 主な前提条件 |
| --- | --- | --- | --- | --- | --- |
| DB互換対応 | 権限見直し（SELECT ANY TABLEから必要Object Grantへの置換設計） | 16 User（CPAT-001） | 0.25～0.5／User | 4～8 | 各Userの参照Objectを特定できる |
| DB互換対応 | Export外Grantの再作成手順・確認 | 6件（CPAT-002＝DMS-001） | 0.1～0.25／件 | 0.6～1.5 | Physical方式の場合は不要となる可能性がある（加算は維持） |
| DB互換対応 | Timezone Versionの影響調査・対応方針 | 1件（CPAT-003） | 2～4／件 | 2～4 | データ修正が必要な場合は追加 |
| DB互換対応 | DB Jobの切替手順（停止・再開・二重実行防止） | 8件（CPAT-004＝DMS-003） | 0.25～0.5／件 | 2～4 | 依存はJOB-002→JOB-001のみ |
| DB互換対応 | 重複Indexの継続・削除判断 | 2組（DMS-002） | 0.5～1／組 | 1～2 | 削除時の性能確認は試験区分に含めない |
| DB互換対応 | Resource Manager Planの扱いの確認 | 1件（DMS-004） | 1～2／件 | 1～2 | Targetで制御を継続できる |
| **DB互換対応 小計** | | | | **10.6～21.5** | |
| APL接続・設定 | 接続設定変更・Driver適合確認 | 1 Application（APP-001） | 1～2／Application | 1～2 | 環境数が多い場合は増加（環境数未取得） |
| APL接続・設定 | DNS／Pool切替手順 | 1件（APP-010） | 1～2／件 | 1～2 | 試験は試験区分に含める |
| APL接続・設定 | DB LinkのTarget接続確認 | 4本（APP-005、LNK-001～004） | 0.5～1／本 | 2～4 | 接続先がTargetから到達可能。代替方式への変更が必要な場合は追加 |
| APL接続・設定 | DIRECTORY・UTL_FILEのTarget制約確認 | 2件（APP-008、DIR-001～002） | 0.5～1／件 | 1～2 | 外部化が必要な場合は追加 |
| **APL接続・設定 小計** | | | | **5～10** | |
| 試験 | 代表業務シナリオの回帰・整合性試験（受注・在庫引当・売上確定・取消） | 4シナリオ（E-007第6章） | 1～2／シナリオ | 4～8 | 正常系・異常系・同時更新を含む。1回実施 |
| 試験 | 業務Batchの実行・Window確認 | 35件（E-002） | 0.1～0.25／件 | 3.5～8.75 | 01:00～04:00内の完了を確認。1回実施 |
| 試験 | 外部Interfaceの回帰試験 | 6本（APP-007） | 0.5～1／本 | 3～6 | 外部システム側の協力が得られる |
| 試験 | 権限のアクセス試験 | 16 User（CPAT-001） | 0.1～0.25／User | 1.6～4 | 代表業務によるアクセス確認 |
| 試験 | 性能試験 | —（Baseline未提供） | — | 未算定 | GAP-005 |
| **試験 小計** | | | | **12.1～26.75** | |
| **3区分 合計** | | | | **27.7～58.25（約28～58）** | 基盤・移行・PMは含まない |

T-01の3区分は性能試験を含まないため、T-02（性能試験を含む）と範囲は完全には同一ではありません。この差を考慮しても、T-01のAI概算の上限（約58人日）はT-02の算定済み小計の下限（75人日）を下回ります。ただし、どちらも未検証の概算です。

### 6.8 Compatibilityに関する所見

- **T-01**：Migration Blockerは検出されていません。移行前の必須対応は、権限・Grant（COMP-001・002）、Timezone（COMP-003）、Job切替（COMP-004）と、Targetサービス制約の確認（DB Link・DIRECTORY・Resource Manager：COMP-006～008）です。Export外Grantの指摘は、Exportを伴う論理移行のときに直接影響します（分析上の推論）。Physical方式を採用する場合の扱いは方式確定時に再確認します。
- **T-02**：Blockerは確定していませんが、Migration level C-5の手動変換が中核業務Package（PKG_ORDER等）に及び、Application側でも42＋12＋18箇所の改修と挙動差の検証が必要です。方式はLogicalに限られ、データ型変換に伴う整合性検証とRollback設計の範囲が広がります。
- **候補選定への影響**：互換性の観点では、T-01の方が必須対応の種類・範囲が限定的です。これが5.3の暫定推奨理由(1)の根拠です。ただしT-01の工数はAI概算（確度：低）であり、検証が必要です。
- **未評価事項**：Targetサービス固有の制約（両候補）、実Repository照合、変換試行、全11,602 Objectの明細照合。

---

## 7. 移行方式の評価（推奨Target DB前提）

### 7.1 評価方針

**評価前提： T-01（暫定推奨）／Oracle Database 19c／Oracle Database@Azure（サービス種別・HA構成は未確定）**

本章はT-01の暫定推奨を前提としています。T-02に変更した場合、Physical方式は対象外となり、Logical Online／Offlineを再評価します。データ量は1.2 TB（3 PDB）、最大停止時間は12時間、データ損失はゼロ、Rollbackは必須、切替は週末でDNS切替を伴います。ピーク更新量・帯域・同期Toolは未確認のため、所要時間は評価していません。

### 7.2 移行方式比較

| 移行方式 | 適用可否・利用Tool | 想定業務停止時間・根拠 | 複雑度 | 主なリスク・条件 | 評価 |
| --- | --- | --- | --- | --- | --- |
| Physical Online | 追加評価が必要。TargetにStandbyを構築しREDO同期後にSwitchoverする方式（Data Guard、Zero Downtime Migration等の利用可否・ライセンスは未確認） | 書込み停止→最終REDO適用→Switchover→DNS／Pool切替→データ・業務確認。未実測 | 中（RU・PDB・TDEの整合が前提） | Target RU・PDB構成・TDE Wallet移行・Timezone Version・Storageの適用条件、帯域・REDO生成量（GAP-007・008） | **優先評価する有力候補**（確定ではない） |
| Physical Offline | 追加評価が必要。RMAN Backup／Restore（増分適用の有無を含む） | 停止後の最終Backup・転送・Restore・Recovery・確認。12時間内の完了は未実測 | 中 | 帯域・転送時間。Source温存によるRollback | 代替候補（実測次第） |
| Logical Online | 追加評価が必要。Data Pump＋CDC（GoldenGate、Oracle DMS Online等。現行はGoldenGateなし。ライセンス・対象範囲は未確認） | 最終同期と切替。未実測 | 高（同期対象型・DDL・権限再作成） | Export外Grant（COMP-002）、CLOB等の同期対象、同期遅延 | 代替候補 |
| Logical Offline | 追加評価が必要。Data Pump全量 | 1.2 TBの抽出・転送・Import・Index作成・検証。12時間内の完了は未実測 | 中 | 停止時間超過のリスク（未実測のため確定しない） | 評価保留（実測が必要） |
| 段階移行（PDB単位） | 理論上の選択肢 | — | — | PDB横断依存（GRT-005・006、LNK、AUDIT）が未検証 | 未評価 |

「Online」は業務停止ゼロを意味しません。ARCHIVELOG・FORCE LOGGINGが有効であっても、CDCや同期Toolの適用条件は確認済みとは扱いません。初期ロードの期間と業務停止時間は区別して評価します。

### 7.3 推奨移行方式

**推奨方式： Physical Online（優先評価する有力候補。Tool・Versionは未確定）**

同一製品間の移行であり、変換を伴わずにSourceの稼働中に同期でき、停止時間を最終同期・切替・確認に限定できる見込みがあるため、最初に適用条件を確認します。一方、Target RU・PDB構成・TDE Wallet・Timezone・帯域は未確認であり、この方式を確定とはしません。成立しない場合はLogical Online、次にPhysical／Logical Offlineの順で再評価します（判断はPoCの結果によります）。

| 項目 | 方針・条件 |
| --- | --- |
| Schema／コード変換・配置 | 変換なし（同一製品）。権限・Grant（COMP-001・002）、Timezone（COMP-003）を事前に対応 |
| 初期ロード／差分同期 | Standby構築＋REDO同期。所要時間・同期遅延の上限は帯域・REDO量の実測後に決定（GAP-006・007） |
| Application切替 | 書込み停止→Switchover→DNS切替→WebLogic Pool再接続→DB内Job 8件の再開（二重実行防止） |
| データ検証 | 件数・内容・業務整合性の確認手順をRehearsalで確定 |
| Rollback | Target書込み開始前はSourceの継続利用で復帰。書込み開始後は、SourceをStandbyとして維持する逆方向同期による復帰を選択肢とする。判断期限・成立性は未検証（GAP-009） |
| 代替方式・利用条件 | 適用条件が不成立の場合はLogical Online（CDC Toolの確定が必要）を評価する |

---

## 8. 移行準備状況の評価（推奨Target DB前提）

### 8.1 Readiness評価

| 評価領域 | Status | 未完了事項・完了条件 | Owner／Finding ID |
| --- | --- | --- | --- |
| DB互換性・Schema／コード変換 | Amber | Review Required 3件・Review Suggested 3件が未対応。全件の対応と検証の完了が条件 | 未定／COMP-001～006 |
| Application・Interface・Batch改修 | Amber | 接続設定、DNS／Pool、DB Link・DIRECTORYのTarget制約を確認。回帰試験の完了が条件 | 未定／APP-001、005、008、010 |
| Target Environment・HA／DR | 未評価 | サービス種別・Region・Active-Standby構成・RTO／RPO 3時間の充足を確認 | 未定／GAP-004、GAP-010 |
| 性能・容量 | 未評価 | Baselineの取得、判定幅の合意、同等条件での試験 | 未定／GAP-005 |
| Network・Security | 未評価（Network）／Amber（Security） | Network：帯域・遅延・閉域・APL配置。Security：最小権限化、暗号化方式、監査、Security Reviewの完了 | 未定／GAP-006、GAP-011 |
| Migration Tool・初期ロード／CDC | 未評価 | 方式・Tool・ライセンスの適用条件、REDO量・ピーク更新量 | 未定／GAP-007、GAP-008 |
| Data Validation・機能／回帰テスト | Amber | 検証項目は特定済み（E-007第6章）だが未実施。ケース数・環境が未定 | 未定／GAP-022 |
| Operation・Backup／Recovery | 未評価 | Backupポリシーの詳細、監視連携、責任分界 | 未定／GAP-013、GAP-021 |
| Cutover・Rollback準備 | Amber | 要件は明確（12時間、データ損失ゼロ、Rollback、Rehearsal、週末、DNS）。手順は未設計 | 未定／GAP-009、GAP-020 |
| 移行同時に実施するModernization | 対象外 | 任意施策は移行後に実施（6.6） | — |

### 8.2 総合Readiness

**総合判定： Amber（未評価領域を含む）**

Migration Blockerは検出されておらず、評価可能な情報と追加確認事項があるため、Rules第4章に従い原則Amberとしました。ただし、Target環境・HA、性能、Network、移行Tool、運用の各領域は情報不足のため未評価です。これらは推奨Targetの成立条件そのものであり、解消されるまで推奨は暫定のままです。本番移行の開始条件は、12.3の判定項目（必須Remediation、性能・整合性試験、Rehearsalでの12時間内完了、Rollbackの検証、Security Reviewの完了）をすべて満たすことです。DBの推奨だけでGo判定とはしません。

---

## 9. 主要リスク・制約事項（推奨Target DB前提）

Ownerはお客様・実施体制の確定後にアサインします（現時点では未定）。

| ID | Risk／Constraint | 業務・移行への影響 | 発生可能性／Severity | Mitigation・残存リスク | Owner／関連ID |
| --- | --- | --- | --- | --- | --- |
| R-001 | ODAAのTargetサービス・構成が、Active-Standby HA、RTO／RPO 3時間、閉域、監視連携、Backupポリシーを満たさない可能性 | 推奨の前提が崩れる | 未評価／High | サービス仕様の確認と構成設計。不成立時はT-01構成見直しまたはT-02再評価 | 未定／GAP-004、010、011、013、021 |
| R-002 | 性能同等性が未確認（Baseline未提供） | 応答・Batch Window超過 | 未評価／High | Baseline取得と同等条件の試験、Sizingの見直し | 未定／GAP-005 |
| R-003 | 移行方式の適用条件が不成立（RU・TDE・Timezone・PDB・帯域） | 12時間停止の超過、方式の変更 | 未評価／High | 方式PoC、代替方式の並行評価 | 未定／GAP-006～008 |
| R-004 | Target書込み開始後のRollbackが不成立 | データ損失ゼロ要件の未達 | 未評価／High | 逆方向同期等の設計とRehearsal検証。判断期限の設定 | 未定／GAP-009 |
| R-005 | 6か月期限の超過（T-01工数はAI概算のみで未検証、基盤・移行・PMは未算定、PM・基盤担当未確保、稼働率未確定） | 期限未達 | 未評価／High | WBSの作成、要員確保、重点PoCの前倒し | 未定／GAP-001、012 |
| R-006 | 権限・Grantの欠落、最小権限化による業務アクセス障害 | 業務停止・障害 | 中／Medium | 権限棚卸し、再作成手順、アクセス試験 | 未定／COMP-001、002 |
| R-007 | DB Link・UTL_FILE／DIRECTORY・DB Job・Resource ManagerのTargetサービス制約 | Batch・外部連携の不全 | 未評価／Medium | サービス仕様の確認、必要時は外部化（6.6） | 未定／COMP-004～008 |
| R-008 | DNS／Pool切替が不完全で旧接続が残る | 切替時のデータ不整合 | 中／Medium | TTL・Pool再接続・書込み停止手順の検証 | 未定／APP-010、GAP-020 |
| R-009 | Timezone Version差による日時データへの影響 | 日時データの誤り | 未評価／Medium | Target Versionの確認と影響調査 | 未定／COMP-003、GAP-014 |
| R-010 | 3年総TCOでT-01が許容されない可能性（提示月額はT-02の方が低い） | 推奨の見直し | 未評価／Medium | 同一費目・同一期間の総TCO算定 | 未定／GAP-003 |

前提が崩れた場合（R-001、R-003、R-005、R-010）は、Target DBまたは移行方式を再評価します。

---

## 10. 移行前の対応事項（推奨Target DB前提）

### 10.1 Remediation一覧

| ID | 対応事項・対象 | Priority | Owner | 対応時期 | 完了条件／Status | 関連Finding・Risk |
| --- | --- | --- | --- | --- | --- | --- |
| A-001 | T-01のAI概算の検証、総移行工数（同一作業区分）と3年総TCOの算定、T-02との比較 | High | 未定 | Phase 1 | 候補比較の合意／未着手 | GAP-001～003、R-005、R-010 |
| A-002 | ODAAサービス種別・Region・HA構成の確定と必須要件適合の確認 | High | 未定 | Phase 1 | 仕様確認の記録／未着手 | GAP-004、R-001 |
| A-003 | 性能Baselineの取得と判定幅の合意 | High | 未定 | Phase 1 | Baseline資料と合意／未着手 | GAP-005、R-002 |
| A-004 | Network（帯域・遅延・閉域・APL配置）とREDO量・ピーク更新量の測定 | High | 未定 | Phase 1 | 測定結果／未着手 | GAP-006、007、R-003 |
| A-005 | 移行方式PoC（Physical Online優先、Logical Online代替） | High | 未定 | Phase 1 | 適用条件・所要時間の確認／未着手 | GAP-008、R-003 |
| A-006 | Rollback方式（書込み開始後を含む）の設計と検証 | High | 未定 | Phase 2～5 | Rehearsalでの復帰確認／未着手 | GAP-009、R-004 |
| A-007 | Security Review（暗号化、最小権限、監査、閉域） | High | 未定 | Phase 2 | Review完了／未着手 | GAP-011、COMP-001 |
| A-008 | 権限16 User・Grant 6件の再設計と再作成手順 | High | 未定 | Phase 3 | アクセス試験の合格／未着手 | COMP-001、002、R-006 |
| A-009 | Timezone Versionの確認と影響調査 | High | 未定 | Phase 1～3 | 対応要否の記録／未着手 | COMP-003、R-009 |
| A-010 | DB Job 8件の切替手順（停止・再開・二重実行防止）とDB Link・DIRECTORY・Resource Managerの制約確認 | Medium | 未定 | Phase 2～3 | 実機確認／未着手 | COMP-004、006～008、R-007 |
| A-011 | DNS TTL・WebLogic Pool再接続・Driver適合の検証 | Medium | 未定 | Phase 4 | 切替試験の合格／未着手 | APP-001、010、R-008 |
| A-012 | 重複Index 2組の継続・削除判断 | Low | 未定 | Phase 3 | 判断記録／未着手 | COMP-005 |

### 10.2 Priorityの考え方

| Priority | 定義 |
| --- | --- |
| High | 本番移行前に必須。未対応の場合、必須要件未達・移行失敗・重大影響につながる事項 |
| Medium | 移行前の対応を推奨。運用・性能・安定性等への影響と残存リスクを確認する事項 |
| Low | 移行後でも対応可能な改善、または移行可否への直接的な影響が小さい事項 |

任意のModernization（6.6）は必須Remediationに含めていません。

---

## 11. 移行優先順位・Wave案

対象は単一Database（PRODDB、3 PDB）のため、複数DB間のWave設定は対象外です。PDB単位の段階移行は、PDB横断の依存関係（MASTER_PDB・AUDIT_PDBへのGrant、DB Link、監査）が未検証のため未評価です。現時点では一括移行を評価の前提とします。

| Database／Application | 推奨Target | Complexity | Business Impact／Readiness | Dependency・改修量 | 推奨Wave・理由 |
| --- | --- | --- | --- | --- | --- |
| PRODDB（SALES_PDB、MASTER_PDB、AUDIT_PDB）／Sales Management Application | T-01（暫定） | Medium | 本番の基幹業務／Amber | 35 Batch、DB Link 4本、外部Interface 6本。業務コード改修は原則不要の初期前提 | 単一Wave（一括移行）。分割の可否はPDB横断依存の確認後に再評価 |

---

## 12. 移行計画案（推奨Target DB前提）

### 12.1 基本的な進め方

| Phase | 主な実施内容 | 想定期間・工数 | 主な成果物・依存関係 |
| --- | --- | --- | --- |
| 1. 方針確定・重点PoC | A-001～A-005、A-009。T-01／T-02の比較確定、ODAA構成確認、Baseline・Network測定、方式PoC | 未算定 | Target合意、方式案。**Phase 2以降の前提** |
| 2. Migration Design・環境整備 | ODAA環境・HA・閉域・監視連携の構築、Security Review、Cutover・Rollback設計 | 未算定 | Design、Target環境 |
| 3. Remediation・変換／改修 | 権限・Grant、Timezone、Job、DB Link・DIRECTORY対応、接続設定変更 | 未算定 | 対応結果 |
| 4. 統合・性能・移行検証 | 回帰・Transaction・性能（35 Batch 01:00～04:00を含む）、同期、データ整合性 | 未算定 | Test結果 |
| 5. Migration Rehearsal | 本番相当のデータ量・変更量・Network条件で移行・切替・復帰を検証（必須） | 未算定（回数未定） | Rehearsal結果、承認済みRunbook |
| 6. Production Migration | 週末に書込み停止・最終同期・Switchover・DNS切替・業務再開（12時間以内） | 業務停止は最大12時間（要件）。所要は未実測 | 移行・切替結果 |
| 7. Post Migration Validation | データ・業務・性能・運用・Backup／Recoveryの確認、安定化 | 未算定 | Validation Report |
| 8. 後続Modernization（合意時） | DAO共通化、固有SQL整理、ファイル処理・Jobの外部化 | 別途（未算定） | 改善結果 |

期限は合意・プロジェクト開始から6か月以内です（E-001）。各Phaseの期間は、T-01工数の検証と未算定工程の算定（GAP-001）、体制確定（GAP-012）を経て設定します。

### 12.2 主要Milestone

| Milestone | 完了条件 |
| --- | --- |
| Assessment・Target DB合意 | 候補比較・推奨理由・条件・未評価事項・範囲を合意 |
| 重点PoC完了 | 方式の適用条件、同期・切替時間、ODAA構成の適合を確認 |
| Design・環境整備完了 | 構成・方式とNetwork・Security・運用方針を確定し、Security Reviewを完了 |
| Remediation・改修完了 | 必須対応（A-008～A-011）が完了し、必要なテストが実施可能 |
| 統合・性能テスト完了 | 合意した機能・整合性・性能基準を充足 |
| Rehearsal完了 | 12時間以内の停止、Runbook、Rollbackを確認 |
| Go／No-Go判定 | 必須条件を充足し、残存リスクの扱いを合意 |
| Production Migration完了 | 最終同期、切替、業務再開が完了 |
| Validation・引継ぎ完了 | データ・業務・性能・運用の正常性を確認 |

### 12.3 本番移行前の主要判定項目

| 判定項目 | 合格基準・Evidence | 判定／Owner |
| --- | --- | --- |
| 必須Remediation・DB／APL改修 | High事項（A-001～A-009）の完了記録 | 未判定／未定 |
| 機能・回帰・性能・整合性 | 合意済み基準（Baseline取得後に合意）と試験結果 | 未判定／未定 |
| Target・HA・Network・Security | Active-Standby HA、RTO／RPO 3時間、閉域、Security Reviewの完了 | 未判定／未定 |
| Migration Tool・同期 | 対応範囲、同期遅延、最終同期の完了条件 | 未判定／未定 |
| Rehearsal・Cutover時間 | 書込み停止から業務再開まで12時間以内 | 未判定／未定 |
| Runbook・体制・関係者合意 | 手順・役割・連絡・承認 | 未判定／未定 |
| Backup／Recovery／Rollback | 書込み開始後を含む復帰可否、判断期限、データ整合性 | 未判定／未定 |
| 残存リスク・Go／No-Go | 許容条件・判断者・期限 | 未判定／未定 |

---

## 13. 今後の推奨アクション

| Priority | 推奨アクション | 目的・完了条件 |
| --- | --- | --- |
| 1 | T-01のAI概算の検証、総工数・同一条件の3年総TCOの算定、候補比較と暫定推奨の顧客確認 | 推奨の確定または見直しの合意（GAP-001～003、029） |
| 2 | ODAAサービス・HA構成の確認、性能Baseline・Network・REDO量の取得 | 必須要件の評価が可能になること（GAP-004～007） |
| 3 | 移行方式PoC（Physical Online優先）とRollback方式の設計 | 方式の確定（GAP-008、009） |
| 4 | Security Reviewと権限・Grant・Timezoneの対応 | 必須Remediationの完了 |
| 5 | 統合・性能・整合性テスト | 業務・非機能要件の充足 |
| 6 | Runbook作成・Migration Rehearsal | 12時間以内の切替とRollbackの検証 |
| 7 | Go／No-Go・Production Migration | 本番移行・業務再開 |
| 8 | Post Migration Validation・合意した後続Modernization | 正常性・安定化・依存低減の効果確認 |

---

## 14. 総括

本Assessmentでは、現行Oracle Database（PRODDB）と関連Applicationについて、Oracle継続（T-01）とPostgreSQL（T-02）を、互換性、改修・移行工数、可用性、性能、Network、停止・切替時間、運用・コスト、Modernizationの観点で比較しました。

その結果、**Oracle Database 19c／Oracle Database@Azure（T-01）**を、**SQL／PL/SQL変換と業務コード改修を原則伴わず、データ損失ゼロ・Rollback・12時間停止・6か月期限という必須要件に対する不確実性が相対的に小さいこと**から、条件付きで暫定推奨します。対象システムは、**Targetサービスの必須要件適合、移行方式の成立、性能同等性、Rollbackの検証**を満たすことで、同Targetへの移行が**条件付きで可能**となる見込みです。ただし、**T-01工数の検証（現状はAI概算）、総移行工数と3年総TCO、Targetサービス・HA構成、性能Baseline、Network、移行Tool**が未確定であり、その結果によっては推奨がT-02に変わり得ます。このため総合判定は「再評価が必要」としました。

今後は、T-01のAI概算を検証し、工数・TCOを同一条件で算定して候補比較を確定させたうえで、**Physical Online方式（優先評価）**の適用条件確認、必須Remediation、移行後のModernization計画を具体化します。PoC・テスト・Rehearsalで実現性、性能、所要時間、Cutover・Rollbackを確認し、本番Migrationの実施判断につなげます。未解決事項の一覧は`assessment_gaps.md`を参照してください。

---

## Appendix A. Assessment Evidence

| Evidence ID | 資料・結果 | 対象候補・範囲／Version・条件 | 取得日・保管先 |
| --- | --- | --- | --- |
| E-001 | 顧客ヒアリング・移行／非機能要件 | 全候補／確定・既存情報・評価前提・未確認の区分あり | 取得日未記載・`input/hearing_sheet.md` |
| E-002 | Database Inventory・共通明細 | PRODDB／取得条件未記載 | 取得日未記載・`input/db_inventory.md` |
| E-003 | CPAT | T-01／Version未記載、4 Check | 取得日未記載・`input/cpat_result.json` |
| E-004 | Oracle DMS Assessment（E-DMS-001） | T-01／Version未記載、4指摘 | 取得日未記載・`input/dms_assessment.md` |
| E-005 | Ora2Pg（JSON） | T-02／v25.0、52 Schema集計、unit 5分 | 取得日未記載・`input/ora2pg_result.json` |
| E-006 | Ora2Pg（TXT、E-005と同一評価） | T-02／同上 | 取得日未記載・`input/ora2pg_report.txt` |
| E-007 | Application解析・依存関係 | 両候補／Repository・Commitは未提供 | 実施日未記載・`input/application_assessment.md` |
| E-008 | コスト比較（月額提示値。ダミー値） | T-01・T-02／実際の見積りではない | 取得日未記載・`input/TCOComp.txt` |
| — | PoC・テスト・Network検証 | 未実施 | — |

Tool適用条件を確認する際の参考原文： [Ora2Pg公式Documentation](https://ora2pg.darold.net/)／[Ora2Pg公式Repository](https://github.com/darold/ora2pg)。

## Appendix B. Assessment Finding詳細

推奨候補（T-01）の主要Findingの記録です。T-02のFindingは6.2・6.4に記載しています。

| 項目 | COMP-001 | COMP-002 | COMP-003 | COMP-004 | COMP-005 | COMP-006 |
| --- | --- | --- | --- | --- | --- | --- |
| 対象 | USR-001～016（3 PDB） | GRT-001～006 | TZ-001（PRODDB） | JOB-001～008（SALES_PDB） | IDX-DUP-001～002 | RMP-001 |
| Tool／実行条件 | CPAT（Version未記載） | CPAT、DMS | CPAT | CPAT、DMS（Ora2Pg・APLも同一対象） | DMS | DMS |
| 生Result | Review Required | Review Required | Review Required | Review Suggested | Review Suggested | Review Suggested |
| 共通分類 | Review Required | Review Required | Review Required | Review Suggested | Review Suggested | Review Suggested |
| Impact | 最小権限要件、権限欠落 | 業務アクセス障害 | 日時データ | Batch Window・二重実行 | 容量・性能 | リソース制御 |
| Recommendation | 必要Grantへの置換と試験 | 再作成とアクセス試験 | Version確認と影響調査 | 停止・再開・二重実行防止 | 継続・削除判断 | 制御方式の確認 |
| 対応管理 | A-008 | A-008 | A-009 | A-010 | A-012 | A-010 |
| 完了条件 | 全件の権限確認と代表業務アクセス試験 | 6件の権限がTargetで確認済み | 対応要否と確認結果の記録 | 8件の切替・再実行・監視の実機確認 | 判断と検証結果の記録 | 設定方針と性能確認の記録 |
| Status | 未実施 | 未実施 | 未検証 | 明細整合のみ確認、実行試験未実施 | 削除承認なし、性能未検証 | 未検証 |

## Appendix C. 前提条件・制約事項

- 本Assessmentは、2026-11-02時点の`input/`の情報に基づきます。各Inputの取得日は未記載です。
- 候補DB・サービスの仕様、Version、Region、価格は未確定・未確認です。確定した時点で推奨を再評価します。
- Toolの対象範囲・権限・設定・Versionにより結果は変わります。問題未検出やInvalid＝0は、業務同等性・性能・移行成功を保証しません。
- 工数はTool参考値、Inputの補正概算（T-02）、Rules 6-1に基づくAI概算（T-01。分析上の仮定・未検証）、未算定工程を区別し、重複計上していません。算定済み小計・AI概算を総移行工数とは扱いません。
- TCOComp（E-008）の金額はダミー値（サンプル値）です。本Reportの金額（40万円／18万円、1,440万円／648万円、差792万円）は評価手順を示すための参考計算であり、実際の費用比較には使用できません。また、月額単純累計は3年総TCOではなく、同等構成・同一費目であることも確認されていません。
- 性能・同期・業務停止時間は未検証です。本番相当の条件で検証します。
- 顧客名、評価観点の重み付け、推奨への合意は未取得です。
- Detailed Migration Plan、Runbook、Cutover・Rollback Procedure、詳細改修・HA設計は後続工程で具体化します。

