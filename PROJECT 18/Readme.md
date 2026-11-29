# PROJECT 18 — Cross-Enterprise Data Clean Room

## Overview
Built a Snowflake data clean room to securely perform CPG campaign attribution without exposing customer PII.

## Key Work
- Loaded retail and ad JSON data into Bronze tables.
- Matched records using `HASHED_EMAIL` in the Silver layer.
- Created a Secure Gold View with minimum-user privacy filtering.
- Shared only aggregated Gold data using Snowflake Data Sharing.
- Provisioned a CPG Reader Account with warehouse and resource monitoring.
- Performed PII audit and Silver-to-Gold reconciliation.

## Key Objects
- `BRONZE_RETAIL_TRANSACTIONS`
- `BRONZE_AD_EXPOSURES`
- `SILVER_ATTRIBUTION_MATCH`
- `SECURE_GOLD_CAMPAIGN_ATTRIBUTION_PERFORMANCE`
- `SHARE_CPG_PARTNER_ANALYTICS`
- `CPG_READER_ACCT_01`

## Final Validation

| Metric | Result |
|---|---:|
| Silver Match Value | 234.70 |
| Gold Shared Value | 234.70 |
| PII Exposure | FALSE |
| Reconciled | TRUE |

## Technologies
Snowflake SQL • Secure Views • Data Sharing • Reader Accounts • Resource Monitors • JSON/VARIANT