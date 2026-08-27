# ☁️ Azure Data Fundamentals & Retail Analytics Profile

A practical Azure data profile developed through the **Azure Data Fundamentals (DP-900)** course, continued self-study, and industry experience. It demonstrates cloud computing fundamentals, relational and non-relational data services, data ingestion, Microsoft Fabric Lakehouse concepts, and practical SQL analysis using retail and sales datasets.

## 🔍 Profile Overview

This profile showcases how Azure services can be combined to build a modern retail data solution:

- **Azure SQL Database** for structured relational data.
- **Azure Storage Account and Blob Storage** for raw, semi-structured, and unstructured data.
- **Azure Cosmos DB** for flexible JSON document data.
- **Eventstreams** for real-time ingestion of sales and application events.
- **Azure Data Factory** and other ingestion methods for batch data movement.
- **Microsoft Fabric Lakehouse** for analytical workloads using raw, cleaned, and curated data.
- **SQL** for extracting business insights from customers, stores, products, inventory, and orders.

The project uses anonymised, realistic retail data and does not contain production customer information.

## 🗃️ Datasets

| Dataset | Description |
|---|---|
| **customers** | Customer ID, name, city, segment, and signup date. |
| **stores** | Store ID, name, city, region, and opening date. |
| **products** | Product ID, name, category, unit price, and supplier. |
| **orders** | Retail transactions linking customers, stores, and products with date, quantity, and status. |
| **inventory** | Product stock quantities, reorder levels, and availability. |
| **JSON documents** | Flexible customer profiles, product attributes, reviews, or application records. |
| **Streaming events** | Near-real-time sales, stock, and point-of-sale events received through Eventstreams. |
| **Blob files** | CSV exports, JSON files, product images, campaign assets, and review files. |

`orders` acts as the main fact table, with relationships to customers, stores, and products. The datasets demonstrate structured, semi-structured, and unstructured data across different Azure services.

