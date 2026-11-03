# Oracle Database 移行アセスメント報告書

## Oracle Migration Assessment Report

| 管理項目 | 内容 |
| --- | --- |
| お客様／対象システム | [お客様名／システム名] |
| 報告日／評価基準日 | [日付]／[日付] |
| 報告書Version／作成者 | [Version]／[作成者] |
| 推奨Target DB／Platform | [DB製品・Version]／[サービス・構成] |

> 記入要領：角括弧内は案件ごとに記入します。未確認事項は「未評価」、対象に該当しない事項は「対象外」とし、理由を記載します。候補DBは案件の検討範囲に合わせて設定し、PostgreSQLとSQL Serverの両方を必須対象とはしません。第5・6章は移行先候補の比較・推奨に使用し、第7～14章は第5章で推奨したDB・Platformを前提として記載します。複数DBの場合は対象DBごとに推奨先を明示します。

---

## 1. Assessment結果サマリー

### 1.1 本Assessmentの目的

本Assessmentは、現行Oracle Databaseを中心に、関連するApplication、Interface、Batchおよび運用の依存関係を評価し、クラウド移行先として適切なTarget DBと移行方針を推奨することを目的としています。

Oracle継続利用（Oracle Database@Azure等）およびPostgreSQL、SQL Server等の他DBから、合意した候補を比較します。DB・Applicationの非互換の程度、改修・移行工数、可用性、性能、Network、許容停止時間、コストおよびModernization効果を総合的に評価します。

Oracle標準Tool、Ora2Pg等の移行・変換Tool、Application解析、ヒアリングおよび必要な技術検証の結果を統合し、推奨Target DBを前提とした移行方式、Readiness、Risk、RemediationおよびHigh-Level Migration Planを整理します。

### 1.2 総合評価

| 評価項目 | 評価 | 評価概要・根拠 |
| --- | --- | --- |
| 推奨Target DB／Platform | [DB／サービス・構成] | [主要な選定理由] |
| 移行実現性 | Green / Amber / Red / 未評価 | [必須条件・未解決課題] |
| DB互換性 | Green / Amber / Red / 未評価 | [データ型・SQL・PL/SQL等] |
| Application互換性 | Green / Amber / Red / 未評価 | [接続・SQL・トランザクション等] |
| 非機能要件適合性 | Green / Amber / Red / 未評価 | [可用性・性能・Network等] |
| 移行準備状況 | Green / Amber / Red / 未評価 | [推奨DBに対するReadiness] |
| 移行複雑度／業務影響 | Low / Medium / High / 未評価 | [改修範囲・停止時間・依存関係] |
| Modernization方針 | [同時実施／段階実施／当面保留] | [対象と期待効果] |
| 総合判定 | 移行可能 / 条件付き移行可能 / 再評価が必要 / 未評価 | [判定理由・条件] |

**判定基準：** Green＝評価した必須要件を満たし重大な未解決課題なし、Amber＝対応または検証を条件として適合、Red＝必須要件未達または重大課題に対する実行可能な対応策が未確立。情報不足は「未評価」とし、Greenに含めません。重大な必須要件の未達を平均点で相殺せず、未評価事項が意思決定に与える影響を明示します。

### 1.3 Assessment結果の要点

| 論点 | 結果サマリー |
| --- | --- |
| 候補DB比較と推奨理由 | [候補間の主要な差・推奨理由・代替候補を選ばない理由] |
| DB・Applicationの非互換 | [重大課題・影響範囲・改修方針] |
| 移行・改修工数とコスト | [概算範囲・主な工数要因・見積確度] |
| Modernization | [PL/SQLの配置見直し、DB依存低減等の対象・効果] |
| 移行要件への適合 | [可用性・性能・Network・停止時間等の充足状況] |
| 推奨移行方式と準備状況 | [方式・条件・主要な未完了事項] |
| 次のステップ | [候補確定に必要なPoC／Remediation／Rehearsal] |

### 1.4 推奨方針

**推奨Target DB： [DB製品・Version]**  
**推奨Target Platform： [クラウドサービス・Region・構成]**  
**推奨移行方式： [方式・利用Tool・同期／切替方針]**

[必須要件の充足、非互換対応、総工数・コスト、運用適合性、Modernization効果を踏まえた推奨理由を記載]

| 推奨の条件・優先確認事項 | 必要な対応／検証 | 未達時の方針 |
| --- | --- | --- |
| [主要課題1] | [対応・PoC] | [代替候補／方式の再評価] |
| [主要課題2] | [対応・PoC] | [対応方針] |
| [主要課題3] | [対応・PoC] | [対応方針] |

---

## 2. Assessmentの対象・前提条件

### 2.1 Assessment対象

| 項目 | 内容 |
| --- | --- |
| 対象システム／対象Database | [名称・一覧] |
| 対象Application／Interface／Batch | [名称・Repository・対象範囲] |
| 対象環境 | Production / Test / Development |
| Source DB／Platform | [Oracle Version・Edition／OS・基盤] |
| 移行先候補DB | [Oracle／PostgreSQL／SQL Server／その他から合意した候補] |
| 候補Platform | [DBごとのクラウドサービス・Version・構成] |
| Assessment実施期間 | [期間] |
| 対象Version・情報基準日 | [DB・Application・ToolのVersion／取得日] |
| 評価対象データ／コード範囲 | [Schema・Object・Repository・除外範囲] |

