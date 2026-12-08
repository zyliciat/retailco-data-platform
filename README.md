# retailco-data-platform

## 1 Overview
This is a exercise data platform just for practice.

![Architecture Diagram](./assets/architecture/retailco-architecture-1. Azure architecture.drawio.png)

| Source | Owned by | Arrives as | Built-in problems you'll have to handle |
|---|---|---|---|
| Web orders | E-commerce team | JSON files dropped into a landing folder, several per day | Duplicates, resent files, a malformed record, a new field added mid-week, late arrivals |
| Customer changes | CRM team | CDC files (insert/update/delete with a sequence number) | Out-of-order changes, deletes, customers who move country |
| Products | Merchandising | Full snapshot CSV every night | Discontinued products disappear from the file; prices change |
| CRM master data | CRM team | A live Azure SQL database | You must read it without hurting the source; no files |

linked github account in databricks settings to allow databricks to do push and pulls to github repos, and clone github repo

## 2 Infra Setup
RetailCo will be based in Singapore. All resources in Azure portal will be named `type-project-purpose-env`

1. Create all these infra resources
| Resource | Resource Name |
|--|--|
|Resource Group | rg-retailco-lab-sea|
| Storage Account | stretailcolab|
| Key Vault | kv-retailco-lab-sea |
| Databricks workspace | dbw-retailco-lab-sea |
| Access Connector for databricks | ac-retailco-lab-sea |
| Azure SQL Server / DB | sql-retailco-sea or sqldb-retailco |
| Unity Catalog | retailco_dev and retailco_prod |
| Schemas | raw, bronze, silver gold, ops |
| Security Groups | retailco_engineers, retailco_analysts, retail_pii_readers |

Infra configs:
- when creating the storage account make sure hierarchical namespace is enabled
- grant key vault secrets officer to be able to add secrets
- grant the access connector storage blob data contributor access
- Check in databricks that there is a catalog named after your workspace which means that unity catalog is enabled
- allow sql to have both entra and sql authentication, for sql server to enable public access and set exception to allow azure services to access, for SQL DB  add current client IP address setting

can also open a new notebook and do sql check:
- select current_metastore();
- select current_catalog();
- select current_user();

## 3 databricks Environment set up

### Databricks mock user account and group creation and role assignments 
Create a databricks admin account and grant owner privileged access in azure portal to the subscription

Then go to databricks account console to create 3 groups: retailco_engineers, retailco_analysts, retail_pii_readers, retailco_country_sg
 https://accounts.azuredatabricks.net/ 

can create additional mock accounts
accounts used:
- DB admin account: dbadmin@<tenant>.onmicrosoft.com
- Engineer 1 account:  engineer1@<tenant>.onmicrosoft.com
- Engineer 2:  engineer2@<tenant>.onmicrosoft.com
- Analyst 1: analyst1@<tenant>.onmicrosoft.com
- Analyst 2: analyst2@<tenant>.onmicrosoft.com

Create the users in entra id dont assign them any role in azure portal then on databricks with the admin account, add the members to the groups and grant the group `user` rights to the workspace. 
Assign DB admin account admin access to the databricks workspace as well

### Create service principal to run jobs autonomously
In databricks account console, add new service principal called sp-retailco-deployer, then add this service principal as a user in your workspace. (use the application ID)

### Storage credentials and external location
in databricks workspace, under catalog, add a new credential cred_retailco_lab with azure managed identity, and plug in the ID of the access connector created on azure portal. (use the ID from the properties tab)

### Create external locations in the catalog

Create landing, dev and prod containers on ADLS, where the ADLS storage account is `stretailcolab`.

| Name | URL | Credential |
|---|---|---|
| loc_landing | `abfss://landing@<storageaccount>.dfs.core.windows.net/` | `cred_retailco_lab` |
| loc_dev | `abfss://dev@<storageaccount>.dfs.core.windows.net/` | `cred_retailco_lab` |
| loc_prod | `abfss://prod@<storageaccount>.dfs.core.windows.net/` | `cred_retailco_lab` |

## 4 Source data
Mock data being generated referencing the generate-source-data notebook
- landing_source_files to mock generate json and csv product, orders and customer data
- sql db data to mock sql data pulled from crm data source

### keyvault

- grant keyvault secrets user to Azuredatabricks to let databricks read keyvault secrets
- open `https://<workspaceurl>.azuredatabricks.net/#secrets/createScope` to create secret scope. scopename retailco, manage principal for all workspace users, NSR name: vault URI, resource ID = keyvault resource ID

sql-password: sql db password

# 5 Bronze Ingestion (Code-first approach)
There are 4 bronze tables, they will be ingested in separate notebooks, 1 notebook per table manually via code notebooks first.

| Bronze table | Source | Method | Why this method |
|---|---|---|---|
| `bronze.products` | Nightly CSV snapshot in landing/source_files | `COPY INTO` | Small, simple, SQL-only, one file per day |
| `bronze.orders` | JSON files, several a day in landing/source_files | Auto Loader | Handles many files, schema changes, and bad records |
| `bronze.customers_cdc` | CDC CSV files in landing/source_files | Auto Loader | Ensures change files are tracked and not missed or double-loaded |
| `bronze.crm_loyalty` | Azure SQL table | Lakehouse Federation + watermark | Reads directly from the live database; no files required |

