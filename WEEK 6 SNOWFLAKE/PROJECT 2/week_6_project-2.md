Week_6_PROJECT 2: 

Day 27 — Snowflake Architecture, Virtual Warehouses & Bulk Data Ingestion

Platform & Requirements
-----------------------
Platform: Snowflake Data Cloud   

Interface: Snowsight Web UI & SnowSQL CLI

Prerequisites: Active Snowflake Enterprise Free Trial account, local terminal with SnowSQL installed.  


 Problem Statement:
 ------------------
 You are a Senior Data Engineer at GlobalMart Enterprise. Following initial setup, GlobalMart is migrating daily transactional streams into Snowflake.
 
 The team needs to:
 1. Build multi-cluster Virtual Warehouses to handle concurrent query loads and auto-scaling.   

 2. Ingest bulk transactional records into internal named stages using file formats and error-handling options.  
 
 3. Leverage micro-partition metadata, query profiles, and metadata functions to inspect data layout without consuming unnecessary compute credits.   
 
 4. Perform programmatic data transformations, stage audits, and zero-copy database cloning. 

Setup Instructions (Instructor Ingestion Code)
------------------------------------------------
Run this base setup script in Snowflake to provision the target database, staging schema, internal stages, base raw table, and populate 50 raw transaction records:


-- Create base database and schema for Day 27

CREATE OR REPLACE DATABASE GLOBALMART_INGEST_DB;
CREATE SCHEMA GLOBALMART_INGEST_DB.SALES_STAGING;
USE DATABASE GLOBALMART_INGEST_DB;
USE SCHEMA SALES_STAGING;

-- Create Raw Orders Staging Table
CREATE OR REPLACE TABLE TRANSACTIONS_RAW (
    TRANSACTION_ID VARCHAR(50),
    CUSTOMER_ID INT,
    PRODUCT_SKU VARCHAR(50),
    ORDER_DATE TIMESTAMP_NTZ,
    UNIT_PRICE NUMBER(10,2),
    QUANTITY INT,
    STATUS VARCHAR(20)
);

-- Create an Internal Named Stage
CREATE OR REPLACE STAGE DAILY_INVENTORY_STAGE
    FILE_FORMAT = (TYPE = 'CSV' FIELD_OPTIONALLY_ENCLOSED_BY = '"' SKIP_HEADER = 1);

