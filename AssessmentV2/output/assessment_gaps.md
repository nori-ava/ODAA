# Assessment Gaps／未確認・未評価事項

| 管理項目 | 内容 |
| --- | --- |
| 対象 | Sales Management System／PRODDB |
| 対応Report | `assessment_report.md` v2.1（2026-11-02） |
| 評価前提 | 暫定推奨：T-01 Oracle継続（Oracle Database@Azure）。代替有力候補：T-02 PostgreSQL。T-03 SQL Serverは未評価 |
| 総合判定／総合Readiness | 再評価が必要／Amber（未評価領域を含む） |

> 本ファイルは、Report内の前提条件、未確認事項、Risk、Remediationと同じGAP-IDで対応しています。未解決のGapを確認済み・対応済みとして扱わないでください。

## 1. Gap一覧（意思決定への影響順）

| ID | 未確認・未評価事項 | 関連評価項目（Report） | 不足しているEvidence | 評価・推奨結果への影響 | 必要な追加確認・対応 | Priority |
| --- | --- | --- | --- | --- | --- | --- |
| GAP-001 | T-01の工数はAI概算（DB・APL・試験の3区分で約28～58人日、確度：低）のみで、単位工数は未検証。性能試験・基盤・移行・PMは未算定 | 5.2、5.3、6.7、R-005、A-001 | 単位工数の実績・社内標準による裏付け、DataSource数・環境数、試験ケース数・回数、性能試験の範囲 | 候補間の総工数比較と6か月期限への適合の確度が低い | 担当者がAI概算の内訳（Report 6.7）を検証し、未算定工程を含めてT-02と同一の作業区分でWBSを作成する | High |
| GAP-002 | T-02の未算定工程（基盤・Network・Security・運用、移行設計・同期・Rehearsal・切替、PM等）と総移行工数 | 5.2、6.7 | 候補構成、方式・Tool、体制 | 算定済み小計75～115人日しかなく、総工数が確定できない | 同上 | High |
| GAP-003 | 3年間（36か月）総TCO | 5.2、5.3、R-010、A-001 | 価格基準日・見積出典、構成の同等性（TCOCompの「OracleEE／HA／8CPU／1.2TB」が両候補に共通か）、ライセンス・運用・Network費の包含範囲、税・割引・為替、人日単価、予算上限、現行契約額 | 推奨を見直す主要な条件。月額単純累計の差792万円は参考値にとどまる | 同一費目・同一期間で総TCOを算定する（TCOComp第6章の定義） | High |
| GAP-004 | Targetサービス・構成（T-01：ODAAのサービス種別・Region・Active-Standby HA構成・3 PDB対応・RU。T-02：サービス・Version・HA） | 5.1、5.4、8.1、R-001、A-002 | サービス仕様、構成案、責任分界 | 可用性・Security・運用・コストの評価が未評価のまま | 候補ごとに構成を仮置きから確定し、仕様を確認する | High |
| GAP-005 | 現行性能Baseline（応答時間・処理量・同時接続・Batch所要時間）と判定幅 | 5.2、8.1、R-002、A-003 | 実測資料（通常時・ピーク時） | 性能適合が未評価。Green判定はできない | Baselineを取得し、判定幅を合意する | High |
| GAP-006 | Network（実効帯域・遅延・閉域接続）とApplication（WebLogic）の配置 | 5.2、5.4、7.1、R-003、A-004 | 測定結果、配置方針 | 方式の所要時間、性能、DB Link経路が評価できない | 帯域・遅延を測定し、配置方針を確定する | High |
| GAP-007 | ピーク更新量・REDO生成量（日次増加5 GBは差分同期量として扱わない） | 4.2、7.2、R-003、A-004 | 更新・削除を含む変更量の実績 | 同期の追随性と最終同期時間を評価できない | AWR等の実績を取得する（取得方法は顧客と確認） | High |
| GAP-008 | 移行方式・Tool・ライセンスの適用条件（Physical Online：RU整合・TDE Wallet・Timezone・PDB・Storage。Logical：CDC Tool・対象型・DDL。T-02：CDC Tool） | 7.2、7.3、R-003、A-005 | 製品仕様、ライセンス、PoC結果 | 推奨方式を確定できない | 方式PoCを実施し、適用条件を確認する | High |
| GAP-009 | Target書込み開始後を含むRollbackの方式・判断期限・データ保全 | 7.3、8.1、R-004、A-006 | 設計案、Rehearsal結果 | データ損失ゼロ・Rollback必須要件への適合が未評価 | 復帰方式を設計し、Rehearsalで検証する | High |
| GAP-010 | HA・RTO／RPO 3時間の実現性と、DR要件の確定（「不要」とあるが情報区分が「既存情報／未確定」） | 2.3、4.4、5.4、R-001 | 構成仕様、顧客の確定回答 | 可用性が未評価。DR要否によって構成・コストが変わる | DR要否を顧客と確定し、HA構成で目標を充足できるか確認する | High |
| GAP-011 | Security要件（暗号化方式、最小権限〔16 UserのSELECT ANY TABLE〕、監査、閉域）とSecurity Review計画 | 5.2、8.1、R-001、A-007 | 候補ごとの仕様、Review計画 | Security ReviewはT-01でAmber、T-02で未評価。移行前の完了が必須 | Security Reviewを計画・実施する | High |
| GAP-012 | 体制（PM・基盤担当の確保、各担当の稼働率）と6か月期限の成立性 | 4.4、6.7、R-005 | 体制表、稼働率 | 期限適合がいずれの候補も未確認 | 体制を確定し、WBSと突合する | High |
| GAP-013 | Backupポリシーの詳細（保持期間・取得頻度・復旧目標・復旧実績） | 4.4、5.4、8.1 | 顧客資料 | 運用領域が未評価 | ポリシーの詳細を取得し、候補ごとの適合を確認する | Medium |
| GAP-014 | Timezone Version（Target側の実Version。42は仮値）と対象日時データ | 5.5、COMP-003、R-009、A-009 | Targetサービス仕様、対象列の調査 | 日時データへの影響と対応要否が未確定 | Target Versionを確認し、影響を調査する | Medium |
| GAP-015 | DB Link 4本（T-01：Targetからの接続性・認証・経路。T-02：代替方式と鮮度の合意） | COMP-007、R-007、A-010 | 接続先の所在・Network、鮮度要件・外部契約 | 外部Master参照の継続方式が未確定 | 接続条件を確認し、鮮度について合意する | Medium |
| GAP-016 | DIRECTORY・UTL_FILE（T-01：Targetサービスのファイルアクセス可否。T-02：代替方式） | COMP-008、R-007、A-010 | サービス仕様 | Export・Import処理の継続方式が未確定 | 仕様を確認し、必要に応じて外部化する | Medium |
| GAP-017 | DB内Job 8件の詳細スケジュール・実行時間・PDB横断依存（外部Batch 27件・DB内8件の内訳はApplication評価上の前提） | COMP-004、R-007、A-010 | スケジュール定義、実行履歴 | Batch Window内での完了と切替手順が未評価 | 実行履歴を取得し、依存関係を確認する | Medium |
| GAP-018 | Application Repository・Commitが未提供。全件の検出明細、動的SQLの生成パターン、Runtime分岐 | 6.5、6.8 | Repository・検索ログ | 改修範囲の確度（T-02は特に大きい）。T-01でも改修不要を確定できない | 実Repositoryで照合・解析する | Medium（T-02選定時はHigh） |
| GAP-019 | WebLogic・JDBC Driverの適合（Version、XA利用有無） | 6.5、APP-001、A-011 | サポートマトリクス、設定 | 接続・Transactionの適合が未確認 | 仕様を確認し、接続試験を行う | Medium |
| GAP-020 | DNS TTL、WebLogic Poolの再接続挙動 | APP-010、R-008、A-011 | 設定値、試験結果 | 切替手順・停止時間に影響 | 切替試験を行う | Medium |
| GAP-021 | 運用（監視基盤連携、運用スキル、Oracle・Microsoft・顧客の責任分界） | 5.2、5.4、8.1 | 運用設計方針 | 運用領域が未評価 | 候補ごとに運用モデルを確認する | Medium |
| GAP-022 | 試験範囲（ケース数・環境・回数） | 6.7、8.1 | 試験計画 | 試験工数（T-01）を算定できない | 試験計画を作成する | Medium |
| GAP-023 | Resource Manager Plan（SALES_RESOURCE_PLAN）のTargetでの扱い | COMP-006、A-010 | サービス仕様 | 性能制御の方式が未確定 | 仕様を確認する | Low |
| GAP-024 | 重複Index 2組の継続・削除判断 | COMP-005、A-012 | 利用状況・性能影響 | 移行可否への影響は小さい | 判断を記録する | Low |
| GAP-025 | Evidenceのメタ情報（CPAT・DMSのVersion、全Inputの取得日・実行条件・権限） | 3.4、Appendix A | 実行記録 | Evidenceの追跡性・鮮度が確認できない | メタ情報を追記する | Medium |
| GAP-026 | Ora2PgのSchema別内訳、全11,602 Objectの明細（Inventory側も未掲載） | 2.1、6.4 | 明細 | T-02の変換範囲をSchema単位で把握できない | 明細を取得する | Low |
| GAP-027 | SQL Server（T-03）を候補範囲に含めるか | 5.1、6.4 | 顧客回答、評価Evidence | 候補比較の網羅性（未評価のまま。不適合とは判断していない） | 顧客と範囲を確認し、含める場合は評価する | Low |
| GAP-028 | **解消（v2.1）**：`input/arc.md`は空ファイルだったため、Repositoryから削除した | 3.1 | — | なし | なし | — |
| GAP-029 | 評価観点の重み付けと推奨に関する顧客合意 | 5.3、13 | 合意記録 | 推奨は定性比較による暫定 | 顧客と合意する | Medium |
| GAP-030 | 外部Interface 6本の詳細（SFTP 4本・HTTPS 2本はApplication評価上の前提） | 4.3、6.5 | Interface一覧 | 回帰試験の範囲 | 一覧を確定する | Low |

