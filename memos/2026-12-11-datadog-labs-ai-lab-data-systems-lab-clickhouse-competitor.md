tags:: [[$DDOG]], [[Datadog]], [[R&D]], [[labs]], [[innovation]], [[ClickHouse]], [[database]], [[observability]], [[Husky]], [[Quickwit]], [[Datadog-BYOC]], [[SaaS]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-11
file-updated-at:: 2026-12-11

- ## Datadog runs "labs"-style teams: an AI lab and a data-systems lab, which produced a new ClickHouse competitor
	- **Source**: X thread, December 10, 2026, 4,376 views (user-provided screenshot).
		- **Matt Slotnick** (@matt_slotnick), a software commentator.
		- **A reply from AJ Stuyvenberg** (@astuyve), a **staff engineer at Datadog**.
	- **Thesis**: Datadog "appears to have a very serious 'labs' type effort," which produced its new **ClickHouse competitor** (Slotnick).
		- **Confirmed from inside**: a Datadog staff engineer says there is "both a **solid AI lab** and something akin to a **data systems lab** doing great work."
		- **Slotnick's view**: that's "smart and something every single scaled software company needs to be doing."

- ## What was said
	- | Who | Post |
	  | --- | --- |
	  | **Matt Slotnick** | "How does Datadog launch a ClickHouse competitor and not call it DogHouse?" (quoting a Datadog launch post, which isn't in the screenshot) |
	  | **Matt Slotnick** | "Datadog appears to have a very serious 'labs' type effort, which created this. Smart and something every single scaled software company needs to be doing" |
	  | **Matt Slotnick** (his February 22 post, quoted) | "If every incumbent software vendor took **3%–5% of their FCF** and put it towards a small but appropriately constructed **labs group** that worked exclusively to build **net new solutions for their install base**, it would solve a lot of their problems" |
	  | **AJ Stuyvenberg** (Datadog staff engineer) | "There is both a **solid AI lab** and something akin to a **data systems lab** doing great work" |

- ## Context in the repo
	- **The product is Dogbase** (update, 2026-12-11): the ClickHouse competitor is **Dogbase**, a managed, ClickHouse-wire-compatible real-time analytics database for agents, launched in private preview on December 10 ([[2026-12-11-datadog-dogbase-olap-database-for-agents]]). Earlier related evidence:
		- **The benchmark**: Datadog's **BYOC log engine** searched 1 billion cold logs on S3 **2.6× faster than ClickHouse**, 12× faster than OpenSearch and 15× faster than DuckDB.
		- **Who built it**: the authors include François Massot and Pascal Seitz, founders of **Quickwit**, a log search engine Datadog acquired in 2025 ([[2026-12-07-datadog-byoc-logs-cold-search-benchmark-victoriametrics-founder-endorsement]]). The BYOC engine is a separate product from Dogbase.
	- **A track record of in-house data systems**: Datadog built **Husky**, its third-generation event store, an unbundled, schemaless column store optimized for scans and aggregations ([[2026-11-09-datadog-husky-event-store-architecture-consistency]]). The "data systems lab" points to that capability being organized and aimed at new products.

- ## Memo's reading
	- **Why labs matter for incumbent software**: the repo's AI-disruption memos argue that scaled SaaS vendors risk losing ground to AI-native rivals and to customers building their own tools.
		- **Related memos**: [[2026-11-30-wilkinson-software-starving-to-death-saas-margins]] and [[2026-11-11-horizontal-saas-build-vs-buy-in-the-ai-era]].
		- **Slotnick's prescription**: a small, protected team building new products for the existing customer base, funded with 3–5% of FCF. That is a way to answer the threat without disrupting the core business.
	- **Datadog's edge**: it already has deep in-house database expertise (Husky, the Quickwit team), so its labs can ship infrastructure products such as a ClickHouse-class analytics or log engine, not just AI features.
		- **New markets**: that opens markets adjacent to observability, such as analytics databases and BYOC, where Datadog competes with ClickHouse and Snowflake-style warehouses.
		- **Fit with the business model**: it suits Datadog's land-and-expand model. New products sold to its ~33K paying customers raise spend per customer.
	- **An insider's confirmation**: the claim that Datadog runs both an AI lab and a data-systems lab comes from a staff engineer, not just an outside observer. But it gives no headcount, budget or product list.
	- **Related**: [[Datadog-DDOG-thesis]], [[DDOG-2026-Q3]].
