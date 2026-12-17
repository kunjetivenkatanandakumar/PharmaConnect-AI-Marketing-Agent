# PharmaConnect AI – Deployment Guide

## Prerequisites

- n8n Cloud or a self-hosted n8n instance.
- Google Gemini API credentials.
- Google account with Gmail and Google Sheets access.
- Exported PharmaConnect AI workflow JSON.

## Deployment Procedure

1. Create an n8n instance.
2. Import the workflow JSON.
3. Configure the Google Gemini Chat Model credential.
4. Configure Gmail OAuth2 credentials.
5. Configure Google Sheets OAuth2 credentials.
6. Create the PharmaConnect AI - Audit Log spreadsheet.
7. Create the Execution Logs worksheet.
8. Configure the Google Sheets node to append rows.
9. Configure the Form Trigger and its authentication.
10. Configure restricted reviewer access.
11. Test the complete workflow.
12. Publish after successful validation.
13. Copy the Form Trigger Production URL.
14. Test access from another device.

## Audit Log Schema

- project
- execution_id
- completed_at
- data_source
- compliance_status
- violations_detected
- human_approval_status
- reviewer_name
- final_status
- gmail_draft_created
- gmail_draft_id
- publishing_allowed
- audit_message

## Validation Requirements

Test the approved execution path, rejected execution path and compliance-flagged execution path.

Confirm that only approved reports passing automated screening can generate Gmail drafts.

Verify that rejected and flagged reports are logged without generating drafts.

## Security Guidelines

- Never commit API keys, OAuth tokens or passwords.
- Restrict access to the workflow editor.
- Authenticate form users and reviewers.
- Do not expose execution-specific approval links publicly.
- Use synthetic demonstration data.
- Keep Gmail configured for draft creation only.
- Review API usage and cloud execution limits.

## Deployment Limitations

The current implementation is a demonstration prototype. Dynamic monthly data integration, automated scheduling, reviewer notifications and secure report delivery require further development.

Cloud availability depends on the hosting subscription. A free trial does not provide permanent hosting.
