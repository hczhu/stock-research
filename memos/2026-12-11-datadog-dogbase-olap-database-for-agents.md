tags:: [[$DDOG]], [[Datadog]], [[Dogbase]], [[OLAP]], [[database]], [[ClickHouse]], [[$SNOW]], [[Databricks]], [[DataFusion]], [[Husky]], [[MCP]], [[agents]], [[real-time-analytics]], [[observability]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-11
file-updated-at:: 2026-12-11

- ## Datadog enters the OLAP database market with Dogbase, a real-time analytics database built for AI agents
	- **Source**: Datadog blog, "[Introducing Dogbase: A high-performance analytical database for agents](https://www.datadoghq.com/blog/introducing-dogbase/)," December 10, 2026, by Khayyam Guliyev, Joy Bestourous, Legina Chen, Ruben Oanta and Mitch Ward (user-provided text). It is a vendor announcement, and its performance claims aren't independently verified.
	- **Thesis (Datadog's)**: agents generate and query data continuously, in bursty, highly concurrent, recursive loops. That needs a database that handles high concurrency and stays fast on both fresh and historical data without "exploding your costs."
		- **What Dogbase is**: a **managed SQL database for real-time analytics** (OLAP), **ClickHouse wire-protocol compatible**, with a built-in **MCP server**.
		- **Business data**: it lets customers bring analytical and business data alongside their observability data in Datadog.
		- **Status**: **private preview** for select Datadog customers.
	- **This is the "ClickHouse competitor"** Matt Slotnick credited to Datadog's labs effort ([[2026-12-11-datadog-labs-ai-lab-data-systems-lab-clickhouse-competitor]]).

- ## What Dogbase offers (Datadog's claims)
	- | Capability | Detail |
	  | --- | --- |
	  | **Performance at machine scale** | Continuous ingestion, high query concurrency, low-latency queries on live and historical data under bursty load. In internal benchmarks and with early adopters, it "dramatically outperforms the current leading OLAP systems." No figures are given |
	  | **Cost-efficiency** | Economical to keep and query more data at full fidelity. **Distributed DataFusion** spreads heavy queries across machines while small queries skip distributed overhead |
	  | **Relational primitives** | Users create tables, define schemas and join agent traces, clickstreams, operational events and business data with SQL, without a predefined data model |
	  | **Agent-native access** | Built-in **MCP server**; guidance that helps agents discover data and write efficient queries; agents can chain query operations in code. Joins and aggregations run in Dogbase instead of pulling raw data into context windows, which cuts token use |
	  | **Open interoperability** | SQL-first; **fully compatible with the ClickHouse wire protocol**; supports OTel and existing pipelines. Built on open-source **Arrow, Parquet, DataFusion, OTel and Tantivy**, which Datadog contributes to |
	  | **Business outcomes** | Puts business data next to Datadog's operational data, so an agent investigating an outage can see revenue impact, or one tuning checkout can measure conversion alongside latency |
	- **Continuous self-tuning**: Datadog's "software factories" keep testing and tuning Dogbase's engines against customers' data and query patterns. This builds on its **BitsEvolve** and **Unicron** autonomous-optimization work.
	- **Use cases**: automated agent evaluations, model training analysis, inference safety, product analytics and embedded audit trails.
	- **Dogfooding**: Dogbase already stores and queries the agent traces behind Datadog's **Agent Observability** product.
	- **Scale behind it**: Datadog processes **more than 100 trillion events and billions of queries a day**.
	- **Lineage**: Distributed DataFusion was first built for **Husky**, Datadog's event store ([[2026-11-09-datadog-husky-event-store-architecture-consistency]]). Dogbase sits alongside Datadog's **BYOC** log engine ([[2026-12-07-datadog-byoc-logs-cold-search-benchmark-victoriametrics-founder-endorsement]]).

- ## Memo's reading
	- **A new market for Datadog**: Dogbase takes Datadog from observability into **general real-time analytics (OLAP)**, the territory of ClickHouse, and of Snowflake and Databricks at the real-time end.
		- **Easy switching from ClickHouse**: ClickHouse wire-protocol compatibility is the clearest sign of the target. Existing ClickHouse clients and pipelines can point at Dogbase with little change.
		- **The target's size**: ClickHouse's ARR passed **\$350M** in 2026 on AI-agent demand ([[2026-08-09-datadog-openai-renewal-x-post-disclosure-timeline]]), so the market is real and growing.
	- **Distribution through Datadog's customers**: Dogbase launches to existing customers, and its pitch is to bring business data **alongside** observability data. That is a land-and-expand move: more data and more spend from the ~33K paying customers Datadog already has, rather than winning new database buyers cold.
	- **Built for agent demand**: the design targets a workload the repo sees growing: agents querying data recursively and in parallel. Features such as the MCP server and in-database chaining that cuts token use speak to the token-optimization trend ([[2026-11-30-expert-call-enterprise-token-optimization-claude-displacement-open-weight]]).
	- **Who it competes with**:
		- **ClickHouse**: the most direct target.
		- **Snowflake and Databricks**: their own real-time and agent-context pitches ([[2026-11-27-openai-athena-semantic-layer-enterprise-agents]], [[Snowflake-SNOW-thesis]]).
		- **Datadog's own partners**: it may also compete with customers who use Datadog alongside a separate warehouse.
		- **Datadog's edge**: operating its own data at huge scale (100T+ events a day), plus the open-source DataFusion and Tantivy base.
	- **Too early to judge**: it is in private preview, with no pricing and no benchmark numbers. Datadog says R&D takes 2–3 years to show up in revenue ([[Datadog-DDOG-thesis]]), so Dogbase is an option for 2028+ revenue, not a near-term driver.
