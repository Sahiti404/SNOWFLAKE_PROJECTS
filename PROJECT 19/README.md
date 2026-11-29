# Project 19A — E-Commerce Sales, Inventory & Fulfillment

## Overview
Designed a Snowflake data warehouse model for e-commerce sales, inventory snapshots, and order fulfillment lifecycles.

## Key Implementations
- **Junk Dimension:** `DIM_ORDER_INDICATORS`
- **Transaction Fact:** `FACT_SALES_TRANSACTIONS`
- **Degenerate Dimension:** `ORDER_ID`
- **Periodic Snapshot:** `FACT_INVENTORY_SNAPSHOT`
- **Accumulating Snapshot:** `FACT_ORDER_FULFILLMENT`
- Fulfillment milestone lag and lifecycle status calculations
- Revenue aggregation by payment method

## Technologies
- Snowflake
- SQL
- Dimensional Data Warehouse Modeling