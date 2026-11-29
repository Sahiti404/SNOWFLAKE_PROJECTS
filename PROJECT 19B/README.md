# Project 19B — Healthcare Patient Journeys & Promotion Coverage Factless Models

## Overview
A Snowflake SQL data modeling project focused on healthcare patient journeys, staff coverage, and treatment billing. The project demonstrates multiple fact table designs and analytical techniques.

## Key Implementations
- Created a **Factless Fact Table** to track doctor-on-duty assignments and identify departments with zero night-shift coverage.
- Built an **Accumulating Snapshot Fact Table** to track patient triage, admission, and discharge milestones.
- Created a **Transaction Fact Table** for treatment billing with `CLAIM_ID` as a **Degenerate Dimension**.
- Calculated `NET_CHARGE` and categorized measures as **Additive** and **Non-Additive**.
- Performed billing aggregation by encounter and identified **unbilled encounters** using `LEFT JOIN`.

## Technology
- **Snowflake SQL**
- **Snowflake Stages & COPY INTO**
- **SQL Data Modeling & Aggregation**