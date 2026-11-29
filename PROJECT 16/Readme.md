# Project 16 – Healthcare Claims & Billing CDC Pipeline

## Overview
Built a Snowflake healthcare claims pipeline using **Bronze, Silver, and Dynamic Table layers** with JSON ingestion, invalid-record quarantine, CDC stream tracking, deduplication, and financial reconciliation.

## Key Components
- JSON ingestion using `COPY INTO`
- Invalid JSON handling with `TRY_PARSE_JSON`
- Quarantine table for malformed records
- Stream-based CDC tracking
- Silver-layer claim deduplication using `ROW_NUMBER()`
- Net payable calculation
- Dynamic Table for provider-level financial summaries
- Dynamic Table refresh and DAG monitoring
- Bronze/Silver/Gold reconciliation

## Reconciliation
- Bronze Total: **257,700**
- Silver Total: **197,700**
- Gold Total: **152,700**
- Reconciled: **TRUE**

## Technologies
**Snowflake SQL | Streams | Dynamic Tables | JSON | CDC | COPY INTO**