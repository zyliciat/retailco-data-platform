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

# 5 Bronze ingestion
There are 4 bronze tables, they will be ingested in separate notebooks, 1 notebook per table.

| Bronze table | Source | Method | Why this method |
|---|---|---|---|
| `bronze.products` | Nightly CSV snapshot in landing/source_files | `COPY INTO` | Small, simple, SQL-only, one file per day |
| `bronze.orders` | JSON files, several a day in landing/source_files | Auto Loader | Handles many files, schema changes, and bad records |
| `bronze.customers_cdc` | CDC CSV files in landing/source_files | Auto Loader | Ensures change files are tracked and not missed or double-loaded |
| `bronze.crm_loyalty` | Azure SQL table | Lakehouse Federation + watermark | Reads directly from the live database; no files required |

