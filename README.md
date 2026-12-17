# PharmaConnect AI – Marketing Agent

### AI-Powered Marketing Intelligence | Responsible AI | Business Process Automation

## Project Overview

PharmaConnect AI is a cloud-deployed, data-driven marketing intelligence agent designed for pharmacy retail businesses. It analyzes synthetic retail sales, profitability, inventory and competitive pricing data to generate actionable marketing recommendations for non-medicinal products.

The project combines generative AI, business analytics, automated compliance keyword screening, human-in-the-loop approval and audit logging within an n8n automation workflow.

## Business Problem

Traditional marketing planning requires manual analysis of sales performance, inventory availability, product profitability and promotional opportunities.

PharmaConnect AI demonstrates how intelligent automation can reduce repetitive analytical work while maintaining human oversight and responsible communication practices.

## Key Features

- AI-powered marketing intelligence using Google Gemini.
- Automated business performance analysis.
- Product promotion and campaign recommendations.
- Inventory-based marketing strategies.
- Competitor pricing analysis.
- Automated compliance keyword screening.
- Mandatory human approval before email draft creation.
- Gmail draft automation without automatic email sending.
- Google Sheets execution audit logging.
- Cloud-hosted, mobile-accessible request form.
- Manual workflow execution for testing.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Google Gemini | AI-generated marketing intelligence |
| JavaScript | Data processing and business analytics |
| Gmail | Approved report draft generation |
| Google Sheets | Execution audit logging |
| n8n Cloud | Cloud hosting |
| n8n Forms | User-facing request portal |
| GitHub | Version control and project documentation |

## System Architecture

```mermaid
flowchart TD
    A[Manual Trigger] --> C[Pharmacy Sales Data]
    B[Form Trigger] --> C
    C --> D[Business Analytics Engine]
    D --> E[AI Marketing Agent]
    G[Google Gemini] -.-> E
    H[Calculator] -.-> E
    E --> I[Compliance Validation Engine]
    I --> J{Compliance Decision}
    J -->|Passed| K[Human Approval]
    J -->|Flagged| L[Compliance Review Handler]
    K --> M{Approval Decision}
    M -->|Approved| N[Approved Report Handler]
    M -->|Rejected| O[Rejected Report Handler]
    N --> P[Gmail Draft Generator]
    P --> Q[Final Execution Summary]
    O --> Q
    L --> Q
    Q --> R[Google Sheets Audit Log]
```

## Workflow Execution

1. The user submits a marketing request or manually executes the workflow.
2. Synthetic pharmacy retail data is processed.
3. The Business Analytics Engine calculates business performance indicators.
4. Google Gemini generates marketing recommendations.
5. The compliance engine screens the generated content for predefined keyword violations.
6. Reports that pass screening proceed to human review.
7. Approved reports are prepared as Gmail drafts.
8. Rejected or flagged reports follow separate handling paths.
9. Execution outcomes are recorded in Google Sheets.

## Responsible AI and Governance

The project incorporates safeguards designed to support responsible AI-assisted marketing:

- Synthetic demonstration data.
- Focus on non-medicinal retail products.
- Automated screening for predefined prohibited claims.
- Human approval before draft creation.
- No automatic email sending.
- Execution audit trails.
- Restricted access to connected credentials.

Keyword screening is a preliminary safeguard and does not establish legal or regulatory compliance.

## Cloud Deployment

The workflow has been migrated from a local n8n environment to n8n Cloud and published.

A mobile-accessible form allows users to submit marketing requests without accessing the private workflow editor.

Live demonstration access is available only through an appropriately configured and authorized environment.

## Installation and Setup

1. Clone or download this repository.
2. Import the workflow JSON into an n8n instance.
3. Configure your own Google Gemini credentials.
4. Configure Gmail and Google Sheets credentials.
5. Create the required audit spreadsheet.
6. Configure form authentication and reviewer access.
7. Test approved, rejected and compliance-flagged execution paths.
8. Publish the workflow after validation.

Credentials are not included in this repository.

## Project Status

- Local workflow development: Completed.
- Cloud migration: Completed.
- Cloud workflow publication: Completed.
- Mobile form submission: Tested.
- Full mobile-triggered execution validation: Pending.
- Dynamic monthly data integration: Planned.
- Monthly automated scheduling: Planned.
- Reviewer notification automation: Planned.
- Permanent cloud hosting: Planned.

## Future Enhancements

- Dynamic monthly sales database integration.
- Month-over-month business performance comparison.
- Marketing campaign KPI monitoring.
- Automated monthly reporting.
- Role-based reviewer access.
- Reviewer notification automation.
- Enhanced AI reliability evaluation.
- Secure report delivery portal.
