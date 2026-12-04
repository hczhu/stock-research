tags:: [[$AMZN]], [[AWS]], [[Trainium]], [[Trainium3]], [[Annapurna]], [[$NVDA]], [[Vera-Rubin]], [[GB300]], [[$AMD]], [[MI355X]], [[$GOOGL]], [[TPU]], [[InferenceX]], [[SemiAnalysis]], [[inference]], [[TCO]], [[Anthropic]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-04
file-updated-at:: 2026-12-04

- ## SemiAnalysis: Trainium3 beats every accelerator except Nvidia's Vera Rubin on tokens per dollar for agentic inference
	- **Source**: SemiAnalysis, "AWS Challenger: Trainium3 Inference and Microarchitecture Deep Dive," November 27, 2026 (paid, 59-page PDF), plus three of its InferenceX charts (user-provided).
		- **Benchmark**: **GLM-5.2/5.3** (744B parameters), on **AgentX**, which replays real coding-agent sessions.
		- **Costs**: "Owning at Large Hyperscaler Volume," from SemiAnalysis's July 2026 pricing surveys and AI Cloud TCO model.
		- **Readings**: chart values are memo estimates read from the curves, about ±5%.
	- **Thesis (SemiAnalysis)**: **Trainium3 (PDS rack, vLLM) delivers better tokens per dollar of total cost of ownership (TCO) than every accelerator except Nvidia's Vera Rubin, across the whole interactivity range.** It beats GB300 NVL72, AMD's MI355X and Google's TPU7x.
	- **Vera Rubin is still the best**: its curve sits above everything else on cost efficiency, and it is the only system that reaches very high interactivity (~1,050 tokens per second per user). A reader comment on the report asks why the headline isn't that Vera Rubin "beats all the other chips, including Trainium, on Tokens per \$ by a wide mile."

- ## What Trainium is, and how Trainium3 differs
	- **What it is**: Trainium is AWS's in-house AI accelerator, designed by its **Annapurna Labs** unit. It is used for both training and inference; Inferentia is the older inference-only line.
		- **Who uses it**: Anthropic is the anchor customer, with Project Rainier's ~500K+ Trainium2 chips and up to 5 GW of Trainium capacity. OpenAI has about 2 GW of Trainium3/4 commitments ([[Amazon-AMZN-thesis]]).
		- **Bedrock**: Trainium powers most of Amazon Bedrock's token usage.
		- **External sales**: AWS now sells Trainium to outside customers as a complete data center AI solution ([[2026-12-02-x-post-aws-trainium-full-stack-ai-solution]]).
	- **Design philosophy (SemiAnalysis)**: Nvidia GPUs began as graphics chips, and each generation "bolted on" AI hardware (Tensor Cores, then TMA, then Tensor Memory). Trainium was **built from the ground up for machine learning**, with tiles as a basic unit.
		- **Software was the weak point**: in the past that design made software "a humongous challenge, but now no longer." Trainium3 now runs the open-source **vLLM** serving stack.
		- **Profiling tools**: SemiAnalysis calls Trainium's profiler "by far the industry leader." Anthropic's head of performance has said performance analysis is "way better" on Trainium than on Nvidia GPUs.
	- **Generation differences** (SemiAnalysis microbenchmarks plus repo background):
		- | Feature | Trainium2 (NeuronCore-v3) | Trainium3 (NeuronCore-v4) |
		  | --- | --- | --- |
		  | Low-precision math | **FP8** through a "double row" mode (2× BF16 throughput in theory). It reaches 2× only for larger matrix shapes and power-throttles more often | **Microscaling formats MXFP4 and MXFP8** (a new instruction). Quad-MXFP8 gives up to **4× BF16 throughput** for larger shapes. Unlike Nvidia and AMD, the quantization step is left to the software |
		  | Utilization | | New **row tiling mode** runs several smaller matrix multiplications at once on the same compute array (near 2–4× for N ≥ 128) |
		  | Other compute | Data-movement engines that generate DMA descriptors in hardware (first in this generation) | More engines can compute activation functions, not just the scalar engine |
		  | Memory per chip | | **144 GB HBM3e at 4.9 TB/s**; 8 NeuronCores per chip, each pair sharing one HBM stack |
		  | Scale | Project Rainier (Indiana), ~500K+ chips | 16-chip nodes; **NL32x2 Switched** racks (32 chips per rack). Gen2 switch trays put every chip in a rack one switch hop away. An UltraServer reaches 144 chips and 362 MXFP8 PFLOPS ([[2026-05-21-toms-hardware-custom-ai-asic-state-of-play]]) |
		- **Power limits**: the chip boosts to **2.4 GHz**. With all cores busy, BF16 runs near full speed, FP8 and MXFP4 at about 90% of peak, and **MXFP8 at only 68.6%** because of power throttling.
		- **Memory bandwidth**: AWS's data-movement engines reach peak memory bandwidth even on small transfers, which SemiAnalysis says isn't possible on Nvidia GPUs.

- ## Key data points from the charts
	- **Cost per chip-hour** (owning at large hyperscaler volume):
		- | | Vera Rubin (VR200) | GB300 | MI355X | H200 | MI325X | TPU7x | **Trainium3** |
		  | --- | --- | --- | --- | --- | --- | --- | --- |
		  | \$/chip/hr | **\$3.61** | \$2.31 | \$1.50 | \$1.22 | \$1.10 | \$1.03 | **\$0.83** |
	- **Tokens per \$1 TCO vs. P90 interactivity** (tokens per second per user), the first chart:
		- | System | Peak tokens per \$1 | At ~135 tok/s/user | At ~250 tok/s/user | Highest interactivity reached |
		  | --- | --- | --- | --- | --- |
		  | **Vera Rubin NVL72 FP4** (Dynamo TRT-LLM) | **~149M** (at ~205 tok/s/user) | (curve starts at ~205) | **~115M** | **~1,050** |
		  | **Trainium3 PDS FP4** (vLLM) | **~134M** (at ~90) | **~100M** | ~38M | ~480 |
		  | MI355X FP4 (Mooncake ATOMesh) | ~101M (at ~38) | ~30M | | ~185 |
		  | GB300 NVL72 FP4 (Dynamo SGLang) | ~99M (at ~90) | ~44M | ~14M | ~345 |
		  | TPU7x FP8 (vLLM) | ~62M (at ~20) | ~20M | ~13M | ~310 |
		  | H200 FP8 / MI325X FP8 | ~5M or less | | | |
	- **Tokens per \$1 vs. P90 end-to-end latency** (the second chart):
		- **Vera Rubin**: ~149M at only ~17 seconds, with the lowest latency of all at ~7 seconds.
		- **Trainium3**: ~106M at ~27 seconds and ~134M at ~42 seconds.
		- **GB300**: ~99M at ~33 seconds.
		- **Others**: MI355X ~101M at ~54 seconds; TPU7x ~62M at ~75 seconds.
		- SemiAnalysis calls Trainium3 "very competitive" on end-to-end latency.
	- **Tokens per \$1 vs. P90 time to first token (TTFT)** (the third chart, Trainium3 vs. GB300):
		- **Below ~7 seconds**: **GB300 delivers more tokens per dollar**, for example ~69M at ~4 seconds vs. ~40M at ~4.5 seconds for Trainium3.
		- **Above ~7 seconds**: Trainium3 overtakes, reaching ~106M at ~7.5 seconds and ~134M at ~8.5 seconds.
		- SemiAnalysis names TTFT as the area with "room for improvement."
	- **Why the pattern** (SemiAnalysis):
		- | Metric | Trainium3 | GB300 (Blackwell Ultra) | Trainium3 as % of GB300 |
		  | --- | --- | --- | --- |
		  | FP4 compute | 2,517 TFLOPS | 15,000 TFLOPS | **17%** |
		  | HBM bandwidth per chip | 4.9 TB/s | 8.0 TB/s | **61%** |
		  | HBM capacity per chip | 144 GB | 288 GB | **50%** |
		  | TCO | | | **~30%** (36% on the \$/chip/hr above) |
		- **Prefill**: TTFT is set mainly by prefill, which is compute-bound, where Trainium3 has only 17% of the FLOPS. Trainium also relies on **pipelined prefill**, which favors throughput over latency.
		- **Decode**: decode is memory-bandwidth-bound, where Trainium3 has 61% of the bandwidth at about 30% of the cost. That makes it strong on tokens per dollar.
		- **HBM capacity**: half the capacity of GB300 is enough. That fits SemiAnalysis's "Short King" view that extra HBM must pay for itself in throughput ([[2026-09-14-semianalysis-four-high-hbm-rubin-ultra-capacity-cut]]).
	- **Profit margin at 135 tok/s/user** (a typical OpenRouter speed), using Z.ai's list price, 60% fleet utilization and 3-year rental prices: **Trainium3 73.5%**, against **53%** for runner-up GB300.

- ## Memo calculations
	- **Vera Rubin's lead**:
		- **At peak efficiency**: about **11% more tokens per dollar** than Trainium3 (~149M vs. ~134M).
		- **At ~250 tok/s/user**: about **3×** Trainium3 (~115M vs. ~38M).
		- **Above ~480 tok/s/user**: Vera Rubin is the only option.
	- **Per chip, not per dollar**: multiplying peak tokens per dollar by cost per chip-hour gives each chip's output at its most cost-efficient setting.
		- | System | Peak tokens per chip-hour |
		  | --- | --- |
		  | **Vera Rubin** | **~538M** |
		  | GB300 | ~229M |
		  | MI355X | ~152M |
		  | Trainium3 | ~111M |
		  | TPU7x | ~64M |
		- **What it shows**: Trainium3 wins on **cost**, at about 23% of a Vera Rubin chip-hour, not on raw performance. A Vera Rubin chip produces about **4.8×** as many tokens.
	- **Versus GB300 at ~135 tok/s/user**: Trainium3 gives about **2.3×** the tokens per dollar (~100M vs. ~44M).

- ## Memo's reading
	- **Nvidia still leads at the top**: Vera Rubin has the best tokens per dollar at every interactivity level it covers. It is the only system for very fast, interactive serving, and it does far more per chip. Trainium3's win is against Nvidia's **previous** generation (GB300) and against AMD and Google's TPU7x, not against Rubin.
	- **Trainium3's position**: a low-cost, bandwidth-heavy decode engine, best for throughput-oriented, cost-sensitive agentic inference at moderate speed (~100–250 tok/s/user). Its weaker compute shows up in time to first token. Ultra-low-latency serving stays with Nvidia.
	- **For Amazon**: the result backs the case for AWS's custom silicon in [[Amazon-AMZN-thesis]]. Trainium2/3 are largely sold out, the chip business runs at \$20B+, and Trainium3 is "nearly fully subscribed." It also helps explain why Anthropic routes workloads by price and performance across four chip families ([[2026-10-26-anthropic-s1-notes]]).
		- **Contrast with earlier doubts**: as recently as 2023 the Amazon thesis recorded skepticism that Trainium was "not competitive even after heavy discounting."
	- **The cost lead comes from supply chain and design**: SemiAnalysis says it isn't only Amazon's low-cost supply chain but also microarchitecture choices, such as reaching peak memory bandwidth on small transfers.
	- **Related**:
		- AMD MI355X on Kimi K3: [[2026-11-29-semianalysis-amd-mi355x-kimi-k3-agentic-revenue-per-gw]].
		- TPU economics: [[2026-09-07-semianalysis-tpuv7-inference-externalization]].
		- Trainium software stack: [[2026-11-18-trainium-tpu-native-pytorch-backends-privateuse1]].
