tags:: [[OpenAI]], [[ai-compute-demand]], [[compute]], [[data-center]], [[Stargate]], [[$ORCL]], [[$AMZN]], [[AWS]], [[Trainium]], [[$MSFT]], [[Azure]], [[Georgia-Power]], [[$SO]], [[Anthropic]], [[$ANT]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-04
file-updated-at:: 2026-12-04

- ## WSJ: OpenAI raised planned compute spending to ~\$750B through 2030 and started its first self-designed data center
	- **Source**: Wall Street Journal, Anissa Gardizy, "OpenAI's Planned Cloud Spending Hits \$750 Billion as Computing Efforts Ramp Up," **July 22, 2026** (user-provided text). It is based on a person with knowledge of OpenAI's projections, plus an interview with Sachin Katti, OpenAI's VP of compute strategy. The December 2026 WSJ report still cites "around \$750 billion" of commitments by the end of the decade ([[2026-12-04-wsj-openai-trails-q4-revenue-targets-arr-flat-50b]]).
	- **Thesis (WSJ)**: OpenAI raised projected compute spending **through 2030 to about \$750B**, from about **\$600B** earlier in 2026, as it signed more cloud deals.
		- **Georgia**: it is also starting **Project Camellia** in Georgia, the first data center it designs and develops itself, backed by a **\$20B** initial investment and **3.2 GW** of contracted power.
		- **Tension with the CFO**: the spending has caused tension between CEO Sam Altman and CFO Sarah Friar. Friar has worried OpenAI may not be able to pay for future compute contracts if revenue doesn't grow fast enough.

- ## OpenAI's compute plans and commitments
	- | Item | Detail |
	  | --- | --- |
	  | **Planned compute spending through 2030** | **About \$750B** (July 2026), up from about **\$600B** earlier in 2026 |
	  | Altman's earlier figure | **\$1.4T** of planned computing capacity. Friar "walked back" that claim, reassuring investors the plan was \$600B through 2030 |
	  | **Project Camellia** (Effingham County, Georgia; Savannah Gateway Industrial Hub) | **\$20B** to start. **3.2 GW** contracted from Georgia Power, delivered **2028–2032**. OpenAI owns the land and is choosing a partner to build and operate the site. It paid a "meaningful amount" to reserve power, which gives the utility confidence to build new generation |
	  | **Oracle** | Data center capacity totaling **6 GW**, mostly still under development |
	  | **Amazon Web Services** | Expanded at the end of February 2026 to **\$138B over eight years**, including **2 GW on Trainium** |
	  | **Microsoft Azure** | An additional **\$250B** of incremental cloud spending committed in 2025, with no timeline given |
	  | **Stargate** | Announced at the White House in January 2025 as a JV with SoftBank and Oracle to invest up to **\$500B** over four years. It "struggled to get off the ground" |
	- **How OpenAI gets compute**: at its other sites, OpenAI **rents chips from cloud providers** such as Oracle and AWS. Camellia is the first site where OpenAI is the lead designer and developer, a revival of its push to control more of its data centers.
	- **Leadership**:
		- **Brent Mayo**: hired from xAI, where he helped build the first **Colossus** supercomputer in Memphis. He is now head of data center build and delivery, responsible for making sure partners' data centers finish on time.
		- **Uday Ruddarraju**: also ex-xAI Colossus, promoted in July to CTO of computing capacity. He reports to President Greg Brockman.

- ## Memo calculations
	- **Revisions**: the \$750B plan is **25% above** the \$600B Friar gave investors earlier in 2026, and about **54%** of Altman's \$1.4T.
	- **Annual pace**: \$750B over the roughly 4.5 years from mid-2026 to the end of 2030 is about **\$170B a year** on average.
	- **The disclosed deals by year**:
		- **AWS**: \$138B over eight years is about **\$17B a year**.
		- **Azure**: \$250B, with no timeline given.
		- **Oracle**: no dollar figure is given.
		- **Capacity**: Oracle (6 GW), AWS Trainium (2 GW) and Georgia (3.2 GW) add up to at least **~11 GW**.
	- **Against revenue**:
		- **Commitments vs. ARR**: \$750B is about **15×** OpenAI's \$50B ARR at the end of November 2026.
		- **Revenue targets vs. spend**: OpenAI's revenue targets (\$35B in 2026, \$105B in 2027) stay below the ~\$170B-a-year average spending pace unless growth reaccelerates sharply.
	- **Versus Anthropic, over the same horizon to 2030**:
		- | | OpenAI | Anthropic |
		  | --- | --- | --- |
		  | Compute commitments through 2030 | ~\$750B (planned spending) | **\$451.6B** (committed before 2031; S-1) |
		  | Average per year | ~\$170B | ~\$106B |
		  | Latest annualized revenue | ~\$50B (end of November) | ~\$81B (end of October, S-1) |
		  | Commitments ÷ annualized revenue | **~15×** | **~5.6×** |
		- **What it shows**: OpenAI plans about **1.7×** Anthropic's pre-2031 compute spending on about **60%** of Anthropic's annualized revenue. Anthropic's figures are from [[2026-11-28-anthropic-compute-commitments-900b-timeline]] and [[2026-10-26-anthropic-s1-notes]].
	- **Georgia's \$20B**: \$6.25B per GW of contracted power. That is only the starting investment; a fully built AI data center, including chips, costs several times more per GW.

- ## Memo's reading
	- **Moving from renter to builder**: hiring two leaders of xAI's Colossus build and starting a self-designed 3.2 GW site moves OpenAI from renting cloud capacity toward coordinating a vertically designed industrial system, the shift described in the Katti podcast memo ([[2026-07-16-mad-podcast-sachin-katti-openai-compute-infrastructure]]). That is the same direction as Anthropic Direct. Both labs want to own the design and timing of their compute, not just rent it.
	- **Financing risk is the key issue**: OpenAI committed more compute against less revenue than Anthropic, and its CFO has flagged the risk. Since this July report, ARR has been flat at \$50B for two months, and OpenAI cut its funding round ([[2026-12-04-wsj-openai-trails-q4-revenue-targets-arr-flat-50b]]). Its ability to pay depends heavily on revenue reaccelerating.
	- **Who's exposed**: Oracle (6 GW, mostly still being built), AWS (\$138B), Microsoft (\$250B), Georgia Power and the chip vendors all rely on OpenAI's ability to pay. Vendor financing and backstops add to that exposure ([[2026-09-11-nvidia-backstop-universe-credit-support]]).
	- **Power booked years ahead**: OpenAI reserved Georgia Power capacity for 2028–2032 with a deposit. That is another sign that grid power, not chips, sets the timeline for new AI capacity.