## 2. 未評価領域一覧（Reportの判定との対応）

| 領域 | Report上の判定 | 未評価の理由 | 関連GAP |
| --- | --- | --- | --- |
| 非機能要件適合性（全体） | 未評価（1.2） | Baseline・HA構成・Networkが未確定 | GAP-004～006、010 |
| Target Environment・HA／DR | 未評価（8.1） | サービス・構成が未確定 | GAP-004、010 |
| 性能・容量 | 未評価（5.2、8.1） | Baselineが未提供 | GAP-005 |
| Network | 未評価（5.2、8.1） | 帯域・遅延・配置が未確認 | GAP-006 |
| Migration Tool・初期ロード／CDC | 未評価（8.1） | 方式・Tool・変更量が未確認 | GAP-007、008 |
| Operation・Backup／Recovery | 未評価（8.1） | Backupポリシーの詳細・運用モデルが未確認 | GAP-013、021 |
| 停止・切替時間、データ同期・整合性・Rollback | 未評価（5.2） | 未実測・未設計 | GAP-006～009 |
| コスト／TCO | 未評価（5.2） | 総TCOの算定根拠がない | GAP-003 |
| T-01の移行工数 | AI概算のみ（6.7）。性能試験・基盤・移行・PMは未算定 | 単位工数が未検証 | GAP-001 |
| T-02の総移行工数 | 未算定（6.7） | 未算定工程がある | GAP-002 |
| T-02のSecurity・運用 | 未評価（5.2） | Toolの評価対象外、仕様未確認 | GAP-004、011、021 |
| T-03 SQL Server | 未評価（5.1） | 評価Evidenceがない | GAP-027 |
| PDB単位の段階移行 | 未評価（7.2、11） | PDB横断依存が未検証 | GAP-017 |

