# retailco-data-platform

## 1 Overview
This is a exercise data platform just for practice.

![Architecture Diagram](./assets/retailco_archi.png)

| Source | Owned by | Arrives as | Built-in problems you'll have to handle |
|---|---|---|---|
| Web orders | E-commerce team | JSON files dropped into a landing folder, several per day | Duplicates, resent files, a malformed record, a new field added mid-week, late arrivals |
| Customer changes | CRM team | CDC files (insert/update/delete with a sequence number) | Out-of-order changes, deletes, customers who move country |
| Products | Merchandising | Full snapshot CSV every night | Discontinued products disappear from the file; prices change |
| CRM master data | CRM team | A live Azure SQL database | You must read it without hurting the source; no files |


## 2 Infra
RetailCo will be based in Singapore. All resources in Azure portal will be named `type-project-purpose-env`

| Resource | Resource Name |
|--|--|
|Resource Group | rg-retailco-lab-sea|
| Storage Account | stretailcolab|
| Key Vault | kv-retailco-lab |
| Databricks workspace | dbw-retailco-lab |
| Access Connector | ac-retailco-lab |
| Azure SQL Server / DB | sql-retailco or sqldb-retailco |
| Unity Catalog | retailco_dev and retailco_prod |
| Schemas | raw, bronze, silver gold, ops |
| Security Groups | retailco_engineers, retailco_analysts, retail_pii_readers |
