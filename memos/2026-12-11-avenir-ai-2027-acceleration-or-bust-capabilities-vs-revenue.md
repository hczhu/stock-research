tags:: [[Avenir]], [[AI]], [[ai-compute-demand]], [[Anthropic]], [[$ANT]], [[OpenAI]], [[AI-capex]], [[$NVDA]], [[Vera-Rubin]], [[METR]], [[cybersecurity]], [[forward-deployed-engineers]], [[$PLTR]], [[generative-video]], [[R&D]], [[revenue-run-rate]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-11
file-updated-at:: 2026-12-11

- ## Avenir, "AI 2027: Acceleration or bust?": capabilities and compute are exploding, but frontier-lab net new revenue isn't keeping up
	- **Source**: Avenir (Jared Sleeper, Sophie Starck), "AI 2027: Acceleration or bust?," 15-slide deck, about December 2026 (user-provided PDF). Revenue figures are **Avenir estimates**, not company actuals. Earlier Avenir decks are in [[2026-04-08-avenir-future-of-saas-2026-01]] and [[2026-03-28-avenir-future-of-saas-chart-data]].
	- **Thesis (Avenir)**: AI has a new paradox.
		- **Capabilities**: improving exponentially. Task length is now doubling every **1.7 months**.
		- **Compute**: so is token production capacity, at about **4.4×** by end-2027.
		- **Revenue**: Anthropic and OpenAI's combined **monthly net new revenue run-rate (NNRRR)** is **38% below its April 2026 peak**.
		- **The gap**: matching the capability and compute trend would take about **\$200B of extra frontier-lab revenue run-rate in 2027** above the current trend. Avenir names four demand sources worth **\$300B+**, none of which has yet shown up in lab revenue. "Whether they do will define AI investing in 2027."
	- **The "Rorschach chart"**: is capability a **leading indicator** of revenue (the "SF view"), or does flat net new revenue "tell us something" (the "NY view")?

- ## The paradox in data
	- **Capabilities** (METR measured, plus estimates from Anthropic's internal index): the length of coding and ML tasks models complete with 80% success.
		- **Doubling time**: every **3.3 months** before, every **1.7 months since Opus 4.5**.
		- **Measured**: **Claude Mythos Preview** at **3.1 hours**.
		- **Estimated**: "Model 4" at **~38 hours**, from Anthropic's internal index.
		- **Growth**: about **12× since April 2026**.
	- **Revenue: Anthropic + OpenAI combined monthly NNRRR (Avenir estimates, \$B)**:
		- | Month | NNRRR | Month | NNRRR |
		  | --- | --- | --- | --- |
		  | Jun '25 | 3.1 | Mar '26 | 14.6 |
		  | Jul '25 | 1.7 | **Apr '26** | **16.2** (peak) |
		  | Aug '25 | 2.5 | May '26 | 5.3 |
		  | Sep '25 | 2.5 | Jun '26 | 7.0 |
		  | Oct '25 | 2.1 | Jul '26 | 11.2 |
		  | Nov '25 | 3.4 | Aug '26 | 9.6 |
		  | Dec '25 | 0.7 | Sep '26 | 12.1 |
		  | Jan '26 | 6.7 | Oct '26 | 12.0 |
		  | Feb '26 | 10.0 | **Nov '26** | **10.0** (**−38%** vs. April) |
		- **Combined run rate**: about **\$144B today**.
		- **Caveat**: Avenir says October and November carry an error bar, but "not enough to change the trend."

- ## Compute keeps growing
	- **Hyperscaler capex (Avenir estimates)**: **\$261B** (2024) → **\$448B** (2025) → **\$870B** (2026E) → **\$1.3T** (2027E).
	- **Efficiency per megawatt**: on DeepSeek-v4-Pro (1.6T), **Vera Rubin NVL72** produces **2× to 30×** the tokens per second per MW of **GB300 NVL72**, depending on interactivity (NVIDIA chart, redrawn). SemiAnalysis measured **2.1× to 7.2×**.
	- **Token production capacity**: Avenir's index of cumulative capex × tokens per dollar reaches **~4.4× by Q4 2027** (Q4 2026 = 1.0×).
		- **Assumptions**: Hopper 1×, Blackwell 10×, Vera Rubin 50×. Rubin's share of new capacity rises from 10% to 80%. Bernstein expects Rubin to be ~60% of 2027 racks.
	- **The revenue needed**:
		- | Path | Combined run rate, Dec '27 | Monthly addition |
		  | --- | --- | --- |
		  | Today | ~\$144B | |
		  | **Current trend** | **\$292B** | +\$11B a month |
		  | **Matching capabilities and compute** | **\$492B** | +\$27B a month |
		  | **Gap** | **~\$200B** | "28 Databricks' worth" |

- ## Four demand sources (Avenir)
	- | Theme | What it is | "ChatGPT moment" | Key evidence | Potential 2027 incremental run rate |
	  | --- | --- | --- | --- | --- |
	  | **The Great Rewrite (cyber)** | AI finds code flaws faster than teams can patch them, forcing enterprise apps to be rewritten and raising cyber spend | Apr 2026 (**Claude Mythos Preview**) | Monthly published CVEs hit **17,059 in October 2026**, more than all of 2018 (16,510). Enterprises plan to spend **\$0.79** on code security in 2027 per **\$1** on AI for code today | **\$75B** (80% of the ~\$95B AI-for-code market), vs. **\$67B** combined revenue of all public cyber companies |
	  | **The Great Recursion (R&D)** | R&D budgets become token budgets for any research that can be roughly verified | Aug 2026 (recursive self-improvement) | Median **OpenAI researcher's agent spend** reached about **\$2,400 a day** (~\$600K a year) by October 2026. **~\$2.5T** of non-China R&D spend is next: drug discovery, chips, materials, aerospace, high-frequency trading | **\$60B** (1% of ~10M non-China researchers × \$600K) |
	  | **The Great Re-Org (enterprise diffusion)** | Always-on agents become useful for white-collar work, moving spend from software to **labor budgets**, deployed by forward-deployed engineers (FDEs) | Nov 2026 (**Fable 5.2**) | **Remote Labor Index**: share of projects where AI matched a professional. Opus 4.5 3.8% → Opus 4.6 4.2% → Fable 5 15.8% → Fable 5.1 17.9% → Opus 5.5 21.3% → **Fable 5.2 41.3%** | **\$73B** (~26K FDEs today × 3 → +52K net new × ~\$1.4M ARR each) |
	  | **The Great Render (generative media)** | Generated video follows coding's adoption curve, about 13 months behind | Aug 2026 (fal **H3 Max**) | Frontier-quality video per second of generation: Seedance 1.0 0.12s (Jun '25) → **fal H3 Max Turbo 3.25s** (Aug '26), **27×** faster | **\$100B** (35% of YouTube uploads, film/TV and game development, plus AI companions) |
	  | **Total** | | | | **\$308B** + unknown "surprise" use cases |
	- **FDE scale**:
		- **Today**: about **26K** people on LinkedIn have "forward deployed" in their title, including Palantir's ~2.5K.
		- **The plan**: about **52K** new hires is **~20× Palantir's** FDEs, but still **<1%** of ~6.0M management consultants.
		- **Momentum**: FDE counts doubled in a year, and job postings are up **700–1,000%**.
	- **Video sizing**:
		- **Prices**: generated video at **\$6.26 a minute**, live avatars at **\$0.31 a minute**.
		- **Pools**: YouTube uploads ~\$100B, film/TV production ~\$100B, game development ~\$50B, AI companions ~\$12B. 35% of each pool, plus companions, comes to ~\$100B.

- ## Memo calculations
	- **Net new revenue isn't falling, it's flat**: Avenir's monthly figures sum to about **\$31B in Q1 2026, \$29B in Q2 and \$33B in Q3**, and \$22B in October–November. The "−38% since April" compares with one spike month. Quarterly additions have stayed at roughly **\$30B**, not grown, while capabilities rose ~12×.
	- **The 2026 total**: about **\$115B** of net new run-rate in January–November, against about **\$16B** in June–December 2025.
	- **The size of the gap**:
		- **Required pace**: \$144B to \$492B is **3.4×** in 13 months, against **2.0×** on the current trend.
		- **Coverage**: the four themes (\$308B) would cover the \$200B gap about **1.5×** if they all arrived.
	- **Capex vs. revenue**:
		- **Capex growth**: hyperscaler capex grows **+94% in 2026** and **+49% in 2027**.
		- **Against lab revenue**: 2027 capex of \$1.3T is about **4.5×** the \$292B trend-line lab run rate at end-2027. Hyperscalers have other AI customers, but the two labs are the largest.
	- **Versus the repo's revenue figures**: Avenir's ~\$144B combined run rate and ~\$10B November NNRRR fit the company-level data.
		- **Anthropic**: ~\$81B in October (S-1), rising toward ~\$90B by FUNDA's estimate.
		- **OpenAI**: flat at ~\$50B through November (WSJ).
		- **What it implies**: nearly all of November's net new revenue was Anthropic's ([[2026-12-04-wsj-openai-trails-q4-revenue-targets-arr-flat-50b]], [[2026-12-02-openai-anthropic-arr-seesaw-2027-revenue-forecasts]]).

- ## Memo's reading
	- **The key debate for AI stocks in 2027**: if capability leads revenue (SF view), 2027 brings a step-up in lab revenue that absorbs the Vera Rubin capacity wave. If not (NY view), \$1.3T of capex and ~4.4× more token capacity land on demand growing at a flat ~\$30B a quarter. That points to falling token prices and pressure on GPU rental rates, already visible in the **10% November drop in B300/GB300 rental prices** ([[2026-12-04-semianalysis-b300-gb300-rental-prices-ease-sub-3-year-market]]).
	- **Consistent with field evidence of slower spend growth**: the expert call on enterprises moving from "token maxing" to token optimization ([[2026-11-30-expert-call-enterprise-token-optimization-claude-displacement-open-weight]]) and OpenAI's flat ARR both fit the NY view for now.
	- **Each theme maps to stocks**:
		- **Cyber (Mythos)**: supports cybersecurity vendors and code-security spend. Avenir's comparison to the \$67B of all public cyber revenue shows how big a shift it would be.
		- **R&D and FDE themes**: favor the labs themselves, partner-led deployment (Anthropic's S-1 names Accenture, Deloitte, KPMG and PwC), and Palantir-style FDE models.
		- **Generative media**: favors video-model providers and GPU demand, and pressures traditional production budgets.
	- **Capabilities are real**: the Remote Labor Index doubling in a single release (21.3% → 41.3%) and Mythos's cyber impact are concrete capability jumps. Avenir's point is that **deployment, not model quality, is now the bottleneck**. That puts FDEs, integrators and agent platforms at the center of 2027.
	- **Limits**:
		- **Estimates**: the NNRRR series is Avenir's estimate, and the opportunity sizes are top-down, "what you have to believe" arithmetic.
		- **Interested party**: Avenir is a growth investor, and its legal notice says some information comes from its funds' portfolio companies.
