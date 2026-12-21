tags:: [[SRAM]], [[DRAM]], [[HBM]], [[HBM4]], [[HBF]], [[memory-hierarchy]], [[memory-wall]], [[advanced-packaging]], [[CoWoS]], [[gain-cell]], [[KV-cache]], [[decode]], [[TPU]], [[TPU-8i]], [[Groq]], [[$NVDA]], [[Trainium]], [[$AMZN]], [[Cerebras]], [[$CBRS]], [[d-Matrix]], [[Nagare-Labs]], [[$TSM]], [[TSMC]], [[$MU]], [[SK-hynix]], [[Samsung]], [[$GOOGL]], [[Asianometry]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-20
file-updated-at:: 2026-12-20

- ## Asianometry: the missing tier between SRAM and HBM. SRAM has stopped scaling, HBM keeps improving, and whoever fills the gap "is going to make a lot of money"
	- **Source**: Jon Y, Asianometry newsletter and video, "The Missing Piece Between SRAM and HBM," December 17, 2026. The investor supplied the text. Jon Y calls it "a few scattered thoughts," so it is an essay, not a research report.
	- **Thesis (Jon Y's)**: AI memory has a gap between **Tier 0, on-chip SRAM** (fastest, but tiny and no longer scaling) and **Tier 1, HBM** (big and getting better every generation). Chipmakers work around it with inference chips that are "mostly SRAM," but those chips are "fighting a losing battle" as models and KV caches grow. Something with **more capacity than SRAM and more bandwidth than HBM** is needed, the way flash SSDs filled the gap between DRAM and hard drives in the 2000s. The gap "will persist" until something emerges.
	- **The memory hierarchy, as Jon Y lays it out**:
		- **Tier 0**: SRAM, on the chip.
		- **Gap**: nothing today. This memo's subject.
		- **Tier 1**: HBM, stacked DRAM next to the chip.
		- **Tier 1.5**: High Bandwidth Flash (HBF), TSV-stacked flash with large capacity and good bandwidth. Its fate is "up in the air."
		- **Tier 2**: system DRAM.
	- Related:
		- [[2026-06-08-hbm-cost-scaling-dram-density-sram-limits]]: HBM cost, DRAM density slowdown and the limits of SRAM-only inference.
		- [[2026-07-03-sram-renewed-life-ai-memory-architecture]]: the case that SRAM is getting a second life in AI.
		- [[2026-05-30-cerebras-trainium-openai-sram-route-valuation]] and [[2026-05-21-hbm-perf-ratio-cerebras-vs-gpus]]: the SRAM route and Cerebras.
		- [[2026-05-31-gtc-2026-groq-heterogeneous-inference]]: Groq inside Nvidia's inference stack.
		- [[2026-07-06-carmack-nand-flash-vs-hbm-ai-inference-memory]]: flash as AI inference memory.
		- [[2026-11-20-kuo-google-cuts-2027-tpu-8i-shifts-to-8t]]: Google cutting 2027 TPU 8i shipments.
		- [[2026-09-14-asianometry-hot-chips-semicon-taiwan-2027-compute-glut]]: an earlier Asianometry memo.
		- [[DRAM-memory-ssd-index-thesis]] and [[TSMC-TSM-thesis]] (its appendix explains CoWoS).
- ## SRAM vs. DRAM vs. HBM
	- Figures are from the article unless marked *general background*, which is standard industry knowledge, not from the article.
	- | | **SRAM** (Tier 0) | **System DRAM** (Tier 2) | **HBM** (Tier 1) |
	  | --- | --- | --- | --- |
	  | **What it is** | Memory built into the chip itself, next to the logic | Separate memory chips on the circuit board (DIMMs) | DRAM dies stacked vertically and placed beside the processor inside the same package |
	  | **Bit cell** | 6 transistors forming a latch | 1 transistor and 1 capacitor (*general background*) | Same DRAM cell as system DRAM; the difference is the stacking and packaging |
	  | **Density** | TSMC N2: about **38.1 Mb/mm²**. A14: about **47 Mb/mm²** | 1b node (ramped 2022): **430–450 Mb/mm²**, about 10x SRAM | Same DRAM density, multiplied by stacking many dies |
	  | **Capacity per device** | Hundreds of MB per chip (Groq 3 LPX: **500 MB**). A whole Cerebras wafer: **44 GB** | Large and cheap per bit | HBM4: about **36 GB per stack** |
	  | **Bandwidth** | **5, 30, even 100+ TB/s** | Too low to feed a GPU. That is why HBM was invented | HBM4: about **2–3 TB/s per stack** |
	  | **Speed** | Read or written every clock cycle | Nanoseconds | Nanoseconds, with far more parallel lanes |
	  | **Energy** | Lowest: data doesn't leave the chip | High: data crosses the board | In between: data travels millimeters inside the package (*general background*) |
	  | **Manufacturing** | Made in the same logic process as the chip, in one pass | Separate DRAM fabs | DRAM fabs plus TSV stacking and advanced packaging (CoWoS) |
	  | **Heat** | Tolerates heat well | Heat raises refresh rate and lowers bandwidth | Same heat weakness, and worse when stacked on hot logic |
	  | **Scaling outlook** | "Dead as a doornail." N2 adds only ~10%; A14's ~24% gain is a one-time step | Slowing, but still far denser | Still improving each generation, though HBM4 didn't add capacity over HBM3e |
	  | **Main advantage** | Fastest, lowest-energy memory there is | Cheapest capacity | Best mix of capacity and bandwidth for GPUs and TPUs |
	  | **Main drawback** | Tiny capacity, costly die area, yield risk | Bandwidth | Bandwidth still an order of magnitude below SRAM; tall stacks; packaging cost |
	- **Yield**: just 32 Mb of SRAM is 33.5 million 6-transistor bitcells, enough to start worrying about yield.
	- **Die area**: SRAM eats chips. Nearly a third of Google's TPU v4 die was SRAM cache, and Intel's 2006 Itanium 2 "Montecito" was 92% SRAM by transistor count.
	- **Bragging rights**: foundries use SRAM density to show off a new node, because it is "the ultimate expression of manufacturing excellence."
- ## Why Packaging Is the Reason HBM Exists
	- **Jon Y's line**: "packaging is the very reason why we have HBM in the first place."
	- ^^**HBM uses the same DRAM cells as ordinary memory. What makes it HBM is the packaging: DRAM dies stacked with through-silicon vias (TSVs) and placed beside the processor on a silicon interposer. That packaging lets one stack connect through 1,024 (HBM3e) or 2,048 (HBM4) data wires, instead of the 64 a DDR5 memory channel gets on a circuit board.**^^
	- **The explanation** (*general background*, not from the article):
		- **Bandwidth = number of wires × speed per wire.** You can raise memory bandwidth either by running each wire faster or by adding wires.
		- **A circuit board limits the wires.** Ordinary DRAM sits on a board, centimeters from the processor. Board traces are coarse, so a DDR5 memory channel is only 64 bits wide (about 51 GB/s at 6.4 Gb/s per pin). Getting more bandwidth means running each pin faster, which costs power and signal integrity. GPU memory (GDDR) pushes per-pin speed hard for this reason.
		- **An interposer removes the limit.** A silicon interposer is a slab of silicon with wiring etched at chip-like fineness (the "wafer" layer in CoWoS). Its wires are tens of times finer than a board's, so thousands of them fit between the processor and the memory. HBM3e uses a **1,024-bit** interface per stack; HBM4 doubles it to **2,048 bits**. At about 8–10 Gb/s per pin, that is roughly **2–2.5 TB/s** per stack, in line with the article's 2–3 TB/s.
		- **Short wires save energy.** The memory sits millimeters from the processor, so each bit takes far less energy to move than across a board.
		- **TSVs give capacity in a small footprint.** Vertical wires drilled through each DRAM die let 8–16 dies stack into one cube, so a lot of capacity fits right next to the processor where the wide interface can reach it.
		- **Stack height adds capacity, not bandwidth.** A stack's peak bandwidth is its interface width times the speed per wire, the same for an 8-high or a 16-high stack. Extra dies share that interface and add only gigabytes. HBM4 doubled bandwidth by doubling the wires to 2,048, not by adding layers. TSVs matter for bandwidth only because they carry the wide interface down through every die; older wire-bonded stacks couldn't fit that many connections.
	- **Why it matters for investors** (*my framing*): HBM's bandwidth comes from packaging, not from the memory cell, which is why **CoWoS capacity** at TSMC has been the bottleneck for AI accelerators and why HBM makers' **TSV stacking yields** decide who wins. Jon Y's point is that packaging also has limits: stacking more dies adds distance, and putting DRAM on hot logic causes heat problems. So packaging alone may not fill the SRAM–HBM gap.
- ## The Lesson From Hard Drives: Gaps in the Hierarchy Create New Products
	- **The problem**: from 1995 to 2005, hard-drive capacity grew **10–50x** (enterprise drives from about 9 GB to 150 GB; consumer drives reached 500 GB), but rotation speeds only doubled. Random I/O per stored byte fell about **10x**.
		- **Jim Gray (2003)**: "We have an embarrassment of riches in that we're able to store more than we can access."
		- **RAM couldn't keep up either**: the median PC's storage-to-RAM ratio went from about **30:1** in 1992 (120 MB to 4 MB) to **100:1** in 1999 (13 GB to 128 MB), and was over 130:1 in 1998.
	- **The fix**: in the mid-2000s, flash SSDs became cheap enough to slot between DRAM and hard drives. By 2008, Sun was shipping SSDs in its systems. A 2009 test found random-access latency across 500 GB improved **40x**.
	- **The moral**: "we are looking for imbalances between the memory hierarchy tiers." Imbalances create bottlenecks, and then an opening for something new.
- ## Google's TPUs: Searching for the Right SRAM-to-HBM Balance
	- | TPU | HBM | On-chip SRAM | Note |
	  | --- | --- | --- | --- |
	  | **2017 TPU** | 16 GiB, about 700 GB/s | 32 MiB "scratchpad" | |
	  | **TPU v4 (2020)** | Newer HBM | **160 MiB** total, including a **128 MiB "CMEM"** cache | CMEM: 2 TB/s read and 1 TB/s write. It improved performance and seemed cheaper than doubling HBM bandwidth, but took nearly a third of the die |
	  | **Next generations** | Newer HBM each time | CMEM dropped; **128 MiB** total for several years | Gains came from better HBM instead |
	  | **TPU 8i (2026)** | | **3x** more SRAM (about 384 MiB, *my math*) | An inference-only chip. The SRAM holds the **KV cache** near the compute. Designer Norman Jouppi called it "mostly SRAM" |
	- **Jon Y's reading**: "HBM's bandwidth and capacity have gotten too good; and since SRAM does not scale, everyone starts designing these specialized inference chips that are mostly SRAM."
- ## The SRAM Accelerators
	- **Why they exist**: inference has two phases. **Prefill** is compute-bound and best run on GPUs. **Decode** is limited by memory bandwidth. "HBM is fast but SRAM is faster."
	- | Company | Chip | SRAM approach | Capacity |
	  | --- | --- | --- | --- |
	  | **Nvidia (Groq)** | Groq LPUs, "acquired" by Nvidia for about **\$20B** | LPUs are about **40–50% SRAM**. GPUs pass a vector back and forth with a rack of hundreds of LPUs | Groq 3 LPX: **500 MB** per chip. A 256-LPU system: about **128 GB**. Racks can scale to a thousand or more LPUs |
	  | **Amazon** | **Trainium3SR**, a decode-only accelerator, recently announced | Sounds similar to the Groq LPU. Jon Y guesses it is mostly SRAM | Not given |
	  | **Cerebras** | Wafer-scale chip; now public at about **\$30B** | Maximizes SRAM by using the whole wafer | **44 GB** per wafer. Four wafers held Llama 3.1-70B (about 140 GB) at Hot Chips 2024 |
- ## Why SRAM Accelerators Are "Fighting a Losing Battle"
	- **Sharding**: a model's weights must be split across many chips. That wastes bandwidth, and batching users together only helps so much.
	- **Cost**: adding another 3-nm SRAM wafer costs more than adding another HBM stack.
	- **Models keep growing**: leading open models are already about **2 TB** (Kimi K3.1 Pro), and KV caches get very large in long-running agentic jobs.
	- **Sid Sheth, d-Matrix founder**: d-Matrix's first product was an SRAM accelerator, but it didn't scale. "You can't out-game model growth just by packing more memory into one chip. Everyone needs external memory eventually."
	- **Scale of the problem** (*my math*, weights only, ignoring KV cache and redundancy):
		- | To hold a 2 TB model | Units needed |
		  | --- | --- |
		  | Groq 3 LPX chips (500 MB each) | about **4,000** |
		  | Cerebras wafers (44 GB each) | about **46** |
		  | HBM4 stacks (36 GB each) | about **56** |
	- **HBM's own trend** (*my math*): the time to read a full stack once is falling. The 2017 TPU's 16 GiB at 700 GB/s took about 25 ms; an HBM4 stack's 36 GB at 2–3 TB/s takes about 12–18 ms. Bandwidth is growing faster than capacity, which matches Jon Y's point that HBM's capacity-to-bandwidth ratio is declining.
- ## Technologies on the Horizon
	- | Option | How it works | Jon Y's view |
	  | --- | --- | --- |
	  | **Advanced packaging** (d-Matrix and others) | Stack DRAM, or something like it, on top of the SRAM chips | Limited. SRAM on SRAM adds distance, and soon "you might as well go to HBM." DRAM on logic overheats: heat raises refresh rates and cuts bandwidth |
	  | **Gain cells** | A two-transistor DRAM with **no capacitor**: charge is stored on the gate of one transistor | "A lot of potential." Silicon gain cells probably won't work commercially, so a new material is likely needed, which means an immature supply chain |
	  | **Nagare Labs** | A stackable gain-cell memory from Georgia Tech professors **Suman Datta** and **Shimeng Yu**, out of stealth in October 2026 | Aimed at exactly the SRAM–HBM niche. Details unknown |
	  | **High Bandwidth Flash (HBF)** | TSV-stacked flash for capacity | Sits lower, between HBM and system DRAM. Fate undecided |
	  | **Exotic options** | Ferroelectric SRAM, photonic SRAM, compute-in-memory SRAM | Too early to judge |
	- **Conclusion (Jon Y's)**: the gap "will persist," shaping how system architects and model makers design everything, "until something emerges, and if or when it finally does, that guy is going to make a lot of money."
- ## Read-Through (my framing)
	- **HBM isn't being displaced**: even the SRAM-heavy designers say they need external memory ("everyone needs external memory eventually"). The SRAM accelerators add to HBM demand rather than replacing it. That supports \$MU, SK hynix and Samsung, and the HBM case in [[DRAM-memory-ssd-index-thesis]].
	- **SRAM-heavy chips are good for TSMC**: SRAM stores about a tenth as many bits per area as DRAM, so chips that are 40–50% SRAM, or a whole wafer of it, use a lot of leading-edge wafer area per gigabyte. TSMC sells that area (*my inference*).
	- **Big players are covering both paths**: Nvidia bought Groq, Amazon added Trainium3SR and Google built the SRAM-heavy TPU 8i, while all of them keep using HBM. The prefill/decode split is pushing data centers toward mixed hardware rather than one winner.
	- **A data point on the TPU 8i**: Kuo reported that Google is cutting 2027 TPU 8i shipments by about 1M units and shifting toward the training-focused 8t ([[2026-11-20-kuo-google-cuts-2027-tpu-8i-shifts-to-8t]]). Kuo attributes it to compute priorities, not SRAM limits, so this shouldn't be read as proof of Jon Y's "losing battle" (*my inference*).
	- **Packaging remains the battleground**: HBM's bandwidth comes from packaging, and the first fixes for the gap (DRAM on logic) are packaging too. CoWoS-type capacity and hybrid bonding stay strategic, though Jon Y thinks packaging alone hits limits.
	- **Who could fill the gap**: startups (d-Matrix, Nagare Labs), memory makers with custom HBM base dies, or a new material. Nothing is close to commercial in the article. This is an option to watch, not something to invest in yet.
	- **What to watch**: gain-cell and 3D DRAM-on-logic announcements; SRAM capacity in new inference chips (Groq/Nvidia, Trainium3SR, TPU 8i successors); HBM capacity per stack in HBM4E and HBM5; HBF progress; and Cerebras's and Nvidia–Groq's results on very large models.
	- **Caveats**: Jon Y's own "scattered thoughts." The Trainium3SR SRAM content is a guess. The Groq price and Cerebras valuation are given in passing.
