tags:: [[SemiAnalysis]], [[$AMZN]], [[AWS]], [[Trainium]], [[Trainium3SR]], [[Trainium3]], [[Trainium4]], [[HBM]], [[HBM4]], [[KV-cache]], [[vLLM]], [[SGLang]], [[$NVDA]], [[Groq]], [[Cerebras]], [[$CBRS]], [[SRAM]], [[DRAM]], [[decode]], [[inference]], [[ASIC]], [[semiconductor]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-23
file-updated-at:: 2026-12-23

- ## SemiAnalysis: SRAM decode accelerators compared, Trainium3SR vs. Groq 3 LPX vs. Cerebras CS-4
	- **Source**: SemiAnalysis, "The Everything Store Now Sells Annapurna Silicon" (AWS re:Invent 2026 wrap, "Amazon Enters the Low Latency Arena with Trainium3SR"), emailed 2026-12-04. Table "SRAM Decode Accelerators: Trainium3SR vs Groq 3 LPX vs Cerebras CS-4", citing Amazon, Nvidia, Cerebras and SemiAnalysis (user-provided screenshot).
	- **One-liner**: all three drop HBM and serve decode from on-chip SRAM. **Trainium3SR** pairs the most SRAM per rack (512 GB) with **32–64 TB of DDR5**, giving **~13–26×** Groq's DRAM per FP4 PFLOP. Cerebras has no off-chip DRAM, and Groq sits in between.
	- **Groq is now an Nvidia product**: the LP30 / LPX column lists Nvidia as the vendor.

- ## Specs (SemiAnalysis table plus memo-derived rows)
	- (est.) = SemiAnalysis estimate (marked with an asterisk in the source).
	- | Spec | Trainium3SR (Amazon) | Groq 3 LP30 / LPX (Nvidia) | WSE-3 Turbo / CS-4 (Cerebras) |
	  | --- | --- | --- | --- |
	  | **Chip** | | | |
	  | Process node | TSMC N5 | Samsung SF4 | TSMC N5 |
	  | Package | 4-die MCM | Monolithic die | Wafer-scale |
	  | SRAM capacity | 4 GB | 0.5 GB | 44 GB |
	  | SRAM bandwidth | >400 TB/s (est.) | 150 TB/s | 43.2 PB/s |
	  | Compute | ~1 PFLOPS FP4 | 1.2 PFLOPS FP8 | 30.3 PFLOPS FP16 |
	  | HBM | None | None | None |
	  | Execution model | Semaphore-based | Statically scheduled | Dataflow |
	  | **Rack** | | | |
	  | Chips per rack | 128 (16 sleds) | 256 (32 trays) | 3 wafers |
	  | SRAM per rack | **512 GB** | 128 GB | 132 GB |
	  | SRAM bandwidth per rack | >50 PB/s (est.) | 40 PB/s | **129.6 PB/s** |
	  | Compute per rack (as stated) | ~130 PFLOPS FP4 (est.) | 315 PFLOPS FP8 | 91 PFLOPS FP16 |
	  | DRAM per sled / tray | 2–4 TB DDR5 (est.) | Up to 256 GB per FPGA | None |
	  | System DRAM per rack | **32–64 TB DDR5 (est.)** | ~12 TB DDR5 | None |
	  | Scale-up | NeuronLink v3: sled mesh plus switch trays | Groq C2C, 640 TB/s | Wafer-to-wafer, 2 µs |
	  | Scale-out | 1.6T EFA per sled | Spectrum-X | 2.4 Tbit/s per wafer |
	  | Racks for 1T params (FP4) | **2 (est.)** | 5 (est.) | 5 (est.) |
	  | Cooling | **Air** | Liquid | Liquid |
	  | *Derived:* compute per rack, FP4-equivalent | ~130 PFLOPS | ~630 PFLOPS | ~364 PFLOPS |
	  | *Derived:* **DRAM GB per PFLOP FP4** | **~246–492** | **~19** | **0** |
	- **How the derived rows are computed**:
		- **FP4-equivalent compute** assumes throughput doubles with each halving of precision: FP8 × 2 for Groq, FP16 × 4 for Cerebras. Trainium3SR is already quoted in FP4.
		- **DRAM GB per PFLOP FP4** = system DRAM per rack (1 TB = 1,000 GB) ÷ FP4-equivalent compute per rack. Trainium3SR: 32,000–64,000 GB ÷ 130. Groq: 12,000 GB ÷ 630.
		- **If Groq 3 runs no faster at FP4 than at FP8**, its ratio is ~38 GB per PFLOP, so Trainium3SR's lead narrows to ~6–13×. Cerebras stays at 0 whatever the precision.
	- **Per chip vs. per rack**: Trainium3SR has 8× Groq's SRAM per chip (4 GB vs. 0.5 GB) and half as many chips per rack, so it has 4× the SRAM per rack. Cerebras's 3 wafers hold about a quarter of Trainium3SR's SRAM per rack (132 GB vs. 512 GB), but deliver **~2.6×** its SRAM bandwidth (129.6 vs. >50 PB/s).
	- **Racks for 1T params**: 1T parameters at FP4 is ~500 GB of weights. Trainium3SR's 512 GB per rack holds them in roughly one rack, and SemiAnalysis estimates 2 racks for the full model. Groq and Cerebras need 5.
	- **Related**:
		- Trainium3 (HBM) inference economics: [[2026-12-04-semianalysis-trainium3-inference-perf-tco-vs-vera-rubin-gb300]].
		- Trainium3SR at re:Invent: [[2026-12-21-the-circuit-aws-reinvent-enterprise-inference-neoclouds]].
		- SRAM–HBM capacity gap: [[2026-12-17-asianometry-sram-hbm-gap-memory-hierarchy]].

- ## Trainium4 vs. Trainium3: compute grows 10×, HBM capacity only 2×
	- **Source**: SemiAnalysis table "Amazon Trainium4 vs Trainium3 Chip Specs", citing Amazon and SemiAnalysis (user-provided screenshot). Likely from the same re:Invent wrap article, whose subtitle covers Trainium4; not confirmed.
	- | Spec (per chip) | Trainium3 | Trainium4 | Trainium4 vs. Trainium3 |
	  | --- | --- | --- | --- |
	  | Dense FP4 compute | 2.52 PFLOPS | ~25 PFLOPS | 10× |
	  | FP4 FLOPs per byte of HBM bandwidth | ~514 | ~1,120 | 2.2× |
	  | HBM generation | HBM3E | HBM4 | — |
	  | HBM stacks | 4 × 12-hi | 8 × 12-hi | 2× |
	  | HBM capacity | 144 GB | 288 GB | 2× |
	  | HBM pin speed | ~9.6 Gbps | 11 Gbps | 1.15× |
	  | Interface per stack | 1,024-bit | 2,048-bit | 2× |
	  | Bandwidth per stack | ~1.2 TB/s | ~2.8 TB/s | 2.3× |
	  | HBM bandwidth | 4.9 TB/s | ~22.5 TB/s | 4.6× |
	  | *Derived:* **HBM GB per PFLOP FP4** | **~57** | **~11.5** | **0.2× (5× less)** |
	- **Derived row**: HBM capacity ÷ dense FP4 compute (144 ÷ 2.52; 288 ÷ 25).
	- **The source's figures are internally consistent**: per-stack bandwidth = interface width × pin speed (2,048 × 11 Gbps ≈ 2.8 TB/s), and FLOPs per byte = compute ÷ HBM bandwidth (25 PFLOPS ÷ 22.5 TB/s ≈ 1,110).
	- **Memory per PFLOP FP4 across Amazon's three chips**, using the first table for Trainium3SR (8 chips per sled, so 2–4 TB of DDR5 ≈ 250–500 GB per chip):
		- | Chip | Fast memory per PFLOP FP4 | Capacity tier per PFLOP FP4 |
		  | --- | --- | --- |
		  | Trainium3 | ~57 GB HBM3E | (HBM is the capacity tier) |
		  | Trainium4 | ~11.5 GB HBM4 | (HBM is the capacity tier) |
		  | Trainium3SR | ~4 GB SRAM | ~246–492 GB DDR5 |

- ## KV-cache offload from HBM to CPU DRAM is already standard in inference serving stacks
	- **Two different flows**:
		- **Prefill → decode handoff**: a request's KV normally goes **straight from HBM to HBM** over RDMA or NVLink, not through a DRAM pool. Examples: [DistServe](https://arxiv.org/abs/2401.09670) (OSDI '24), [Splitwise](https://arxiv.org/abs/2311.18677) (ISCA '24), and NIXL in vLLM's split prefill/decode setup.
		- **Offload for reuse** (multi-turn chats, agents, shared prompt prefixes): KV is copied from HBM to **CPU DRAM**, then SSD. This is supported in every major open-source serving stack.
	- | System | DRAM role | Reported result |
	  | --- | --- | --- |
	  | **Mooncake** (Moonshot AI / Kimi), [FAST '25 best paper](https://www.usenix.org/conference/fast25/presentation/qin) | Pools the GPU cluster's idle CPU, **DRAM**, SSD and network into a shared KV store | Kimi serves **115% / 107% more requests** on A800 / H800 clusters in production |
	  | **vLLM OffloadingConnector** (native since v0.11), [vLLM blog](https://vllm.ai/blog/kv-offloading-connector) | Background GPU → **CPU DRAM** offload | Time to first token **2–22× lower** on CPU hits; throughput **up to 9×** |
	  | **SGLang HiCache**, [LMSYS blog](https://lmsys.org/blog/2025-09-10-sglang-hicache) | KV tracked across GPU and **host memory**, with Mooncake, 3FS or file storage behind it | (none quoted) |
	  | **NVIDIA Dynamo KV Block Manager**, [docs](https://docs.nvidia.com/dynamo/latest/architecture/kv_cache_manager.html) | Tiers: GPU HBM → **CPU memory within and across nodes** → SSD → remote storage | (none quoted) |
	  | **CachedAttention**, [USENIX ATC '24](https://www.usenix.org/conference/atc24/presentation/gao-bin-cost) | Inactive conversations' KV kept in host memory and disk | Up to **70% lower inference cost** |
	- **Adoption**: usually opt-in rather than on by default. Kimi's production use is the documented large-scale deployment. How widely other providers run it isn't public.
	- **Relevance**: a second source of server-DRAM demand in inference. It applies to ordinary HBM GPU clusters, so it doesn't depend on SRAM decode racks gaining volume.

- ## The investor's take: in decode-specialized racks, server DRAM replaces HBM as the capacity tier
	- **View**: in Amazon's decode-specialized **Trainium3SR**, DDR5 replaces HBM as the capacity tier, at ~250–500 GB per FP4 PFLOP vs. ~57 → 11.5 GB of HBM per PFLOP on Trainium3 → Trainium4. **If SRAM decode racks gain volume, server DRAM gains bit share in inference.**
	- **Not universal**: Groq 3 LPX has ~19 GB of DRAM per PFLOP and Cerebras CS-4 has none.
