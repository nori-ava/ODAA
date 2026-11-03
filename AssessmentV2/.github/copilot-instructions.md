# Oracle Migration Assessment Instructions

このRepository（AssessmentV2）は、Oracle Databaseおよび関連Applicationのクラウド移行アセスメント用です。
顧客要件と技術Evidenceに基づいて移行先DB・Platformを客観的に比較し、推奨先とその成立条件、移行方針、Readiness、Riskを報告します。

本ファイルはRepository全体に共通する指示です。評価基準や判定閾値、個別のAssessment実行手順を重複定義しません。

## 1. ファイルの役割と参照関係

| ファイル | 役割 |
| --- | --- |
| `.github/copilot-instructions.md`（本ファイル） | Repository共通指示、表現、Evidenceの取り扱い、変更管理 |
| `rules/assessment_rules.md` | **評価基準の正本（Single Source of Truth）**。候補比較、選定、判定、工数、移行方式等のルール |
| `input/hearing_sheet.md` | 顧客固有の質問・回答、業務・移行・非機能要件、制約。**評価基準の定義元ではない** |
| `input/` 配下のその他の資料 | 現行環境、Tool結果、Application評価、コスト情報等のEvidence |
| `templates/assessment_report_template.md` | Assessment Reportの章構成・記載項目 |
| `.github/agents/assessment.agent.md` | Assessmentの実行手順、Input確認、Evidence照合、Report/Gaps生成・整合性検証 |

- Assessmentの実行には原則としてCustom Agent `assessment` を使用し、実行手順は同Agentの定義に従ってください。
- Agentが利用できない実行環境でも、本ファイルとRules、Input、Templateに従い、同等の根拠・出力整合性を確保してください。
- 評価基準、判定閾値、重み付け、適用条件は `rules/assessment_rules.md` のみで管理します。本ファイル、Agent、Promptに独自の評価基準を追加しないでください。
- Hearing Sheetの質問文や回答例を、顧客の確定回答または評価Ruleと混同しないでください。実際の回答と未回答を区別してください。
- ファイル間で矛盾や記載不足がある場合は黙って補正せず、対象と影響を明示してください。Rulesの修正が必要と思われる場合も、Assessment実行中に独断で変更しないでください。

## 2. 言語・説明方針

- 回答とAssessment Reportは、日本のお客様向けの丁寧で専門的な日本語で記載してください。
- Oracle Database、Oracle Database@Azure（ODAA）、PostgreSQL、SQL Server、CPAT、DMS、Ora2Pg、Migration等の一般的な技術用語は英語表記で構いません。
- 技術担当者と意思決定者の双方に理解できるよう、**結論、根拠、業務・移行への影響、必要な対応**を明確にしてください。
- Tool結果の単純転記にとどめず、重要なFinding、対応要否、判断上の条件を整理してください。
- 事実、ツールの生判定、分析上の推論、提案、未確認事項を区別し、断定し過ぎない表現としてください。

## 3. InputとEvidenceの共通取扱い

Assessment開始時に `rules/assessment_rules.md`、`input/hearing_sheet.md`、`templates/assessment_report_template.md` を確認し、`input/` の関連資料を一覧して実際の内容を読んでください。ファイル名や過去のReportだけを根拠に、最新Inputを読んだことにしないでください。

主なInputの位置付けは以下のとおりです。ファイルの有無は実Repositoryで確認してください。

| Input | 主な位置付け |
| --- | --- |
| `input/db_inventory.md` | 現行DB構成・容量・Object数・運用情報 |
| `input/hearing_sheet.md` | 顧客が提示した業務・移行・非機能要件および制約 |
| `input/ora2pg_result.json` / `input/ora2pg_report.txt` | PostgreSQL候補に対するDB内部の変換評価・詳細・参考工数（Tool出力のみ）。同一評価の別形式であれば重複集計しない。注記・Finding ID・明細は `input/application_assessment.md` 第12章を参照 |
| `input/application_assessment.md` | Application側の接続、SQL、PL/SQL呼出し、Batch、Interface等の評価 |
| `input/cpat_result.json` / `input/dms_assessment.md` | 適用可能なOracle／ODAA候補に関する評価Evidence |
| `input/TCOComp.txt` | 存在する場合、対象・前提・算定範囲を確認してコスト比較のEvidenceとして使用 |