### 2.2 Assessment範囲

| 評価領域 | 対象範囲 |
| --- | --- |
| 現行DB | Version・Edition・Patch、容量、Schema・Object、NLS、Feature・Option、負荷、HA／DR・運用 |
| Application | DB接続・Driver・ORM、埋込みSQL・動的SQL、PL/SQL呼出し、トランザクション、Interface・Batch依存 |
| Tool分析 | 適用可能なOracle標準Tool、Ora2Pg等の結果、変換試行、コード解析結果の確認・統合 |
| 候補比較 | DB・Application非互換、改修・移行工数、可用性、性能、Network、停止時間、Security、運用・コスト |
| Modernization | PL/SQLのDB側継続／Application側分離、DB依存低減、マネージドサービス活用等の適合性・優先順位 |
| 推奨先の移行方針 | 移行方式、Risk・Constraint、Remediation、Readiness、Wave、High-Level Migration Plan |

### 2.3 対象外・後続工程で詳細化する事項

Application改修の詳細設計・実装、本番Migration作業、Detailed Migration Runbook、分単位のCutover Plan、詳細Performance Tuning、詳細HA／DR設計、全面的な機能・回帰テスト、詳細Rollback Procedureは後続工程で具体化します。ただし、これらの必要性、概算工数、評価・検証方針は本Assessmentで整理します。

---

## 3. Assessment実施方法

### 3.1 Assessmentで利用する情報

顧客ヒアリング、Database Inventory、DB設定・Data Dictionary・負荷情報、Applicationコード・構成、Interface・Batch依存関係、Assessment Tool結果、変換試行・PoC結果、候補Platform情報、Security・Network・運用要件、顧客固有の制約・標準を使用します。

### 3.2 使用するAssessment Tool

| Tool／方法 | 主な利用目的 | 適用候補・範囲 | Evidence ID |
| --- | --- | --- | --- |
| Oracle CPAT | Oracle移行の互換性・事前課題確認 | [サポート対象となるOracle移行先・構成] | [E-xxx] |
| Oracle Database Migration Service Assessment | 当該サービスの移行互換性・固有条件確認 | [適用可能な移行先・方式] | [E-xxx] |
| Ora2Pg | PostgreSQL向けDB Object・PL/SQLの変換課題、移行難易度・変換工数の参考値確認 | [Schema・Object・解析対象コード] | [E-xxx] |
| SQL Server向け評価・変換Tool等 | SQL Server向けSchema・コード変換課題、対応範囲確認 | [採用Tool・Version・対象] | [E-xxx] |
| SQL／Data Dictionary Query | DB構成・Object・Feature・実利用の確認 | [対象DB] | [E-xxx] |
| Application解析／GitHub Copilot等 | Oracle依存箇所の抽出、影響分析・改修候補の整理支援 | [Repository・解析範囲・実行条件] | [E-xxx] |
| Additional Validation Script／変換試行・PoC | 顧客固有条件、挙動・性能・接続性・移行時間の検証 | [検証条件・サンプル] | [E-xxx] |

Toolは対象DB・Version・移行先への適用条件を確認して選定します。CPAT／Oracle DMSの結果を他DBへの互換性評価に流用せず、Ora2Pgの評価をSQL Serverの評価に読み替えません。AIによる解析結果は根拠となるコード・設定を確認し、必要な技術検証を行ってから評価に反映します。

### 3.3 Assessmentの進め方

1. 現行環境・移行目的・必須要件・候補DBの確認
2. Database InventoryとApplication・依存関係の整理
3. 候補ごとのDB・Application互換性分析、Tool実行・結果統合
4. Modernization方針と改修・移行・テスト工数の概算
5. 可用性・性能・Network・停止時間・コスト等の比較、必要な検証
6. Target DB・Platformの推奨と条件・代替候補の整理
7. 推奨DBを前提とした移行方式・Readiness・Risk・Remediationの評価
8. High-Level Migration Plan・Wave・次のアクションの策定

### 3.4 評価Evidenceと確認範囲

| Evidence ID | 情報／Tool・Version | 取得日・実行条件 | 対象・Coverage | 制限・未確認事項 |
| --- | --- | --- | --- | --- |
| E-001 | [情報源] | [日時・権限・設定] | [対象／母数／解析済み範囲] | [未取得・除外・サンプル評価] |
| E-002 | [情報源] | [条件] | [範囲] | [制限] |

---

## 4. 現行環境の整理

### 4.1 Database構成

| 項目 | 現行環境 |
| --- | --- |
| Database Name／DB Unique Name | [名称] |
| Oracle Version／Edition／RU・Patch | [構成] |
| OS／Version／Platform | [構成] |
| Database Size／主要Schema | [容量・名称] |
| Character Set／NCHAR／NLS | [設定] |
| CDB／Non-CDB／PDB数 | [構成] |
| Single Instance／RAC | [構成] |
| ARCHIVELOG／FORCE LOGGING | [Enabled／Disabled] |
| TDE／Wallet | [利用状況・管理方法] |
| Data Guard／GoldenGate／ASM | [利用状況] |
| 使用Feature・Option | [実利用・代替が必要な機能] |

