tags:: [[Asianometry]], [[hollow-core-fiber]], [[optics]], [[networking]], [[data-center]], [[latency]], [[$MSFT]], [[Azure]], [[Lumenisity]], [[$GLW]], [[Corning]], [[Heraeus]], [[$AMZN]], [[AWS]], [[Huawei]], [[YOFC]], [[Lightera]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-23
file-updated-at:: 2026-12-23

- ## Asianometry: hollow-core fiber moves from HFT links to data-center interconnect
	- **Source**: Asianometry (Jon Y), "Hollow Core: Breakthrough Optical Fiber", newsletter emailed 2026-11-29; [video](https://www.youtube.com/watch?v=g6mOO3D9Mkc). The memo covers the "Hollow Cores and the Data Center" and "Conclusion" sections, with background from earlier in the piece.
	- **One-liner**: light travels ~47% faster in an air core than in solid silica, so hollow-core fiber (HCF) cuts propagation delay by ~1/3. Cloud builders want it to **spread data centers farther apart under a fixed latency budget**. Microsoft has built an in-house supply chain. Cost, compatibility and long-term reliability are still open.
	- **First buyers were high-frequency traders** on short links (a few to tens of miles). Early suppliers: Furukawa's OFS (since merged into **Lightera**) and **Lumenisity**, a University of Southampton spinout.

- ## Why data centers want it: latency sets how far apart buildings can be
	- **AWS (Matt Rehder, VP Network Engineering, Feb 2026 interview)**: an availability zone is several data centers that customers treat as one facility, which needs latency **under roughly 0.5 ms**. HCF "lets us widen that radius" when land or power isn't available close enough. It is "significantly more expensive than traditional fiber", but worth it "if it enables expansion where we otherwise couldn't build".
	- **AI training**: tens of thousands of GPUs must exchange data quickly. HCF can link clusters **dozens of km apart** while staying inside the latency budget.
	- **Source's estimate**: on a latency-limited network, HCF extends reach by **~45%**, which roughly **doubles the area** that can be networked.
	- **Memo's check of the physics** (group index ~1.47 for standard single-mode fiber, ~1.0 for an air core):
		- | Metric | Solid-core (SMF) | Hollow-core | HCF vs. SMF |
		  | --- | --- | --- | --- |
		  | Speed of light in fiber | ~204,000 km/s | ~300,000 km/s | ~1.47× (+47%) |
		  | One-way delay per km | ~4.9 µs | ~3.3 µs | ~32% less |
		  | Fiber path in 0.5 ms, one-way | ~100 km | ~150 km | +47% |
		  | Fiber path in 0.5 ms, round trip | ~50 km | ~75 km | +47% |
		  | Area within a fixed radius | 1× | ~2.15× | +115% |
		- The fiber-path rows are ceilings: switching, transceivers and routes that are longer than the straight-line distance all eat into the 0.5 ms. The source's +45% reach and +100% area are slightly below the ideal +47% / +115%, which fits real HCF having an effective index a little above 1.
		- **Wording note**: the source says "30% boost in speed"; more precisely, latency drops ~30% and speed rises ~47%.

- ## Microsoft is building its own HCF supply chain
	- **Timeline**:
		- **Dec 2022**: acquired Lumenisity and built a factory for it. Loss then was **~2.5 dB/km**, far worse than solid-core fiber.
		- **Nov 2024 (Ignite)**: Satya Nadella said Azure will deploy **15,000+ km of HCF over two years**, i.e. by about late 2026.
		- **Sep 2025**: [Nature Photonics paper](https://eprints.soton.ac.uk/504565/) (Microsoft Azure Fiber and Southampton) on a double-nested antiresonant nodeless fiber (DNANF): **0.091 dB/km at 1,550 nm**, and **below 0.2 dB/km across 66 THz**. Microsoft [told Network World](https://www.tomshardware.com/tech-industry/hollow-core-fiber-research-smashes-optical-loss-record) that ~**1,200 km** was already carrying live cloud traffic.
		- **Sep 2025**: Microsoft [named Corning and Heraeus Covantics](https://www.fierce-network.com/broadband/microsoft-strikes-new-deal-corning-boost-its-hollow-core-fiber) as its first HCF manufacturing partners. Corning makes it in North Carolina; Heraeus in Europe and the US. Azure engineers transfer Microsoft's process IP and help with yields. No volumes or financial terms were disclosed.
	- **Loss compared** (dB/km; lower is better):
		- | Fiber | Loss | Loss over 100 km |
		  | --- | --- | --- |
		  | Solid-core silica, 1985 | ~0.154 | ~15.4 dB |
		  | Solid-core silica, best today | ~0.139–0.14 | ~14 dB |
		  | Lumenisity HCF at acquisition (2022) | ~2.5 | ~250 dB |
		  | Microsoft DNANF (2025), at 1,550 nm | **0.091** | ~9.1 dB |
		- Solid-core loss barely moved in ~40 years because Rayleigh scattering in glass sets a floor. An air core removes most of that floor. Microsoft's HCF improved **~27×** in about three years and now beats solid-core fiber by **~35%** at 1,550 nm.
		- **Caveat**: the 0.091 dB/km figure is a single reported value. The paper's two measurement methods disagree (cutback ~0.055–0.065 dB/km, OTDR ~0.11 dB/km).
	- **Progress against the 15,000 km target**: 1,200 km live in late 2025 is ~8% of it. No newer figure was found.
	- **Others**: **Huawei** is doing substantial HCF research, which the source links to its need to work around constraints. **YOFC and China Mobile** have run an [800G HCF test link over 20 km](https://developingtelecoms.com/telecom-technology/optical-fixed-networks/16859-yofc-and-china-mobile-debut-world-s-first-800g-hollow-core-fibre-transmission-network.html.md).

- ## Open problems the source lists
	- **Cost**: a 2024 bid for a mainland-China telecom project reportedly priced a 20 km reel of HCF at **~\$13.45/km vs. ~\$2.70/km** for solid-core fiber, ~5×. The memo could not find this bid; treat the figures as unverified.
	- **Inside the data center**, most links use multimode modules and fiber. HCF leaks badly at some wavelengths, so it doesn't fit there yet. Its near-term role is **between buildings and campuses**.
	- **Splicing** is hard. A bad splice adds loss and instability, and can let air and water vapor into the core.
	- **Long-term reliability**: water vapor can diffuse into the core, degrading performance and possibly causing chemical reactions.
	- **From other coverage**: HCF and solid-core infrastructure are not directly compatible. Operators lack field crews trained for HCF, and it tolerates less crushing and pulling than single-mode fiber. Standardization could take about five years.

- ## Related
	- Inference latency vs. bandwidth: [[2026-07-07-interconnect-first-inference-latency-over-bandwidth-lpddr]].
	- AI infrastructure, including optics: [[2026-07-16-dylan-patel-podcast-ai-infra-memory-cpu-optics-power]].
	- Another Asianometry memo: [[2026-12-17-asianometry-sram-hbm-gap-memory-hierarchy]].
