tags:: [[$DDOG]], [[Datadog]], [[Datadog-BYOC]], [[Quickwit]], [[log-management]], [[observability]], [[object-storage]], [[S3]], [[ClickHouse]], [[OpenSearch]], [[DuckDB]], [[Parquet]], [[VictoriaMetrics]], [[VictoriaLogs]], [[Aliaksandr-Valialkin]], [[benchmarks]], [[self-hosting]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-07
file-updated-at:: 2026-12-11

- ## Datadog BYOC Logs Benchmark: 2.6–15× Faster Cold Search on S3, and a Competitor's Founder Calls It the Honest Kind of Benchmark
	- **Sources**:
		- Datadog [X post](https://x.com/datadoghq), Dec 7, 2026, 11:44 AM, about 9.3K views. It links the results site https://hippodrome.datadoghq.com/, which is JavaScript-only and couldn't be read.
		- Datadog blog, ["Is Parquet good enough for your logs? Benchmarking cold search on S3"](https://www.datadoghq.com/blog/log-search-engine-benchmark/), Dec 7, 2026, by François Massot, Sarjeel Yusuf and Pascal Seitz. The post discloses: "We have a horse in this race." My fetch of the post was truncated about halfway. The versions, per-engine data volumes and cost table below come from a summary of the rest of the post. The cost table is internally consistent (*my check*).
		- A reply from **Aliaksandr Valialkin** ([@valyala](https://x.com/valyala)), founder of **VictoriaMetrics**, a competing open-source observability vendor whose products include VictoriaLogs. The user supplied the screenshot.
	- **Thesis (Datadog's claim)**: on 1 billion logs stored on S3 and searched cold, Datadog's **BYOC** ("bring your own cloud") log engine ran **15× faster than DuckDB, ~12× faster than OpenSearch and 2.6× faster than ClickHouse**. It had the lowest estimated AWS cost once searches pass **~130 a month**.
	- **Why the reply matters**: a vendor benchmark is easy to dismiss. Valialkin, a competitor's founder, says this one is "**more honest** than the majority of benchmarks I've seen so far," because it measures the storage format rather than the cache.
	- Related:
		- [[2026-12-07-openai-internal-observability-codex-datadog-dashboards-to-skills]] and [[2026-08-09-datadog-openai-renewal-x-post-disclosure-timeline]]: OpenAI moved log management from Datadog to ClickHouse.
		- [[2026-12-03-aws-athena-duckdb-databricks-snowflake]]: DuckDB and querying "Parquet in a bucket."
		- [[2026-11-09-datadog-husky-event-store-architecture-consistency]], [[2026-11-09-datadog-pricing-bill-surprise-mechanics]] and [[2026-11-18-lightweight-observability-stack-victoriametrics-homelab]].
		- [[Datadog-DDOG-thesis]].
- ## What Datadog BYOC Logs Is
	- **Datadog's log engine, running in the customer's own infrastructure**: it stays integrated with the Datadog SaaS interface. It was announced Oct 31, 2025, and is built on **Quickwit**, a search engine designed for object storage that Datadog acquired.
	- **Architecture**: compute is separate from storage. Indexers write index pieces ("splits") straight to object storage: S3, Google Cloud Storage, Azure Blob Storage or an on-premises cluster. A central metastore tracks the splits. Stateless search nodes fetch data from object storage in parallel. Datadog says it can store and search logs "at petabyte scale in any region."
	- **Target customers** (per Datadog): security teams keeping high-volume telemetry, organizations with data-residency rules (finance, healthcare, government), and engineering teams. No pricing model was stated.
- ## The Benchmark
	- **Dataset**: SearchBench, an open-source log-search benchmark from SereneDB that Datadog didn't create. It uses **1 billion OpenTelemetry logs**: **41 GB** as Parquet, **285 GB** uncompressed. The logs and indexes sit on S3.
	- **Hardware**: one **16-core Graviton4** machine per engine (m8gd.4xlarge, 64 GiB, us-east-1).
	- **Engines**:
		- DuckDB: sorted Parquet, no index. This is the "Parquet in a bucket" baseline.
		- OpenSearch: searchable snapshots on S3.
		- ClickHouse OSS: its new full-text index on S3.
		- Datadog BYOC.
		- SereneDB was excluded because its index can't be stored on S3. Grafana Loki is "up next."
	- **Queries**: SearchBench has 92 queries. Datadog dropped 21 BM25 ranking queries and 14 that some engine couldn't run: BYOC lacks fuzzy and join queries, and ClickHouse lacks phrase proximity. That left **57**: 28 counts, 13 group-bys and 16 fetches of 100 logs from a time window.
	- **Cold methodology**: before every query, the engine was restarted and the OS page cache dropped. Data caches were disabled, and metadata caches were left on. OpenSearch's file cache can't be disabled, so its hot runs were excluded from the comparison.
	- **Results across the 57 queries** (aggregate is a geometric mean):
		- | Engine | BYOC speedup vs. engine | Data downloaded | S3 GET requests | Size on S3 |
		  | --- | --- | --- | --- | --- |
		  | **Datadog BYOC** | — | **38 GB** | 26,400 | 45.2 GB |
		  | ClickHouse | **2.6×** | 51 GB | 64,100 | 62.4 GB |
		  | OpenSearch | **~12×** | 89 GB | 10,600 | 85.9 GB |
		  | DuckDB | **15×** | 357 GB | 401,600 | 26.6 GB |
	- BYOC wasn't fastest on every query. On a count of "error," ClickHouse took 0.29 s vs. BYOC's 0.42 s. On another query, DuckDB matched BYOC (1.38 s vs. 1.46 s).
- ## The Cost Model
	- Scenario: ingest 1 billion logs, store them for one month and search them cold. It is priced at \$0.92 per hour for the machine, \$0.023 per GB-month on S3 and \$0.0004 per 1,000 GET requests.
	- | Item | BYOC | ClickHouse | OpenSearch | DuckDB |
	  | --- | --- | --- | --- | --- |
	  | Ingestion | \$0.42 | \$0.15 | \$0.80 | \$0.16 |
	  | Storage (1 month) | \$1.04 | \$1.43 | \$1.97 | \$0.61 |
	  | Per 1,000 cold searches | **\$0.37** | \$0.96 | \$2.05 | \$5.58 |
	  | Total with 1,000 searches | **\$1.83** | \$2.54 | \$4.83 | \$6.35 |
	  | Searches needed to beat DuckDB | **~132** | ~176 | ~570 | — |
	- **Reading the "~130 searches" claim**: plain Parquet with DuckDB is cheapest to ingest and store, so it wins at low search volume. BYOC's lower cost per search beats it after about 130 searches a month. On these numbers BYOC is also cheaper than ClickHouse at any search volume (*my math*).
	- **Ingestion isn't like-for-like**: BYOC ingests JSON and used **7.3 core-hours** (472,000 logs/s), vs. **2.6** for ClickHouse and **14.0** for OpenSearch.
	- **Datadog's stated caveats**: the track is short (logs span only 29 minutes, the logs are similar to each other, and queries touch few fields). A longer track is "on our to-do list." Datadog invites others to rerun it. Its conclusion on Parquet: "On small datasets, it works. It gets harder on hundreds of terabytes."
	- **Not in the cost model**: Datadog's own BYOC license or subscription fee. These are AWS infrastructure costs only.
- ## The VictoriaMetrics Founder's Reply
	- **How observability queries usually work**: most queries cover recently ingested data and repeat at fixed intervals tied to the current time. That allows caching that doesn't depend on the database: cache results by time bucket, compute only the new buckets, and reuse the cached ones.
	- **Why that doesn't work for history**: for queries over historical data, the data "is missing in all the caches at all the levels with 100% probability," so it must be read from storage. Datadog's benchmark tests exactly this workload of **heavy queries**.
	- **The verdict**: "This is more honest benchmark than the majority of benchmarks I've seen so far. The rest of benchmarks measure the cache efficiency, not the underlying storage format efficiency."
	- **The ask**: "It would be great adding VictoriaLogs to the comparison." VictoriaLogs, VictoriaMetrics' own log database, wasn't tested.
- ## Why It Matters for \$DDOG (my framing, not Datadog's or Valialkin's)
	- **An answer to the self-hosting threat**: the biggest log customers are the most likely to leave for cheaper back ends. OpenAI moved log management to ClickHouse. BYOC lets such customers keep logs in their own S3 at infrastructure cost and still use Datadog's interface. On Datadog's numbers, BYOC beats ClickHouse on both cold-search speed and total cost.
	- **Credibility from a competitor**: a founder whose company sells a competing log database calls the method honest. That doesn't confirm Datadog's results, but it makes the cold-search framing harder to dismiss as cache tricks.
	- **Open questions**:
		- **Pricing**: Datadog hasn't said what it charges for BYOC. If BYOC replaces SaaS log revenue at a lower price, it could keep customers but shrink revenue per customer.
		- **Independent reruns**: whether a third party reproduces the results.
		- **Longer tracks**: Datadog promised a longer track with more varied data. How the ranking holds on hundreds of terabytes is untested.
		- **More engines**: VictoriaLogs and Grafana Loki haven't been compared yet.
- ## My Replies to @richardartoul: Logs Mostly Get Cold Queries (added 2026-12-11)
	- **Source**: my [X reply](https://x.com/hzhu_/status/2130185065045123234) (2026-12-08) to [@richardartoul](https://x.com/richardartoul/status/2130025650023022708), with two follow-ups below. He called the benchmark post "stupid and dishonest": with all caching disabled and an unrealistic use case, the system that spends more time and money upfront pre-indexing wins. He argues intelligent caching for repeated, overlapping or similar queries is one of the most important problems for observability databases.
	- **The blog addresses this exact point**: I quoted it. On cold search on S3, BYOC "won by a significant distance, and that's the race that matters most for teams that manage large volumes of logs. You rarely search most of the logs you keep... That search is cold by definition."
	- **Follow-up reply (2026-12-08)** ([link](https://x.com/hzhu_/status/2130330702516531328)), to his [reply](https://x.com/richardartoul/status/2130272842520420444) that this is "not how these systems are used in practice": the point matches my DevOps experience. Recurring dashboard queries run against metrics, not logs. Logs mostly get cold queries.
	- **Follow-up reply (2026-12-08)** ([link](https://x.com/hzhu_/status/2130356316745113681)), to his [reply](https://x.com/richardartoul/status/2130337029955125441) "That's because your logging system is slow": storing and querying logs inherently costs more than metrics. You can throw more resources at log queries to speed them up, but you pay for it. For recurring aggregated numbers, it's more cost-effective to create metrics and query those.
