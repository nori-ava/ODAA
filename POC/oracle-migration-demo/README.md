# Oracle Migration Demo

## Overview

This repository demonstrates an end-to-end Oracle database migration from an on-premises environment to Oracle Database@Azure using Oracle Zero Downtime Migration (ZDM).

## Source Environment

- On-Premises Oracle Database

## Target Environment

- Oracle Database@Azure (ODAA)

## Migration Method

- Oracle Zero Downtime Migration (ZDM)

## Repository Structure

### Input Directory

#### assessment/

Assessment-related input artifacts, including:

- Customer assessment interview results
- CPAT output
- DMS output
- Environment and migration requirements

### Output Directories

#### migration/

Migration artifacts and automation scripts, including:

- ZDM response files
- Migration execution scripts
- Evaluation scripts

#### validation/

Post-migration validation artifacts, including:

- Validation SQL scripts
- Validation shell scripts
- Verification reports

## Generated Artifacts

The following artifacts should be generated based on the assessment inputs:

1. Pre-Migration Check Script
2. ZDM Physical Migration Response File
3. ZDM Evaluation Script
4. ZDM Migration Execution Script
5. Post-Migration Validation SQL Script
6. Post-Migration Validation Shell Script
7. Migration Runbook

## Workflow

```text
Input
 ├─ Customer Assessment Output
 ├─ Customer Interview Results
 ├─ CPAT Output
 ├─ DMS Output
 └─ Migration Requirements

            ↓

Analysis & Script Generation

            ↓

Output
 ├─ Pre-Migration Check Script
 ├─ ZDM Response File
 ├─ ZDM Evaluation Script
 ├─ ZDM Migration Script
 ├─ Validation SQL
 ├─ Validation Shell Script
 └─ Migration Runbook
```

## Security Guidelines

- Never store passwords, access tokens, API keys, private keys, or other secrets directly in source code.
- Use environment variables, parameter files, or secure secret management solutions for sensitive information.
- Exclude confidential information from commits and generated artifacts.
- Follow organizational security and compliance requirements.

## Development Guidelines

- Scripts should be reusable and environment-independent.
- Environment-specific values should be externalized through variables or environment variables.
- Generated artifacts should be thoroughly reviewed before execution in production environments.
- Validation scripts should verify migration completeness, data consistency, and application readiness.

## Expected Outcome

The generated artifacts provide a repeatable and automated migration framework for:

- Oracle Database assessment
- Migration planning
- ZDM-based migration execution
- Post-migration validation
- Operational handover and runbook documentation

Do not include passwords, tokens, or private keys directly in source code.

Scripts should use variables or environment variables for environment-specific values.