## 3. Input間の差異・整合確認事項

| ID | 内容 | 判断 | 評価への影響・扱い |
| --- | --- | --- | --- |
| DIFF-001 | `ora2pg_result.json`と`ora2pg_report.txt`は同一評価の別形式 | 整合 | 統合して扱い、Finding・costは二重計上していない |
| DIFF-002 | Ora2Pg工数の表示：23人日（7時間／日・切上げ）と20人日（8時間／日換算）。いずれも160時間 | 整合（換算差のみ） | 加算しない。T-02のDB変換25～40人日に包含 |
| DIFF-003 | DB内Job件数：Inventory・CPAT・DMS・Ora2Pg・Applicationとも8件（JOB-001～008）。業務Batchは35件（DB内8＋外部27） | 整合（v1.0のDIFF-002は解消） | 明細の一致のみを確認。動作・所要時間は未検証（GAP-017） |
| DIFF-004 | Object総数・容量：Inventory（11,602件でOra2Pgと一致と記載、1.2 TB）とOra2Pg（11,602、1,200,000 MB） | 整合 | 全Objectの明細は未掲載（GAP-026） |
| DIFF-005 | Export外Grant：CPAT-002とDMS-001は同一の6件（GRT-001～006） | 整合 | 1作業として計上（COMP-002） |
| DIFF-006 | TCOCompの構成記載「OracleEE／HA／8CPU／1.2TB」が両候補に共通かどうか不明 | 未解決 | 月額は参考値にとどめる（GAP-003） |
| DIFF-007 | DR：要件は「不要」だが、情報区分は「既存情報／未確定」 | 未解決 | DR要否を確定するまで構成・コストは暫定（GAP-010） |
| DIFF-008 | CPAT-003の比較Target Timezone Version 42は仮値（target_service_verified＝false） | 未解決 | 影響を確定しない（GAP-014） |
| DIFF-009 | v1.0 ReportのT-01限定概算「12～24人日」は、Input（`application_assessment.md`第8章ではT-01は全区分未算定）に根拠がない | 本版で修正 | v2.0で不採用とした。v2.1では、改定後のRules 6-1に従い、作業項目ごとの内訳を示したAI概算（約28～58人日）に置き換えた（GAP-001） |
| DIFF-010 | Interface内訳（SFTP 4本・HTTPS 2本）とBatch内訳は、Application評価では「前提」と記載 | 未解決 | Inventoryの明細とは一致。外部Interfaceの一覧は未確定（GAP-030） |

