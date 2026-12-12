tags:: [[DRAM]], [[NAND]], [[HBM]], [[hyperscalers]], [[capex]], [[pricing]], [[LTA]], [[TrendForce]], [[semiconductor]], [[$MU]], [[$005930.KS]], [[$000660.KS]], [[$SNDK]], [[$NVDA]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-18
file-updated-at:: 2026-11-18

- ## TrendForce: Memory to Take 68% of Major CSP CapEx in 2027
	- **Source**: TrendForce press release, "Memory Prices Soar; DRAM and NAND Flash to Account for 68% of Major CSP CapEx in 2027," 25 August 2026 (user-provided PDF of the press-center page). Covers the world's nine major CSPs; individual CSPs are not named.
	- **Thesis**: In TrendForce's model, memory price inflation, not bit volume, drives most of the 2026–2027 rise in CSP capex. Spending on everything else stops growing in 2027. Memory suppliers capture most of the incremental AI dollar. The same arithmetic also shows the pressure building on CSPs to raise budgets again or cut memory content per system.
- ## CSP CapEx and Memory's Share
- | Year | Nine-CSP capex | YoY | Memory (DRAM + NAND) share | Implied memory spend | Implied non-memory spend |
  |---|---|---|---|---|---|
  | 2024 | \$272B | — | not stated | — | — |
  | 2025 | \$466B | +71% | not stated | — | — |
  | 2026E | \$922B | +98% | 47% | ≈\$433B | ≈\$489B |
  | 2027F | \$1,383B | +50% | 68% | ≈\$940B | ≈\$443B |
	- The implied-spend columns are my arithmetic (capex × share), not TrendForce figures. On these numbers, memory spend rises ≈117% in 2027 while non-memory spend (GPUs/ASICs ex-memory, CPUs, networking, buildings, power) **falls ≈9%**. Memory supplies more than 100% of the 2027 capex increase.
	- **Scope check against Counterpoint**: Counterpoint's June 2026 forecast puts the *entire* 2027 server-memory market at ≈\$867B (see [[2026-06-23-counterpoint-global-memory-market-2025-2027]]). The nine CSPs alone are said to spend ≈\$940B. TrendForce's "memory share" likely counts memory at system-purchase value, including HBM embedded in accelerators and SSD/module markups, so it is not directly comparable to memory-vendor revenue. Treat 68% as directional rather than a revenue forecast.
- ## Contract Price Path
- | Product | Period | Contract price change |
  |---|---|---|
  | Server DRAM | 2H25 cumulative | +64% |
  | Server DRAM | 2026 cumulative (E) | ≈+270% |
  | Server DDR5 | 1Q26 / 2Q26 / 3Q26E / 4Q26F (QoQ) | +93–98% / +53–58% / +13–18% / +3–8% |
  | LPDDR5X (server) | 1H26 / 2H26F (HoH) | +30–40% / +100–150% |
  | Enterprise SSD | 2H25 / 2026 cumulative (E) | ≈+35% / ≈+235% |
  | HBM | 2026F (YoY) / 2027 | mostly flat / +70–140% |
	- **Server DDR5 is decelerating sharply.** Quarterly increases fall from ~95% to ~5% across 2026. The QoQ midpoints compound to ≈+270%, matching the annual figure, so nearly all of 2026's gain is already in the 1H26 base. The 2027 tailwind shifts to HBM, which renews under annual contracts, plus LPDDR5X.
	- **LTA price ceilings**: some long-term agreements signed from 2Q26 onward include price caps that could limit further increases. TrendForce still expects contract prices to stay "broadly elevated" in 2027. Read with [[2026-09-04-dram-feed-cxmt-share-break-and-lta-floor-arithmetic]] on LTA floors.
- ## Bit Supply and Allocation
	- **HBM + RDIMM = 51% of 2026 DRAM bit supply.** Suppliers are steering scarce capacity to server products, which keeps consumer DRAM tight. That is consistent with [[2026-11-13-memory-shortage-pc-pricing-demand-and-inventory]].
	- **2027 server DRAM + HBM bit supply +27%.** The growth is back-half weighted, from process migrations and new fabs ramping in 2H27. Combined with +70–140% HBM pricing, price remains the larger driver of 2027 memory spend.
- ## TrendForce's Two Implications
	- **Price pass-through up the stack**: higher memory costs give NVIDIA and server OEMs justification to raise system prices. CSPs would then need still more capex to hold accelerator unit targets. This is supportive of [[$NVDA]] pricing power, but it also means a fixed capex budget buys fewer accelerators.
	- **Demand-side optimization**: CSPs may cut memory capacity per system instead. Options include leaner RDIMM configurations, less HBM per future AI chip, and ASICs with the model architecture hardwired into silicon. This is the main mechanism by which a 68% share could cap memory volume growth: a 68% bill-of-materials share invites engineering away from memory.