### 4.2 Database利用状況

| 項目 | 内容・測定条件 |
| --- | --- |
| Schema／Table／Index数 | [件数] |
| View／Materialized View／Sequence数 | [件数] |
| Package／Procedure／Function／Trigger数 | [件数・コード規模] |
| 最大Table Size／LOB | [容量・利用状況] |
| Daily Data Growth／変更量 | [容量・ピーク時変更量] |
| Peak Transaction／同時接続 | [指標・取得期間] |
| CPU／Memory／I/O／主要SQL | [通常・ピーク・業務繁忙時] |
| Batch Window／Maintenance Window | [時間帯・許容時間] |
| Backup／Recovery／HA／DR | [方式・現行RTO／RPO・実績] |

### 4.3 Application・外部依存関係

| 項目 | 内容 | Migration／他DB化への影響 |
| --- | --- | --- |
| Application／言語・Framework | [一覧・Version] | [改修範囲] |
| DB Driver／接続方式／ORM | [JDBC・ODP.NET等／設定] | [Driver・Dialect・接続変更] |
| SQL／PL/SQL呼出し | [埋込み・動的SQL・Package] | [変換・代替処理] |
| Transaction | [境界・分離レベル・分散処理] | [挙動・整合性への影響] |
| Middleware／Batch／Scheduler | [構成] | [ジョブ・処理変更] |
| DB Link／External Interface | [依存先・方式] | [接続・連携の変更] |
| File Transfer／外部ファイル利用 | [構成] | [代替・配置変更] |
| Monitoring／Backup／DR | [構成] | [運用変更] |
| External Authentication／Security | [構成] | [認証・権限変更] |

### 4.4 移行・非機能要件

| 要件 | 目標・制約 | 必須／希望 | 根拠・合意状況 |
| --- | --- | --- | --- |
| 可用性／HA／DR | [SLA・RTO・RPO・障害範囲] | [必須／希望] | [参照] |
| 性能 | [応答時間・TPS・Batch完了時間] | [必須／希望] | [参照] |
| Network | [接続経路・遅延・帯域・閉域要件] | [必須／希望] | [参照] |
| 許容業務停止時間 | [Application停止～業務再開の上限] | [必須／希望] | [参照] |
| 切替・同期／データ整合性 | [切替Window・許容同期遅延・欠損許容] | [必須／希望] | [参照] |
| Security／Compliance | [認証・暗号化・監査・データ所在地] | [必須／希望] | [参照] |
| 運用／保守 | [監視・Backup・人材・サポート] | [必須／希望] | [参照] |
| 予算／期限／契約 | [上限・更改期限・ライセンス条件] | [必須／希望] | [参照] |
| Modernization目標 | [DB依存低減・保守性・運用改善等] | [必須／希望] | [参照] |

---

## 5. 移行先候補の比較・推奨

### 5.1 候補DB・Platform概要

DB製品名だけでなく、Version・サービス・HA構成・Region等を具体化した候補同士を比較します。表の候補は案件の合意範囲に合わせて追加・削除します。

| 候補ID | Target DB／Version・Edition | Platform／サービス | Region・HA／DR構成案 | 検討目的・前提 |
| --- | --- | --- | --- | --- |
| T-01 | Oracle [Version・Edition] | [Oracle Database@Azure等] | [構成] | [既存資産活用等] |
| T-02 | PostgreSQL [Version] | [採用候補サービス] | [構成] | [他DB化等] |
| T-03 | SQL Server [Version・Edition] | [採用候補サービス] | [構成] | [他DB化等] |

### 5.2 候補比較表

各候補欄には「評価＋根拠／概算値」を記入します。非互換は件数だけでなく、重要業務への影響、改修難易度およびテスト範囲を評価します。

| 比較観点 | 要件・評価基準 | T-01 | T-02 | T-03 |
| --- | --- | --- | --- | --- |
| DB非互換の程度 | [データ型・SQL・PL/SQL・Feature・代替可能性] | [評価・根拠] | [評価・根拠] | [評価・根拠] |
| Application非互換の程度 | [Driver・ORM・SQL・Transaction・Interface] | [評価・根拠] | [評価・根拠] | [評価・根拠] |
| 改修・移行工数 | [DB変換＋APL改修＋テスト＋基盤＋移行準備／実施、人日範囲] | [概算・確度] | [概算・確度] | [概算・確度] |
| 可用性／HA／DR | [SLA・RTO・RPOの適合性] | [評価・根拠] | [評価・根拠] | [評価・根拠] |
| 性能・拡張性 | [重要SQL・TPS・応答・Batch・容量] | [評価・検証状況] | [評価・検証状況] | [評価・検証状況] |
| Network・配置 | [APLとの遅延・帯域・接続性・転送量] | [評価・根拠] | [評価・根拠] | [評価・根拠] |
| 停止・切替時間 | [初期ロード・同期・切替・検証・業務再開] | [想定・確度] | [想定・確度] | [想定・確度] |
| データ同期・整合性 | [CDC適用・対象型／Object・同期遅延・検証] | [評価・根拠] | [評価・根拠] | [評価・根拠] |
| Security／Compliance | [認証・暗号化・監査・所在地] | [評価・根拠] | [評価・根拠] | [評価・根拠] |
| 運用・サポート | [監視・Backup・保守・既存スキル] | [評価・根拠] | [評価・根拠] | [評価・根拠] |
| コスト／TCO | [移行・改修費＋共通期間の運用費・ライセンス・通信費] | [概算・前提] | [概算・前提] | [概算・前提] |
| Modernization効果 | [DB依存低減・保守性・運用負荷・期待KPI] | [効果・追加工数] | [効果・追加工数] | [効果・追加工数] |
| 総合評価 | [必須要件・未評価事項・主要な利点／制約] | [推奨／条件付き／非推奨／保留] | [判定] | [判定] |

