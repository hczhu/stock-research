tags:: [[$META]], [[Meta]], [[Muse]], [[consumer-AI]], [[agents]], [[app-downloads]], [[Sensor Tower]], [[J.P. Morgan]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-30
file-updated-at:: 2026-11-30

- ## J.P. Morgan: Muse downloads are accelerating, with a record 600K on November 22
	- **Source**: an X post quoting a J.P. Morgan note on Muse, posted 15:32 on 11/29/26, 6.8K views (user-provided screenshot). It includes J.P. Morgan's "Figure 3: Muse Global Downloads are Accelerating." The data is **Sensor Tower's** estimate of global cumulative daily downloads since launch. These are third-party panel estimates, not Meta's figures.
	- **Thesis (J.P. Morgan)**: "Despite investor perception that the buzz around Muse has dissipated, global adoption is in fact accelerating."
		- **Download pace**: the first **10M downloads took nearly 40 days** and the next **10M took about 28 days**.
		- **Record day**: Muse hit its **highest daily downloads on record, 600K, on 11/22**.

- ## The download curve (Sensor Tower, read from the chart)
	- Day 1 is **September 8, 2026**. Values are approximate except the two milestones the chart marks.
	- | Day since launch | Date | Cumulative global downloads |
	  | --- | --- | --- |
	  | 1 | 9/8 | ~0 |
	  | 10 | 9/17 | ~1.3M |
	  | 19 | 9/26 | ~4M |
	  | 31 | 10/8 | ~8M |
	  | **40** | **10/17** | **10M** (marked milestone) |
	  | 49 | 10/26 | ~13.5M |
	  | 58 | 11/4 | ~16.5M |
	  | **67** | **11/13** | **20M** (marked milestone) |
	  | ~74 | ~11/20 | ~25M (end of chart) |
	- **Shape**: the curve is close to a straight line through mid-October, then gets steeper from about day 58 (early November).

- ## Memo calculations
	- **Average daily downloads**:
		- | Stretch | Days | Average per day |
		  | --- | --- | --- |
		  | First 10M | ~40 | **~250K** |
		  | Next 10M | ~28 | **~357K** (+43%) |
		  | Record day (11/22) | 1 | **600K**: 2.4× the first-10M average and 1.7× the second |
	- **The latest week**: at about 600K a day, the week after the 20M milestone adds about **4M**, which fits the chart ending near 25M around day 74. At that rate, **30M** would come in early December.
	- **Against other data**:
		- **Businessweek** cited Sensor Tower at **more than 7M US downloads in the first month** ([[2026-10-13-businessweek-meta-muse-openai-dots-agent-business-models]]). That is consistent with roughly 8M global by day 31 on this chart, so early downloads were mostly US.
		- **Apptopia's** 2.8M downloads in the first 12 days ([[2026-09-21-apptopia-muse-launch-metrics-vs-chatgpt]]) is above this chart's ~1.5M at day 12. The two panels measure differently, so compare trends, not levels.
		- **Similarweb** put Muse app DAU at **10.24M on 11/13** ([[2026-11-17-similarweb-meta-muse-10m-dau]]), the same day this chart passes **20M downloads**. That implies DAU at about **51% of cumulative downloads**, which is unusually high. The two panels differ in method and coverage, so treat that ratio as indicative only.
		- **Meta's own figures**: on the Q3 call, Meta said more than 10M people set Muse up in the US and Canada in about six weeks, and about 25% used it on a given day ([[META-2026-Q3]]).

- ## Memo's reading
	- **Two independent panels agree on acceleration**: Sensor Tower downloads and Similarweb DAU both steepen from late October into November. That undercuts the "buzz has dissipated" view J.P. Morgan is arguing against.
	- **Possible causes (not established)**: J.P. Morgan doesn't explain the acceleration. Candidates from the repo:
		- **Muse Wonder and paid tiers**: the Muse Wonder model launched, with paid tiers ([[2026-11-10-cheeky-pint-meta-muse-wonder-training-msl-anecdotes]]).
		- **Meta Glasses**: Muse was due to come to Meta Glasses in November.
		- **New countries**: Meta planned expansion beyond the US and Canada ([[META-2026-Q3]]).
		- **Holiday shopping**: the 11/22 record fell in the week before Black Friday, which fits Muse's shopping use cases.
	- **Downloads aren't retention**: cumulative downloads only rise. What matters for Meta's monetization (subscriptions now, merchant fees later) is daily use and retention. Similarweb's DAU curve is the better gauge, and so far it is rising too.
	- **For $META**: steady acceleration two and a half months after launch supports the [[Meta-META-thesis]] case that Muse is a new owned surface, not just launch hype. Whether its usage adds to or replaces time on Facebook and Instagram is still unresolved ([[2026-09-21-apptopia-muse-launch-metrics-vs-chatgpt]]).
