![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

# Automated Data Validation CI/CD Pipeline on AWS

## Overview

A production-ready CI/CD pipeline automating KYC data validation for field operations. Replaces a **4–6 hour manual weekly process** with a fully scheduled automated run using GitHub Actions and AWS.

Built during the **3MTT DevOps Certification** (NITDA/Federal Ministry of Communications).
🏅 [Verify Certificate: FE/24/8065225603](https://app.3mtt.training/verified=FE/24/8065225603)

## The Problem → Solution

| Before | After |
|--------|-------|
| 4–6 hours manual validation every Monday | Fully automated, runs every Monday 6 AM UTC |
| Manual duplicate checks on spreadsheets | Python script validates 100% of records automatically |
| No audit trail | JSON + Markdown reports saved as artifacts |
| No anomaly detection | Automated spike and pattern detection |

## Architecture
```
GitHub Push / Cron Schedule
        ↓
GitHub Actions Workflow
        ↓
Python Validation Script  →  validation_report.json
        ↓
Report Generator          →  validation_report.md
        ↓
GitHub Artifacts (30-day retention)
        ↓
AWS S3 Archive (if configured)
```

## Features

- **Duplicate detection** across all record fields
- **Required field validation** (agent_id, verification_type, client_name, date, status)
- **Date format validation** (YYYY-MM-DD compliance)
- **Anomaly detection** — volume spikes, unusual status distributions
- **Weekly schedule** via GitHub Actions cron (`0 6 * * 1`)
- **AWS CloudFormation** infrastructure as code
- **pytest test suite** — 40+ test cases

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Orchestration | GitHub Actions |
| Language | Python 3.9+ |
| Data Processing | Pandas |
| Testing | pytest |
| Cloud | AWS (S3, Lambda, CloudFormation) |
| IaC | CloudFormation YAML |

## Quick Start
```bash
git clone https://github.com/endrissuofe/ci-cd-aws-pipeline.git
cd ci-cd-aws-pipeline
pip install -r requirements.txt
python scripts/validate_data.py
python scripts/generate_report.py
pytest tests/ -v
```

## Project Structure
```
ci-cd-aws-pipeline/
├── .github/workflows/data-validation.yml  # GitHub Actions workflow
├── scripts/
│   ├── validate_data.py                   # Validation logic
│   └── generate_report.py                 # Report generation
├── data/sample_verifications.csv          # Sample KYC dataset
├── tests/test_validation.py               # pytest test suite
├── infrastructure/cloudformation.yml      # AWS infrastructure
├── requirements.txt
└── README.md
```

## Certification

**3MTT DevOps Certificate** — NITDA / Federal Ministry of Communications, Dec 2025
Verify: [app.3mtt.training/verified=FE/24/8065225603](https://app.3mtt.training/verified=FE/24/8065225603)

## Author

**Endris Suofe**
[LinkedIn](https://www.linkedin.com/in/endrissuofe/) · [GitHub](https://github.com/endrissuofe)
