tags:: [[Databricks]], [[OpenAI]], [[customer-concentration]], [[build-vs-buy]], [[Apache-Spark]], [[Delta-Lake]], [[open-source]], [[lakehouse]], [[$SNOW]], [[ClickHouse]], [[$DDOG]], [[Blind]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-23
file-updated-at:: 2026-12-23

- ## The investor's take: OpenAI is no longer Databricks' largest customer
	- **View**: OpenAI has moved most of its data processing off Databricks onto **open-source Spark and its own fork of Delta Lake**, run in-house. Databricks used to call OpenAI **"one of our largest customers"**; it is no longer the largest.
	- **Evidence strength: weak to moderate.** The main source is an anonymous Blind thread from Databricks employees. Public sources through mid-2026 still describe OpenAI as a heavy Databricks user. A December 2026 report still lists Databricks among OpenAI's internal data sources, so this looks like a **partial migration, not a full exit**.

- ## Source: Blind thread in the Databricks company channel, Nov 10 – Dec 6, 2026
	- **Question (Nov 10)**: "How OpenAI runs data processing without Databricks… Are they using only Snowflake or ClickHouse now?" ~800 views, 9 comments.
	- **Replies** (paraphrased; likes in brackets):
		- | Claim | Likes |
		  | --- | --- |
		  | OpenAI **forked Delta and uses open-source Spark**. Most big tech companies do something similar, so it was expected. | 18 |
		  | OpenAI **hired a few Databricks engineers** and is rebuilding some Databricks features from scratch. | 13 |
		  | Like any big tech company: **heavily modified in-house open source**. | 7 |
		  | "Aren't they one of our biggest customers?" Reply: **"were"**. | 2 / 7 |
		  | OpenAI has Apache Spark PMC member(s) and can run its own stack unless that proves more expensive. The same poster also doubted the premise. | 5 |
		  | "Good for them, bad for us" (Dec 6). | — |
	- **What nobody claimed**: no replier said OpenAI moved to Snowflake or ClickHouse. The consensus answer is **build, not switch vendors**.
	- **Limits of the source**: the posters are anonymous, the likes are few, and none cite numbers. "Were" is a single one-word reply. Whether OpenAI was ever the *largest* customer, rather than "one of the largest", isn't established.

- ## Checking the claim against public sources
	- | Date | Source | What it says |
	  | --- | --- | --- |
	  | 2024 onward | [Databricks customer story](https://www.databricks.com/customers/openai) | Databricks calls OpenAI one of its largest customers. OpenAI uses Databricks on Azure and AWS. Usage data lands in Delta tables governed by Unity Catalog; the security team runs streaming pipelines into governed Delta tables. |
	  | Sep 25, 2025 | [Databricks–OpenAI partnership](https://techcrunch.com/2025/09/25/databricks-will-bake-openai-models-into-its-products-in-100m-bet-to-spur-enterprise-adoption/) | OpenAI models become native in Databricks and Agent Bricks. Databricks commits to **at least $100M paid to OpenAI** (TechCrunch). |
	  | Jun 2026 | [Databricks DAIS 2026 recap](https://www.databricks.com/blog/openai-and-databricks-dais-2026-making-enterprise-ai-real) | Partnership extended to GPT models and Codex inside Databricks. Joint engineering on Photon, Lakehouse, Spark Declarative Pipelines, caching and storage tuning. |
	  | Nov 10–11, 2026 | Blind thread (above) | OpenAI runs open-source Spark plus a Delta fork in-house; "were" one of the biggest customers. |
	  | Dec 2026 | Pragmatic Engineer, via [[2026-12-07-openai-internal-observability-codex-datadog-dashboards-to-skills]] | OpenAI's internal Codex connects to "**Databricks**, Datadog, internal logs", so Databricks is still in use somewhere. |
	- No independent reporting on OpenAI cutting its Databricks spend was found.
	- **Why June 2026's joint engineering matters**: tuning Photon, caching and storage together is what a customer does before it learns enough to run the stack itself. It fits the "hired our guys, rebuilding from scratch" reply.
	- **The money runs both ways**: Databricks owes OpenAI at least \$100M for model access. If OpenAI's platform spend shrinks, Databricks' net position with OpenAI worsens on both sides.

- ## The same pattern at Datadog
	- Datadog's largest customer, which analysts identify as OpenAI, **renewed even as its usage fell** in 2026; Datadog guided Q4 to the contractual minimum. See [[2026-08-09-datadog-openai-renewal-x-post-disclosure-timeline]].
	- AI labs at OpenAI's scale can staff open-source committers and rebuild vendor features. Their spend on data infrastructure SaaS behaves like a **ramp, then build-in-house cycle**, not durable recurring revenue.
	- **What makes Databricks easier to replace here**: its core engines (Spark, Delta) are open source, and OpenAI employs Spark PMC members. The proprietary layers (Photon, Unity Catalog, serverless) matter less to a customer that runs its own platform team.

- ## Related
	- Build vs. buy: [[2026-11-11-horizontal-saas-build-vs-buy-in-the-ai-era]].
	- Another workload leaving Spark: [[2026-12-08-atlan-duckdb-on-s3-replaces-spark-starrocks-clickhouse]].
	- Databricks strategy: [[2026-10-28-databricks-ali-ghodsi-future-of-firm]].