## 4. Rules・Inputへの改善提案（Assessment中は変更していません）

| ID | 対象 | 内容 | 理由 |
| --- | --- | --- | --- |
| IMP-001 | `rules/assessment_rules.md` 6-1 | **対応済み（2026-11-02）**：作業項目ごとに単位工数を仮定する「AI概算（分析上の仮定・未検証）」を許可するよう改定した。将来、実績・社内標準に基づく単位工数を示すInputを用意すれば、AI概算を置き換えられる | 改定前は、算定要求と「根拠のない固定工数」の禁止が両立せず、T-01が未算定になっていた |
| IMP-002 | `rules/assessment_rules.md` 第2章 | **対応済み（2026-11-02）**：空ファイル`arc.md`を削除したため、Rulesの変更は不要になった | — |
| IMP-003 | `rules/assessment_rules.md` 第4・8章 | 重大度の生判定がないTool（Ora2Pg）から共通分類への対応基準と、移行複雑度（Low／Medium／High）の基準の追加を提案 | 本ReportではAgentが判定理由を明記して分類したが、基準がRulesにない |
| IMP-004 | `rules/assessment_rules.md` 第2章 | `TCOComp.txt`の説明「ODAAvsPostGre」が候補範囲を限定するようにも読める。候補範囲（SQL Server等）を合意する手順の明記を提案 | T-03の扱いが曖昧（GAP-027） |
| IMP-005 | `rules/assessment_rules.md` 第4章 | 主要必須要件（性能・HA等）の一部が未評価の場合に、総合Readinessを「Amber」とするか「未評価／判断保留」とするかの境界の明確化を提案 | 本ReportはAmber（未評価領域を含む）とし、総合判定を「再評価が必要」としたが、解釈の余地がある |
| IMP-006 | `input/hearing_sheet.md` | お客様名、予算上限、現行契約額、WebLogicの配置方針、ピーク更新量、DR要否の確定回答を回答項目として追加することを提案 | Gapの主要因（GAP-003、006、007、010） |

## 5. Reportとの整合確認

- Report 1.4・5.3の「推奨の条件」「未評価事項」は、GAP-001～GAP-011、GAP-029と対応しています。
- Report 8.1のReadinessで「未評価」とした領域は、本ファイル第2章とすべて一致しています。
- Report 9章のRisk（R-001～R-010）と10章のRemediation（A-001～A-012）は、関連するGAP-IDで本ファイルと相互に参照できます。
- 未解決のGapはReport上でも「未確認」「未評価」「未算定」として扱い、確認済み・対応済みとは記載していません。
- 推奨（T-01暫定）、総合判定（再評価が必要）、総合Readiness（Amber）は、ReportとGapsで同一です。