### 5.3 推奨Target DB・選定理由

まず必須要件への適合を確認し、重大な未達・未評価事項を明示します。そのうえで顧客が重視する観点による利点・制約を比較して推奨します。重み付き採点を用いる場合は、観点・重み・採点基準を合意し、未評価の扱いを記録します。

| 項目 | 内容 |
| --- | --- |
| 推奨候補 | [T-xx／DB／Platform／構成] |
| 主な選定理由 | [要件・互換性・総工数・TCO・Modernizationとの対応] |
| 許容する制約・Trade-off | [課題と許容理由] |
| 推奨の前提条件 | [Remediation・PoC等] |
| 未評価事項・推奨の確度 | [不足情報・結果によって変わる判断] |
| 代替候補／非採用理由 | [候補・理由・再検討条件] |
| 顧客合意状況 | [合意／暫定・確認者・日付] |

### 5.4 推奨Target Environment概要

| 項目 | 推奨構成・条件 |
| --- | --- |
| Target DB／Version／Edition | [構成] |
| Platform／サービス／Region | [構成] |
| Capacity／Storage／拡張方針 | [構成・Sizing根拠] |
| HA／Backup／DR／RTO・RPO | [構成・目標] |
| Application配置／Network Connectivity | [接続経路・遅延・帯域] |
| Security／認証・権限 | [要件・構成] |
| Monitoring／Operation Model | [運用方式・責任分界] |

### 5.5 Source／推奨Target差分評価

| 評価項目 | Source | 推奨Target | 影響・Gap | 対応要否・Finding ID |
| --- | --- | --- | --- | --- |
| DB製品・Version・Edition | [現行] | [推奨] | [差分] | [対応] |
| データ型・文字／日時・NULLの扱い | [現行] | [推奨] | [差分] | [対応] |
| SQL・PL/SQL・DB Feature | [現行] | [推奨] | [差分] | [対応] |
| Application接続・Transaction | [現行] | [推奨] | [差分] | [対応] |
| OS／Storage／Network | [現行] | [推奨] | [差分] | [対応] |
| Security／Backup／HA・DR／Monitoring | [現行] | [推奨] | [差分] | [対応] |

---

## 6. DB・Application互換性およびModernization評価

### 6.1 候補別Compatibility評価概要

候補ごとのDB・Application解析結果を、第5章の比較・推奨の根拠として整理します。複数Toolが同じ課題を指摘した場合は統合Finding IDに集約し、Toolの生の判定と報告書の評価を併記します。チェック件数・Object件数・コード箇所数は区別し、解析範囲が異なるToolの件数を単純比較しません。

| 候補 | 評価領域・Coverage | Critical | Review Required | Review Suggested | Informational | Passed | 未評価 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [T-xx] | [DB／対象Object・母数] | [件数] | [件数] | [件数] | [件数] | [件数] | [範囲] |
| [T-xx] | [Application／対象コード・母数] | [件数] | [件数] | [件数] | [件数] | [件数] | [範囲] |

Critical＝移行可否・必須要件に重大な影響、Review Required＝移行前に対応・詳細確認が必要、Review Suggested＝対応推奨、Informational＝情報確認、Passed＝確認範囲で問題未検出。これらは報告書の共通分類であり、Tool固有判定との対応ルールを記録します。

### 6.2 主要Finding

| ID | 候補・対象 | Finding／Severity | 業務・移行への影響 | 推奨対応・概算工数 | Evidence ID |
| --- | --- | --- | --- | --- | --- |
| COMP-001 | [T-xx／Object・コード] | [課題・重大度] | [機能・性能・停止時間等] | [対応・人日範囲] | [E-xxx] |
| COMP-002 | [対象] | [課題] | [影響] | [対応] | [参照] |
| APP-001 | [対象] | [課題] | [影響] | [対応] | [参照] |

### 6.3 Oracle標準Tool評価結果（適用候補のみ）

| Tool・Version | 対象候補／Check | 生Result／共通分類 | 影響・推奨対応 | Finding／Evidence ID |
| --- | --- | --- | --- | --- |
| CPAT [Version] | [対象・Check] | [結果／分類] | [対応] | [ID] |
| Oracle DMS Assessment [Version等] | [対象・Check] | [結果／分類] | [対応] | [ID] |

適用しない場合は「対象外」とし、理由を記載します。

