tags:: [[Shopify]], [[$SHOP]], [[BFCM]], [[e-commerce]], [[GMV]], [[holiday-season]], [[consumer-spending]], [[infrastructure]], [[YugabyteDB]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-29
file-updated-at:: 2026-11-29

- ## Shopify's Black Friday 2026: \$7.6B in a day, peak sales up a third
	- **Sources**:
		- Shopify's Black Friday recap (user-provided text, November 2026).
		- Two screenshots of Shopify's live **BFCM dashboard**, taken at 20:47:48 UTC. The date isn't shown.
		- 2025 comparisons come from Shopify's [BFCM 2025 release](https://www.shopify.com/news/bfcm-data-2025) and Tobi Lütke's Black Friday 2025 post (as reported by [iPhone in Canada](https://www.iphoneincanada.ca/2025/12/01/shopify-record-black-friday-sales/)).
	- **Thesis**: Shopify merchants sold **\$7.6B on Black Friday 2026**, up about **23%** from the \$6.2B Lütke reported for Black Friday 2025 (memo calculation).
		- **Peak**: sales reached **\$6.8M per minute**, **33%** above 2025's \$5.1M. That is a much faster rise than the 11% gain from 2024 to 2025.
		- **Infrastructure**: at peak, the edge served **13.1M requests per second** and the databases **71.2M queries per second**.

- ## Headline numbers vs. 2025
	- | Metric | Black Friday / BFCM 2026 | 2025 | 2024 | Change, 2026 vs 2025 (memo calculation) |
	  | --- | --- | --- | --- | --- |
	  | **Black Friday sales** (one day) | **\$7.6B** | \$6.2B (Lütke post; not in the official release) | | **+23%** |
	  | **Peak sales per minute** | **\$6.8M** | \$5.1M (12:01pm EST, Black Friday) | \$4.6M | **+33%** (2025 vs 2024: +11%) |
	  | BFCM weekend total (Fri–Mon) | Not yet reported | \$14.6B (+27%; +24% constant currency) | \$11.5B | |
	  | Unique shoppers | 70.8M on the dashboard (running count at the time of the screenshot) | More than 81M over the weekend | | |
	  | Merchants with their best sales day | 99,668 on the dashboard (running count) | More than 94,900 over the weekend | | |
	- **One day as a share of last year's weekend**: Black Friday 2026 alone equals about **52%** of the full four-day 2025 BFCM total (memo calculation).
	- **Shape of the day**: \$7.6B over 1,440 minutes averages about **\$5.3M per minute**. The \$6.8M peak is about **1.3×** that average, so sales stayed high across the day rather than spiking briefly (memo calculation).

- ## Peak infrastructure load (Shopify recap)
	- | System | Peak |
	  | --- | --- |
	  | Edge requests | **13.1M per second** |
	  | Database queries | **71.2M per second** |
	  | Shopify Functions (merchant-defined discount, shipping and payment logic that runs inside checkout) | **252K per second** |
	- **Per-request ratios (memo calculations)**: about **5.4 database queries per edge request**, and about 1 Functions call for every 50 edge requests. The peaks may not have happened at the same moment, so these are approximate.
	- **Per-order ratios (memo calculation; assumes the dashboard's ~\$102 average order applied at peak)**: \$6.8M a minute is about **66,700 orders per minute**, or about 1,100 a second. That works out to roughly **11,800 edge requests**, **64,000 database queries** and **230 Functions calls per order**. Most edge traffic is browsing, not checkout, so this measures how much traffic goes with each sale, not the cost of the checkout itself.

- ## Live dashboard snapshot (20:47:48 UTC)
	- **Activity per minute at the time of the screenshot**
		- | Metric | Value | Derived (memo calculation) |
		  | --- | --- | --- |
		  | Sales per minute | **\$3,501,920** | About 51% of the day's \$6.8M peak |
		  | Orders per minute | **34,370** (34,20x in the second screenshot) | **Average order about \$101.89** |
		  | Items per minute | **101,199** | **About 2.9 items per order**, about \$34.60 per item |
		  | Shipping distance in the last minute | **49.3M km** | About 1,430 km per order |
		- **Which day it was (memo's reading)**: \$3.5M a minute is well below the \$5.3M average Black Friday implies. 20:47 UTC is 3:47pm EST, normally a busy hour. So the screenshot was likely taken on another day of the BFCM weekend, or the US daytime peak had already faded. The dashboard doesn't show the date.
	- **Top categories (orders per minute)**
		- | Rank | Category | Orders per minute | Share of ~34,200 orders per minute (memo calculation) |
		  | --- | --- | --- | --- |
		  | 1 | T-shirts | 1,024 | 3.0% |
		  | 2 | Books | 899 | 2.6% |
		  | 3 | Shirts & tops | 793 | 2.3% |
		  | 4 | Hoodies | 728 | 2.1% |
		  | 5 | Face serums | 677 | 2.0% |
		- **Apparel**: T-shirts, shirts and hoodies together are about **7.4%** of orders, which is consistent with a merchant base heavy in apparel and direct-to-consumer brands.
		- **Other tickers**: 328 bar soaps and 183 moving and shipping boxes per minute.
	- **Top cities (orders per minute)**
		- | Rank | City | Orders per minute | Share (memo calculation) |
		  | --- | --- | --- | --- |
		  | 1 | **London** | **779** | 2.3% |
		  | 2 | New York | 726 | 2.1% |
		  | 3 | Los Angeles | 335 | 1.0% |
		  | 4 | Chicago | 267 | 0.8% |
		  | 5 | Toronto | 231 | 0.7% |
		- **London over New York**: London leads New York even though the screenshot was taken at 8:47pm London time. That reflects how much of Shopify's sales are international. The top five cities together are only about **6.8%** of orders, so demand is spread widely.
		- **Milestone ticker**: "Best sales day: merchant in India."
	- **Infrastructure at the time of the screenshot (per second)**
		- | Metric | Value |
		  | --- | --- |
		  | Webhooks delivered | 479.0K |
		  | YugabyteDB queries | 803.3K |
		  | Observability events | 74.9M |
		  | Telemetry ingested | 209 GB |
		  | Cache commands | 242.0M |
		  | Database queries | 50.0M |
		  | GraphQL requests | ~67.5K (the leading digits are cut off in the screenshot) |
		- **Compared with the peak (memo calculation)**: 50.0M database queries per second is about **70%** of the 71.2M peak, while sales per minute were at about 51% of peak. Database load seems to fall more slowly than sales, which fits a large base load from browsing, apps and background jobs.
		- **Other ratios (memo calculations)**: about **4.8 cache commands per database query**, and 1.5 observability events per database query. 209 GB per second of telemetry would be about **18 PB a day** if sustained.
		- **YugabyteDB**: the dashboard lists YugabyteDB (a distributed SQL database) as its own line, at about 1.6% of total database query volume. Shopify's main store data runs on sharded MySQL.

- ## Memo's reading
	- **Growth is accelerating**: a 33% increase in peak sales per minute, after 11% in 2025, and roughly 23% one-day growth suggest BFCM 2026 is on track to beat 2025's 27% weekend growth or come close to it. The weekend total will confirm this when Shopify reports it.
	- **What it means for GMV**: BFCM is a small slice of Shopify's annual GMV, but it shows the trend going into Q4. Growth near 20–30% on Black Friday is consistent with Shopify continuing to take share from overall e-commerce.
	- **Infrastructure as a selling point**: Shopify publishes these load numbers to market to enterprise merchants. Handling 13.1M edge requests per second supports its pitch that merchants don't need to build their own platforms ([[2026-09-11-tobi-lutke-founder-mode-as-a-service-shopify]]).
	- **Related**:
		- Agentic commerce and checkout: [[2026-11-19-stratechery-eric-seufert-agentic-commerce]].
