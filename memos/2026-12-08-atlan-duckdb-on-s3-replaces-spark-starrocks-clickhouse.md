tags:: [[DuckDB]], [[Atlan]], [[Apache-Spark]], [[Delta-Lake]], [[StarRocks]], [[ClickHouse]], [[Apache-Iceberg]], [[Parquet]], [[S3]], [[object-storage]], [[$AMZN]], [[AWS]], [[Databricks]], [[$SNOW]], [[$DDOG]], [[data-warehouse]], [[lakehouse]], [[data-catalog]], [[AI-agents]], [[build-vs-buy]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-08
file-updated-at:: 2026-12-08

- ## Atlan Moves Its Whole Data Platform to DuckDB on S3, Replacing Spark, StarRocks and (in Progress) ClickHouse
	- **Source**: DuckDB blog case study, ["How Atlan Moved Its Data Platform from Spark and StarRocks to DuckDB on S3"](https://duckdb.org/2026/12/01/atlan-metadata-platform-duckdb), December 1, 2026, by Mustafa Khan, Geertjan Wielenga and Tim Cox. Khan is a senior software engineer at Atlan who led the migration. This is a promotional case study on DuckDB's own blog. Apart from the ~40% cost cut, the performance and cost claims are qualitative ("faster," "far less to run").
	- **Thesis (the case study's claim)**: Atlan runs its **entire data platform, both analytical and operational**, on DuckDB and object storage.
		- **Offline**: metadata and lineage pipelines moved from a Spark + Delta Lake cluster to DuckDB running **in-process** inside Python workers. The workers read Parquet and Iceberg straight from S3 and write results back.
		- **Online**: StarRocks clusters were shut down in October 2026 and replaced by an in-house DuckDB service on ephemeral compute, one instance per tenant, at **~40% lower cost**.
		- **In progress**: ClickHouse for trace storage is being replaced with DuckDB writing directly to object storage.
		- No cluster, no coordinator, no second system to run.
	- **Why it matters**: it is a production example, at Fortune-100 customer scale, of "**Parquet/Iceberg in a bucket plus an embedded engine**" replacing both a distributed processing cluster and an online analytical database. That is the pattern the Athena/DuckDB and Datadog BYOC memos describe from the vendors' side.
	- Related:
		- [[2026-12-03-aws-athena-duckdb-databricks-snowflake]]: AWS put DuckDB inside Athena, and how it overlaps with Databricks and Snowflake.
		- [[2026-12-07-datadog-byoc-logs-cold-search-benchmark-victoriametrics-founder-endorsement]]: cold search on S3, comparing DuckDB, ClickHouse, OpenSearch and Datadog BYOC.
		- [[2026-07-18-databricks-lakebase-ltap-database-from-storage-up]] and [[2026-11-15-palantir-user-experiences-databricks-compute-layer]].
		- [[Snowflake-SNOW-thesis]] and [[Amazon-AMZN-thesis]].
- ## Who Atlan Is and Why the Load Is Growing
	- **The product**: Atlan began as a data catalog and lineage tool. It pulls metadata from every warehouse, database and BI tool an organization runs, so teams can see where a number came from, who owns it and whether it can be trusted. Its customers skew toward large enterprises, including **Fortune 100** companies.
	- **The AI angle**: Atlan now calls itself "the context layer for AI." When an agent answers "what was our churn rate last quarter?", a 200 OK response doesn't mean the answer is right, because the agent may not know which source it used. Atlan gives agents governed, verifiable context, so their output can be traced like a dashboard's.
	- **Agents add load**: agents read that context far more often than people do, and write back what they learn. That puts much more load on the platform underneath.
- ## Before: Spark + Delta Lake (Until 2024)
	- **The workload**: technical metadata, usage data and lineage for every data asset in connected systems. Lineage was among the heaviest jobs: Atlan ingests customers' warehouse **query history, billions of rows**, and works out which tables feed which reports.
	- **What went wrong**:
		- Costs grew with every customer.
		- Pipelines regularly failed with **out-of-memory errors** that engineers had to investigate.
		- The workload was batch analytics over files in object storage, so a distributed cluster added cost and operational work that didn't pay off.
- ## After: Where DuckDB Now Runs
	- | Workload | Before | After | Result (per Atlan) |
	  | --- | --- | --- | --- |
	  | Offline metadata and lineage pipelines | Apache Spark + Delta Lake cluster | DuckDB **in-process** in Python workers (Kubernetes pods, Temporal workflows), reading Parquet from S3 and writing results back | Faster than Spark and "far less to run." Same data volume: **hundreds of millions of rows** on a typical day, **billions** on the busiest. |
	  | Online processing and serving | **StarRocks** clusters (shut down October 2026) | In-house DuckDB service on **ephemeral compute**, isolated per tenant, reading and writing object storage directly | **~40% lower cost**, and one engine for processing and serving |
	  | Trace storage | **ClickHouse** | DuckDB writing directly to object storage (in progress) | Faster on Atlan's workload and easier to deploy |
	  | New AI registry (on AWS) | — | DuckDB reading and writing S3, with **Apache Iceberg** tables and an Iceberg REST catalog | Built on the same foundation from the start |
	- **Default for anything on S3**: after the Spark migration, DuckDB became Atlan's default engine for any workload that reads or writes S3.
- ## Why DuckDB Fit
	- **In-process, with no external dependencies**: it runs inside the Python process the pipeline already uses. Khan: "It almost seemed too good to be true: in-process, zero external dependencies, lightweight, and super fast."
	- **Reads object storage directly**: Parquet and Iceberg on S3, with no cluster to size and no coordinator to keep running.
	- **Deployment in the customer's cloud**: many enterprise customers want both the platform and their data to stay in their own cloud account. With DuckDB there is no second system to deploy there, and the data stays in open formats (Parquet, Iceberg) that other engines can also read.
	- **Start small**: run a small component inside the existing process, and add infrastructure only when a workload needs it.
	- **Not painless at first**: Atlan had followed DuckDB since the 0.2 releases. Early builds crashed with **segmentation faults**, and Atlan filed issues in 2024 that led to improvements in DuckDB's Parquet reader. Several Atlan patches are in **DuckDB 2.0** (October 21, 2026).
- ## Read-Through for Public Companies (my framing, not the case study's)
	- **Databricks (private) and Spark**: this is the workload Spark was built for, batch analytics over files in object storage. It moved to a single-node embedded engine because the data per job fits on one machine. Atlan's volume is billions of rows on peak days, large but not huge, so one worker per job is enough. That puts a ceiling on how far down-market a distributed Spark cluster can sell.
	- **\$SNOW and managed warehouses**: Atlan didn't use Snowflake here, but the pattern weighs on warehouse spending: open formats in the customer's own bucket, and a free engine that any compute can run. Iceberg makes the data portable across engines.
	- **\$AMZN / AWS**: S3 is the system of record in every row of the table above. S3 storage and request revenue is neutral to positive whichever engine wins. Ephemeral compute on Kubernetes replaces always-on clusters.
	- **ClickHouse and StarRocks (both private)**: online analytical databases are losing a workload where per-tenant isolation and object-storage-native design matter more than raw query speed. This is the same pressure the Datadog BYOC benchmark puts on ClickHouse for logs. \$DDOG is relevant only by analogy: trace and log storage is moving to object storage.
	- **Caveats**: this is one company with a metadata workload that splits naturally by tenant. The case study is published by DuckDB and gives no figures beyond the ~40% StarRocks saving. Atlan's AI-agent read load is described but not quantified.