### 6.4 Ora2Pg・他DB向けTool評価結果

| Tool・Version／候補 | 評価対象・実行条件 | 結果・非互換／変換課題 | 推奨対応 | Finding／Evidence ID |
| --- | --- | --- | --- | --- |
| Ora2Pg [Version]／PostgreSQL [Version] | [SHOW_REPORT・工数推定設定・Schema・権限等] | [難易度・手動対応対象・参考工数] | [変換／改修／検証] | [ID] |
| [SQL Server向けTool等]／[T-xx] | [対象・設定] | [変換結果・未対応Object等] | [対応] | [ID] |

Ora2Pg等のTool工数は、その解析対象と算定条件に基づく参考値として記録します。Application全体の改修・テスト、環境構築、移行準備・本番移行等の工数は別途算定し、Tool推定を総移行工数として扱いません。工数推定を実行していない場合は「未算定」と記載します。

### 6.5 Application評価結果

| 評価観点 | 対象候補・依存箇所 | 非互換／影響 | 対応方針・検証 | Finding／Evidence ID |
| --- | --- | --- | --- | --- |
| 接続・Driver・ORM | [設定・コード箇所] | [互換性・Dialect] | [置換・接続試験] | [ID] |
| Oracle固有SQL・動的SQL | [SQL・コード箇所] | [構文・結果差分] | [変換・結果比較] | [ID] |
| PL/SQL・Package呼出し | [Object・呼出し元] | [代替・配置変更] | [DB側変換／APL側分離] | [ID] |
| Transaction・ロック | [処理・境界] | [分離レベル・整合性] | [同時実行・異常系試験] | [ID] |
| 型・NULL・日付／文字処理 | [処理箇所] | [意味・精度・比較差分] | [変換・境界値試験] | [ID] |
| Batch・Interface・外部機能 | [依存関係] | [実行・連携変更] | [代替・連携試験] | [ID] |

静的解析で確認できない動的生成SQL、設定による分岐、実行時依存は未確認範囲として記録し、ログ・実行確認等で補完します。

### 6.6 Modernization評価・推奨方針

| 対象・現状課題 | 選択肢・推奨方針 | 期待効果／KPI | 追加工数・リスク | 実施時期 |
| --- | --- | --- | --- | --- |
| PL/SQL業務ロジック | [Target DB側変換／Application・Service側分離／段階対応] | [保守性・DB依存低減等] | [性能・Transaction・ネットワーク呼出し増加等] | [移行同時／移行後] |
| Oracle固有SQL・接続依存 | [SQL整理・データアクセス層見直し等] | [変更容易性・試験性] | [改修・回帰テスト] | [時期] |
| DB内ジョブ・外部処理 | [継続／外部サービス化] | [監視・保守負荷低減] | [連携・運用変更] | [時期] |
| 運用・基盤 | [マネージドサービス・運用自動化等] | [運用工数・復旧時間等] | [サービス制約・責任分界] | [時期] |

移行に必要な互換性対応と、追加のModernization施策を区別します。PL/SQLの分離は一律に推奨せず、業務ロジック、性能、Transaction整合性、改修効果を踏まえて判断します。

### 6.7 改修・移行工数の概算

| 工数区分 | T-01：人日範囲 | T-02：人日範囲 | T-03：人日範囲 | 算定根拠・確度 |
| --- | --- | --- | --- | --- |
| DB Schema・データ型・SQL／PL/SQL変換 | [範囲] | [範囲] | [範囲] | [Tool参考値・補正・対象量] |
| Application・Interface・Batch改修 | [範囲] | [範囲] | [範囲] | [コード箇所・難易度] |
| 機能・回帰・性能・整合性テスト | [範囲] | [範囲] | [範囲] | [試験範囲・代表処理] |
| 基盤・Network・Security・運用整備 | [範囲] | [範囲] | [範囲] | [構成・既存資産] |
| 移行設計・PoC・Rehearsal・本番移行 | [範囲] | [範囲] | [範囲] | [方式・回数・データ量] |
| 管理・調整・教育等 | [範囲] | [範囲] | [範囲] | [体制・責任分界] |
| 移行に必要な総工数 | [範囲] | [範囲] | [範囲] | [重複を除く合算] |
| 任意のModernization追加工数 | [範囲] | [範囲] | [範囲] | [追加範囲・総工数への包含有無] |

工数と経過期間を区別し、要員数・並行作業・依存関係・予備工数の前提を記載します。AI支援による効率化を織り込む場合は、検証した適用範囲とレビュー・テスト工数を示します。

### 6.8 Compatibilityに関する所見

[移行前の必須対応、方式・停止時間への影響、データ整合性・Application改修への影響、移行後対応の可否、候補選定への影響、未評価事項を記載。第5章の選定理由と整合させる]

---

## 7. 移行方式の評価（推奨Target DB前提）

### 7.1 評価方針

**評価前提： [推奨候補ID・DB・Platform・構成]**

推奨Target DBへの適用可否、データ量・変更量、許容停止時間、Application改修・リリース、同期・整合性、Network、Tool、Rollback要件を踏まえて方式を比較します。異種DBへの移行は論理移行・Schema／コード変換を前提に評価し、Oracleの物理移行方式をそのまま適用しません。

