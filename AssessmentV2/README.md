# Oracle Database Migration Assessment

Oracle Databaseおよび関連Applicationのクラウド移行に向けて、顧客要件と技術Evidenceをもとに移行先候補を比較し、Assessment Reportと未解決Gapを整理するための作業Repositoryです。

Oracle Database@Azure（ODAA）等でのOracle継続利用に加え、案件の検討範囲に応じてPostgreSQL、SQL Server等も候補として評価します。特定の移行先をあらかじめ前提とせず、評価基準は [`rules/assessment_rules.md`](rules/assessment_rules.md) を正本とします。

## Repository構成

| パス | 用途 |
| --- | --- |
| `.github/copilot-instructions.md` | Repository共通の指示、Evidenceの取扱い、報告方針 |
| `.github/agents/assessment.agent.md` | Assessment Agentの役割、評価手順、制約 |
| `.github/prompts/generate-assessment.prompt.md` | Assessment実行用Prompt |
| `input/` | DB情報、顧客要件、Tool結果、Application評価等の入力Evidence |
| `rules/assessment_rules.md` | 候補比較、Readiness、Migration Method、工数等の評価基準 |
| `templates/assessment_report_template.md` | Assessment Reportの構成テンプレート |
| `output/` | Assessment Report、Gaps、関連成果物 |

### Inputの例

- `db_inventory.md`: 現行Databaseの構成・容量・Object等
- `hearing_sheet.md`: 顧客要件、移行制約、未回答事項
- `cpat_result.json`、`dms_assessment.md`: Oracle移行候補に関するTool評価
- `ora2pg_result.json`、`ora2pg_report.txt`: PostgreSQL候補に関する変換評価
- `application_assessment.md`: ApplicationのDatabase依存・改修影響
- `TCOComp.txt`: コスト比較Evidence（存在する場合）

実際に利用できるInputは案件ごとに異なります。Agent実行前に `input/` のファイルと内容を確認してください。ファイル名だけで評価範囲や結果を推定しないでください。

## Assessmentの実行

1. VS Codeでこのフォルダーを開きます。
2. `.github/agents/assessment.agent.md` で定義された `assessment` Agentを選択します。
3. `.github/prompts/generate-assessment.prompt.md` の手順で実行します。
4. `input/` のEvidenceを確認し、`rules/assessment_rules.md` と `templates/assessment_report_template.md` に従って評価します。
5. `output/` のReportとAssessment Gapsを確認し、Evidenceとの整合性をレビューします。

標準の実行手順は、Input Validation、Evidence Analysis、Rule-based Evaluation、Report Generation、Gap Identification、Consistency Validationです。AgentはAssessment ReportとAssessment Gapsを生成・更新する想定です。生成物は必ず担当者が確認し、未確認事項や条件付きの判断を確定結果として扱わないでください。

## 評価・Evidenceの原則

- 評価基準は `rules/assessment_rules.md` に集約し、AgentやPromptで独自の基準・閾値を追加しません。
- 顧客回答、Toolの生結果、分析上の推論、仮定、未確認事項を区別します。
- Toolの結果を本来の適用候補以外の互換性証明として流用しません。
- Evidence不足は「未評価」「要確認」等として明示し、推測で補完しません。
- Report、Gaps、Inputの記載に差異がある場合は、黙って補正せず差異と影響を確認します。
- `input/`、`rules/`、`templates/` はAssessment実行時に無断で変更しません。