Key concepts:
- COPY INTO: SQL-based file ingestion. Tracks previously loaded files, making repeated runs idempotent.
- Auto Loader: Incrementally discovers and processes new files without manually tracking them.
- Schema evolution: Detects new source columns and updates the Bronze table schema.
- Schema hints: Specify expected data types for important columns during ingestion.
- _rescued_data: Preserves unexpected or malformed data that cannot be parsed correctly.
- _source_file: Records the original file path for data lineage and troubleshooting.
- _ingested_at: Records when the data entered Bronze.
- Checkpoint: Tracks streaming progress and processed files. Each Auto Loader stream needs its own checkpoint.
- Watermark: Uses a timestamp such as updated_at to identify records that have changed since the previous load.
- Lakehouse Federation: Allows external database tables to be queried through Unity Catalog without first copying the data.

Other considerations: 
- Raw data: Keep source values as STRING where appropriate. Type conversion and data cleansing happen in Silver.
- Snapshot history: Append daily product snapshots instead of overwriting them, so historical changes can be tracked.
- Auto Loader: Use cloudFiles with schemaLocation and checkpointLocation. These serve different purposes.
- Schema changes: With the default addNewColumns behaviour, Auto Loader may stop once when a new column appears. Rerunning allows ingestion to continue with the updated schema.
- Bad records: Preserve malformed data using _rescued_data instead of silently dropping it.
- CDC sequence: Store seq as BIGINT, not STRING, to ensure numeric ordering is correct.
- Watermark: Use MAX(updated_at) to identify new or updated records. Use COALESCE with an initial timestamp for the first load.
- Credentials: Store database passwords in Databricks Secrets. Never hard-code credentials in notebooks.

Checkpoint vs watermark
| Feature | Checkpoint | Watermark |
|---|---|---|
| Used by | Auto Loader / Structured Streaming | Batch incremental ingestion |
| Tracks | Processed files and streaming progress | Latest processed timestamp |
| Purpose | Avoid reprocessing previously discovered files | Identify new or updated database records |
| Example | `checkpointLocation` | `MAX(updated_at)` |

<sub>Important: Deleting a checkpoint can cause Auto Loader to process previously loaded files again, introducing duplicates into Bronze.</sub>

# 6 Bronze to Silver (Code-first approach)
Build clean, deduplicated, and properly typed Silver tables from Bronze using hand-written SQL and PySpark.

| Silver table | Processing pattern | Key activities |
|---|---|---|
| `silver.orders` | Streaming + `foreachBatch` MERGE | Incremental processing, data cleansing, deduplication, type conversion, timezone handling |
| `silver.order_lines` | Streaming + `foreachBatch` MERGE | Explode nested order items into individual order lines |
| `silver.orders_quarantine` | Append | Capture invalid records with rejection reasons |
| `silver.customers` | Batch MERGE (SCD Type 1) | Apply latest CDC changes, handle deletes, prevent out-of-order updates |
| `silver.customers_history` | Hand-written SCD Type 2 MERGE | Maintain customer history with effective dates and current-record flags |
| `silver.products` | Snapshot MERGE | Synchronise product data and handle missing products with soft deletes |
| `silver.loyalty` | Full rebuild | Recreate the table using the latest record per customer |

Key concepts:
- Data cleansing:	Use TRY_CAST, timestamp conversion and standardisation such as UPPER(TRIM()).
- Deduplication: Use ROW_NUMBER() to keep the latest record per business key before MERGE.
- Quarantine: Separate invalid records and store rejection reasons for investigation.
- Incremental processing: Use readStream + foreachBatch to process new Bronze records.
- MERGE: Insert new records and update existing records without creating duplicates.
- CDC ordering: Use s.seq > t.seq to prevent older changes overwriting newer records.
- SCD Type 1: Overwrite existing records; only the latest version is retained.
- SCD Type 2: Preserve historical versions with effective dates and current-record flags.
- Soft delete: Mark records as inactive instead of physically deleting them.
- Snapshot sync: Compare against the latest complete snapshot to identify new, changed and missing records.
- Full rebuild: Recreate smaller tables from the source of truth when incremental processing is unnecessary.
- Constraints: Use CHECK constraints to enforce important data quality rules.

Other key considerations
- Orders: Store timestamps in UTC and derive order_date_sg for Singapore reporting.
- Quarantine: Use txnAppId and txnVersion to prevent duplicate appends when a streaming batch is retried.
- MERGE: Deduplicate source records first; multiple source rows matching the same target key can cause MERGE failures.
- Customers: Always apply the CDC sequence ordering guard (s.seq > t.seq).
- SCD Type 2: Process business days in order. Close the previous record and insert a new version when customer attributes change.
- Products: Only use NOT MATCHED BY SOURCE with a complete snapshot. Soft deletes preserve historical references.
- Loyalty: Full rebuild is suitable for small tables where simplicity is preferable to incremental logic.

Idempotency check:
1. Run all Silver notebooks.
2. Record row counts for every Silver table.
3. Rerun all notebooks (for SCD2, rerun the last processed day).
4. Record row counts again and compare.
5. Check Delta table history for unnecessary inserts, updates or deletes.