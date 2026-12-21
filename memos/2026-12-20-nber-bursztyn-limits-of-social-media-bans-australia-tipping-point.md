tags:: [[$META]], [[Meta]], [[$SNAP]], [[Snap]], [[$GOOGL]], [[YouTube]], [[TikTok]], [[Australia]], [[UK]], [[regulation]], [[teen-safety]], [[age-verification]], [[social-media-ban]], [[network-effects]], [[threshold-models]], [[social-norms]], [[AI-chatbots]], [[NBER]], [[research-paper]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-20
file-updated-at:: 2026-12-20

- ## NBER paper: Australia's under-16 social media ban fails because teens won't quit until two-thirds of their peers do, and adherence fell from 27% to 6% in two months
	- **Source**: Leonardo Bursztyn (University of Chicago, NBER), Angela L. Duckworth (Penn), Rafael Jiménez-Durán (Bocconi), Aaron Leonard (University of Chicago), Filip Milojević (MIT), Christopher Roth (LMU Munich) and Cass R. Sunstein (Harvard Law School), "Understanding the Limits of Social Media Bans," NBER working paper. The investor supplied the text, without Methods or supplementary material. The publication date isn't shown; the data run through June 2026. This is the NBER study cited in [[2026-12-08-bloomberg-australia-under-16-social-media-ban-one-year-kids-still-scrolling]].
	- **Thesis (the authors')**: when a ban is easy to get around, whether teens obey depends on whether their **peers** obey. Being off a platform is costly when friends are still on it. Teens said they would quit only once about **two-thirds of peers** had quit, but only about **a quarter** had. Below that tipping point, adherence erodes instead of growing. It fell from **27% to 6%** between March–April and June 2026. "Formal rules may struggle to change behavior when social forces favor non-adherence."
	- **The model**: Granovetter's **threshold model** of collective behavior. Each person adopts a behavior once the share of others doing it reaches a personal threshold. A ban succeeds only if adherence passes a tipping point, after which quitting reinforces itself.
	- Related:
		- [[2026-12-08-bloomberg-australia-under-16-social-media-ban-one-year-kids-still-scrolling]]: Bloomberg's one-year review and Australia's new duty-of-care law.
		- [[2026-02-19-zuckerberg-testimony-teen-revenue-share-age-verification]]: teens are about 1% of Meta's revenue.
		- [[2026-08-26-meta-state-ag-teen-safety-agreement]]: Meta's US teen-safety deal.
		- [[2026-05-21-ofcom-uk-children-online-services-passive-measurement]]: how UK children use online services.
		- [[Meta-META-thesis]].
- ## The Ban and the Data
	- **The law**: Australia's Online Safety Amendment (Social Media Minimum Age) Act took effect on **December 10, 2025**. Platforms must take reasonable steps to keep under-16s off, with civil penalties of up to **A\$49.5M**. **Users and parents face no penalty.** In June 2026 the government announced that maximum penalties would double.
	- **Enforcement so far**:
		- Platforms removed or restricted **4.7M accounts** in the first days, and blocked **300,000+** more by early March 2026.
		- On March 31, 2026, the eSafety Commissioner opened investigations into **Facebook, Instagram, Snapchat, TikTok and YouTube** for possibly failing to take reasonable steps.
	- **Surveys** (an opt-in online panel of Australian teens):
		- | Survey | When | Sample | Purpose |
		  | --- | --- | --- | --- |
		  | **Main** | March–April 2026 | 507, ages 14–18 | Compare banned 14–15-year-olds with unbanned 16–18-year-olds |
		  | **US comparison** | Same period | 300, ages 14–18 | Same-age benchmark |
		  | **Mechanism** | April 2026 | 464, ages 13–18 | Beliefs about peers and personal thresholds |
		  | **June follow-up** | June 2026 | 787 (422 re-interviewed, 365 new) | Track change over time |
	- **How adherence is measured**: unbanned 16–18-year-olds show how many banned teens *would* use the platforms without the ban. Adherence = 1 − (banned teens' use rate ÷ that counterfactual rate).
- ## Finding 1: Only About a Quarter Complied After Four Months
	- **Past-week use of a banned platform, March–April 2026**:
		- | Age | 14 | 15 | 16 | 17 | 18 |
		  | --- | --- | --- | --- | --- | --- |
		  | **Banned?** | Yes | Yes | No | No | No |
		  | **Use** | 57% | 68% | 81% | 87% | 91% |
	- **Banned 14–15-year-olds: 63.8%** used a banned platform, against **87.1%** of unbanned 16–18-year-olds. Adherence: **27%** (1 − 63.8 ÷ 87.1).
	- **Robustness**:
		- **US benchmark**: using same-age US teens as the counterfactual gives **35%** adherence.
		- **Honest answers**: a randomized-response question, which lets each teen deny any individual answer, gave **64.5%** use, almost the same as direct reports.
		- **Other surveys**: eSafety, the Molly Rose Foundation and Pureprofile found **61–78%** of under-16s kept access.
	- **Use moved rather than fell**: use fell only slightly on most banned platforms, while use of **messaging apps, streaming services and AI chatbots rose**.
- ## Finding 2: Why Adherence Was Low
	- **The paper tests three channels**:
		- | Channel | What it means | Evidence |
		  | --- | --- | --- |
		  | **Personal cost** (fear of punishment) | Perceived sanctions on rule-breakers | **98%** knew about the ban, and **86%** knew which platforms. **22%** wrongly believed under-16s faced consequences. This should have *raised* adherence |
		  | **Effort cost** (difficulty of access) | Harder to get on | **75%** said getting around it was easy or very easy. **60%** had never had an account removed |
		  | **Social cost** | Being off when friends are on | **52%** of teens still using cited a social reason, mostly friends' use or fear of missing out |
	- **Workarounds banned teens knew about**:
		- | Workaround | Share |
		  | --- | --- |
		  | Lying about age at sign-up | 57% |
		  | New account with a false birthdate | 44% |
		  | A parent's or older sibling's account | 42% |
		  | A VPN | 30% |
	- **Adults helped**: **22%** of non-compliers said a parent, older sibling or other adult helped them keep access.
	- **Friends predict use**: own use rose from **15%** among teens with no friends still on banned platforms to **86%** among those with five. Each additional friend added about **15 percentage points** (95% CI 11–19). The authors don't read this as causal, since friends also resemble each other.
- ## Finding 3: The Tipping Point Is Far Above Actual Adherence
	- | Measure | Value |
	  | --- | --- |
	  | What teens believed peer adherence was | **30%** (close to the actual 27%) |
	  | Share of peers who must quit before a teen would quit (average threshold) | **66%** (64% among banned 14–15-year-olds) |
	  | Same, by randomized reference group | Age peers 67%, grade 69%, school 63% |
	  | Threshold teens guessed for a typical peer | **73%** |
	  | Compliers' belief about adherence | **48%** |
	  | Compliers' own threshold | **47%**: right at the margin |
	  | Compliers who'd go back if only 33% of peers had quit | **About 44%** |
	- **The equilibrium**: F(x) is the share of teens who would comply if at least x of their peers did. Adherence rises where F(x) > x and falls where F(x) < x. F lay below the 45-degree line almost everywhere, so the **only stable adherence level was 17%** (22% among banned 14–15-year-olds). The observed 27% was in the zone where adherence erodes.
	- **Re-weighting** the samples to match the population changed adherence by at most 1 point, and the stable level from 17% to 18%.
- ## Finding 4: The Popular Kids Stayed On
	- **Who seemed popular**: **45%** said compliers were *less* popular than non-compliers, **51%** said equally popular and only **4%** said more popular.
	- **Instagram followers**: non-compliers had nearly twice as many followers as compliers (**366 vs. 201**) among banned 14–15-year-olds.
	- **Status raises thresholds**: teens who saw compliers as less popular stated higher thresholds (**71% vs. 60%**).
	- **The contrast with smoking**: when smoking declined, connected groups quit together and remaining smokers ended up on the edges of their social networks. Here, non-adherence was the socially rewarded behavior. The authors compare it to failed product launches, where "what spread was the decision not to switch."
- ## Finding 5: Adherence Collapsed by Month Six
	- | | March–April 2026 | June 2026 |
	  | --- | --- | --- |
	  | **Past-week use, banned 14–15-year-olds** | 63.8% | **92.2%** |
	  | **Implied adherence** | 27% | **6%** |
	  | **Use by age (14 / 15 / 16 / 17 / 18)** | 57 / 68 / 81 / 87 / 91% | 93 / 92 / 96 / 98 / 98% |
	- **Same teens, both waves**: among the 93 banned teens interviewed twice, use rose from **66% to 90%** and adherence fell from **25% to 7%**. So the drop wasn't caused by a change in who was surveyed.
	- **Teens' own explanation**: **50%** said they stopped using one or more platforms when the ban began, then returned "once I noticed that most people were still using them." **63%** said more friends were using social media than a month earlier.
	- **Not an enforcement failure**: enforcement *tightened* over the period: five platforms were under investigation and penalties were set to double.
	- **Unbanned teens' use also rose** between waves, from 81–91% to 96–98%. The paper benchmarks each wave against unbanned teens in the same survey, so this doesn't change the adherence measure (*my observation*).
- ## What Could Still Work (the authors)
	- **Ways the decline could reverse**:
		- **Teens misjudging their peers**: little support, since beliefs about peer adherence were accurate.
		- **The law shifts norms over time**, as smoking laws did.
		- **Future cohorts**: teens who never had accounts may comply more than teens who already used social media.
	- **Four levers**:
		- **Coordinated limits instead of a ban**: **72%** of banned teens would prefer an app that limits social media use over the ban.
		- **Campaigns on norms, plus rewards** for teens who prove they stayed off. These work best when they appeal to teens' concern for status and autonomy. Campaigns combined with taxes were central to reducing youth smoking.
		- **Attractive alternatives** for the several hours a day social media fills.
		- **A compliant tier**: let platforms offer a version without restricted features that **keeps teens' networks**. That builds on the shift to messaging, lowers teens' cost of complying and strengthens platforms' incentive to enforce.
	- **Even full adherence** would address only part of teen mental health, which also involves parents, schools and broader life circumstances.
- ## Limitations (the authors)
	- **Self-selected sample**: an opt-in online panel. Girls are overrepresented in the mechanism and June surveys (57–58%), and Catholic-school students underrepresented (11–14% vs. 20%). Re-weighting barely changed the results.
	- **June response**: 43% of earlier respondents returned. The within-person result matches the cross-section.
	- **Stated thresholds**: these are self-reported. People tend to understate how much peers sway them, but the questions asked about quitting social media in general, which is harder than leaving only banned platforms. The June data are the behavioral test, and adherence fell as predicted.
- ## Read-Through (my framing)
	- **This puts a number on the platforms' network effect**: teens need about two-thirds of their peers gone before they'll leave, each friend still on adds about 15 points to the odds of staying, and the most-followed teens stay longest. Partial, easily evaded bans can't break that. For \$META, \$SNAP, \$GOOGL (YouTube) and TikTok, under-16 bans look like a weak threat to engagement (*my inference*).
	- **Regulators will likely move to other levers**: the paper's own fixes (coordinated limits, compliant tiers, norm campaigns) shift pressure from banning users to **product design**. That fits Australia's new duty-of-care law, with fines of up to 5% of global revenue, which is the bigger risk ([[2026-12-08-bloomberg-australia-under-16-social-media-ban-one-year-kids-still-scrolling]]) (*my inference*).
	- **A compliant teen tier favors incumbents**: a version that keeps teens' networks but strips features resembles Meta's existing teen accounts. It would protect the network while lowering engagement and ad revenue per teen. Since teens are about 1% of Meta's revenue, the cost is small (*my inference*).
	- **Activity moves to messaging, streaming and AI chatbots**: if regulators restrict feeds, teen attention goes to messaging (where Meta owns WhatsApp), streaming and chatbots. AI chatbots are becoming a teen channel of their own, and Australia's duty-of-care law already covers them (*my inference*).
	- **The long-term risk is future cohorts**: the ban failed for teens who already had accounts. If children who reach their teens without accounts stay off, the inflow of young users shrinks slowly over years. Snap, with the youngest users, is most exposed. That is something to track over time, not a near-term effect (*my inference*).
	- **The UK's May 2027 ban**: the same dynamics should apply unless the UK enforces much harder or coordinates adherence, for example with whole schools or grades going off together (*my inference*).
	- **What to watch**: eSafety's investigation outcomes and penalties; whether Australia or the UK allows compliant teen tiers; the next adherence surveys, especially for teens who turn 13 or 14 after the ban; teen use of AI chatbots and messaging; and any teen-user disclosures from Snap and Meta.
	- **Caveats**: one country, an opt-in panel and self-reported use and thresholds. The paper covers only the first six months.
- ## Note on Penalty Figures
	- The paper gives the maximum penalty as **A\$49.5M** and says the government announced in June 2026 that it would double. Bloomberg's December article gives **A\$109M**. Bloomberg's figure likely reflects the increase, but doubling A\$49.5M gives A\$99M, not A\$109M. Neither source explains the gap (*my math*).
