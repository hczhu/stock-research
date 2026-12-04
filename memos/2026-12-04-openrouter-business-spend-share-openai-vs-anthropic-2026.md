tags:: [[OpenRouter]], [[OpenAI]], [[Anthropic]], [[$ANT]], [[model-usage-mix]], [[market-share]], [[GPT-6]], [[GPT-6.2]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-04
file-updated-at:: 2026-12-04

- ## OpenRouter: OpenAI's share of business spend vs. Anthropic rose from ~20% to a 58% peak in September, then fell back to ~36%
	- **Source**: WSJ chart "Share of business spending on OpenAI and Anthropic models, weekly," source **OpenRouter**, published with "OpenAI Trails Internal Targets in Year-End Push to Increase Revenue" (December 3, 2026) ([[2026-12-04-wsj-openai-trails-q4-revenue-targets-arr-flat-50b]]). User-provided image.
		- **Coverage**: spending by **hundreds of thousands of developers and 120,000 companies** on Anthropic and OpenAI models. OpenRouter says the data largely represents **developers and AI-native startups**, plus some older tech companies and large enterprises.
		- **Denominator**: only OpenAI + Anthropic, so the two shares sum to 100%. Weekly from the first Monday in January (January 5) to mid-November 2026, 46 weeks.
		- **Values**: read from the bar heights (memo estimates, about ±1 point).
	- **Thesis (from the chart)**: Anthropic held most of the spend between the two labs all year except one week.
		- **H1 2026**: OpenAI held only **~18–30%**.
		- **Gains**: OpenAI's share stepped up in mid-June and July, then spiked with the **GPT-6** launch to about **58%** in mid-September, its only week above half.
		- **Since October**: it has settled back to about **34–39%**, still well above its H1 level.

- ## The data (memo estimates from the chart)
	- **Monthly**:
		- | Month (2026) | OpenAI share, weekly average | Weekly range | Anthropic share (average) |
		  | --- | --- | --- | --- |
		  | Jan | ~22% | 20–25% | ~78% |
		  | Feb | **~20%** (low for the year) | 18–23% | ~80% |
		  | Mar | ~23% | 21–25% | ~77% |
		  | Apr | ~24% | 21–28% | ~76% |
		  | May | ~27% | 21–30% | ~73% |
		  | Jun | ~30% | 22–35% | ~70% |
		  | Jul | ~39% | 36–43% | ~61% |
		  | Aug | ~36% | 35–38% | ~64% |
		  | **Sep** | **~51%** | 47–**58%** | ~49% |
		  | Oct | ~35% | 34–38% | ~65% |
		  | Nov (three weeks) | ~37% | 36–39% | ~63% |
	- **Quarterly**: OpenAI's average share was about **22% in Q1, 27% in Q2, 42% in Q3 and 36% so far in Q4** (memo calculation).
	- **Notable weeks**:
		- **Low**: about **18%** in mid-February.
		- **Step-up**: from ~22% to ~33% in mid-June, then above 40% in mid-July.
		- **Peak**: about **50% in the first week of September** and **~58% the next week**, the only week OpenAI led.
		- **Back down**: below 36% by the first week of October.

- ## Memo calculations: against the revenue data
	- **Matches the release timing in the WSJ story**:
		- **GPT-6 (September)**: OpenAI's share peaked as GPT-6 launched to a strong reception.
		- **GPT-6.2**: the share fell back as GPT-6.2 got a mixed response.
		- **Revenue**: OpenAI's ARR then stayed flat at about \$50B from September to November.
	- **Matches FUNDA's quarterly "seesaw" in direction**: FUNDA put OpenAI's share of the two labs' **net new ARR** at 24% in Q1, 10% in Q2, 58% in Q3 and 26% in Q4 ([[2026-12-02-openai-anthropic-arr-seesaw-2027-revenue-forecasts]]). OpenRouter's spend share also peaks in Q3, at ~42% for the quarter, and drops in Q4. The two measure different things (net new revenue vs. share of total spend), so only the direction is comparable.
	- **Doesn't match the earlier gateway data in level**: the repo's OpenRouter gateway chart ([[2026-11-25-ai-gateway-model-mix-spend-vs-tokens-databricks-vercel-openrouter]]) had, in mid-November, **Anthropic at 67.4%** and **OpenAI at 16.1%** of proprietary spend, with Google included.
		- **On the same basis**: OpenAI's share of OpenAI + Anthropic there is about **19%**, against **~36%** in this chart.
		- **Why they may differ**: the WSJ dataset is "business spending" by a defined set of developers and companies, while the gateway chart is all OpenRouter spend. Both show a mid-September OpenAI spike (~55% vs. ~58%).

- ## Memo's reading
	- **Anthropic leads developer spend, but by less than in H1**: Anthropic held about 63–80% of spend between the two labs in every month except September. OpenAI has roughly doubled its H1 share of about 20% to about 36% in Q4. Its gains are real but partly reversed after GPT-6.
	- **Share moves with model launches**: a single launch moved about 20 points of share in a couple of weeks, then gave most of it back within a month. Developer spend is mobile between labs. That fits the S-1's evidence that recent releases drive most revenue ([[2026-10-26-anthropic-s1-notes]], "Customer Usage Patterns").
	- **What this data covers**: it skews to developers and AI-native startups. Enterprise spend through the clouds (Bedrock, Azure, Vertex) and direct contracts may move more slowly and differently.