### 7.2 移行方式比較

| 移行方式 | 適用可否・利用Tool | 想定業務停止時間・根拠 | 複雑度 | 主なリスク・条件 | 評価 |
| --- | --- | --- | --- | --- | --- |
| Physical Online | [Oracle継続利用時の適用条件／異種DBは対象外] | [時間・根拠] | [評価] | [条件] | [判定] |
| Physical Offline | [Oracle継続利用時の適用条件／異種DBは対象外] | [時間・根拠] | [評価] | [条件] | [判定] |
| Logical Online | [初期ロード＋差分同期／CDC・変換Tool] | [時間・検証状況] | [評価] | [同期対応・DDL・変更量等] | [判定] |
| Logical Offline | [書込み停止＋抽出・変換・ロード] | [時間・検証状況] | [評価] | [全量移行時間・停止許容等] | [判定] |
| 段階移行・その他（必要時） | [分割単位・連携・Tool] | [時間・根拠] | [評価] | [依存関係・整合性] | [判定] |

利用Toolの製品名・Version・ライセンス・対応Source／Target・対象Objectを確認します。「Online」は業務停止ゼロを意味せず、Application切替・最終同期・検証に伴う停止を含めて評価します。

### 7.3 推奨移行方式

**推奨方式： [方式・Tool・Version]**

[推奨DBへの適合性、容量・変更量、許容停止時間、改修・同期・運用・Rollback条件を踏まえた理由を記載]

| 項目 | 方針・条件 |
| --- | --- |
| Schema／コード変換・配置 | [事前変換・DDL適用・DB／APL変更] |
| 初期ロード／差分同期 | [手順・所要時間・対象・遅延上限] |
| Application切替 | [停止・接続変更・リリース・業務再開] |
| データ検証 | [件数・内容・業務整合性の確認] |
| Rollback | [判断期限・復帰先・Target書込み後の整合性回復] |
| 代替方式・利用条件 | [方式／切替条件] |

---

## 8. 移行準備状況の評価（推奨Target DB前提）

### 8.1 Readiness評価

| 評価領域 | Status | 未完了事項・完了条件 | Owner／Finding ID |
| --- | --- | --- | --- |
| DB互換性・Schema／コード変換 | [Green／Amber／Red／未評価] | [条件] | [担当・ID] |
| Application・Interface・Batch改修 | [Status] | [条件] | [担当・ID] |
| Target Environment・HA／DR | [Status] | [条件] | [担当・ID] |
| 性能・容量 | [Status] | [条件] | [担当・ID] |
| Network・Security | [Status] | [条件] | [担当・ID] |
| Migration Tool・初期ロード／CDC | [Status] | [条件] | [担当・ID] |
| Data Validation・機能／回帰テスト | [Status] | [条件] | [担当・ID] |
| Operation・Backup／Recovery | [Status] | [条件] | [担当・ID] |
| Cutover・Rollback準備 | [Status] | [条件] | [担当・ID] |
| 移行同時に実施するModernization | [Status／対象外] | [条件] | [担当・ID] |

### 8.2 総合Readiness

**総合判定： [Green／Amber／Red／未評価]**

[判定理由・重大未完了事項・未評価範囲・移行開始条件を記載。任意の移行後Modernizationは、本番移行の必須Gateと区別する]

---

## 9. 主要リスク・制約事項（推奨Target DB前提）

| ID | Risk／Constraint | 業務・移行への影響 | 発生可能性／Severity | Mitigation・残存リスク | Owner／関連ID |
| --- | --- | --- | --- | --- | --- |
| R-001 | [DB／APL非互換・変換後の挙動差等] | [影響] | [評価] | [対策・残存] | [担当・Finding] |
| R-002 | [性能・Transaction・Network等] | [影響] | [評価] | [対策・残存] | [担当・Finding] |
| R-003 | [同期・切替時間・Rollback等] | [影響] | [評価] | [対策・残存] | [担当・Finding] |
| R-004 | [工数・期限・Modernization同時実施等] | [影響] | [評価] | [対策・残存] | [担当・Finding] |

本番Migration・Cutover判断に影響するリスクは継続管理し、前提が崩れた場合にTarget DBまたは移行方式を再評価する条件を明示します。

---

## 10. 移行前の対応事項（推奨Target DB前提）

### 10.1 Remediation一覧

| ID | 対応事項・対象 | Priority | Owner | 対応時期 | 完了条件／Status | 関連Finding・Risk |
| --- | --- | --- | --- | --- | --- | --- |
| A-001 | [DB変換・非互換解消] | [High等] | [担当] | [時期] | [検証条件／状態] | [ID] |
| A-002 | [Application・Batch改修] | [Priority] | [担当] | [時期] | [条件／状態] | [ID] |
| A-003 | [性能・Network・同期・運用検証] | [Priority] | [担当] | [時期] | [条件／状態] | [ID] |

### 10.2 Priorityの考え方

