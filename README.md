# Pharmacy Expiry & Refill Alert

Part of Tariq Jameel's Healthcare Business Process Automation Portfolio.

## Business challenge
Stock wastage and shortages.

## Proposed automation solution
Daily check for expiry within 30 days or refill due, Gmail alert.

## Business workflow
Trigger → validation/decision in n8n → Google Sheets record → Gmail notification → log. Built, tested with synthetic data, and published in n8n Cloud (tariqjm.app.n8n.cloud) on 2026-12-26.

## Expected business impact
Reduced inventory losses. No savings or clinical outcomes are claimed without measured evidence.

## Technology
n8n Cloud, Google Sheets, Gmail, JavaScript. Synthetic data only in demos; verify rules/ranges with professionals before real use. Flags/reports are not medical diagnoses.

## Setup
Recreate the workflow in n8n, connect your own Google Sheets/Gmail credentials, select your sheets, map columns, test with synthetic data, then publish.
