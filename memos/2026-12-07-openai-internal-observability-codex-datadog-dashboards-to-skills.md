tags:: [[$DDOG]], [[Datadog]], [[OpenAI]], [[Codex]], [[ChatGPT-Work]], [[observability]], [[Databricks]], [[Grafana]], [[dashboards]], [[agentic-monitoring]], [[internal-tools]], [[skills]], [[build-vs-buy]], [[customer-concentration]], [[Pragmatic-Engineer]], [[Gergely-Orosz]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-07
file-updated-at:: 2026-12-11

- ## OpenAI's Internal Observability: Codex Queries Datadog Directly, and Hand-Built Dashboards Give Way to Skills
	- **Source**: Gergely Orosz, The Pragmatic Engineer, ["Inside OpenAI's agentic software factory"](https://newsletter.pragmaticengineer.com/p/openai-software-factory), September 15, 2026. It is based on interviews with seven OpenAI staff. The section "Observability: hand-built internal tools slowly replaced by Codex" is behind the paywall, and the user supplied it as a screenshot. The pipeline details come from the free part of the article.
	- **Thesis (Orosz's reporting)**: at OpenAI, **Codex is now the main interface to observability data**. It connects to **Datadog**, Databricks, logs and other sources, then writes aggregates and JOINs to answer questions about how the system behaves. Purpose-built team dashboards and internal debugging tools are "slowly being replaced" by dashboards that Codex and ChatGPT Work generate on demand. Teams now distribute a **skill that builds the dashboard**, not the dashboard itself.
	- **Why it matters for \$DDOG**: OpenAI is reported to be Datadog's largest customer. In this workflow Datadog is still a **data source the agent reads**, but the dashboards and exploration tools that people used to open are becoming disposable output of the agent.
	- Related:
		- [[2026-08-09-datadog-openai-renewal-x-post-disclosure-timeline]]: OpenAI's Datadog spending, renewal and migration timeline. It already cites this article as "named usage."
		- [[2026-11-09-ben-congdon-agentic-monitoring-observability]]: how agents can expand monitoring demand.
		- [[2026-09-13-pragmatic-engineer-codex-harness-shrinks-cloud-execution]] and [[2026-06-02-information-inside-openai-codex-chatgpt-combination]]: how Codex is organized at OpenAI.
		- [[2026-11-11-horizontal-saas-build-vs-buy-in-the-ai-era]] and [[Datadog-DDOG-thesis]].
- ## How OpenAI Observes Codex Itself
	- **Direct user feedback**: a thumbs up / thumbs down button inside Codex asks users whether things worked as expected.
	- **Telemetry**: Codex records data such as how long a normal turn (one agent response) takes. The team maps out the distributions and pays special attention to **p90, p95 and p99** values.
- ## Codex as the Query Layer Over Datadog and Databricks
	- **What it connects to**: "OpenAI's version of Codex is connected to **Datadog**, Databricks, logs, and other data sources." In the free part of the article, step 2 of OpenAI's pipeline (gathering context) lists the same sources: "Databricks, Datadog, internal logs, etc."
	- **What it does with them**: it goes through the sources, creates aggregates and JOIN statements, and answers questions about how parts of the system behave. An engineer asks Codex a question instead of clicking through Datadog's interface or a log explorer.
	- **Production observation** (step 7): OpenAI's "internal observability stack, including a bunch of custom tools that generate logs, metrics, trace & wide event data," plus dashboards the agent generated earlier in the pipeline. Engineers used to build dashboards to monitor services. Agents now monitor at the level of **each change's deployment**.
	- **Agentic deploy** (step 6): the agent watches the relevant monitoring graphs and can **build its own monitoring dashboard** for the signals that matter.
	- **Perf Factory** (step 8): agents sift through alerts and dashboards, remove duplicate signals, find real latency regressions, find their root causes and propose fixes.
	- **Sevbot** (step 9): an incident-response agent built on Codex. OpenAI's goal is to mitigate some outages autonomously, and on-call is still in place.
- ## From Permanent Dashboards to Skills
	- **The old model** (Orosz's experience before AI): a team keeps a set of Grafana dashboards linked from its wiki, opens them during an outage, and tweaks or adds dashboards over time. It also maintains custom debugging tools such as log viewers. That took effort but "greatly helped the team."
	- **What is happening at OpenAI**: those dashboards and tools are disappearing, to the point that developers distribute the skills that build dashboards rather than the dashboards. Joe Gershenson, lead of the Core Agent team: "When it comes to internal tools like internal pages or dashboards; increasingly, we're just building a skill that sits inside Codex, and distributing the skill itself."
	- **Dashboards are now temporary**: people still make and use dashboards, but not "permanent" ones. The **Sites plugin** makes it trivial to generate a lightweight web app from Codex. Developers tell Codex to build a dashboard, or Codex does it on its own, and they share it when it helps collaboration.
	- **Orosz was surprised** by this, given how useful purpose-built team dashboards and log explorers were before AI.
- ## Datadog Context From Earlier Memos
	- **OpenAI is Datadog's largest customer** (Stifel, Truist and Bernstein identify it, and Datadog doesn't name it). Stifel estimated about **\$300M** of spending in FY2025, about 8.8% of Datadog revenue. Datadog reported a **nine-figure renewal** in Q2 2026 covering **17 products**, with usage declining from Q3. Bernstein estimated about **\$100M of ARR reduction** from the downsizing. Q4 2026 guidance assumes the customer spends only its contractual minimum.
	- **Workloads moved elsewhere**: The Information reported in August 2026 that OpenAI had moved some workloads, including log management, from Datadog to **ClickHouse**. Truist expected workloads to stay split between Datadog and **Chronosphere**.
	- **What this article adds**: OpenAI still uses Datadog after the renewal, and the main client is now an agent rather than an engineer at a dashboard. The article gives no spending figures and doesn't say which Datadog products Codex queries.
- ## Open Questions for \$DDOG (my framing, not Orosz's)
	- **Where the value sits**: if agents write the queries and build throwaway dashboards, the value of Datadog's interface (dashboards, log explorer, notebooks) falls relative to its data collection, storage and query engine. That makes Datadog easier to compare with cheaper back ends like ClickHouse, which OpenAI already uses for logs.
	- **Agents may query more**: per-change deployment monitoring, Perf Factory and Sevbot all run more queries over more signals than humans did. Under usage-based pricing that could raise query and data volume even as interface use falls. This is the argument in the Ben Congdon memo.
	- **Datadog's own response**: whether Datadog's agent products and integrations (Bits AI, its MCP server) keep it as the layer agents query, or whether customers like OpenAI connect their own agents directly to cheaper stores.
	- **Read-across to other customers**: OpenAI is an early and extreme case, building with unlimited tokens. The same move from dashboards to skills at ordinary enterprises would take longer and depend on how good their coding agents are.
- ## My X Post (added 2026-12-11)
	- **Source**: my [quote post](https://x.com/hzhu_/status/2130086563073954129) (2026-12-07), tagged [[$DDOG]], quoting my [earlier post](https://x.com/hzhu_/status/2128244035651526964) that infra software will thrive because AI agents need its primitives.
	- **View**: OpenAI's internal Codex illustrates that reasoning. AI agents need infra SaaS like Datadog and Databricks: Codex is connected to them, while purpose-built dashboards and tools are replaced by ones that coding agents generate on the spot. The earlier argument is in [[2026-07-27-vibe-coding-demand-destruction-vs-saas-operating-cost]].
