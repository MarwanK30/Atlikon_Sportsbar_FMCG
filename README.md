# SportsBar × Atlikon: FMCG Data Integration on Databricks

An end-to-end data engineering project that brings an acquired company’s raw, inconsistent data into a parent company’s analytics model, using **Databricks, PySpark, SQL and Delta Lake**.

## Business problem

**Atlikon** (parent company) already has a curated Gold layer. **SportsBar**, a company it acquired, delivers raw CSV files with different structures, a different level of detail and data quality problems. The goal is one consistent model for reporting across both companies.

## Architecture

![Project architecture](resources/project_architecture.png)

The project follows the **Medallion Architecture**, organised in Unity Catalog (`fmcg` catalog):

| Layer | Purpose |
|---|---|
| **Bronze** | Raw data, plus load timestamp, file name and file size |
| **Silver** | Cleaned, standardised and validated data |
| **Gold** | Business-ready tables, merged into the parent company’s model |

## Data

| Source | Content |
|---|---|
| Atlikon | 18 customers, 397 products, 794 price records, 93,055 sales rows, plus 4,485 incremental rows |
| SportsBar, history | 151 daily order files (Jul–Nov 2025), 51,810 rows |
| SportsBar, incremental | 31 daily order files (Dec 2025), 9,967 rows |
| SportsBar, reference | Raw customer, product and price files |

## Data quality work

| Problem | Solution |
|---|---|
| Duplicate records | Deduplication on business keys |
| Extra spaces and inconsistent capitalisation | Trimming and title case |
| Misspelled city names (e.g. “Bengalurruu”) | Mapping to standard names; remaining blanks defaulted to New Delhi |
| “Protien” typo in products | Corrected with regular expressions |
| Mixed date formats | Parsed into a single date type |
| Negative or non-numeric prices | Converted to positive values, or 0 if not numeric |
| Missing order quantities | Rows removed |
| Non-numeric customer and product IDs | Replaced with a fallback ID (999999) |

## Data modelling

- **Star schema:** `fact_orders` with customer, product, price and date dimensions.
- **Conformed product key:** `product_code` generated with SHA-256 from the product name.
- **Grain alignment:** SportsBar’s daily sales are aggregated to Atlikon’s monthly level.
- **Yearly pricing:** a window function selects the latest non-zero price per product and year.
- **Reporting view:** `vw_fact_orders_enriched` joins the fact and dimensions and calculates revenue (`total_amount_inr`).

## Loading strategy

- **Full load** for historical data.
- **Incremental load** for new daily files:
  1. Files arrive in a `landing` folder in a Unity Catalog Volume.
  2. They are appended to Bronze, staged, and moved to `processed`.
  3. Delta `MERGE` upserts the new records into Silver and Gold.
  4. Only the affected months are recalculated and merged into the parent table.

## Orchestration

A **Databricks Lakeflow Job** runs the notebooks in dependency order:

`Customers → Products → Prices → Orders (incremental)`

## Dashboard

A Databricks dashboard shows revenue, quantity, customers and average selling price, with trends by month and breakdowns by product, channel, customer and variant. It can be filtered by year, quarter, month, channel and category.

![FMCG dashboard](2_dashboarding/fmcg_dashboard.png)

## Tech stack

Databricks · PySpark · SQL · Delta Lake (MERGE, Change Data Feed) · Unity Catalog · Lakeflow Jobs · Databricks Dashboards

## Repository structure

```
├── 0_data/            # Parent and child company source files
├── 1_codes/
│   ├── 1_setup/       # Catalog, schemas, utilities, date dimension
│   ├── 2_dimension_data_processing/
│   └── 3_fact_data_processing/   # Full and incremental loads
├── 2_dashboarding/    # Reporting view and dashboard export
├── 3_pipeline/        # Lakeflow Job definition
└── resources/         # Architecture diagrams
```

## How to run

1. Import the notebooks into a Databricks workspace and update the `%run` and job notebook paths.
2. Run `setup_catalogs`, then upload the source files to the Volume.
3. Create the parent company’s Gold tables from its full-load files.
4. Run the date dimension, the dimension notebooks and the full-load fact notebook.
5. For new data, upload files to `orders/landing` and run the job.
6. Create the reporting view and open the dashboard.
