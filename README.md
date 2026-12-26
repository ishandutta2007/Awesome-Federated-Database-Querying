# Awesome-Federated-Database-Querying

## Top Federated Database Querying Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Distributed Cross-Database SQL Query Engines, GraphQL Supergraph & Subgraph Federation, PostgreSQL Foreign Data Wrappers, Hybrid Local-Cloud Query Engines & Multi-Source Data Virtualization*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Federated Database Querying**. These distributed SQL engines, GraphQL federation routers, and database wrapper frameworks allow applications and analysts to join, query, and mutate data across heterogeneous databases—PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, ClickHouse, S3/Iceberg lakes, and microservices—through a single unified query interface without physically migrating data.



**Examples** include MongoDB Atlas Data Federation, Starburst Galaxy, Dremio Cloud, Denodo Platform, Trino (Enterprise/Managed), Presto (IBM watsonx.data / Managed), CData Virtuality & Connect Cloud, Hasura DDN, Apollo GraphOS (Apollo Federation), and WunderGraph Cosmo Cloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, distributed MPP cross-database SQL engines (Trino, Presto, StarRocks, Apache Doris, Apache Drill, Apache Calcite), federated GraphQL routers & data engines (WunderGraph Cosmo, Apollo Router, Hasura GraphQL Engine, GraphQL Mesh), PostgreSQL Foreign Data Wrappers (PostgreSQL FDWs, Supabase Wrappers, Steampipe), and hybrid embeddable engines (DuckDB, GlareDB, MindsDB) — ideal for database architects, platform engineers, GraphQL/API leads, and data engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Trino (Enterprise / Managed Cloud Providers)](https://trino.io)** | Commercial managed offerings (Amazon Athena, Starburst, Alibaba EMR) built around the open-source Trino MPP SQL engine for interactive cross-database analytics. | **$5.00 / TB** scanned on Amazon Athena (10 MB min/query); Starburst Galaxy Pro starts at **~$0.50 / credit**. | **Athena:** No free SQL queries (DDL & failed 0-byte queries free). **Starburst Galaxy:** 3 forever-free clusters + 30-day Enterprise trial ($500 credits). | **~$716.92B** annual revenue (Amazon FY2025) |
| **[Presto (IBM watsonx.data & Managed Presto)](https://prestodb.io)** | Enterprise-supported distributed SQL query engine (with native C++ Velox acceleration) federating object storage, relational databases, and NoSQL stores for BI and AI workloads. | Starts at **~$1.00 / Resource Unit (RU)** pay-per-use on IBM Cloud. | **Lite Plan:** **30-day** free trial with **500 Resource Units** (max 1 small Presto engine + 1 small Spark engine). | **~$67.54B** annual revenue (IBM FY2025) |
| **[MongoDB Atlas Data Federation](https://mongodb.com)** | Serverless query federation service allowing developers to query, join, and aggregate live MongoDB Atlas clusters alongside AWS S3, Azure Blob, and Google Cloud Storage buckets using MQL or SQL. | Starts at **$5.00 / TB** of data processed (10 MB minimum per query). | **No free tier** for Data Federation (10 MB min charge per query; M0 free tier is 512 MB for core Atlas clusters only). | **~$2.46B** annual revenue (MongoDB FY2026) |
| **[Starburst Galaxy](https://starburst.io)** | Fully managed cloud data lakehouse and federated SQL platform powered by Trino featuring Warp Speed caching, cross-cloud governance, and 50+ enterprise database connectors. | Pro tier starts at **~$0.50 / compute credit** (pay-as-you-go). | **Free-forever tier:** Up to **3 standard clusters**; plus **30-day** Enterprise free trial with **$500 in compute credits**. | **$3.35B** valuation (>$100M ARR) |
| **[Dremio Cloud](https://dremio.com)** | Self-service lakehouse and federated query platform built on Apache Arrow and Apache Iceberg offering semantic virtual views, Reflections acceleration, and zero-copy database federation. | Starts at **$0.20 / Dremio Compute Unit (DCU)** (pay-as-you-go). | **30-day** free trial with **$400 in compute credits** (Community Edition available free for self-hosting). | **$2.0B** valuation (~$40M–$66M est. revenue) |
| **[Apollo GraphOS (Apollo Federation)](https://apollographql.com)** | Enterprise GraphQL supergraph platform enabling organizations to compose distributed domain subgraphs and database backends into a unified, governed API graph. | Developer plan starts at **$5.00 / million requests**. | **Free-forever tier:** **60 requests/min** per router instance, **3 team members**, 1 router instance/variant, **1-day** data retention. | **$1.5B** valuation (~$37M–$83M est. ARR) |
| **[Denodo Platform](https://denodo.com)** | Industry-benchmark enterprise data virtualization and logical data fabric suite unifying relational databases, cloud warehouses, SaaS APIs, and mainframes with AI-assisted query optimization. | AWS Marketplace PAYG starts around **$35.51 / hour** (software fee on `m6i.xlarge`/`m6a.xlarge`, excl. AWS infra). | **Developer Tier:** **60-day** free evaluation; **Professional Tier:** **30-day** free trial on AWS/Azure/GCP marketplaces. | **>$1B** valuation (~$160M–$280M+ est. revenue) |
| **[Hasura DDN (Data Delivery Network)](https://hasura.io)** | Next-generation federated GraphQL and semantic data delivery platform uniting PostgreSQL, MongoDB, SQL Server, Snowflake, and REST APIs into a single low-latency supergraph. | DDN Base plan starts at **$5.00 / active model / month** (model >1,000 hits/month). | **Free-forever tier:** **1 supergraph developer**, unlimited models & API requests, **15-minute** observability/trace retention. | **$1.0B** valuation (~$30M–$40M+ est. ARR) |
| **[CData Virtuality & CData Connect Cloud](https://cdata.com)** | Enterprise data virtualization and universal connectivity platform exposing 270+ relational databases, NoSQL stores, ERPs, and SaaS APIs as unified virtual SQL endpoints. | CData Connect Cloud/AI starts at **$79 / month** billed annually (**$99 / month** monthly). | **14-day** fully functional free trial (no credit card required); Connect Spreadsheets free tier: **1 user, 3 data sources**. | **~$800M** valuation (~$100M ARR) |
| **[WunderGraph Cosmo Cloud](https://wundergraph.com)** | Cloud-native GraphQL Federation and API management platform providing schema registry, distributed tracing, and high-throughput supergraph routing across microservices and databases. | Launch plan starts at **$499 / month** (up to 10 team members, 250M requests/month). | **Free-forever Developer tier:** Up to **10M requests/month**, **3 team members**, 1 federated graph, 10 subgraphs, **7-day** retention. | **~$25M–$50M** est. valuation ($10.5M total funding) |



## Open-Source GitHub Projects



- **[Trino (`trinodb/trino`)](https://github.com)**  

  Flagship open-source distributed MPP SQL query engine engineered for fast interactive analytics across heterogeneous databases—joining PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, Iceberg, Kafka, and Elasticsearch in one query.



- **[Presto (`prestodb/presto` & Prestissimo C++ Velox)](https://github.com)**  

  Battle-tested Linux Foundation open-source distributed SQL query engine originally created at Meta for low-latency federated queries across petabyte data lakes and operational databases.



- **[WunderGraph Cosmo (`wundergraph/cosmo`)](https://github.com)**  

  Full-featured open-source (Apache 2.0) Apollo Federation alternative written in Go and TypeScript featuring a high-speed Router, Schema Registry, Studio UI, and OpenTelemetry tracing.



- **[Apollo Router (`apollographql/router`)](https://github.com)**  

  Ultra-fast, open-source GraphQL Federation runtime written in Rust executing distributed query plans across multiple database-backed subgraphs with minimal latency overhead.



- **[Hasura GraphQL Engine (`hasura/graphql-engine`)](https://github.com)**  

  Leading open-source engine generating instant, low-latency GraphQL APIs with **Remote Joins** across PostgreSQL, SQL Server, BigQuery, and custom REST/GraphQL endpoints.



- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com)**  

  Versatile open-source federated query gateway unifying PostgreSQL, MySQL, MongoDB, REST/OpenAPI, gRPC, SOAP, and Kafka streams into a single federated GraphQL schema.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Ultra-fast, in-process open-source analytical SQL engine written in C++ featuring native extensions (`postgres`, `mysql`, `sqlite`, `httpfs`, `iceberg`) to attach and join live databases directly without ETL.



- **[StarRocks (`StarRocks/starrocks`) & Apache Doris (`apache/doris`)](https://github.com)**  

  Next-generation open-source vectorized MPP analytical engines featuring Multi-Catalog federation to query and join MySQL, PostgreSQL, Oracle, SQL Server, Iceberg, and Hive tables at sub-second speed.



- **[PostgreSQL Foreign Data Wrappers (`postgres_fdw`, `mongo_fdw`, `tds_fdw`, `oracle_fdw`, `multicorn`)](https://github.com)**  

  Built-in SQL/MED (`Management of External Data`) federation layer in PostgreSQL allowing standard Postgres instances to mount and join remote Postgres, MySQL, MongoDB, SQL Server, and Oracle tables as local foreign tables.



- **[Supabase Wrappers (`supabase/wrappers`)](https://github.com)**  

  Modern open-source Rust framework for building PostgreSQL Foreign Data Wrappers with pre-built connectors for Firebase, BigQuery, ClickHouse, Stripe, Airtable, S3, and Redis.



- **[GlareDB (`GlareDB/glaredb`)](https://github.com)**  

  Modern open-source SQL database written in Rust engineered specifically for hybrid and federated database querying—joining PostgreSQL, BigQuery, Snowflake, MongoDB, and Parquet files in one query.



- **[Apache Calcite (`apache/calcite`)](https://github.com)**  

  Industry-standard open-source dynamic data management and SQL query optimization framework providing cost-based federated query planning, predicate pushdowns, and adapters across dozens of databases.



- **[MindsDB (`mindsdb/mindsdb`)](https://github.com)**  

  Open-source AI data virtualization and federated query engine connecting 200+ databases, SaaS apps, and vector stores into a unified SQL/AI layer for cross-database joins and ML predictions.



- **[Apache Drill (`apache/drill`)](https://github.com)**  

  Schema-free open-source SQL query engine engineered for ad-hoc exploration and federated joins across MongoDB, HBase, Kafka, JSON/Parquet files, and relational databases.



- **[ClickHouse (`ClickHouse/ClickHouse` - External Table Engines)](https://github.com)**  

  Blazing-fast open-source columnar OLAP database featuring native `PostgreSQL`, `MySQL`, `MongoDB`, `SQLite`, `S3`, and `Iceberg` table functions to join external databases directly with ClickHouse tables.



- **[Steampipe (`turbot/steampipe`)](https://github.com)**  

  Developer-favorite open-source CLI and PostgreSQL FDW server exposing 140+ live cloud, SaaS, and DevOps APIs (AWS, GitHub, Kubernetes, Okta, Jira) as queryable SQL tables alongside relational databases.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer federating business metrics and intelligent pre-aggregations across multiple underlying SQL databases behind unified SQL/REST/GraphQL APIs.



- **[Apache DataFusion (`apache/datafusion`)](https://github.com)**  

  Extensible, high-performance open-source query execution engine written in Rust using Apache Arrow—serving as the core building block for custom federated SQL and lakehouse systems.



- **[Apache Ranger (`apache/ranger`) & OPA (`open-policy-agent/opa`)](https://github.com)**
