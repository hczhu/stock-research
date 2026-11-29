tags:: [[ai-compute-demand]], [[Anthropic]], [[$ANT]], [[compute]], [[AI-capex]], [[data-center]], [[$AMZN]], [[$GOOGL]], [[$NVDA]], [[$AMD]], [[$AVGO]], [[Trainium]], [[TPU]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-28
file-updated-at:: 2026-11-29

- ## Anthropic's \$900.9B of compute commitments: half before 2031, \$70.7B in the next 12 months
	- **Source**: Anthropic's S-1, "Our Approach to Compute" section (user-provided text, November 2026). The full analysis sits in [[2026-10-26-anthropic-s1-notes]].
	- **Thesis**: as of and after September 30, 2026, Anthropic has signed purchase commitments and leases worth about **\$900.9B**, "substantially all" for compute and infrastructure.
		- **Before 2031**: about **\$451.6B**, half the total.
		- **The next 12 months**: **\$70.7B**, about 2.8× Anthropic's current annualized compute spend.
		- **Why it matters**: it is one of the largest disclosed sources of forward AI-compute demand from a single buyer. It spans Trainium, TPUs, Nvidia GPUs and AMD GPUs.

- ## Commitments by timeline
	- | Timeline | Committed spend | Share of total (memo calculation) | Average per year (memo calculation) |
	  | --- | --- | --- | --- |
	  | Due in the **12 months after September 30, 2026** (about Q4 2026 to Q3 2027) | **\$70.7B** | 7.8% | \$70.7B |
	  | Expected to be incurred **before December 31, 2030** (includes the 12-month amount) | **\$451.6B** | 50.1% | About \$106B a year over the ~4.25 years from Oct 2026 to Dec 2030 |
	  | &nbsp;&nbsp;of which October 2027 to December 2030 (memo calculation) | About \$380.9B | 42.3% | About \$117B a year over ~3.25 years |
	  | **2031–2045** ("substantially all of the remainder") | About **\$449.3B** (memo calculation: \$900.9B − \$451.6B) | 49.9% | About \$30B a year over 15 years |
	  | **Total** | **\$900.9B** | 100% | |
	- **What's included**: purchase commitments and lease agreements, including short-term commitments and **leases not yet commenced**. The S-1 points to its "Contractual Obligations" section for the breakdown, which isn't in the excerpt.

- ## Scale against today's spending and revenue (memo calculations)
	- | Comparison | Value | Multiple of the next-12-month commitment (\$70.7B) |
	  | --- | --- | --- |
	  | Annualized 9M 2026 compute spend (\$18.8B over nine months) | About \$25B a year | **About 2.8×** |
	  | Annualized Q2 2026 revenue | \$46.2B | **About 1.5×** |
	  | Altimeter's Q4 2026E ARR | \$86B | **About 82%** of ARR |
	- **Ramp**: the average for October 2027 to December 2030 (about \$117B a year) is another **1.7×** the first-year amount. Anthropic's committed compute spending would therefore rise from about \$25B (2026 run-rate) to about \$70B (next 12 months) to about \$117B a year on average through 2030.
	- **The tail**: 2031–2045 averages only about \$30B a year. That looks more like long-dated **data-center and equipment leases** than chip purchases.

- ## Who the money goes to (from the reconstructed stack in the S-1 memo)
	- | Counterparty or category | Estimated commitment | Character |
	  | --- | --- | --- |
	  | Google cloud | \$114.5B | Non-cancelable minimum spend |
	  | Amazon (AWS) cloud | \$110.0B | Non-cancelable minimum spend |
	  | Microsoft cloud | \$44.9B | Non-cancelable minimum spend |
	  | Broadcom equipment-related leases | \$161.2B | Non-cancelable; paid as equipment is ready |
	  | Short-term counterparties | \$21.0B | Non-cancelable |
	  | Nscale and Lambda | \$85.9B | Committed as capacity is accepted |
	  | SpaceXAI | Up to \$120.5B | Cancelable with 90 days' notice from 2027 |
	- **A notable match**: the three non-cancelable cloud and equipment categories plus short-term sum to **exactly \$451.6B**, the S-1's pre-2031 amount. That suggests the firm commitments sit before 2031, with the contingent and cancelable items in the later tail. This is an inference; the excerpt doesn't map categories to years.
	- **Different measures**: the reconstructed stack totaled about \$855B, about \$46B below the disclosed \$900.9B.
	- **Update from the final prospectus (2026-11-29)**: the disclosed amounts now give **Microsoft at least \$47.2B (up to \$49.2B)**, **Google hosting at least ~\$121.3B**, and **Broadcom \$161.2B** across all equipment leases. They also add Google's **\$125–150B of additional TPU compute** (2028–2031) and **AMD's more than \$20B**, both outside the \$900.9B. The full deal-by-deal table, with dates, terms, deal types and cancellation terms, is under "Compute Commitment Stack" in [[2026-10-26-anthropic-s1-notes]].

- ## What it means for AI compute demand (memo's reading)
	- **Committed demand, not forecasts**: unlike capex guidance, these are signed obligations, many non-cancelable. They support multi-year demand for Google TPUs, AWS Trainium, Nvidia and AMD GPUs, Broadcom-built equipment, and the data-center and power chain behind them.
	- **Suppliers are spread out**: Google and Amazon each account for over \$110B, and Broadcom for about \$161B in equipment leases. That fits Anthropic's "single, fungible pool" across four chip families, and it spreads the demand across suppliers rather than concentrating it in Nvidia.
	- **The risk is on the buyer's side**: the first-year \$70.7B is 1.5× current annualized revenue. Absorbing it depends on revenue continuing to compound through 2027, or on offloading capacity, as with the reported H200 non-renewal at SpaceX ([[2026-11-25-spacex-blackwell-spot-price-cut-gpu-rental-cooldown]]). The S-1 says Anthropic will make compute bets "that may seem irresponsibly large at first glance."
	- **Related**:
		- Nvidia's vendor commitments and implied memory spend: [[2026-11-18-nvidia-vendor-commitments-implied-memory-spend-2027]].
		- TPU cost per gigawatt: [[2026-11-18-mbi-google-tpu-gigawatt-cost-vs-nvidia]].
		- TPU orders from Anthropic through 2029: [[2026-11-15-google-tpu-openai-anthropic-orders-2029-mediatek-quillfish]].