| Priority | 定義 |
| --- | --- |
| High | 本番移行前に必須。未対応の場合、必須要件未達・移行失敗・重大影響につながる事項 |
| Medium | 移行前の対応を推奨。運用・性能・安定性等への影響と残存リスクを確認する事項 |
| Low | 移行後でも対応可能な改善、または移行可否への直接的な影響が小さい事項 |

任意のModernizationは必須Remediationと区別し、移行と同時に実施する範囲、移行後に実施する範囲、追加工数を明示します。

---

## 11. 移行優先順位・Wave案

複数Databaseの場合は、各DBの推奨Target、Complexity、Business Impact、Readiness、Application・データ連携の依存関係からWaveを設定します。単一DBの場合は「対象外」または段階移行の単位を記載します。

| Database／Application | 推奨Target | Complexity | Business Impact／Readiness | Dependency・改修量 | 推奨Wave・理由 |
| --- | --- | --- | --- | --- | --- |
| [対象1] | [T-xx] | [Low等] | [評価] | [依存・改修] | [Wave 1・理由] |
| [対象2] | [T-xx] | [評価] | [評価] | [依存・改修] | [Wave 2・理由] |
| [対象3] | [T-xx] | [評価] | [評価] | [依存・改修] | [Wave 3・理由] |

Wave 1では代表性とリスクを考慮してPilotを選び、変換・移行・検証手順を確認します。Wave 2以降はPilot結果を反映し、重要度・依存関係・改修完了状況に応じて展開します。低リスクのPilotだけで、複雑なDBや異なるTargetの実現性を確認済みとはしません。

---

## 12. 移行計画案（推奨Target DB前提）

### 12.1 基本的な進め方

| Phase | 主な実施内容 | 想定期間・工数 | 主な成果物・依存関係 |
| --- | --- | --- | --- |
| 1. 方針確定・重点PoC | 推奨DBの重大未確認事項、代表変換・性能・同期方式を確認 | [期間／人日] | [推奨条件確認・構成／方式確定] |
| 2. Migration Design・環境整備 | DB・APL構成、Network・Security・HA／DR、Tool、Cutover・Rollback設計 | [期間／人日] | [Design・Target環境] |
| 3. Remediation・変換／改修 | Schema・SQL／PL/SQL変換、APL・Interface・Batch改修、合意したModernization | [期間／人日] | [変換資産・改修資産・対応結果] |
| 4. 統合・性能・移行検証 | 機能・回帰・Transaction、性能、初期ロード・同期、データ整合性確認 | [期間／人日] | [Test／PoC Result・課題対応] |
| 5. Migration Rehearsal | 本番相当のデータ量・変更量・Network条件で移行・切替・復帰を検証 | [期間／人日・回数] | [Rehearsal Result・承認Runbook] |
| 6. Production Migration | 初期ロード・同期、書込み停止、最終同期、APL切替、業務再開 | [全体期間／業務停止時間／人日] | [移行・切替結果] |
| 7. Post Migration Validation | データ・業務・性能・運用・Backup／Recovery確認、安定化 | [期間／人日] | [Validation Report・運用引継ぎ] |
| 8. 後続Modernization（合意時） | 移行後に実施する改善・KPI測定 | [別途期間／人日] | [改善結果・効果測定] |

期間は固定せず、第6章の概算工数、改修範囲、要員数、並行可能な作業、外部依存・調整期間を反映します。初期ロード期間と業務停止時間を区別し、重大な不確実性は詳細設計・大規模改修に着手する前に重点PoCで確認します。

### 12.2 主要Milestone

| Milestone | 完了条件 |
| --- | --- |
| Assessment・Target DB合意 | 候補比較・推奨理由・条件・未評価事項・範囲を合意 |
| 重点PoC完了 | 候補選定を左右する互換性・性能・同期等の条件を確認 |
| Design・環境整備完了 | 推奨構成・方式とNetwork・Security・運用方針を確定 |
| Remediation・改修完了 | 必須DB／APL対応が完了し、必要なテストが可能 |
| 統合・性能テスト完了 | 合意した機能・整合性・性能基準を充足 |
| Rehearsal完了 | 移行・業務停止時間、Runbook、Rollbackを確認 |
| Go／No-Go判定 | 必須条件を充足し、残存リスクの扱いを合意 |
| Production Migration完了 | 最終同期・APL切替・業務再開完了 |
| Validation・引継ぎ完了 | データ・業務・性能・運用正常性を確認 |

### 12.3 本番移行前の主要判定項目

| 判定項目 | 合格基準・Evidence | 判定／Owner |
| --- | --- | --- |
| 必須Remediation・DB／APL改修 | [High事項・必須改修の完了] | [判定・担当] |
| 機能・回帰・性能・整合性 | [合意済み基準とTest Result] | [判定・担当] |
| Target・HA／DR・Network・Security | [利用可能・目標充足・検証結果] | [判定・担当] |
| Migration Tool・同期 | [対応範囲・遅延・最終同期の完了条件] | [判定・担当] |
| Rehearsal・Cutover時間 | [停止～業務再開が許容時間内] | [判定・担当] |
| Runbook・体制・関係者合意 | [手順・役割・連絡・承認] | [判定・担当] |
| Backup／Recovery／Rollback | [復帰可否・判断期限・再同期・データ整合性] | [判定・担当] |
| 残存リスク・Go／No-Go | [許容条件・判断者・期限] | [判定・担当] |

