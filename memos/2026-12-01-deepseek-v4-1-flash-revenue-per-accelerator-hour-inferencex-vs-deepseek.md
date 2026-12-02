tags:: [[DeepSeek]], [[$NVDA]], [[$AMD]], [[Huawei]], [[Ascend]], [[GB300]], [[GB200]], [[B300]], [[B200]], [[MI355X]], [[SemiAnalysis]], [[InferenceX]], [[inference]], [[tokenomics]], [[KV-cache]], [[GPU-rental-pricing]], [[China]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-01
file-updated-at:: 2026-12-01

- ## DeepSeek V4.1 Flash Revenue per Accelerator-Hour: DeepSeek's Own Blackwell Fleet (\$47.50) Beats SemiAnalysis's Best GB300 Config (\$41.30)
	- **Source**: bar chart "DeepSeek V4.1 Flash revenue per accelerator-hour, at off-peak token prices," subtitled "InferenceX best configuration per SKU vs. DeepSeek's reported production figures." It was supplied by the user on Dec 1, 2026, and its publisher isn't shown. The chart cites three sources: SemiAnalysis's InferenceX Revenue & Profit Estimator (Dec 1, 2026), DeepSeek's DeepInfer deployment Q&A (Dec 1, 2026) and DeepSeek's API pricing. Bar totals are labeled. The compute-cost segments are *my readings* of the bars, accurate to about ±\$0.3.
	- **Thesis (from the chart)**: DeepSeek reports **\$47.50** per accelerator-hour from serving V4.1 Flash on its own Nvidia Blackwell fleet ("SM100"). That is above SemiAnalysis's best modeled configuration on any chip, **GB300 NVL72 at \$41.30**, and about **2.2× the modeled GB200 NVL72**. DeepSeek's Huawei Ascend 950DT earns **\$17.60**, above the modeled B300 and B200 and well below rack-scale GB200 and GB300. AMD's MI355X makes **\$3.82**, barely above its rent. At DeepSeek's off-peak prices, every Nvidia configuration earns roughly **3–8× its 3-year rental cost** (*my math*).
	- **Identifies the unnamed rival**: this chart labels the "competitor" column of DeepSeek's production chart as **DeepSeek SM100**, with the same \$47.50 figure. SM100 is Nvidia's architecture code for Blackwell B200/GB200-class GPUs. B300 and GB300 are a later variant, SM103.
	- Related:
		- [[2026-12-01-deepseek-v4-1-flash-ascend-950dt-production-serving-data]]: DeepSeek's per-card production data behind the two blue bars.
		- [[2026-11-18-huawei-ascend-950dt-inference-economics-vs-h200]].
		- [[2026-06-09-deepseek-v4-inference-performance-gpus-engines-semianalysis]].
		- [[2026-11-29-semianalysis-amd-mi355x-kimi-k3-agentic-revenue-per-gw]].
		- [[2026-11-29-gigawatt-llm-inference-revenue-closed-frontier-models]].
- ## The Chart
	- | Accelerator | Basis | Revenue per accelerator-hour | Compute cost, 3-year rent (*read*) | Profit (*my math*) | Revenue ÷ rent (*my math*) |
	  | --- | --- | --- | --- | --- | --- |
	  | DeepSeek SM100 (Nvidia Blackwell) | DeepSeek production | **\$47.50** | not shown | — | — |
	  | GB300 NVL72 | InferenceX model | **\$41.30** | ~\$5.0 | ~\$36.3 | ~8.3× |
	  | GB200 NVL72 | InferenceX model | **\$21.64** | ~\$4.0 | ~\$17.6 | ~5.4× |
	  | DeepSeek Ascend 950DT | DeepSeek production | **\$17.60** | not shown | — | — |
	  | B300 | InferenceX model | **\$15.28** | ~\$4.3 | ~\$11.0 | ~3.6× |
	  | B200 | InferenceX model | **\$10.56** | ~\$3.7 | ~\$6.9 | ~2.9× |
	  | MI355X | InferenceX model | **\$3.82** | ~\$2.9 | ~\$0.9 | ~1.3× |
	- **Prices**: DeepSeek's off-peak rates of **\$0.15** per million input tokens, **\$0.003** per million cached input tokens and **\$0.60** per million output tokens. These are the ¥1 / ¥0.02 / ¥4 prices in DeepSeek's production chart, converted at 6.7 CNY per USD.
	- **InferenceX assumptions**: P90 output speed of **138 tokens/s per user**, **60% utilization**, and the "actual cache hit" rate, presumably the 97.2% in DeepSeek's production chart. The 138 tokens/s matches the Ascend 950DT's measured output speed (137.9), so the modeled Nvidia and AMD chips are held to the 950DT's interactivity.
- ## Context
	- **Rack scale is what pays**: in InferenceX's model, GB300 NVL72 earns **2.7×** as much as standalone B300 servers, and GB200 NVL72 earns **2.0×** as much as B200 (*my math*). The chips are the same. The rack-scale NVLink domain lets large mixture-of-experts models like V4.1 Flash spread their experts widely across GPUs. Rent rises far less than revenue: about \$5.0 vs. \$4.3 per hour for GB300 vs. B300 (*read*). This matches SemiAnalysis's June finding that GB300 NVL72 with wide expert parallelism dominated DeepSeek V4 throughput.
	- **DeepSeek's own Blackwell stack beats the benchmark, but the bases differ**:
		- DeepSeek's \$47.50 is about **2.2× InferenceX's GB200 NVL72** and **4.5× its B200**, on what is likely the same chip generation (*my math*). The chart doesn't say whether DeepSeek's SM100 is GB200 NVL72 or B200 servers.
		- DeepSeek's figure assumes prefill at 80% load and decode at full load. That is about **87%** effective utilization, *my math* from the production chart's revenue split. InferenceX assumes **60%**.
		- Scaling InferenceX to DeepSeek's load (×~1.45) gives roughly **\$31** for GB200 NVL72 and **\$60** for GB300 NVL72 (*my math*, rough). On that basis DeepSeek's SM100 fleet beats the modeled GB200 by about 50% but trails the modeled GB300.
		- DeepSeek's SM100 also runs faster than the benchmark target, at about **239 tokens/s** per user (average) vs. InferenceX's 138 tokens/s at P90.
	- **Ascend 950DT vs. Nvidia, adjusted the same way**: at 60% utilization, the 950DT's \$17.60 would be about **\$12** (*my math*). That falls between the modeled B200 (\$10.56) and B300 (\$15.28), and is far below rack-scale Blackwell. This fits the Nov 18 report, which put the 950DT at about 86% of H200 throughput.
	- **What a 950DT card costs**: the Nov 18 report put 950DT bare-metal rent at RMB 84.3K per 8-card server per month. That is about **\$2.2 per card-hour** (*my math*: 84.3K ÷ 8 ÷ 720 hours ÷ 6.7). Against \$17.60 of revenue, the 950DT would earn about **8×** its rent, similar to GB300's ratio. That rent figure comes from a different source, and Chinese pricing for domestic chips isn't comparable to Western 3-year rents, so this is only directional.
	- **AMD barely covers rent**: MI355X's profit is about **\$0.9 per hour** on this model. In June SemiAnalysis reported that AMD lacked Day-0 DeepSeek V4 support and that its distributed serving was still broken. This chart suggests the software gap still caps MI355X on DeepSeek models. A separate SemiAnalysis estimate puts MI355X serving Kimi K3 at about \$32.6B of revenue per GW per year, at Kimi's much higher list prices.
	- **Off-peak prices understate revenue**: all bars use DeepSeek's discounted off-peak rates. Peak-hour revenue per accelerator-hour would be higher for every chip.
