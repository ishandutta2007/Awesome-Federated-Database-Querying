<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Federated Database Querying Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Federated-Database-Querying/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Federated Database Querying

> **Curated list of SaaS/commercial platforms and open-source GitHub projects for Federated Database Querying, Distributed Cross-Database SQL Engines, GraphQL Supergraph Federation, PostgreSQL Foreign Data Wrappers (FDWs), and Multi-Source Data Virtualization.**

**Last updated: December 2026**

Federated database querying enables applications, data engineers, and AI workloads to **query, join, and mutate data across heterogeneous databases**—including PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, ClickHouse, Snowflake, S3/Iceberg data lakes, and REST/GraphQL microservices—through a **single unified query interface without physically migrating data (zero-ETL)**.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Data Virtualization & Federated Querying market** is estimated at **$6.25B–$6.68B in 2025** and is projected to reach **$7.46B–$8.10B in 2026** (growing at ~17.8%–19.4% CAGR), driven by multi-cloud architectures, zero-ETL analytics, AI data readiness, and strict data-sovereignty regulations.

The sector is **moderately concentrated** rather than winner-take-all: established enterprise vendors (Denodo, IBM, SAP, TIBCO) and hyperscalers (AWS Athena, Google Cloud, Azure) capture a large share of enterprise spend, while a **vibrant, fragmented tail** of open-source engines (DuckDB, Trino, Presto, MindsDB) and specialized GraphQL/cloud-native startups (Starburst, Dremio, Hasura, Apollo, WunderGraph) compete aggressively on developer experience, cost, and workload specialization.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending):*

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** <a href="https://github.com/duckdb/duckdb/stargazers"><img src="https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white" alt="DuckDB stars"/></a>  
  Ultra-fast, in-process open-source analytical SQL engine written in C++ featuring native extensions (`postgres`, `mysql`, `sqlite`, `httpfs`, `iceberg`) to attach and join live databases directly without ETL.