-- Populate Initial Data Stream (50 Transaction Records)
INSERT INTO TRANSACTIONS_RAW VALUES 
('TXN-1001', 1001, 'PROD-A', '2026-09-01 08:30:00', 150.00, 2, 'COMPLETED'),
('TXN-1002', 1002, 'PROD-B', '2026-09-01 08:45:00', 299.99, 1, 'COMPLETED'),
('TXN-1003', 1003, 'PROD-C', '2026-09-01 09:12:00', 45.50, 5, 'CANCELLED'),
('TXN-1004', 1004, 'PROD-A', '2026-09-01 09:30:00', 150.00, 1, 'COMPLETED'),
('TXN-1005', 1005, 'PROD-D', '2026-09-01 10:05:00', 89.00, 3, 'PENDING'),
('TXN-1006', 1006, 'PROD-B', '2026-09-01 10:20:00', 299.99, 2, 'COMPLETED'),
('TXN-1007', 1007, 'PROD-E', '2026-09-01 11:00:00', 1200.00, 1, 'COMPLETED'),
('TXN-1008', 1008, 'PROD-C', '2026-09-01 11:15:00', 45.50, 10, 'COMPLETED'),
('TXN-1009', 1009, 'PROD-A', '2026-09-01 11:45:00', 150.00, 4, 'REFUNDED'),
('TXN-1010', 1010, 'PROD-D', '2026-09-01 12:10:00', 89.00, 1, 'COMPLETED'),
('TXN-1011', 1011, 'PROD-B', '2026-09-02 08:15:00', 299.99, 3, 'COMPLETED'),
('TXN-1012', 1012, 'PROD-E', '2026-09-02 08:50:00', 1200.00, 2, 'COMPLETED'),
('TXN-1013', 1013, 'PROD-A', '2026-09-02 09:10:00', 150.00, 1, 'COMPLETED'),
('TXN-1014', 1014, 'PROD-C', '2026-09-02 09:40:00', 45.50, 2, 'COMPLETED'),
('TXN-1015', 1015, 'PROD-B', '2026-09-02 10:00:00', 299.99, 1, 'PENDING'),
('TXN-1016', 1016, 'PROD-D', '2026-09-02 10:30:00', 89.00, 5, 'COMPLETED'),
('TXN-1017', 1017, 'PROD-E', '2026-09-02 11:15:00', 1200.00, 1, 'CANCELLED'),
('TXN-1018', 1018, 'PROD-A', '2026-09-02 11:50:00', 150.00, 3, 'COMPLETED'),
('TXN-1019', 1019, 'PROD-C', '2026-09-02 12:30:00', 45.50, 8, 'COMPLETED'),
('TXN-1020', 1020, 'PROD-B', '2026-09-02 13:00:00', 299.99, 2, 'COMPLETED'),
('TXN-1021', 1021, 'PROD-A', '2026-09-03 08:00:00', 150.00, 1, 'COMPLETED'),
('TXN-1022', 1022, 'PROD-D', '2026-09-03 08:25:00', 89.00, 2, 'COMPLETED'),
('TXN-1023', 1023, 'PROD-E', '2026-09-03 09:00:00', 1200.00, 1, 'REFUNDED'),
('TXN-1024', 1024, 'PROD-B', '2026-09-03 09:30:00', 299.99, 4, 'COMPLETED'),
('TXN-1025', 1025, 'PROD-C', '2026-09-03 10:10:00', 45.50, 12, 'COMPLETED'),
('TXN-1026', 1026, 'PROD-A', '2026-09-03 10:45:00', 150.00, 2, 'COMPLETED'),
('TXN-1027', 1027, 'PROD-D', '2026-09-03 11:15:00', 89.00, 1, 'PENDING'),
('TXN-1028', 1028, 'PROD-E', '2026-09-03 11:50:00', 1200.00, 3, 'COMPLETED'),
('TXN-1029', 1029, 'PROD-B', '2026-09-03 12:15:00', 299.99, 1, 'COMPLETED'),
('TXN-1030', 1030, 'PROD-C', '2026-09-03 13:00:00', 45.50, 6, 'CANCELLED'),
('TXN-1031', 1031, 'PROD-A', '2026-09-04 08:10:00', 150.00, 2, 'COMPLETED'),
('TXN-1032', 1032, 'PROD-B', '2026-09-04 08:40:00', 299.99, 1, 'COMPLETED'),
('TXN-1033', 1033, 'PROD-D', '2026-09-04 09:15:00', 89.00, 4, 'COMPLETED'),
('TXN-1034', 1034, 'PROD-E', '2026-09-04 09:50:00', 1200.00, 1, 'COMPLETED'),
('TXN-1035', 1035, 'PROD-C', '2026-09-04 10:20:00', 45.50, 15, 'COMPLETED'),
('TXN-1036', 1036, 'PROD-A', '2026-09-04 11:00:00', 150.00, 5, 'PENDING'),
('TXN-1037', 1037, 'PROD-B', '2026-09-04 11:30:00', 299.99, 2, 'COMPLETED'),
('TXN-1038', 1038, 'PROD-D', '2026-09-04 12:00:00', 89.00, 3, 'COMPLETED'),
('TXN-1039', 1039, 'PROD-E', '2026-09-04 12:45:00', 1200.00, 2, 'COMPLETED'),
('TXN-1040', 1040, 'PROD-C', '2026-09-04 13:15:00', 45.50, 4, 'COMPLETED'),
('TXN-1041', 1041, 'PROD-A', '2026-09-05 08:00:00', 150.00, 3, 'COMPLETED'),
('TXN-1042', 1042, 'PROD-B', '2026-09-05 08:30:00', 299.99, 2, 'COMPLETED'),
('TXN-1043', 1043, 'PROD-C', '2026-09-05 09:00:00', 45.50, 7, 'COMPLETED'),
('TXN-1044', 1044, 'PROD-D', '2026-09-05 09:30:00', 89.00, 2, 'CANCELLED'),
('TXN-1045', 1045, 'PROD-E', '2026-09-05 10:00:00', 1200.00, 1, 'COMPLETED'),
('TXN-1046', 1046, 'PROD-A', '2026-09-05 10:30:00', 150.00, 1, 'COMPLETED'),
('TXN-1047', 1047, 'PROD-B', '2026-09-05 11:00:00', 299.99, 3, 'COMPLETED'),
('TXN-1048', 1048, 'PROD-C', '2026-09-05 11:30:00', 45.50, 10, 'REFUNDED'),
('TXN-1049', 1049, 'PROD-D', '2026-09-05 12:00:00', 89.00, 5, 'COMPLETED'),
('TXN-1050', 1050, 'PROD-E', '2026-09-05 12:30:00', 1200.00, 2, 'COMPLETED');