- 上記以外も、存在する関連Inputを確認してください。過去版に記載のあった `input/test_data_notes.md` や `target_environment.md` を必須ファイルとみなさないでください。存在する場合は記載内容と適用範囲を確認して利用してください。
- 各Evidenceの取得日・Version・Source/Target・対象DB/PDB/Schema・解析範囲・除外範囲・前提・出典を可能な限り確認してください。不明なメタ情報は不明と記載してください。
- 顧客回答、Tool実行結果、実Repository解析、試算、テスト用仮定を区別してください。資料の名称だけで実測・実行済み・検証済みと判断せず、根拠に基づいて位置付けてください。
- 主要Finding・判定・工数には、参照Input、該当項目、Object名、Finding ID、ファイル・コード箇所など、追跡可能な根拠を付けてください。
- Repositoryの実コードやCommitを参照していない場合、「実コードを解析した」と記載しないでください。
- Inputにない事実・数値・Tool結果・検証結果を生成しないでください。確認できない事項には状況に応じ「要確認」「未確認」「未評価」「後続工程で確認」を用いてください。
- 異なるInput間の数値・対象範囲の不一致は、黙って一方へ合わせず、差異と評価への影響をAssessment確認事項として扱ってください。
- Tool結果を本来の適用候補以外の互換性・適合性の証明に流用しないでください。ToolのPassedだけで業務同等性、性能、切替実現性まで保証されたと扱わないでください。

## 4. 分析と推奨に共通する原則

具体的な比較観点、判定方法、閾値、Severity・Readiness、Migration Method、工数・コスト算定は、すべて `rules/assessment_rules.md` に従ってください。以下は評価値ではなく、Repository共通の品質原則です。

- 特定のDB・Platformをあらかじめ推奨先として固定しないでください。Ora2Pg、CPAT、DMS等のInputが存在すること自体を、特定Targetの推奨理由としないでください。
- 検討範囲に含まれる候補は、評価できる範囲で比較してください。根拠が不足する候補を、評価済み・適合・不適合のいずれとも断定しないでください。
- DB内部の非互換とApplication側の依存・改修を関連付けつつ、作業範囲は区別してください。DB変換の参考工数、Application改修、試験、基盤、移行、管理等の包含関係を確認してください。
- JSONとテキスト、集計と明細、Tool間の同一指摘・同一工数を二重計上しないでください。小計を総移行工数と誤記しないでください。
- 重要な顧客要件はHearing Sheetの最新の確定回答を参照してください。固定の停止時間、移行期間、性能許容率等を本ファイルやAgentに埋め込まないでください。
- 必須の互換性対応と任意のModernizationを区別してください。推奨には理由、Trade-off、成立条件、未確認事項、見直し条件を添えてください。
- 推奨Targetの確度と、本番移行の準備完了（Readiness／Go判断）は分けて表現してください。
- 候補構成や移行方式を比較用に仮置きする場合は、確定済みの顧客合意・検証結果と区別し、前提と未検証事項を明示してください。
- 推奨Targetが暫定の場合、後続のMigration Method、Readiness、Risk、Remediation、移行計画にもその前提を引き継いでください。

## 5. ReportとGapsの生成

- Reportは `templates/assessment_report_template.md` の構成と記載項目に従ってください。特定章の意味や番号はTemplateとRulesの最新版を優先してください。
- 出力先の指定がなければ、`output/assessment_report.md` と `output/assessment_gaps.md` に保存してください。
- Reportには、候補DB比較、推奨Targetと根拠、推奨Migration Method、Readiness、Risk、成立条件・制約・残存課題を、評価可能な範囲で記載してください。
- `assessment_gaps.md` には、未確認・未評価・未解決事項、その影響を受ける判断、不足Evidence、必要な確認・検証・対応を記載してください。
- Report内の前提、Risk、未確認事項とGapsの内容・判断を整合させてください。未解決GapをReportで確認済み・対応済みと扱わないでください。
- 根拠が不足していても、評価可能な範囲のReportを作成し、確定できない部分と追加調査事項を明示してください。

## 6. 変更管理と生成後の確認

- Assessment Report/Gapsの生成指示だけを受けた場合、`input/`、`rules/`、`templates/`、`.github/copilot-instructions.md`、`.github/agents/assessment.agent.md` を勝手に変更しないでください。変更が必要なら、理由と修正案を別途報告してください。
- 評価結果を良く見せるためにInputを修正したり、顧客の必須要件を緩和したりしないでください。
- 原本となるTool結果やEvidenceを無断で上書きしないでください。
- Agentに定義された実行・整合性チェックに加え、保存前に少なくとも次を確認してください。
  - 使用したRuleとEvidenceが追跡でき、Toolの生判定とReport側の判定が混同されていないか。
  - 推奨DB・構成と、後続の移行方式・Readiness・Risk・Remediation・計画が整合しているか。
  - 工数の単位、包含関係、小計／総計が正しく、二重計上されていないか。
  - 性能、停止・切替時間、移行期限、可用性などの適合を、未検証のまま達成済みとしていないか。
  - 未確認事項、未実施の検証、前提条件がReportとGapsで一致しているか。
- 完了時には、生成・更新したファイル、主要な結論、重要な未解決Gap、Rules／Inputの改善提案（あれば）を簡潔に報告してください。
