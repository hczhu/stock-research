tags:: [[data-center]], [[ai-compute-demand]], [[Fluidstack]], [[TeraWulf]], [[$WULF]], [[Aligned]], [[Anthropic]], [[$GOOGL]], [[Texas]], [[power]], [[natural-gas]], [[water]], [[liquid-cooling]], [[$XEL]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-29
file-updated-at:: 2026-11-29

- ## Abernathy, Texas: two AI campuses (~0.7 GW of IT load) beside an underused gas plant
	- **Source**: a first-hand site-visit post (user-provided text, November 2026; author not given). Project details are cross-checked against public announcements below; the gas plant figures could not be verified.
	- **Thesis**: two large AI data centers are being built in **Abernathy, Texas** (population about 2,900), north of Lubbock, in cotton farmland with almost no residential neighbors.
		- **Size**: a **168 MW Fluidstack campus** and a **524 MW Aligned campus**, about **692 MW** of IT load combined (memo calculation).
		- **Water**: both use **closed-loop liquid cooling**. The post estimates **10–20 million gallons of water a year** for both, compared with **450 million** for a single cheese factory in nearby Lubbock.
		- **Power**: next door is a **774 MW natural gas plant** being expanded to **nearly 1 GW**. Its capacity factor was only **17.7% in 2025**, so much of its capacity sat idle.
	- **The author's takeaway**: "It's one thing to read about gigawatts of compute on Twitter, another to see it being built in the middle of West Texas cotton fields."

- ## The two campuses
	- | Item | Fluidstack campus | Aligned campus |
	  | --- | --- | --- |
	  | Size in the post | **168 MW** | **524 MW** |
	  | Public announcement | 168 MW critical IT (**240 MW gross**) on a 120-acre campus. Joint venture of **TeraWulf and Fluidstack**, backed by **\$1.3B of Google lease support**. Delivery expected in **H2 2026** ([Cooley](https://www.cooley.com/news/coverage/2025/2025-10-28-fluidstack-announces-joint-venture-with-terawulf), [TeraWulf/Fluidstack financing](https://www.nasdaq.com/press-release/terawulf-and-fluidstack-announce-successful-pricing-project-financing-168-mw-hpc)) | **Project Caprock**: announced at **540 MW** on 313 acres in Hale County, just outside Abernathy. Six buildings and 1.65M sq ft; **Xcel Energy** named as a partner; first building 2027, expansions through 2032 ([Aligned](https://aligneddc.com/press-release/aligned-breaks-ground-on-project-caprock/), [Baxtel](https://baxtel.com/campus/aligned-abernathy-campus)) |
	  | Ownership changes | In July 2026, **TeraWulf agreed to sell its 50.1% stake** to an investor group led by Fluidstack, at a premium to its roughly \$450M investment ([TeraWulf release](https://www.barchart.com/story/news/3140182/terawulf-announces-anthropic-lease-at-justified-data-campus-and-sale-of-majority-interest-in-abernathy-joint-venture-to-fluidstack)) | Aligned itself agreed in 2025 to be acquired for about **\$40B** by a BlackRock GIP and MGX consortium ([[2026-07-13-wsj-data-center-builders-stake-sales]]) |
	  | Tenant | Originally Google's TPU-hosting model, with Fluidstack operating and Google backstopping the rent ([[2025-11-28-semianalysis-tpuv7-google-takes-a-swing-at-the-king]]). The final tenant isn't confirmed. **Fluidstack is Anthropic's named colocation partner** in the S-1 ([[2026-10-26-anthropic-s1-notes]], "Anthropic Direct") | Not disclosed |
	- **Size differences**: the post's 524 MW for Aligned is 16 MW below the announced 540 MW. The two may measure different things (IT vs. total load), or the plan may have changed.
	- **Delays**: SemiAnalysis flagged the TeraWulf flagship sites, including Abernathy for Fluidstack, as likely to slip past year-end 2026 ([[2026-06-18-semianalysis-datacenter-2026-not-canceled-rebuttal]]). The post describes both campuses as still under construction in late November 2026.

- ## Water (memo calculations)
	- | Measure | Low (10M gal/yr) | High (20M gal/yr) |
	  | --- | --- | --- |
	  | Per day, both campuses | About 27,000 gallons | About 55,000 gallons |
	  | Per MW of IT load per year | About 14,500 gallons | About 28,900 gallons |
	  | Share of the cheese factory's 450M gallons | **About 2%** | **About 4%** |
	- **Why it's low**: closed-loop liquid cooling recirculates coolant instead of evaporating water, as cooling towers do. Water is used mainly for the initial fill, top-ups and building needs. This matters in West Texas, which draws on the stressed Ogallala aquifer.
	- **Caveat**: the 10–20M gallon range is the post's estimate, not an operator disclosure. It may not include water used to generate the electricity.

- ## Power (memo calculations; plant figures from the post, unverified)
	- **Plant output in 2025**: 774 MW at a 17.7% capacity factor is about **1.2 TWh**, or about **137 MW on average**. About 82% of the plant's possible output went unused.
	- **Campus demand**: applying the Fluidstack campus's ratio of gross to IT load (240/168, about 1.43) to all 692 MW of IT load gives about **990 MW of gross load**. That roughly equals the plant's expanded **"nearly 1 GW"** size.
		- At an 80% load factor, the two campuses would use about **6.9 TWh a year**, nearly **6×** what the plant generated in 2025.
	- **What it means**: a gas plant that mostly ran at peak times (17.7% suggests it ran mainly in peak hours or as backup) becomes a candidate to supply steady, around-the-clock data center demand. Unused generation and transmission capacity, not land, is what attracts data centers to places like Abernathy.
	- **Not established**: the post doesn't say whether the plant supplies the campuses directly (behind the meter) or through the grid. It also doesn't name the plant's owner. Aligned names **Xcel Energy** as a partner on Project Caprock. Xcel's Southwestern Public Service subsidiary is a major utility in the Texas Panhandle and South Plains, but the post doesn't say who serves the site.
	- **Scale**: about 990 MW of gross load is roughly **470,000 GPUs** at the ~2.1 kW all-in per GPU used in [[2026-11-29-gigawatt-llm-inference-revenue-closed-frontier-models]] (memo calculation). On that memo's estimates, that is tens of billions of dollars of potential annual inference revenue.

- ## Memo's reading
	- **The site-selection formula**: cheap rural land, few neighbors to object, closed-loop cooling to defuse water concerns, and **existing power capacity that was barely used**. That recipe repeats across West Texas and the Plains. Power that already exists and is underused, rather than new generation, is the fastest route to gigawatt-scale AI capacity.
	- **Links to Anthropic's build-out**: Fluidstack develops and operates data centers for Anthropic under the S-1's "Anthropic Direct" model. Whether Abernathy ends up hosting Anthropic, Google TPUs or another tenant, it is the kind of facility behind the S-1's \$451.2B of leases not yet commenced. Related Anthropic capacity: [[2026-11-29-anthropic-compute-capacity-gigawatts]].
	- **Gas wins in the near term**: a gas plant expanding toward 1 GW next to about 1 GW of new data center load is the pattern behind gas-turbine and utility demand in AI-power forecasts.