## 🔗 Retail Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    STORES ||--o{ ORDERS : fulfils
    PRODUCTS ||--o{ ORDERS : contains
    PRODUCTS ||--o{ INVENTORY : has

    CUSTOMERS {
        int customer_id PK
        varchar customer_name
        varchar city
        varchar segment
        date signup_date
    }
    STORES {
        int store_id PK
        varchar store_name
        varchar city
        varchar region
        date open_date
    }
    PRODUCTS {
        int product_id PK
        varchar product_name
        varchar category
        decimal unit_price
        varchar supplier
    }
    ORDERS {
        int order_id PK
        date order_date
        int customer_id FK
        int store_id FK
        int product_id FK
        int quantity
        varchar order_status
    }
    INVENTORY {
        int inventory_id PK
        int product_id FK
        int stock_quantity
        int reorder_level
    }
```

## ☁️ Azure Data Architecture

```text
CSV / Excel / JSON / APIs / POS Events
                 |
                 v
       Eventstreams and Batch Ingestion
                 |
       +---------+----------+
       |                    |
       v                    v
Azure Storage Account   Azure SQL Database
Blob and raw files      Relational transactions
       |
       v
Microsoft Fabric Lakehouse
Bronze -> Silver -> Gold
       |
       v
SQL analytics, warehouse models, Power BI
```

### Relational data — Azure SQL Database

Azure SQL Database represents structured transactional data such as customers, products, orders, sales, and inventory. Primary keys and foreign keys maintain relationships and support reliable SQL analysis.

### Non-relational data — Azure Storage Account

Blob Storage provides a location for CSV files, JSON records, images, campaign assets, customer reviews, and other unstructured or semi-structured content.

### Non-relational data — Azure Cosmos DB

Cosmos DB represents flexible JSON documents such as customer profiles, product catalogues, shopping carts, reviews, and application events where fields may vary between records.

### Analytical workloads — Microsoft Fabric Lakehouse

The Lakehouse combines data-lake flexibility with warehouse-style analysis. A medallion structure can be used:

- **Bronze:** raw ingested files and events.
- **Silver:** cleaned, validated, and standardised data.
- **Gold:** curated analytical tables and business metrics.

Parquet and Delta-style tables are suitable for analytical workloads because they support efficient storage, transformation, and querying of larger datasets.

## 🔄 Data Ingestion

### Batch ingestion

Batch data can be ingested from:

- CSV and Excel sales exports.
- JSON files and API responses.
- Daily inventory extracts.
- Existing relational databases.
- Scheduled files placed in Blob Storage.

Azure Data Factory can orchestrate extraction, transformation, and loading into Azure Storage, Azure SQL Database, a warehouse, or a Fabric Lakehouse.

### Eventstreams

Eventstreams support near-real-time ingestion from point-of-sale systems, applications, websites, or other event producers. A sample retail event is shown below:

```json
{
  "transaction_id": "TXN-10045",
  "product_id": "P-204",
  "quantity": 2,
  "sale_amount": 39.98,
  "store_id": "STORE-01",
  "event_time": "2026-08-27T14:45:00Z"
}
```

Events can be routed to a Lakehouse, Blob Storage, or another analytical destination for transformation and reporting.

## 🛠️ Skills Demonstrated

- **SELECT and WHERE** — retrieving and filtering data.
- **ORDER BY** — sorting and ranking result sets.
- **GROUP BY** — summarising data by category, store, or customer segment.
- **Aggregate functions** — using `COUNT`, `SUM`, and calculated values.
- **JOINs** — combining customers, orders, products, stores, and inventory.
- **NULL handling** — identifying missing relationships with `IS NULL`.
- **Schema design** — using primary keys, foreign keys, and relational integrity.
- **Cloud data architecture** — selecting services according to data type and workload.
- **Data ingestion** — using batch pipelines and streaming events.
- **Lakehouse analytics** — separating raw, cleaned, and curated data.

## 💻 Example Queries

### SELECT, WHERE, and ORDER BY

```sql
SELECT
    product_id,
    product_name,
    category,
    unit_price
FROM products
WHERE category = 'Food'
ORDER BY unit_price DESC;
```

This identifies products in the Food category and sorts them from the highest to the lowest price.

### GROUP BY and aggregation

```sql
SELECT
    p.category,
    COUNT(o.order_id) AS total_orders,
    SUM(o.quantity) AS units_sold,
    SUM(o.quantity * p.unit_price) AS estimated_revenue
FROM orders AS o
JOIN products AS p
    ON o.product_id = p.product_id
WHERE o.order_status = 'Delivered'
GROUP BY p.category
ORDER BY estimated_revenue DESC;
```

This compares delivered order activity, units sold, and estimated revenue by product category.

### INNER JOIN

```sql
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id,
    o.order_date,
    o.order_status,
    o.quantity
FROM customers AS c
INNER JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

An `INNER JOIN` returns customers with matching orders.

### LEFT JOIN

```sql
SELECT
    c.customer_id,
    c.customer_name,
    o.order_id,
    o.order_status
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
ORDER BY c.customer_id;
```

A `LEFT JOIN` retains every customer, including customers who have not placed an order.

### FULL OUTER JOIN

```sql
SELECT
    COALESCE(c.customer_id, o.customer_id) AS customer_id,
    c.customer_name,
    o.order_id,
    o.order_date,
    o.order_status
FROM customers AS c
FULL OUTER JOIN orders AS o
    ON c.customer_id = o.customer_id
ORDER BY COALESCE(c.customer_id, o.customer_id), o.order_id;
```

A `FULL OUTER JOIN` returns matched and unmatched records from both tables. The exact syntax may vary by SQL engine.

### Low-stock analysis

```sql
SELECT
    p.product_id,
    p.product_name,
    i.stock_quantity,
    i.reorder_level
FROM products AS p
JOIN inventory AS i
    ON p.product_id = i.product_id
WHERE i.stock_quantity <= i.reorder_level
ORDER BY i.stock_quantity ASC;
```

This identifies products that may require replenishment.

## 🖼️ Query Results and Evidence

The following image placeholders are included for screenshots of SQL scripts and Azure workflows. Replace them with real screenshots when available.

**SQL analysis on retail data** — grouping and aggregating sales by category.

![SQL analysis on retail data](./azure-images/sql_analysis.png)

**Retail star schema** — fact and dimension tables for sales analysis.

![Retail star schema](./azure-images/star_schema.png)

**Azure Blob Storage** — raw CSV, JSON, image, and review files.

![Azure Blob Storage showing raw retail data files](./azure-images/blob_storage.png)

**Eventstreams ingestion** — real-time retail or point-of-sale events.

![Eventstreams pipeline showing retail event ingestion](./azure-images/eventstreams_ingestion.png)

**Microsoft Fabric Lakehouse** — raw, cleaned, and curated analytical data.

![Microsoft Fabric Lakehouse showing analytical data layers](./azure-images/fabric_lakehouse.png)

**Azure SQL Database** — relational tables and SQL scripts.

![Azure SQL Database showing retail tables and query results](./azure-images/azure_sql_database.png)

**Azure Cosmos DB** — JSON document data for flexible retail records.

![Azure Cosmos DB showing JSON document containers](./azure-images/cosmos_db.png)

**Azure Data Factory pipeline** — batch ingestion from files to SQL or Lakehouse.

![Azure Data Factory pipeline showing batch ingestion](./azure-images/data_factory_pipeline.png)

## 🧰 Tools and Services

- **Azure SQL Database** — relational data and T-SQL analysis.
- **Azure Storage Account / Blob Storage** — files and unstructured data.
- **Azure Cosmos DB** — flexible JSON document data.
- **Microsoft Fabric Lakehouse** — analytical workloads and data transformation.
- **Eventstreams** — streaming ingestion.
- **Azure Data Factory** — scheduled and batch ingestion.
- **SQL Server Management Studio (SSMS)** — SQL development and testing.
- **Power BI** — potential reporting and dashboard layer.
- **GitHub** — source control and project documentation.

## 📚 Key Learning Outcomes

- Understanding how cloud computing supports scalable data solutions.
- Selecting Azure services according to data type and business workload.
- Designing a relational retail schema with primary and foreign keys.
- Writing SQL queries using filtering, sorting, grouping, aggregation, and JOINs.
- Working with structured, semi-structured, and unstructured data.
- Understanding Blob Storage, data lakes, data warehouses, and Lakehouses.
- Ingesting data through batch pipelines and Eventstreams.
- Preparing datasets for analytical reporting and business insight.
- Recognising the importance of access control, encryption, and data governance.

## 📁 Project Structure

```text
├── README.md
├── sql/
│   ├── create_tables_and_data.sql
│   ├── select_where_order_by.sql
│   ├── group_by_analysis.sql
│   └── joins_and_outer_joins.sql
├── data/
│   ├── raw/
│   ├── cleaned/
│   └── sample/
├── notebooks/
│   └── fabric_lakehouse_transformations.ipynb
├── pipelines/
│   ├── batch-ingestion.md
│   └── eventstreams-ingestion.md
├── azure-images/
│   ├── sql_analysis.png
│   ├── star_schema.png
│   ├── blob_storage.png
│   ├── eventstreams_ingestion.png
│   ├── fabric_lakehouse.png
│   ├── azure_sql_database.png
│   ├── cosmos_db.png
│   └── data_factory_pipeline.png
└── docs/
    └── data-dictionary.md
```

## 🚀 About This Profile

Built to demonstrate practical cloud data knowledge across Azure services, from ingesting retail and sales data to storing, transforming, querying, and preparing it for analytical insight.
