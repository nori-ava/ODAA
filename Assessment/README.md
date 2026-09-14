# Assessment Report Generation

## Overview

This project automates the creation of an Assessment Report by combining customer assessment data, predefined rules, and report templates.

## Input

The following inputs are required:

### Data Sources
- **CPAT Output**
- **DMS Tool Output**
- **Customer Hearing Output** (Interview Results)

### Rules
- **Report Generation Rules**
  - Analysis logic
  - Recommendation criteria
  - Report writing guidelines

### Templates
- **Assessment Report Template**
  - Standard report structure
  - Section definitions
  - Formatting standards

### Instructions
- **.github/**
  - Copilot instructions
  - Prompt templates
  - Repository-specific guidance

## Process

1. Collect assessment data from CPAT, DMS, and customer interviews.
2. Apply the report generation rules.
3. Populate the Assessment Report Template.
4. Generate findings, recommendations, and supporting content.
5. Produce the final Assessment Report.

## Output

### Assessment Report

A completed Assessment Report containing:

- Executive Summary
- Current State Assessment
- Key Findings
- Risks and Issues
- Recommended Actions
- Target Architecture
- Migration Approach
- Appendices

## Input / Output Flow

```text
Input
 ├─ CPAT Output
 ├─ DMS Tool Output
 ├─ Customer Hearing Output
 ├─ Report Generation Rules
 ├─ Assessment Report Template
 └─ .github Instructions

            ↓

Output
 └─ Assessment Report
```