---

## 13. 今後の推奨アクション

| Priority | 推奨アクション | 目的・完了条件 |
| --- | --- | --- |
| 1 | 候補比較・推奨Target DB・条件の確認／合意 | [意思決定・未評価事項の扱いを合意] |
| 2 | 重大課題・不確実性に対する重点PoC | [推奨条件・工数前提の確認] |
| 3 | Migration Architecture・方式・改修範囲の確定 | [構成・DB／APL配置・Modernization時期を確定] |
| 4 | 必須Remediation・DB変換・Application改修 | [Blocker解消・必要な改修完了] |
| 5 | 統合・性能・整合性テスト | [業務・非機能要件の充足] |
| 6 | Runbook作成・Migration Rehearsal | [手順・所要時間・Rollback検証] |
| 7 | Go／No-Go・Production Migration | [本番移行・業務再開] |
| 8 | Post Migration Validation・合意した後続改善 | [正常性・安定化・Modernization効果確認] |

---

## 14. 総括

本Assessmentでは、現行Oracle Databaseおよび関連Applicationについて、候補DBごとの互換性、改修・移行工数、可用性、性能、Network、停止・切替時間、運用・コストおよびModernizationの観点から比較・評価しました。

その結果、**[推奨Target DB／Platform]**を、**[主な選定理由]**により推奨します。対象システムは、**[事前対応・検証条件]**を満たすことで、同Targetへの移行が**[可能／条件付きで可能／再評価が必要]**と評価します。**[未評価事項・推奨が変更される条件]**については継続確認が必要です。

今後は、推奨Target DBを前提として、**[推奨移行方式]**、必須Remediation、DB・Application改修および**[移行同時／移行後]**のModernizationを具体化します。PoC・テスト・Rehearsalで実現性、性能、所要時間、Cutover・Rollbackを確認し、本番Migrationの実施判断につなげます。

---

## Appendix A. Assessment Evidence

| Evidence ID | 資料・結果 | 対象候補・範囲／Version・条件 | 取得日・保管先 |
| --- | --- | --- | --- |
| [E-xxx] | 顧客ヒアリング・移行／非機能要件 | [対象・合意状況] | [日付・参照先] |
| [E-xxx] | Database Inventory・設定・負荷情報 | [対象・取得条件] | [日付・参照先] |
| [E-xxx] | CPAT／Oracle DMS Assessment | [適用対象・Tool Version] | [日付・参照先] |
| [E-xxx] | Ora2Pg／他DB向けTool結果・変換試行 | [対象・設定・工数算定条件] | [日付・参照先] |
| [E-xxx] | Application解析・依存関係 | [Repository・Commit・解析範囲] | [日付・参照先] |
| [E-xxx] | PoC・テスト・Network検証 | [環境・データ量・負荷条件] | [日付・参照先] |
| [E-xxx] | 候補仕様・コスト・ライセンス根拠 | [サービス・構成・価格基準日] | [日付・参照先] |

Tool適用条件を確認する際の参考原文： [Ora2Pg公式Documentation](https://ora2pg.darold.net/)／[Ora2Pg公式Repository](https://github.com/darold/ora2pg)。使用Version・設定・実際の出力をEvidenceとして保存します。

## Appendix B. Assessment Finding詳細

| 項目 | 記録内容 |
| --- | --- |
| 統合Finding ID／候補・対象 | [ID／T-xx／Schema・Object・ファイル／コード箇所] |
| Tool・Version／実行条件 | [Tool・設定・権限・対象範囲] |
| Check／生Result | [原文・元の判定] |
| 共通分類／評価理由 | [Severity・分類対応・専門家レビュー] |
| Evidence／関連指摘 | [E-xxx・原文位置・同一課題を検出した他Tool] |
| Impact | [業務・機能・性能・整合性・停止時間・移行方式への影響] |
| Recommendation／概算工数 | [変換・改修・代替・PoC・人日範囲] |
| 対応管理 | [Owner・期限・Status・Remediation／Risk ID] |
| 完了条件・確認結果 | [検証方法・結果・残存リスク] |

## Appendix C. 前提条件・制約事項

- 本Assessmentは評価基準日時点の情報、合意した候補DB、取得可能なDB・Application情報と確認範囲に基づきます。
- 候補DB・サービスの仕様、Version、Region、ライセンス・コストは当該時点の根拠を記録します。仕様や要件が変わる場合は推奨を再評価します。
- Toolの対象範囲・権限・設定・Versionにより結果は変わります。問題未検出や変換成功だけで、業務上の同等性・性能・移行成功を保証する評価とはしません。
- Tool推定工数、専門家による補正、Application・テスト・基盤・移行作業およびModernization追加工数の範囲を区別し、重複計上を避けます。
- Source構成・Applicationコード・データ量・変更量・移行要件が変わる場合は、必要な再Assessmentを実施します。
- 性能・同期・業務停止時間の未検証値は仮説／概算として扱い、本番相当条件で検証します。
- Detailed Migration Plan、Runbook、Cutover・Rollback Procedure、詳細改修・HA／DR設計は後続工程で具体化します。
