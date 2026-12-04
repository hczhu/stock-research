tags:: [[SemiAnalysis]], [[GPU-rental]], [[GPU-pricing]], [[B300]], [[GB300]], [[Blackwell]], [[$NVDA]], [[neoclouds]], [[$CRWV]], [[$NBIS]], [[Anthropic]], [[$ANT]], [[compute]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-04
file-updated-at:: 2026-12-04

- ## SemiAnalysis: B300/GB300 rental prices fell 10% in November, as the sub-3-year rental market starts working for the first time in 2026
	- **Source**: SemiAnalysis (@SemiAnalysis_), X thread, December 4, 2026, 50.4K views (user-provided screenshot of posts 1 and 2 of 3).
	- **Thesis (key insight)**: **for most of 2026, the sub-3-year GPU rental market barely functioned.**
		- **Why**: nearly all new supply went into **5-year offtake contracts with AI labs and hyperscalers**, because those are far easier to finance. Shorter-term rentals had thin volume and distorted prices.
		- **What changed in November**: real short-term supply is appearing, and B300 and GB300 contract prices **eased 10% month over month**. For many contracts it's the first monthly decline.
		- **SemiAnalysis's reading**: "This isn't weak demand. Demand remains strong." The decline is "a **market-clearing price at volume**."

- ## The data points
	- | Item | Detail |
	  | --- | --- |
	  | **B300 and GB300 rental contract prices, November 2026** | **−10% month over month**. For many contracts, the first monthly decline |
	  | **2026 market structure** | Nearly all new supply went into **5-year offtakes** with AI labs and hyperscalers. The sub-3-year market had **thin volumes and distorted pricing** |
	  | **What's available now** | Buyers can line up **20K GB300s for a February 2027 start** and negotiate "with real supply behind them" |
	  | **Demand** | "Remains strong," per SemiAnalysis |
	- **Not provided**: the third post of the thread wasn't in the screenshot, and no absolute price levels were given.

- ## Memo's reading
	- **Why the short-term market didn't work**: lenders finance GPU clusters against long contracts with creditworthy buyers. A 5-year offtake with a lab or hyperscaler can be financed and a 1–2 year rental often can't. Builders therefore sold capacity long, leaving almost nothing for shorter terms. Short-term prices reflected scarcity, not a true clearing price.
	- **This explains Anthropic's short-term compute premium**:
		- **The S-1 disclosure**: short-term compute "currently costs significantly more" than multi-year compute, and **\$5.0B** of it cut Q3 2026 revenue per dollar of compute from 2.08× to 1.72× ([[2026-10-26-anthropic-s1-notes]]).
		- **The link**: a barely functioning short-term market is why that compute was expensive.
		- **The implication**: as the market clears at volume, Anthropic's planned growth in short-term compute should get cheaper. That helps its margins in 2027.
	- **Consistent with earlier cooldown signals**:
		- **SpaceX**: it cut Blackwell spot pricing from about \$15 to \$10–12 per GPU-hour, and an H200 cluster was re-marketed at about \$5/hr ([[2026-11-25-spacex-blackwell-spot-price-cut-gpu-rental-cooldown]]).
		- **Modal**: Erik Bernhardsson's account of how fast GPU spot markets swing ([[2026-11-19-modal-bernhardsson-gpu-prices-capacity-sandboxes]]).
		- **SemiAnalysis's framing**: falling prices reflect supply arriving at volume, not demand weakening.
	- **For neoclouds and Nvidia**:
		- **Neoclouds**: those that sold most capacity on 5-year offtakes have locked-in pricing and are largely insulated. Those with more short-term or uncontracted capacity now face falling spot prices.
		- **Nvidia**: a functioning short-term market at lower prices widens access for smaller buyers, which supports demand breadth. The risk is that easing rental prices lower future offtake pricing and the return on new GPU builds.
	- **The alternative reading**: SemiAnalysis says demand is strong, but a 10% monthly decline is large. Continued declines as more 2027 supply arrives would point to oversupply rather than a one-time market clearing.