Tasks & Expected Outputs
-------------------------
Task 1: Multi-Cluster Virtual Warehouse Configuration
Instructions: Write a DDL statement to create a Multi-Cluster Virtual Warehouse named INGEST_LOAD_WH.
Size: SMALL   
Scaling Policy: STANDARD   
Auto-Suspend: 180 seconds   
Min Clusters: 1  
 Max Clusters: 3   
 Comment: 'Multi-cluster compute warehouse for high-concurrency ingestion'
 Validation: Show properties for INGEST_LOAD_WH.

 Expected Output:
 ----------------
 +----------------+---------+-------+--------------+-------------+--------------+-| name           | state   | size  | min_clusters | max_clusters| auto_suspend | scaling_policy    |
|----------------+---------+-------+--------------+-------------+--------------+-------------------|
| INGEST_LOAD_WH | STARTED | Small | 1            | 3           | 180          | STANDARD          |
+----------------+---------+-------+--------------+-------------+--------------


Task 2: Named File Format Specification
Instructions: Create a reusable named file format object in 
            GLOBALMART_INGEST_DB.SALES_STAGING called CSV_BULK_FORMAT. 
Type: CSV  
Field Delimiter: ,   
Skip Header: 1   
Field Optionally Enclosed By: "   
Null String Values: ('NULL', 'null', '')   
Empty Field as NULL: TRUE   
Validation: Describe the attributes of CSV_BULK_FORMAT


Expected Output:
--------------------
+---------------------------+----------------+---------------+
| property                  | property_type  | property_value|
|---------------------------+----------------+---------------+
| TYPE                      | String         | CSV           |
| RECORD_DELIMITER          | String         | \n            |
| FIELD_DELIMITER           | String         | ,             |
| SKIP_HEADER               | Integer        | 1             |
| FIELD_OPTIONALLY_ENCLOSED_BY| String       | "             |
| NULL_IF                   | List           | [NULL, null, ]|
+---------------------------+----------------+---------------+


Task 3: Product SKU Revenue Aggregations
Instructions:
--------------
Query TRANSACTIONS_RAW using virtual columns and aggregations to compute total units sold and total gross revenue (UNIT_PRICE * QUANTITY) per product SKU for orders where status is 'COMPLETED'.   
Validation:
-----------
Execute the aggregation query grouped by PRODUCT_SKU ordered by total revenue descending.

Expected Output:
----------------
+-------------+--------------------+-------------------+
| PRODUCT_SKU | TOTAL_UNITS_SOLD   | GROSS_REVENUE     |
|-------------+--------------------+-------------------|
| PROD-E      |                 12 |          14400.00 |
| PROD-B      |                 22 |           6599.78 |
| PROD-A      |                 22 |           3300.00 |
| PROD-C      |                 72 |           3276.00 |
| PROD-D      |                 20 |           1780.00 |
+-------------+--------------------+-------------------+


Task 4: Zero-Copy Cloning for Development Sandbox
-------------------------------------------------
Instructions: Create a Zero-Copy Clone of the GLOBALMART_INGEST_DB database named GLOBALMART_DEV_DB for testing ingestion pipelines without duplicating underlying storage.  
Validation: List all databases matching pattern GLOBALMART%. 

Expected Output:
------------------
+------------------------+----------------------+
| name                   | origin               |
|------------------------+----------------------|
| GLOBALMART_DEV_DB      | GLOBALMART_INGEST_DB |
| GLOBALMART_INGEST_DB   |                      |
+------------------------+----------------------+

Task 5: Micro-Partition & Storage Metadata Inspection
Instructions: Execute Snowflake system metadata functions to evaluate micro-partition layout, depth, and pruning statistics for table TRANSACTIONS_RAW.   Validation: Run SELECT SYSTEM$CLUSTERING_INFORMATION('TRANSACTIONS_RAW');.   

