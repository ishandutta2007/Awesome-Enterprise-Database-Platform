<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Database Platform Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Database-Platform/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Database-Platform?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Database-Platform/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Enterprise-Database-Platform?style=flat-square" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome Enterprise Database Platform

> **Curated List of Enterprise Database Platforms, Distributed SQL & NewSQL Engines, Document & Wide-Column NoSQL Systems, Multi-Model Databases, Vector Databases & Kubernetes Database Operators**  
> *Last updated: December 2026*

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Database Platforms**. These core transactional, analytical, and operational database engines power mission-critical enterprise workloads—delivering strict ACID serializability, active-active multi-region replication, horizontal sharding, hybrid transactional/analytical processing (HTAP), multi-model JSON/graph/vector storage, and automated high-availability failover.

Ideal for **database architects, DBAs, backend platform engineers, AI/RAG infrastructure teams, and SREs** evaluating cloud-managed DBaaS offerings or self-hosted open-source alternatives.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🚀 Open-Source GitHub Projects](#-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Enterprise Database Management System (DBMS)** market is valued at approximately **$84 billion to $155+ billion** in 2026 (growing at an **11%–18%+ CAGR**), propelled by cloud-native DBaaS migrations, real-time HTAP analytics, and generative AI / vector search workloads. The sector is **highly fragmented and intensely competitive**—spanning hyperscaler cloud services (AWS, Azure, GCP), entrenched legacy incumbents (Oracle, IBM), and a rapidly expanding ecosystem of specialized open-source and polyglot database engines.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing (Starting Paid Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft SQL Server Enterprise & Azure SQL](https://microsoft.com)** | Enterprise relational database platform featuring Always On availability groups, In-Memory OLTP, columnstore indexes, transparent data encryption, and hybrid Azure Arc management. | Starts at **~$4.90/month** (Azure SQL Basic DTU tier, 5 DTUs / 2 GB) | **Always Free (Azure SQL Free Offer):** 100,000 vCore seconds/month, 32 GB data storage, and 32 GB backup storage per database (up to 10 databases per subscription) | **~$245B+ annual revenue** / ~$3T+ market cap (Microsoft) |
| **[Oracle Database Enterprise Edition & Autonomous Database](https://oracle.com)** | Flagship enterprise converged relational database featuring Real Application Clusters (RAC), Active Data Guard, Partitioning, JSON Relational Duality, and AI Vector Search. | Starts at **~$0.336/ECPU/hr** + **$118.40/TB/month** storage (Autonomous Database Serverless) | **Always Free:** 2 Autonomous Database instances, 20 GB storage each, 1 OCPU equiv., max 30 simultaneous sessions; plus 30-day OCI trial with $300 credits | **~$57B annual revenue** / ~$400B+ market cap (Oracle) |
| **[IBM Db2](https://ibm.com)** | Enterprise relational and analytical database engineered for high-throughput OLTP, BLU Acceleration in-memory columnar processing, pureScale clustering, and mainframe/hybrid integration. | Starts at **$99/month** (Db2 on Cloud Standard tier) | **Always Free (Lite Plan):** 200 MB storage, max 15 concurrent connections, single schema, multi-tenant (requires manual reactivation every 30 days) | **~$63B annual revenue** / ~$200B+ market cap (IBM) |
| **[MongoDB Enterprise Advanced & MongoDB Atlas](https://mongodb.com)** | Commercial enterprise document database platform offering advanced security (LDAP/Kerberos, client-side field-level encryption), Ops Manager automation, BI Connector, and multi-region Atlas cloud clusters. | Starts at **$0.08/hr** (~$57/month for M10 dedicated cluster; Flex tier from $0/mo pay-as-you-go) | **Always Free (M0 Cluster):** 512 MB storage, shared RAM/vCPU, capped at 100 ops/sec and 500 connections, auto-pauses after 30 days of inactivity | **~$2.46B FY26 revenue** / ~$22B–$27B market cap (MongoDB) |
| **[CockroachDB Enterprise & CockroachDB Cloud](https://cockroachlabs.com)** | Enterprise distributed SQL database engineered for multi-region serializable ACID transactions, automated range rebalancing, geo-partitioning, and zero-RPO survivability. | Starts at **$0/month** pay-as-you-go (Basic tier; **$0.20/1M RUs** & **$0.50/GiB-month** beyond free allowance) | **Always Free (Basic Tier):** 50 million Request Units (RUs)/month and 10 GiB storage/month (~$15/mo credit equivalent) | **~$160M–$180M est. revenue** / $5B peak valuation (~$2B secondary) (Cockroach Labs) |
| **[Couchbase Enterprise & Capella](https://couchbase.com)** | Enterprise multi-model NoSQL document database combining memory-first key-value performance, SQL++ declarative querying, full-text/vector search, and cross-datacenter replication (XDCR). | Starts at **$0.15/hr per node** (Capella Basic pay-as-you-go) | **Always Free:** 1-node (~8 GB) prototyping cluster with Data, Index, Query & Search services; auto-pauses after prolonged inactivity | **~$220M–$230M revenue** / ~$1.35B acquisition valuation (Couchbase, acquired by Haveli) |
| **[DataStax Enterprise & Astra DB](https://datastax.com)** | Commercial scale-out NoSQL and vector data platform built on Apache Cassandra adding enterprise security, multi-model graph/search capabilities, and serverless cloud operations. | Pay-as-you-go serverless (billed per read/write/storage unit beyond monthly credit) | **Always Free:** **$25/month** recurring credit, up to 5 Astra DB Serverless databases; auto-hibernates when credits are exhausted or inactive | **~$145M–$170M est. revenue** / $1.6B peak valuation (DataStax, acquired by IBM in 2025) |
| **[YugabyteDB Managed & YugabyteDB Anywhere](https://yugabyte.com)** | Commercial enterprise platform for PostgreSQL-compatible distributed SQL featuring automated multi-region clustering, xCluster async replication, and self-service DBaaS orchestration. | Starts at **~$0.10/GB/month** storage + per-vCPU hourly compute (Aeon Standard tier) | **Always Free (Sandbox Cluster):** 1 single-node cluster, 2 vCPU, 4 GB RAM, 10 GB disk, 15 concurrent connections (pauses after 10 days inactivity, deleted after 15 days) | **~$45M–$50M est. revenue** / $1.3B valuation (Yugabyte) |
| **[SingleStore (formerly MemSQL)](https://singlestore.com)** | Distributed, real-time hybrid transactional and analytical (HTAP) SQL database uniting lock-free in-memory rowstores, disk-backed columnstores, JSON, and native vector search. | Starts at **$0.99/hr** (S-00 size: 2 vCPU, 16 GB RAM at 0.25 credits/hr; $3.96/credit) | **Always Free (Shared Tier):** 1 GB compressed storage (~4 GB uncompressed), 1 attached database; plus **$500** in starter credits for Standard tier | **~$123M+ ARR** / ~$500M buyout valuation ($1.3B peak) (SingleStore) |
| **[ScyllaDB Enterprise & ScyllaDB Cloud](https://scylladb.com)** | High-throughput, low-latency commercial NoSQL database drop-in compatible with Apache Cassandra and Amazon DynamoDB (`Alternator`) APIs with workload prioritization and enterprise support. | Starts at **on-demand hourly** instance pricing (Standard, Professional & Premium plans) | **Free Trial Only:** **30-day** Developer Free Trial (on entry-level instances like AWS `t3.micro`) or **48-hour** Production Evaluation trial (1 per account) | **~$37M–$83M est. revenue** / ~$417M–$583M est. valuation (ScyllaDB) |

---

## 🚀 Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source columnar and MPP analytical SQL engine complementing operational databases for real-time OLAP and high-concurrency reporting.

- **[Milvus (`milvus-io/milvus`)](https://github.com/milvus-io/milvus)** [![GitHub_Stars](https://img.shields.io/github/stars/milvus-io/milvus?style=social&color=white)](https://github.com/milvus-io/milvus/stargazers)  
  Cloud-native, distributed open-source vector database built for scalable similarity search, RAG pipelines, and enterprise AI workloads.

- **[TiDB (`pingcap/tidb`)](https://github.com/pingcap/tidb)** [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Cloud-native, MySQL-compatible open-source distributed HTAP database separating stateless SQL compute from TiKV transactional row storage and TiFlash analytical columnar replicas.

- **[Qdrant (`qdrant/qdrant`)](https://github.com/qdrant/qdrant)** [![GitHub_Stars](https://img.shields.io/github/stars/qdrant/qdrant?style=social&color=white)](https://github.com/qdrant/qdrant/stargazers)  
  High-performance open-source vector similarity search engine and vector database written in Rust with extended filtering and distributed deployment support.

- **[SurrealDB (`surrealdb/surrealdb`)](https://github.com/surrealdb/surrealdb)** [![GitHub_Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  Modern, multi-model open-source database written in Rust combining relational tables, schemafull/schemaless documents, graph edges, and real-time WebSocket live queries.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com/cockroachdb/cockroach)** [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  Resilient distributed SQL database engineered for cloud-native horizontal scale, automated shard splitting, and multi-datacenter consensus survivability.

- **[Dragonfly (`dragonflydb/dragonfly`)](https://github.com/dragonflydb/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social&color=white)](https://github.com/dragonflydb/dragonfly/stargazers)  
  Modern, multi-threaded in-memory datastore drop-in compatible with Redis and Memcached workloads, delivering ultra-high throughput and low tail latency.

- **[Valkey (`valkey-io/valkey`)](https://github.com/valkey-io/valkey)** [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  Linux Foundation-backed open-source, high-performance key-value datastore supporting caching, message queues, and primary-replica clustering.

- **[TimescaleDB (`timescale/timescaledb`)](https://github.com/timescale/timescaledb)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  Open-source time-series and real-time analytics SQL database packaged as a PostgreSQL extension with automatic hypertable partitioning and compression.

- **[PostgreSQL (`postgres/postgres`)](https://github.com/postgres/postgres)** [![GitHub_Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  Flagship open-source object-relational database renowned for reliability, MVCC ACID compliance, `JSONB` document storage, logical/streaming replication, and an unmatched extension ecosystem (`pgvector`, `PostGIS`, `TimescaleDB`).

- **[Vitess (`vitessio/vitess`)](https://github.com/vitessio/vitess)** [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated open-source database clustering system for horizontally sharding MySQL across Kubernetes and cloud regions with VTGate connection pooling and online resharding.

- **[Neo4j (`neo4j/neo4j`)](https://github.com/neo4j/neo4j)** [![GitHub_Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  Leading open-source native graph database with ACID transactions, Cypher declarative query language, and enterprise knowledge-graph / fraud-detection capabilities.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com/scylladb/scylladb)** [![GitHub_Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers)  
  Ultra-fast open-source wide-column NoSQL database engineered in C++ with a shared-nothing shard-per-core architecture delivering microsecond tail latencies at massive scale.

- **[ArangoDB (`arangodb/arangodb`)](https://github.com/arangodb/arangodb)** [![GitHub_Stars](https://img.shields.io/github/stars/arangodb/arangodb?style=social&color=white)](https://github.com/arangodb/arangodb/stargazers)  
  Scalable open-source multi-model database natively uniting JSON documents, property graphs, and key-value pairs under a single declarative query language (AQL).

- **[MySQL Server (`mysql/mysql-server`)](https://github.com/mysql/mysql-server)** [![GitHub_Stars](https://img.shields.io/github/stars/mysql/mysql-server?style=social&color=white)](https://github.com/mysql/mysql-server/stargazers)  
  World's most widely deployed open-source relational database management system powering enterprise OLTP, InnoDB clustering, and group replication.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Linux Foundation next-generation sub-second MPP analytical database supporting real-time mutable data, lakehouse queries, and high-concurrency BI.

- **[FerretDB (`FerretDB/FerretDB`)](https://github.com/FerretDB/FerretDB)** [![GitHub_Stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers)  
  Truly open-source (Apache 2.0) MongoDB-compatible document database proxy translating MongoDB wire-protocol queries into SQL on top of PostgreSQL and SQLite.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com/yugabyte/yugabyte-db)** [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  High-performance, Apache 2.0-licensed distributed SQL database built on PostgreSQL and Raft consensus delivering horizontal write scalability, geo-distribution, and PostgreSQL wire compatibility.

- **[Apache Cassandra (`apache/cassandra`)](https://github.com/apache/cassandra)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers)  
  Industry-standard open-source distributed wide-column NoSQL database offering linear horizontal scalability, masterless ring topology, and tunable multi-region consistency.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF open-source Kubernetes operator managing the complete lifecycle of highly available PostgreSQL clusters with automated failover, rolling updates, and S3/MinIO WAL archiving.

- **[Patroni (`patroni/patroni`)](https://github.com/patroni/patroni)** [![GitHub_Stars](https://img.shields.io/github/stars/patroni/patroni?style=social&color=white)](https://github.com/patroni/patroni/stargazers)  
  Battle-tested open-source template for high-availability PostgreSQL clustering using etcd, Consul, or Kubernetes DCS for automated leader election and zero-downtime failover.

- **[MariaDB Server (`MariaDB/server`)](https://github.com/MariaDB/server)** [![GitHub_Stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers)  
  Enterprise-grade open-source relational database offering Galera active-active multi-master clustering, thread pooling, and pluggable storage engines.

- **[Apache CouchDB (`apache/couchdb`)](https://github.com/apache/couchdb)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/couchdb?style=social&color=white)](https://github.com/apache/couchdb/stargazers)  
  Pioneering open-source JSON document database built in Erlang featuring an HTTP/REST API, Mango declarative queries, multi-master replication, and seamless offline-first mobile sync.

- **[Pigsty (`Vonng/pigsty`)](https://github.com/Vonng/pigsty)** [![GitHub_Stars](https://img.shields.io/github/stars/Vonng/pigsty?style=social&color=white)](https://github.com/Vonng/pigsty/stargazers)  
  Battery-included, open-source PostgreSQL distribution and self-hosted RDS/Enterprise DB alternative bundling Patroni HA, PgBouncer, pgBackRest PITR, and Prometheus/Grafana observability.

- **[DocumentDB (`microsoft/documentdb`)](https://github.com/microsoft/documentdb)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/documentdb?style=social&color=white)](https://github.com/microsoft/documentdb/stargazers)  
  Open-source (MIT-licensed) BSON document database engine built natively on PostgreSQL providing MongoDB-compatible CRUD, aggregation pipelines, and vector indexing.

- **[KubeBlocks (`apecloud/kubeblocks`)](https://github.com/apecloud/kubeblocks)** [![GitHub_Stars](https://img.shields.io/github/stars/apecloud/kubeblocks?style=social&color=white)](https://github.com/apecloud/kubeblocks/stargazers)  
  Unified open-source Kubernetes operator for running production database clusters across PostgreSQL, MySQL, MongoDB, Redis/Valkey, Kafka, ClickHouse, and Qdrant.

- **[Percona Server for MySQL (`percona/percona-server`)](https://github.com/percona/percona-server)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-server?style=social&color=white)](https://github.com/percona/percona-server/stargazers)  
  Free, fully compatible, enhanced drop-in replacement for MySQL with enterprise-grade diagnostics, thread pooling, and MyRocks/InnoDB optimizations.

- **[Percona Operator for MongoDB (`percona/percona-server-mongodb-operator`)](https://github.com/percona/percona-server-mongodb-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-server-mongodb-operator?style=social&color=white)](https://github.com/percona/percona-server-mongodb-operator/stargazers)  
  Production-hardened open-source Kubernetes operator automating sharded MongoDB clusters with automated backups and monitoring.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Database-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Database-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Database Platform**! 🙏  
If you find this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new platforms or updates
- 📢 **Sharing** it with your engineering team and community

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!
