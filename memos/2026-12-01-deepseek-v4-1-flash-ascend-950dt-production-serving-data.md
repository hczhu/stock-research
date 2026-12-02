tags:: [[DeepSeek]], [[Huawei]], [[Ascend]], [[China]], [[inference]], [[tokenomics]], [[KV-cache]], [[prompt-caching]], [[prefill-decode-disaggregation]], [[semiconductor]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-01
file-updated-at:: 2026-12-01

- ## DeepSeek V4.1 Flash in Production: Huawei Ascend 950DT Earns About 37% of a Rival Card's Revenue per Hour
	- **Source**: DeepSeek chart "DeepSeek-V4.1-Flash 实际线上运行数据" ("V4.1 Flash live production data"), in Chinese, with the DeepSeek logo. The user supplied it as an image on Dec 1, 2026, without a URL. It covers live traffic in a two-hour window, 16:00–18:00 Beijing time on Dec 1, 2026. It compares Huawei's **Ascend 950DT** (configuration "950DT-PC16 UBL128") with an unnamed rival product ("某竞品", "a certain competitor"). The chart doesn't name the rival or explain the configuration label.
	- **Thesis (from the chart)**: on the same model and the same traffic, one Ascend 950DT card does about **one-third** of the rival card's prefill work and about **40%** of its decode work. At DeepSeek's off-peak prices, it earns **\$17.6 per card-hour vs. \$47.5**. That is about **37%** of the rival, *my math*. Its responses are slower: first-token latency is **277 ms vs. 205 ms** at the median, and output runs at **138 vs. 239 tokens/s** per user. Prompt caching dominates the workload. Requests average **98K input tokens**, and **97.2%** of input tokens hit the cache.
	- Related:
		- [[2026-11-18-huawei-ascend-950dt-inference-economics-vs-h200]]: a third-party report puts the 950DT at 86% of H200 throughput on GLM 5.2, with server rent 35% below H200.
		- [[2026-06-09-deepseek-v4-inference-performance-gpus-engines-semianalysis]]: Day-0 support for DeepSeek V4 on Huawei's CANN software stack.
		- [[2026-11-27-huawei-wafer-to-wafer-hbm-bypassing-jedec-yield-math]].
- ## The Data
	- | Stage | Metric | Ascend 950DT | Rival | 950DT as % of rival (*my math*) |
	  | --- | --- | --- | --- | --- |
	  | Prefill | Throughput per card at full load, cache misses only | 26.03K tokens/s | 77.74K tokens/s | 33% |
	  | Prefill | Throughput per card at full load, including cache hits | 929.6K tokens/s | 2.776M tokens/s | 33% |
	  | Prefill | Average input cache hit rate | 97.20% (shared) | | |
	  | Prefill | Time to first token, P50 | 277 ms | 205 ms | 35% slower |
	  | Prefill | Time to first token, P90 | 459 ms | 380 ms | 21% slower |
	  | Prefill | Average input length | 98.44K tokens (shared) | | |
	  | Decode | Throughput per card | 7.409K tokens/s | 17.84K tokens/s | 42% |
	  | Decode | Output speed per user | 137.9 tokens/s | 238.9 tokens/s | 58% |
	  | KV cache | Retention after a session goes inactive | More than 72 hours (shared) | | |
	  | Revenue | Revenue per card-hour at off-peak prices, prefill at 80% load | **\$17.6** (¥117.9) | **\$47.5** (¥318.1) | 37% |
	- **Footnotes on the chart**:
		- **Prefill-to-decode card ratio**: 1.24:1 on the 950DT and 1:1 on the rival. The 950DT needs relatively more prefill cards to keep up with its decode cards.
		- **Off-peak prices**: ¥0.02 per million cache-hit input tokens, ¥1 per million cache-miss input tokens and ¥4 per million output tokens. The chart converts at 6.7 CNY per USD.
- ## How the Revenue Figure Is Built (*my math*)
	- The chart's revenue figures reproduce exactly from its own numbers. Each card type's revenue is weighted by the prefill-to-decode ratio. Prefill runs at 80% load and decode at full throughput. Revenue per card-hour, in yuan:
	- | Component | Ascend 950DT | Rival |
	  | --- | --- | --- |
	  | Prefill card, cache-miss input | 75.0 | 223.9 |
	  | Prefill card, cache-hit input | 52.1 | 155.4 |
	  | Prefill card, total | 127.0 | 379.3 |
	  | Decode card, output | 106.7 | 256.9 |
	  | Blended across the cluster | **117.9** (1.24 prefill : 1 decode) | **318.1** (1 : 1) |
	- **Cache hits are cheap but not free**: they make up 97% of input tokens but about 41% of prefill-card revenue, because they are priced at 1/50 of a cache miss.
	- **Cache-miss input per request**: about 2.8K tokens, from 98.44K × 2.8%. Long contexts are re-sent on every turn and are mostly served from cache. This pattern matches agent workloads with long contexts. The retention of more than 72 hours lets a user resume a session days later and still get cache hits.
	- **Upper bound, not a run rate**: the figure assumes the observed load continues around the clock at off-peak prices. If it did, a 950DT card would earn about **¥85K a month**, *my math*. The Nov 18 report put a 950DT's all-in cost at **¥63.6K per 8-card server per month**, about ¥8K per card. The two sources use different models (GLM 5.2 vs. V4.1 Flash), workloads and assumptions, so the comparison is only directional.
- ## What the Chart Does Not Show
	- **The rival's identity and price**: the chart compares per card. Whether the 950DT is better or worse per yuan depends on the rival's cost, which the chart doesn't give.
		- **Update**: a later chart that cites DeepSeek's DeepInfer deployment Q&A labels the rival **"DeepSeek SM100"**, meaning Nvidia Blackwell B200/GB200-class GPUs, with the same \$47.50. It also compares both figures with SemiAnalysis InferenceX estimates for other chips. See [[2026-12-01-deepseek-v4-1-flash-revenue-per-accelerator-hour-inferencex-vs-deepseek]].
	- **Peak-hour pricing and load**: the window was 16:00–18:00 Beijing time, but revenue is calculated at off-peak prices. Peak prices aren't given.
	- **Fleet mix**: how much of DeepSeek's V4.1 Flash traffic runs on Ascend vs. the rival.
