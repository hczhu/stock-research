tags:: [[$AMD]], [[MI355X]], [[SemiAnalysis]], [[InferenceX]], [[AgentX]], [[Kimi]], [[Moonshot]], [[revenue-per-GW]], [[inference]], [[tokenomics]], [[KV-cache]], [[GPU-rental-pricing]], [[$NVDA]], [[GB300]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-29
file-updated-at:: 2026-11-29

- ## SemiAnalysis: an AMD MI355X fleet serving Kimi K3 makes about \$32.6B of revenue per GW per year
	- **Source**: SemiAnalysis InferenceX team, "AMD Instinct MI355X Kimi K3 Can Generate Up to \$32B of Revenue per GigaWatt per Year," executive summary, **September 4, 2026** (user-provided PDF).
		- **Throughput**: from InferenceX **AgentX**, which measures how many agentic-coding tokens a production serving stack delivers at a fixed interactivity target.
		- **Prices**: Kimi K3's public OpenRouter list prices.
		- **Costs**: SemiAnalysis's August 2026 pricing surveys and AI Cloud TCO model.
		- SemiAnalysis: "Figures are estimates from benchmark throughput and public list prices, not forecasts of any operator's results."
	- **Thesis**: on AMD's MI355X with vLLM, Kimi K3 (2.8T parameters) at **P90 45 tok/s per user** and **60% utilization** produces about **\$32.6B of revenue per GW per year**.
		- **Owned at hyperscaler volume** (\$1.50 per chip-hour): the operator keeps **\$16.5B**, a **50.7%** margin, after compute and a 30% license fee paid to the model lab.
		- **Rented on a 3-year contract** (\$3.00 per chip-hour, August 2026 pricing): it keeps **\$10.3B**, a **31.5%** margin.

- ## Benchmark inputs
	- | Input | Value |
	  | --- | --- |
	  | Hardware and software | AMD **MI355X**, **vLLM**, FP4, multi-token prediction (MTP), 8-way tensor parallelism (TP8) |
	  | Model | **Kimi K3, 2.8T parameters** (Moonshot) |
	  | Interactivity target | **P90 45 tok/s per user** |
	  | Throughput at that target | **6,115 tok/s per GPU**, interpolated on the measured MI355X vLLM throughput–interactivity curve |
	  | Power | **2.09 kW all-in per chip**, so **478,469 GPUs per GW** |
	  | Utilization | **60%** of benchmarked throughput is sold |
	  | Token mix | **99.2% input**; **93.7%** of input hits the prefix cache |
	  | List price (OpenRouter, per million tokens) | Input **\$3**, cached input **\$0.30**, output **\$15** |
	  | Blended price | **\$0.59 per million tokens** |
	  | Model license fee | **30% of revenue** to the model lab |
	  | Compute cost | **\$1.50 per chip-hour** owned at hyperscaler volume; **\$3.00 per chip-hour** rented (3-year, August 2026) |
	  | Profit definition | Revenue − compute (every GPU-hour, busy or idle) − 30% license fee |

- ## Revenue and profit per GW per year
	- | Item | Owned (\$1.50 per chip-hour) | Rented (\$3.00 per chip-hour) |
	  | --- | --- | --- |
	  | Revenue | **\$32.6B** | **\$32.6B** |
	  | Compute expense | \$6.3B | \$12.6B |
	  | Model license fee (30%) | \$9.8B | \$9.8B |
	  | **Profit** | **\$16.5B** | **\$10.3B** |
	  | Profit margin | **50.7%** | **31.5%** |
	  | Profit per chip-hour | \$3.95 | \$2.45 |
	  | Break-even utilization | **16.5%** | **33%** |
	- **Check (memo calculation)**: 6,115 tok/s × 478,469 GPUs × 31.536M seconds × 60% is about **55.4 quadrillion tokens a year**.
		- **Blended price**: (0.992 × [0.937 × \$0.30 + 0.063 × \$3]) + (0.008 × \$15) is about \$0.586 per million.
		- **Revenue**: about \$32.5B at the unrounded price, or \$32.7B at \$0.59, matching the headline. Compute, license fee, margins and break-even points also reproduce to within rounding.

- ## Derived figures (memo calculations)
	- **Per GPU**: revenue is about **\$67,800 per GPU per year**. That is about \$7.74 per provisioned GPU-hour, or about \$12.91 per hour actually serving traffic.
		- Against the \$3.00 rental rate, a rented GPU brings in about **2.6×** its rent before the license fee.
	- **Where revenue comes from**:
		- | Token type | Share of tokens | Share of revenue |
		  | --- | --- | --- |
		  | Cached input | 93.0% | **48%** |
		  | Uncached input | 6.2% | **32%** |
		  | Output | 0.8% | **20%** |
		- Cache reads alone earn nearly half the revenue, even though they are priced at a tenth of uncached input.
	- **Output throughput**: 0.8% of 6,115 tok/s is about **49 output tok/s per GPU**. At 45 tok/s per user, that is about one active user per GPU, or about 9 per 8-GPU (TP8) serving group. Long agentic contexts fill HBM with KV cache, which keeps the number of users served at once small.
	- **Cost per million tokens served**: about **\$0.068** owned and **\$0.136** rented, against a \$0.59 blended selling price.
	- **Pricing sensitivity**: priced instead at OpenAI and Anthropic list prices from [[2026-11-29-gigawatt-llm-inference-revenue-closed-frontier-models]], with the same token mix and throughput:
		- | Price tier | Prices (input / output / cached, per M) | Blended | Revenue per GW per year |
		  | --- | --- | --- | --- |
		  | Workhorse frontier (GPT-6.2 Sol, Claude Sonnet 5.5) | \$2 / \$10 / \$0.10 | \$0.30 | **About \$16.5B** |
		  | **Kimi K3 on OpenRouter (SemiAnalysis base)** | \$3 / \$15 / \$0.30 | \$0.59 | **About \$32.6B** |
		  | Claude Opus 5.5 | \$4 / \$20 / \$0.20 (cached assumed) | \$0.60 | About \$33.0B |
		  | GPT-6.2 Astra, Claude Fable 5.2 | \$8 / \$40 / \$0.40 (cached assumed) | \$1.19 | About \$66.0B |
		- **Why the workhorse tier halves revenue**: Kimi K3's OpenRouter list price charges **3× the workhorse frontier's cached-input rate** (\$0.30 vs. \$0.10). In a workload that is 93% cached reads, that difference dominates. At OpenAI and Anthropic list prices, these benchmark tokens would only earn more if served by a heavier frontier model with lower throughput.

- ## Cross-check against Nvidia GB300 (memo calculation; rough comparison)
	- **GB300**: the GW memo records SemiAnalysis AgentX on **GB300 NVL72** running Kimi K3 at about **25,544 total tok/s per GPU** at 50 tok/s per user. SemiAnalysis's owned-TCO assumption for GB300 is **\$2.31 per chip-hour** ([[2026-09-07-semianalysis-tpuv7-inference-externalization]]).
	- **Comparison**:
		- | Metric | MI355X (vLLM) | GB300 NVL72 | MI355X vs. GB300 |
		  | --- | --- | --- | --- |
		  | Total tok/s per GPU | 6,115 (at 45 tok/s per user) | About 25,544 (at 50 tok/s per user) | **About 24%** |
		  | Owned cost per chip-hour | \$1.50 | \$2.31 | 65% |
		  | Cost per million tokens (owned) | About \$0.068 | About \$0.025 | **About 2.7× higher** |
		  | Revenue per GW per year at the same price and 60% utilization | \$32.6B | About \$134B | About 24% |
	- **How rough this is**: the two numbers use different interactivity targets (45 vs. 50 tok/s per user) and possibly different serving software and dates. The GB300 figure reached the repo through a secondary write-up. The direction is clear, but the exact multiple is not reliable.
	- **What it suggests**: MI355X still produces large profits per GW at these list prices. Rack-scale GB300 NVL72 serves trillion-parameter agentic workloads far more cost-effectively per token, which fits the view that AMD's rack-scale answer is the MI450 / Helios generation ([[2026-11-10-circuit-nov-6-semi-selloff-2028-capacity-amd-arm-qcom-sitime]]).

- ## Memo's reading
	- **For AMD**: the title figure is positive for AMD, since an MI355X operator breaks even at only 16.5% (owned) or 33% (rented) utilization. But it depends on Kimi K3's OpenRouter price, which charges more for cached input than the frontier labs' workhorse tier. The memo's GB300 comparison puts MI355X at about **a quarter of GB300's throughput per GPU** on this workload.
	- **Renting vs. owning**: doubling the chip-hour rate from \$1.50 to \$3.00 lowers the margin from 50.7% to 31.5%. Renters still earn about \$2.45 per chip-hour, which helps explain why 3-year MI355X rentals at \$3 still clear. Compare the GPU rental price trends in [[2026-11-25-spacex-blackwell-spot-price-cut-gpu-rental-cooldown]].
	- **Agentic economics again center on the cache**: as in [[2026-11-20-kv-cache-reads-llm-inference-gross-margin]], cached input makes up 93% of tokens and nearly half the revenue. **Cache-read pricing** is therefore the main thing that sets revenue per GW for agentic coding, more than output prices.
	- **Lower than the frontier-lab estimates**: \$32.6B per GW is below SemiAnalysis's \$50–115B realistic range for frontier labs in the GW memo. That fits a slower chip, an open model's license-fee structure and OpenRouter-level prices.