Expected Output:
+---------------------------------------------------------------------------------+
| SYSTEM$CLUSTERING_INFORMATION('TRANSACTIONS_RAW')                               |
|---------------------------------------------------------------------------------|
| {                                                                               |
|   "cluster_by_keys" : "NONE",                                                   |
|   "notes" : "Table is unclustered",                                             |
|   "total_partition_count" : 1,                                                  |
|   "total_constant_partition_count" : 0,                                         |
|   "average_overlaps" : 0.0,                                                     |
|   "average_depth" : 1.0                                                         |
| }                                                                               |
+---------------------------------------------------------------------------------+


Task 6: Conditional Data Ingestion & Transformation

Instructions: Create a target summary table DAILY_SALES_METRICS in schema SALES_STAGING. Write an INSERT INTO ... SELECT query that extracts data from TRANSACTIONS_RAW, calculates daily aggregates (Total Transactions, Completed Revenue, Refunded Revenue), and writes the transformed rows.   

Validation: Query DAILY_SALES_METRICS ordered by SALE_DATE.

Expected Output:

+------------+--------------------+-------------------+--------------------+
| SALE_DATE  | TOTAL_TRANSACTIONS | COMPLETED_REVENUE | REFUNDED_REVENUE   |
|------------+--------------------+-------------------+--------------------|
| 2026-09-01 |                 10 |           2144.48 |             600.00 |
| 2026-09-02 |                 10 |           5024.42 |               0.00 |
| 2026-09-03 |                 10 |           6334.86 |            1200.00 |
| 2026-09-04 |                 10 |           8933.57 |               0.00 |
| 2026-09-05 |                 10 |           6918.47 |             455.00 |
+------------+--------------------+-------------------+--------------------+


Task 7: Error-Handling Simulation with Validation Mode

Instructions: Perform a validation check simulating a bulk COPY INTO operation on @DAILY_INVENTORY_STAGE using VALIDATION_MODE = 'RETURN_ERRORS' to catch formatting errors before performing actual writes.   

Validation: Execute validation command against the stage.

Expected Output:
----------------
+---------------------------------------------------------------------+
| error                                                               |
|---------------------------------------------------------------------|
| File is empty or no staged files match expression.                  |
+---------------------------------------------------------------------+


Task 8: Compute Resource Auto-Scaling Modification
Instructions: Modify INGEST_LOAD_WH configuration to use ECONOMY scaling policy (which favors credit savings over immediate cluster spinning) and set auto-suspend to 60 seconds.  
Validation: Show attributes for INGEST_LOAD_WH.   

Expected Output:

+----------------+---------+-------+--------------+-------------+--------------+-------------------+
| name           | state   | size  | min_clusters | max_clusters| auto_suspend | scaling_policy    |
|----------------+---------+-------+--------------+-------------+--------------+-------------------|
| INGEST_LOAD_WH | STARTED | Small | 1            | 3           | 60           | ECONOMY           |
+----------------+---------+-------+--------------+-------------+--------------+-------------------+


Task 9: Internal Stage Metadata QueryingInstructions: Run a stage metadata inspection query using LIST to verify files and byte counts residing inside @DAILY_INVENTORY_STAGE.   
Validation: Run LIST @DAILY_INVENTORY_STAGE;.   

Expected Output:
.+------+------+--------+---------------+
| name | size | md5    | last_modified |
|------+------+--------+---------------+
| 0 Row(s) produced.                   |
+------+------+--------+---------------+


Task 10: SnowSQL Command-Line Session Audit
Instructions: Open terminal and run a SnowSQL command using the -q parameter to calculate global high-level KPI totals (TOTAL_ORDERS_COUNT, TOTAL_GROSS_REVENUE) directly from GLOBALMART_INGEST_DB.SALES_STAGING.TRANSACTIONS_RAW.  

 Terminal Command:
 snowsql -a <your_account_identifier> -u <your_username> -q "SELECT COUNT(*) AS TOTAL_ORDERS_COUNT, SUM(UNIT_PRICE * QUANTITY) AS TOTAL_GROSS_REVENUE FROM GLOBALMART_INGEST_DB.SALES_STAGING.TRANSACTIONS_RAW;"


 Expected Output in Terminal:

 +--------------------+---------------------+
| TOTAL_ORDERS_COUNT | TOTAL_GROSS_REVENUE |
|--------------------+---------------------|
|                 50 |            32078.28 |
+--------------------+---------------------+
1 Row(s) produced. Time Elapsed: 0.312s