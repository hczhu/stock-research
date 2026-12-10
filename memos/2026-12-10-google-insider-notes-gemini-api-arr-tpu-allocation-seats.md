tags:: [[$GOOGL]], [[Google]], [[Gemini]], [[Gemini-Neon]], [[Gemini-Carbon]], [[Gemini-Live]], [[Gemini-Enterprise]], [[Google-Cloud]], [[TPU]], [[ARR]], [[API-revenue]], [[inference-margins]], [[distillation]], [[OpenRouter]], [[Anthropic]], [[$ANT]], [[OpenAI]], [[$ORCL]], [[$NVDA]], [[$MSFT]], [[$INTC]], [[$META]], [[$MRK]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-10
file-updated-at:: 2026-12-10

- ## Google's Gemini Business From the Inside: ~\$30B Unofficial API Run-Rate, a TPU Fleet Mostly Leased Out, and Seats That Are Mostly Cheap
	- **Source**: ten numbered notes supplied by the user as screenshots on Dec 10, 2026. The speaker, publisher and date aren't shown. The detail (internal ARR methods, TPU allocation, model pipelines) suggests notes from a conversation with someone inside Google, written in early December 2026 ("end-November" is the latest date mentioned). **None of it is confirmed by Google**, and some figures are approximate ("~\$5.x B"). Treat it as one unverified account.
	- **Model names**: **Gemini 4 Neon** is Google's coding-strong mid-tier model and **Gemini 4 Carbon** its frontier model (see [[2026-11-27-semianalysis-gdpx-gemini-neon-behavior-not-intelligence-caching]]). **Fable 5.2** and **Opus 5.5** are Anthropic's; **Sol 6.2** is OpenAI's.
	- **Thesis (the notes')**:
		- **API revenue is larger than Google's official figure suggests**: about **\$30B** on a 7-day annualized basis at end-November, vs. about **\$16–17B** under Google's stricter official method.
		- **Growth comes from voice and moderation**, where Google has no strong rival, more than from coding.
		- **Compute is the constraint**: Google has about 7.5M TPUs, but only a few hundred thousand serve API inference. More than 4M are leased out, about 3.5M of them to Anthropic. API growth forces Google to rent NVIDIA GPUs from Oracle, which lowers margins below the 85% list-price target.
		- **Seats are wide but cheap**: about 110M AI seats, but only about 10M are full-priced.
		- **Frontier models are a small, flat slice** (10–20% of revenue). Google's playbook is to train better "Teacher" models and distill them into mid-tier models, and a new mid-tier model that beats Neon is imminent.
	- Related:
		- [[Google-GOOGL-thesis]] and [[GOOG-2026-Q3]]: Google's official figures, including 100M+ knowledge-work seats sold.
		- [[2026-12-02-openrouter-token-share-by-task-gemini-neon-coding]], [[2026-11-23-dhh-gemini-4-neon-coding-agent-harness]] and [[2026-11-23-google-gemini-neon-vs-opus-rauch-personal-eval]]: Neon as a coding model.
		- [[2026-11-15-google-tpu-openai-anthropic-orders-2029-mediatek-quillfish]], [[2026-11-20-kuo-google-cuts-2027-tpu-8i-shifts-to-8t]] and [[2026-10-29-google-tpu-repurchase-guarantees]]: TPU supply and external customers.
		- [[2026-08-06-semianalysis-gemini-cooked-gcp-cooking]] and [[2026-03-31-google-vs-openai-token-throughput-and-api-context]].
- ## 1. API ARR: Two Definitions
	- | Measure | Method | Value |
	  | --- | --- | --- |
	  | **Unofficial** B2B API ARR | A product manager's figure: about 7 days of daily revenue, annualized | **~\$30B** at end-November 2026 |
	  | **Official** ARR (Google finance model) | 30-day average, excluding large customers, one-off revenue and holiday noise | ~\$5.6–6.xB in mid-January 2026; ~\$16.xB at end-July 2026 |
	- **How conservative the official method is**: \$10B of actual revenue might count as only about **\$7B** of ARR.
	- **Growth over the year**: ARR grew from about \$5.xB at the start of the year to about **\$17.xB**, almost entirely on voice and moderation. The notes call it "a quiet news year." The notes don't say which method the \$17.xB uses. It is close to the official end-July figure, so it is probably the official basis (*my inference*).
	- **Comparing with other labs** (*my inference*): the two Google figures differ by nearly 2×. Run-rates that OpenAI and Anthropic report may use shorter windows than Google's official method, so Google's official number likely understates its API business relative to theirs.
- ## 2. Growth Engines: Coding, Voice and Moderation
	- **Coding**: **Neon** is the fastest-growing model.
	- **Voice**: **Gemini for Live** grows even faster than Neon, and has ranked **#1 or #2 in OpenRouter usage** for a long time.
	- **Moderation**: the other main driver of the year's growth.
	- **Why it matters**: the notes say Google has **no strong rival** in voice and moderation. These are high-volume workloads that get little attention, unlike coding.
- ## 3. Model Pipeline: Train a Better Teacher, Then Distill
	- **A new mid-tier model beating Neon is imminent**. It already matches **Fable 5.2 Max** on scores and "feel," at a similar model size to Neon and an unchanged price.
	- **Pricing rule**: all API models are priced to an **85% gross-margin target**, so a similar-size model ships at a similar price.
	- **The playbook**: train a better Teacher model, then distill it into smaller models. One of three qualified pipelines will ship first; the other two are held back.
	- **Ramp** (note 10):
		- 11 pipelines today, of which 3 are qualified.
		- 6 new pipelines launch in January, for about **17 Teachers** in total. Some **TPU v8T** chips were delivered early, in December.
		- A new Teacher can be distilled into a mid-tier model in about **one month**.
		- **The bottleneck for vertical breakthroughs** (3D reverse engineering, real-world robotics data) is **high-quality pretraining data, not compute**.
- ## 4. Inference Margins and Rented GPUs
	- **List price vs. reality**: the official list-price inference gross margin is **85%** across all models, but the actual margin is lower.
	- **Why**: internal TPU allocation for API inference is only a few hundred thousand chips, so API growth forces Google to **rent NVIDIA Blackwell GPUs from Oracle (OCI)**. Leasing H-series GPUs would hurt margins more.
	- **Room for price cuts**: better ROI from next-generation TPUs could eventually support a **50% price cut at the same margin**. *My math*: at an 85% margin, cost is 15% of price. Keeping 85% after halving the price means cost per token must also halve.
- ## 5. TPU Inventory: Most of It Isn't Google's to Use
	- | Use | TPUs |
	  | --- | --- |
	  | Leased externally | **4M+**, of which **Anthropic ~3.5M** |
	  | Consumer products | ~1M |
	  | Training | ~700K |
	  | API inference | A few hundred thousand |
	  | **Total** | **~7.5–7.6M** |
	- *My math*: the listed uses add up to about 6.0–6.2M, leaving roughly 1.3–1.6M unassigned. The notes don't say what those chips do; internal workloads such as Search, Ads and data pipelines are a possible home.
	- **Next year**: Google will use only about **one-third of 7M+ TPUs** itself, and compute stays tight. The notes don't say whether "7M+" is the whole fleet or next year's additions. One-third of the whole fleet would be less than Google uses today (about 3.5M by subtraction, *my math*), so the figure is ambiguous.
	- **How Google frees capacity today**:
		- Pausing consumer projects.
		- Leasing data-pipeline chips by day and running pipelines on them at night.
		- Renting from Oracle.
- ## 6. The Seat Business
	- **Scale**: about **110M AI seats**. Google's Q3 2026 call cited 100M+ knowledge-work seats sold ([[GOOG-2026-Q3]]).
	- **Revenue**: at a conservative **\$5 per seat per month**, that is only about **\$6B annualized** (*my math*: 110M × \$5 × 12 = \$6.6B).
	- **Full-priced seats are few**: only about **10M+** are full-feature licenses priced at tens to hundreds of dollars a month.
	- **Upsell path**: a \$4 entry tier, then \$20 a month, then Enterprise with token-based billing.
	- **Microsoft shops**: seat wins from Microsoft are rare and deal-driven.
- ## 7. Enterprise Seat Wins Ride on Infrastructure Deals
	- | Customer | Seats | What came with it |
	  | --- | --- | --- |
	  | **Intel** | ~200K (largest) | Not stated |
	  | **Meta** | ~100K | TPU leasing |
	  | **Merck** | ~90K | Private deployment and a custom pharma model |
	- **Land and expand, not organic API conversion**: without a tie-up in another business (TPUs, BigQuery, security), winning Microsoft customers is very hard.
	- **Private deployments**: lower margin, but they lock in hardware and security contracts and squeeze out open-source models.
- ## 8. The Model Market by Tier
	- **Frontier**: users free to choose default to **Fable 5.2 Max**.
	- **Feel**: **Opus 5.5** beats Neon on "feel" by about 10+ points.
	- **Cost**: OpenAI's **Sol 6.2** loses on feel and benchmarks but wins on cost. Router-based setups that send most requests to Sol and only some to Opus or Neon save real money.
	- **Google resells a rival**: Sol 6.2 is already sold inside **Gemini Enterprise**, at cheaper credits.
- ## 9. Frontier Models: A Small, Flat Slice
	- **Size**: frontier models are **10–20% of revenue and not growing**, at both Anthropic and Carbon (Google's frontier model).
	- **The real edge is narrow**: Fable's perceptible advantage over Opus is small.
	- **Who buys them**: finance, legal and "For Science" customers (pharma private deployments), who buy "best-in-class" because they have the budget rather than the need.
	- **Share of work**: cutting-edge workloads are about **10% of total work**, possibly less.
- ## Read-Through (my framing, not the notes')
	- **\$GOOGL: the API business may be bigger than it looks**: if the ~\$30B unofficial figure is close, the API business is nearly twice what Google's official method shows. The official method, as described, would understate it by nearly half.
	- **\$GOOGL: growth is concentrated where competition is thin**: voice and moderation drove the year's growth. Those markets are less visible than coding, which may be why the notes call it "a quiet news year."
	- **\$GOOGL: Google has chosen TPU leasing over its own API margins**: about 3.5M TPUs go to Anthropic while Google's own API inference gets a few hundred thousand and rents NVIDIA GPUs from Oracle. That trades API gross margin for leasing revenue and backlog.
	- **\$ORCL and \$NVDA**: Google renting Blackwell capacity on OCI is NVIDIA demand driven by a TPU owner that has leased its own chips out.
	- **\$ANT (Anthropic)**: the ~3.5M-TPU figure, if accurate, makes Anthropic the TPU fleet's dominant user. The notes' view that frontier models are 10–20% of revenue and flat cuts against a large premium for the best model.
	- **\$MSFT**: the notes describe Microsoft customers as hard to win without an infrastructure tie-up, so Copilot seats look defended.
	- **Seat economics**: 110M seats sound large, but at the notes' conservative \$5 per seat, seat revenue (~\$6–7B) is well below API revenue. The ~10M full-priced seats matter more than the headline count.
	- **Distillation means cheaper mid-tier models**: if 85% margins hold while each new Teacher yields a better mid-tier model at the same price, quality per dollar rises fast in the mid tier. That is where most work happens, by the notes' account.
	- **Caveats**: the speaker is unidentified. Several figures are rounded or ambiguous: "\$5.x B," which method the \$17.xB uses, what "7M+ TPUs" refers to, and 1.3–1.6M TPUs unaccounted for. None of it can be checked against Google disclosures, apart from the seat count.