- **[MindsDB (`mindsdb/mindsdb`)](https://github.com/mindsdb/mindsdb)** <a href="https://github.com/mindsdb/mindsdb/stargazers"><img src="https://img.shields.io/github/stars/mindsdb/mindsdb?style=social&color=white" alt="MindsDB stars"/></a>  
  AI-powered federated query engine and data virtualization platform that connects hundreds of databases, vector stores, and SaaS apps under a unified SQL interface.

- **[Hasura GraphQL Engine (`hasura/graphql-engine`)](https://github.com/hasura/graphql-engine)** <a href="https://github.com/hasura/graphql-engine/stargazers"><img src="https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white" alt="Hasura stars"/></a>  
  Leading open-source engine generating instant, low-latency GraphQL APIs with **Remote Joins** across PostgreSQL, SQL Server, BigQuery, and custom REST/GraphQL endpoints.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** <a href="https://github.com/cube-js/cube/stargazers"><img src="https://img.shields.io/github/stars/cube-js/cube?style=social&color=white" alt="Cube stars"/></a>  
  Universal semantic layer federating business metrics and intelligent pre-aggregations across multiple underlying SQL databases behind unified SQL, REST, and GraphQL APIs.

- **[Presto (`prestodb/presto`)](https://github.com/prestodb/presto)** <a href="https://github.com/prestodb/presto/stargazers"><img src="https://img.shields.io/github/stars/prestodb/presto?style=social&color=white" alt="Presto stars"/></a>  
  Battle-tested Linux Foundation open-source distributed SQL query engine originally created at Meta for low-latency federated queries across petabyte data lakes and operational databases.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** <a href="https://github.com/apache/doris/stargazers"><img src="https://img.shields.io/github/stars/apache/doris?style=social&color=white" alt="Apache Doris stars"/></a>  
  High-performance, real-time analytical MPP database featuring Multi-Catalog federation to query and join MySQL, PostgreSQL, Oracle, SQL Server, Iceberg, and Hive tables without data movement.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** <a href="https://github.com/trinodb/trino/stargazers"><img src="https://img.shields.io/github/stars/trinodb/trino?style=social&color=white" alt="Trino stars"/></a>  
  Flagship open-source distributed MPP SQL query engine engineered for fast interactive analytics across heterogeneous databases—joining PostgreSQL, MySQL, MongoDB, SQL Server, Oracle, Iceberg, Kafka, and Elasticsearch in one query.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** <a href="https://github.com/StarRocks/starrocks/stargazers"><img src="https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white" alt="StarRocks stars"/></a>  
  Next-generation vectorized MPP analytical engine supporting external catalog federation across Apache Iceberg, Hudi, Delta Lake, Hive, and JDBC data sources at sub-second speed.

- **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** <a href="https://github.com/turbot/steampipe/stargazers"><img src="https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white" alt="Steampipe stars"/></a>  
  Zero-ETL SQL query engine built on PostgreSQL Foreign Data Wrappers (FDWs) that lets you query cloud APIs (AWS, Azure, GCP, GitHub, Kubernetes) as live SQL tables.

- **[Apache Calcite (`apache/calcite`)](https://github.com/apache/calcite)** <a href="https://github.com/apache/calcite/stargazers"><img src="https://img.shields.io/github/stars/apache/calcite?style=social&color=white" alt="Apache Calcite stars"/></a>  
  Dynamic data management and query optimization framework powering federated SQL parsing, planning, and cross-database adapters across dozens of big-data engines.

- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com/ardatan/graphql-mesh)** <a href="https://github.com/ardatan/graphql-mesh/stargazers"><img src="https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white" alt="GraphQL Mesh stars"/></a>  
  Versatile open-source federated query gateway unifying PostgreSQL, MySQL, MongoDB, REST/OpenAPI, gRPC, SOAP, and Kafka streams into a single federated GraphQL schema.

- **[Apache Drill (`apache/drill`)](https://github.com/apache/drill)** <a href="https://github.com/apache/drill/stargazers"><img src="https://img.shields.io/github/stars/apache/drill?style=social&color=white" alt="Apache Drill stars"/></a>  
  Schema-free SQL query engine for Hadoop, NoSQL (MongoDB, HBase), and cloud storage, enabling self-service federated exploration of nested JSON/Parquet data.

- **[WunderGraph Cosmo (`wundergraph/cosmo`)](https://github.com/wundergraph/cosmo)** <a href="https://github.com/wundergraph/cosmo/stargazers"><img src="https://img.shields.io/github/stars/wundergraph/cosmo?style=social&color=white" alt="WunderGraph Cosmo stars"/></a>  
  Full-featured open-source (Apache 2.0) Apollo Federation alternative written in Go and TypeScript featuring a high-speed Router, Schema Registry, Studio UI, and OpenTelemetry tracing.

- **[GlareDB (`GlareDB/glaredb`)](https://github.com/GlareDB/glaredb)** <a href="https://github.com/GlareDB/glaredb/stargazers"><img src="https://img.shields.io/github/stars/GlareDB/glaredb?style=social&color=white" alt="GlareDB stars"/></a>  
  Embeddable, Rust-based SQL database designed for querying and joining data across PostgreSQL, Snowflake, BigQuery, DuckDB, and Parquet/S3 files in a single query.

- **[Apollo Router (`apollographql/router`)](https://github.com/apollographql/router)** <a href="https://github.com/apollographql/router/stargazers"><img src="https://img.shields.io/github/stars/apollographql/router?style=social&color=white" alt="Apollo Router stars"/></a>  
  Ultra-fast, open-source GraphQL Federation runtime written in Rust executing distributed query plans across multiple database-backed subgraphs with minimal latency overhead.

- **[Supabase Wrappers (`supabase/wrappers`)](https://github.com/supabase/wrappers)** <a href="https://github.com/supabase/wrappers/stargazers"><img src="https://img.shields.io/github/stars/supabase/wrappers?style=social&color=white" alt="Supabase Wrappers stars"/></a>  
  Modern framework for building PostgreSQL Foreign Data Wrappers (FDWs) in Rust, enabling direct SQL queries against Stripe, Firebase, BigQuery, ClickHouse, Airtable, and S3.

---

## 🤝 How to Contribute

Contributions are welcome! Feel free to open a Pull Request to add or update SaaS platforms or open-source federated database querying projects. Please keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Federated-Database-Querying&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Federated-Database-Querying&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Federated Database Querying**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your data engineering and architecture teams
- ☕ **Buy me a coffee / Sponsor** my open-source work on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)
