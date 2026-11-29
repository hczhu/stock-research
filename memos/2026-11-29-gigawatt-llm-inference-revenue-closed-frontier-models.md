tags:: [[ai-compute-demand]], [[revenue-per-GW]], [[inference]], [[tokenomics]], [[pricing]], [[GB300]], [[H100]], [[Anthropic]], [[OpenAI]], [[$NVDA]], [[KV-cache]], [[SemiAnalysis]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-29
file-updated-at:: 2026-11-29

- ## How much revenue a gigawatt of AI data center earns from closed-weight frontier models
	- **Source**: a research write-up by an AI assistant (user-provided screenshots, November 2026). It cites SemiAnalysis's InferenceX benchmarks and its GB300 agentic revenue model, EarthSync's H100 token model, Epoch AI's 2026 TCO benchmark, and late-2026 API list prices. The arithmetic below is checked; the inputs are the source's.
	- **Thesis**: on current-generation hardware, a 1 GW AI data center realistically earns **about \$50–115B a year** from LLM inference on frontier models.
		- **The theoretical ceiling**: pricing GB300 peak throughput at workhorse frontier list prices gives **about \$712B a year**, roughly 6–14× the realistic range.
		- **What closes the gap**: frontier models are heavier to serve than the benchmarked open model, realized prices sit far below list, and much capacity earns nothing.
		- **Re-estimate with a frontier-size model**: Kimi K3 (2.8T total, 104B active parameters) throughput priced at OpenAI and Anthropic list prices gives about **\$45–135B per GW per year at workhorse prices** and \$89–270B at Opus 5.5 prices, consistent with the \$50–115B range once discounts are applied. See "Re-estimate with Kimi K3 throughput."
		- **The revenue mix**: at a 10:1 input-to-output ratio and a 90% cache hit rate, **output tokens drive about 78% of revenue**, and input tokens add about **29% on top** of output revenue.

- ## Step 1: annual output tokens per GW
	- | Hardware | Power and throughput | Annual output tokens per GW |
	  | --- | --- | --- |
	  | **GB300 NVL72** (Blackwell) | All-in facility power about **2.12 kW per chip**, about 472,000 GPUs per GW. SemiAnalysis InferenceX: about **2.54M output tok/s per MW**, about 5,394 tok/s per chip, on DeepSeek-R1 671B (FP4) at commercial interactivity. GB200 NVL72 is about 2.24M tok/s per MW | **About 55.2 quadrillion** (55,188T) |
	  | **H100** (Hopper) | EarthSync's worked model: 5.4T output tokens per MW per year at 75% utilization | **About 5.4 quadrillion** |
	- **The GB300 calculation**: 2.5M tok/s/MW × 1,000 MW × 31,536,000 s × **70% utilization** ≈ 55.2 quadrillion. The 70% is Epoch's 2026 average serving utilization; interactive traffic follows a daily cycle.
	- *Memo calculation*: 1,000,000 kW ÷ 2.12 = about 471,700 chips, and 2.54M ÷ 472 per MW = about 5,380 tok/s per chip. Both match.
	- **Two effects on throughput**:
		- **Caching helps**: a 90% cache hit rate removes 90% of prefill compute, freeing power for decode (generating output).
		- **Long contexts hurt**: long agentic contexts shrink batch sizes because the KV cache fills HBM, which can cut output throughput **2–4×**.
	- **Commercial interactivity**: commercial APIs target about 75–120 tok/s per user.

- ## Step 2: late-2026 API price bands (per million tokens: input / output / cached input)
	- | Tier | Models | Prices |
	  | --- | --- | --- |
	  | **Workhorse frontier** | OpenAI GPT-6.2 Sol, Anthropic Claude Sonnet 5.5 | **\$2 / \$10 / \$0.10** (95% cache-read discount) |
	  | **Flagship** | Claude Opus 5.5 | \$4 / \$20 |
	  | | GPT-6.2 Astra, Claude Fable 5.2 | \$8 / \$40 |
	  | Open-weight / budget | DeepSeek V4 Pro | \$0.435 / \$0.87 |
	- **Input revenue per 1M output tokens at the workhorse tier**:
		- At a **10:1 ratio**, each 1M output tokens comes with 10M input tokens. With a **90% cache hit rate**, that is 1M uncached and 9M cached.
		- | Component | Revenue |
		  | --- | --- |
		  | Uncached input: 1M × \$2.00 | \$2.00 (or \$2.50 at the 1.25× cache-write rate) |
		  | Cached input: 9M × \$0.10 | \$0.90 (or \$1.80 at older \$0.20 cached pricing) |
		  | **Input total** | **\$2.90**, or **+29%** on the \$10 of output revenue |
		  | **Blended revenue** | **\$12.90 per 1M output tokens**, with output about **78%** of the total |

- ## Step 3: annual revenue per GW
	- | Scenario | Annual output tokens | Pricing | Output revenue | Input revenue | **Total per GW per year** |
	  | --- | --- | --- | --- | --- | --- |
	  | H100 + workhorse frontier | 5.4Q | \$2 / \$10 / \$0.10 | \$54.0B | \$15.7B | **About \$69.7B** |
	  | GB300 + open-weight (DeepSeek V4) | 55.2Q | \$0.435 / \$0.87 / \$0.044 | \$48.0B | \$45.6B | **About \$93.6B** |
	  | **GB300 + workhorse frontier (list ceiling)** | 55.2Q | \$2 / \$10 / \$0.10 | \$551.9B | \$160.0B | **About \$711.9B** |
	- *Memo calculations*: all three rows reproduce.
		- 55,188T × \$10/M = \$551.9B, and 55,188T × \$2.90/M = \$160.0B.
		- For DeepSeek, input per 1M output is about \$0.83 (\$0.435 + 9 × \$0.0435).
	- **The realistic range** (SemiAnalysis):
		- GB300 NVL72 **agentic revenue** is modeled at about **\$115B per GW per year**.
		- Actual **frontier-lab API revenue** is estimated at **\$50–100B per GW per year**.
		- Annualized GPU and facility cost is about **\$12B per GW per year**.
	- **Why the \$712B ceiling shrinks to \$50–115B**:
		- **Model size vs. price**: frontier models priced at \$10 per million output tokens are heavier to serve than the benchmarked open MoE model. Long-context agentic KV caches also cut output tokens per second per MW.
		- **Blended price compression**: batch and flex discounts (50% off), enterprise deals, consumer subscriptions, and routing simple traffic to budget tiers (about \$0.50 per million output tokens) pull realized prices well below list.
		- **Non-billable capacity**: off-peak troughs, internal R&D and free-tier traffic.

- ## Re-estimate with Kimi K3 throughput and OpenAI/Anthropic list prices (added 2026-11-29)
	- **Why**: the DeepSeek-R1 benchmark (671B total, **37B active** parameters) is much lighter than closed frontier models. **Moonshot's Kimi K3 / K3.1 Pro** (**2.8T total, 104B active**, LatentMoE, 1M-token context) is the largest open model with public GB300 benchmarks. It activates **2.8×** more parameters per token and carries **4.2×** more weights (about 1.4 TB in MXFP4) than DeepSeek-R1. Its throughput is a better stand-in for frontier-scale models.
	- **The fix**: the source's Kimi screenshots priced the tokens at **Kimi's own list prices**: K3.1 Pro at \$2 / \$10 / \$0.20 cached, and the original K3 at \$3 / \$15 / \$0.30. That gives Moonshot's revenue, not a frontier lab's. Below, Kimi's **throughput** is combined with **OpenAI and Anthropic list prices** to estimate a frontier lab's revenue per GW.
	- **Fixed inputs**:
		- **GPUs**: about **471,700 GB300 GPUs per GW**, at 2.12 kW all-in per GPU.
		- **Hours**: 31,536,000 seconds a year.
		- **Base case**: 10:1 input-to-output ratio and 90% cache hit rate, the source's assumptions.
	- **Throughput regimes for Kimi K3 / K3.1 Pro on GB300 NVL72**:
		- | Regime | Output tok/s per GPU (100% utilization) | Annual output tokens per GPU at 100% (memo calculation) | Annual output tokens per GW at 100% | At 70% utilization | Source |
		  | --- | --- | --- | --- | --- | --- |
		  | **Long-context agentic** | **331.2** | About 10.4B | About 4.93Q | **3.45Q** | TokenSpeed, November 2026 (about 156K output tok/s per MW) |
		  | Long-context agentic, AgentX (50 tok/s per user) | About 204 | About 6.4B | About 3.04Q | 2.13Q | SemiAnalysis AgentX: 25,544 total tok/s per GPU, of which **0.8% are output** |
		  | **Commercial 10:1** (75–100+ tok/s per user) | **About 1,000** | About 31.5B | About 14.9Q | **10.41Q** | vLLM GB300 Pareto curve (about 472K output tok/s per MW) |
		  | **High-throughput ceiling** | **About 2,000+** | About 63.1B | About 29.8Q | **20.83Q** | vLLM GB300 Pareto curve (about 943K output tok/s per MW) |
		- **Against DeepSeek-R1**: Kimi's commercial-regime throughput (about 1,000 tok/s per GPU) is about **one-fifth** of DeepSeek-R1's about 5,394, consistent with 2.8× the active parameters and much larger weights.
		- **Measurement differences**: AgentX reports **total** tokens, 99.2% of them input and mostly cached. Its implied output (136–204 tok/s per GPU) is below TokenSpeed's 331.2.
	- **OpenAI and Anthropic list prices per million tokens** (input / output / cached input):
		- | Tier | Models | Prices | Blended revenue per 1M output tokens at 10:1 and 90% cache hit (memo calculation) |
		  | --- | --- | --- | --- |
		  | Workhorse frontier | GPT-6.2 Sol, Claude Sonnet 5.5 | \$2 / \$10 / \$0.10 | **\$12.90** |
		  | Flagship | Claude Opus 5.5 | \$4 / \$20 / \$0.20* | **\$25.80** |
		  | Top flagship | GPT-6.2 Astra, Claude Fable 5.2 | \$8 / \$40 / \$0.40* | **\$51.60** |
		- *Cached prices for the flagship tiers aren't given in the source. They assume the same **95% cache-read discount** as the workhorse tier.
		- **Blended revenue formula**: output price + 1M uncached input + 9M cached input, per 1M output tokens.
	- **Annual revenue per GW at 70% utilization, 10:1 ratio and 90% cache hit** (memo calculation):
		- | Kimi K3 throughput regime | Workhorse (\$10 output) | Opus 5.5 (\$20) | Astra / Fable 5.2 (\$40) |
		  | --- | --- | --- | --- |
		  | Long-context agentic (331 tok/s per GPU) | **\$44.5B** | **\$89.0B** | \$178.0B |
		  | Commercial 10:1 (1,000 tok/s per GPU) | **\$134.3B** | \$268.7B | \$537.3B |
		  | High-throughput ceiling (2,000 tok/s per GPU) | \$268.7B | \$537.3B | \$1,074.6B |
		- **Revenue scales linearly**: at 100% utilization, multiply each figure by 1/0.7, about 1.43×. Workhorse commercial would be about \$191.9B.
	- **Agentic sensitivity: input-heavy coding traffic** (memo calculation):
		- **The ratio**: AgentX's 99.2% input share is about **124 input tokens per output token**, not 10.
		- **Blended revenue**: at a **95% cache hit rate**, revenue per 1M output tokens becomes about **\$34.18** (workhorse), **\$68.36** (Opus 5.5) and **\$136.72** (Astra / Fable 5.2), because cache reads dominate the bill.
		- **Per GW**: at AgentX's about 204 output tok/s per GPU and 70% utilization, that is about **\$72.7B**, **\$145.5B** and **\$290.9B** per GW per year.
		- **What it shows**: in agentic workloads, **input and cache-read revenue** can exceed output revenue. This matches the KV-cache memo's finding that cache reads are about 67% of an agent's bill ([[2026-11-20-kv-cache-reads-llm-inference-gross-margin]]).
	- **Memo's reading**:
		- **At list price**, a frontier lab serving a Kimi-K3-sized model earns about **\$45–135B per GW at workhorse prices** across the agentic-to-commercial range, and about **\$89–270B** at Opus prices.
		- **After realization losses**, SemiAnalysis's **\$50–115B** sits at or below the workhorse list-price range. That leaves room for realization losses (batch discounts, subscriptions, enterprise pricing, free and internal capacity) of roughly **0–60%** against workhorse list. The realistic range is therefore consistent with a frontier mix weighted toward Sonnet-class pricing with meaningful discounts, not toward Opus or Fable list prices.
		- **Caveats**:
			- Kimi K3 is still an open model, and closed frontier models' sizes are undisclosed. Fable and Astra may be larger than K3, which would lower their throughput below these regimes.
			- The flagship cached prices are assumed.
			- Utilization of 70% is Epoch's estimate.

- ## Closed-weight frontier models specifically (memo calculations and reading)
	- **Implied, not measured: how much of the benchmark gets billed**: at the blended \$12.90 per million output tokens, \$50–115B a year implies about **3.9–8.9 quadrillion** billable output tokens per GW. That is about **7–16%** of the DeepSeek-R1 benchmark's 55.2 quadrillion. This ratio follows from the source's assumptions (SemiAnalysis's revenue range, the 10:1 ratio, the 90% cache hit rate, an open-model benchmark). It is **not an observed utilization figure**. The largest factor, how much heavier closed frontier models are to serve, is undisclosed. The Kimi K3 re-estimate below uses a model closer to frontier scale.
	- **Flagship pricing raises revenue per token but lowers throughput**: Opus 5.5 at \$20 and Fable 5.2 or Astra at \$40 per million output tokens earn 2–4× the workhorse price per token. But they are larger models with fewer tokens per second per MW, so revenue per GW doesn't scale with list price.
	- **How it fits other estimates in the repo**:
		- | Estimate | Revenue per GW per year | Source |
		  | --- | --- | --- |
		  | Claude (Anthropic) | About **\$84B** | MBI ([[2026-11-18-mbi-google-tpu-gigawatt-cost-vs-nvidia]]) |
		  | Anthropic ARR per GW of inference capacity | About **\$56B (Q2 2026) to \$76B (Q4 2026E)** | Altimeter ([[2026-10-26-anthropic-s1-financials-compute-economics]]) |
		  | Anthropic API vs. subscriptions | About **\$84B** API vs. **\$34B** subscriptions | Same memo |
		  | Gemini | About **\$32B** | MBI |
		  | Renting the GW out as compute | About **\$22B** (Google TPU) | MBI |
		  | Anthropic's current monetization of compute | Up to **\$50M per MW** (\$50B per GW), heading toward \$100M per MW | Dylan Patel ([[2026-08-29-dylan-patel-dwarkesh-revenue-per-megawatt-compute-centralization]]) |
		- **The fit**: Anthropic's \$56–84B sits inside the \$50–115B frontier range. Google's Gemini at about \$32B sits below it, consistent with Gemini monetizing more through consumer and search than through API.
	- **Revenue vs. cost per GW**:
		- **Owners**: SemiAnalysis puts annualized GPU and facility cost at about \$12B per GW. Dylan Patel puts the cost to rent at \$10–15M per MW per year. A lab earning \$50–115B per GW therefore earns about **4–10× its compute cost**. That spread pays for training, R&D and the rest of the business.
		- **Spot renters**: spot GB300 rentals at \$10–12 per GPU-hour imply about \$50M per IT MW per year ([[2026-11-25-spacex-blackwell-spot-price-cut-gpu-rental-cooldown]]). That is about the bottom of the revenue range, so a lab running frontier inference on spot capacity would have thin compute margins. This is why labs sign long-term contracts.
	- **Why cache hit rate matters**: cached input is priced at 5% of the uncached rate. Caching boosts throughput by removing prefill work, but cuts input revenue per token. Combined with the KV-cache memo's point that cache reads cost almost nothing to serve ([[2026-11-20-kv-cache-reads-llm-inference-gross-margin]]), high cache hit rates raise **margin** more than **revenue**.
	- **Caveats**:
		- The throughput benchmark uses an open MoE model (DeepSeek-R1), not a closed frontier model.
		- The 10:1 ratio and 90% cache hit rate are assumptions. Agentic coding runs far more input-heavy, with cache reads dominating the bill.
		- The \$50–115B range is SemiAnalysis's estimate, not a disclosed figure.
