tags:: [[$META]], [[Meta]], [[Muse]], [[Muse-Wonder]], [[Meta-AI]], [[personal-agents]], [[agents]], [[distillation]], [[memory]], [[evals]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-29
file-updated-at:: 2026-11-29

- ## Meta Brings Muse Wonder-Trained Specialized Models to Muse and Meta AI: Active Memory and Active Focus
	- **Source**: Meta, ["Bringing Specialized Models to Muse and Meta AI"](https://research.meta.ai/blog/specialized-models-for-muse-and-metaai), Meta research blog, November 6, 2026 (text supplied by the user). All eval figures are Meta's internal evals of the current vs. previous Muse model. Meta doesn't describe the evals' methodology or name the models.
	- **Thesis (Meta's view)**: Meta used Muse Wonder, its frontier model, to train specialized versions of the models behind Muse and Meta AI. Two Muse Wonder features, **Active Memory** and **Active Focus**, now reach the mass-market products. The current Muse model scores **47% vs. 38%** on Meta's Personal Superintelligence Index. It forgets critical context **2.4× less** and completes **67% more** everyday tasks that hit unexpected issues.
	- This is the distillation lever management described on the Q3 call: "distilling the capabilities of Muse Wonder into smaller, more efficient, and highly capable models" plus "specialized models that we can optimize for specific tasks" ([[META-2026-Q3]]).
	- Related: [[Meta-META-thesis]], [[2026-11-10-cheeky-pint-meta-muse-wonder-training-msl-anecdotes]], [[2026-11-17-similarweb-meta-muse-10m-dau]] and [[2026-11-30-jpmorgan-sensor-tower-meta-muse-downloads-accelerating]].
- ## Meta's Evals: Current vs. Previous Muse Model
	- | Eval | Current Muse model | Previous Muse model | Change |
	  | --- | --- | --- | --- |
	  | Personal Superintelligence Index (index score) | **47%** | 38% | +9 pts (*my math*: +24% relative) |
	  | Active Memory eval (tasks correctly using critical context) | **90%** | 76% | +14 pts. Meta: **2.4× reduction** in forgetting critical information |
	  | Everyday tasks where unexpected issues arise | — | — | Meta: **67% improvement** in completion |
	- *My math*: the 2.4× matches the Active Memory chart. The failure rate fell from 24% to 10%, and 24 ÷ 10 = 2.4.
- ## The Two Features
	- **Active Memory**: Muse and Meta AI "remember what matters and recognize when earlier information becomes relevant," so users can build on past conversations. Meta trained the models to:
		- tell temporary information from permanent information,
		- reason across time,
		- distinguish what is still relevant from what has gone stale.
	- **Active Focus**: Muse keeps working toward a goal when it hits unexpected challenges. Meta trained the models on "a variety of bottlenecks reflective of the real world," so they can "try harder, recover, or find alternatives on your behalf."
- ## Muse-Specific and Meta AI Behaviors
	- **Muse**: the specialized models are "excellent multi-taskers." They know when to push on a user's goals independently and when to collaborate live, and they adapt to steers and clarifications mid-task "without getting confused."
	- **Meta AI**: the same improvements make it "a better thinking partner": it breaks complex problems into clear steps, asks sharper follow-up questions and keeps up when the user changes direction mid-conversation.
- ## Not Stated
	- The models' size, serving cost and which users get them (free vs. paid tiers) aren't disclosed, and there are no comparisons against Muse Wonder itself or against competitors' models.
