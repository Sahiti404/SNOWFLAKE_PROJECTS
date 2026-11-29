# PROJECT 17 — Banking Governance & Dynamic Data Security

## Overview
Implemented an end-to-end Snowflake security and governance model for banking transaction data.

## Key Components
- Bronze layer with JSON ingestion and quarantine for corrupted records
- Silver layer for structured banking transactions
- RBAC using `COMPLIANCE_OFFICER`, `NA_ANALYST`, and `EU_ANALYST`
- Dynamic Data Masking for SSN and account numbers
- Row Access Policies for regional data isolation
- Secure View for aggregated, non-PII audit reporting
- End-to-end reconciliation and governance validation

## Technologies
- Snowflake SQL
- RBAC
- Dynamic Data Masking (DDM)
- Row Access Policies (RAP)
- Secure Views
- Data Governance