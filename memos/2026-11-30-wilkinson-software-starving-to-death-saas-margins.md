tags:: [[SaaS]], [[software-disruption]], [[Andrew-Wilkinson]], [[vibe-coding]], [[build-vs-buy]], [[per-seat-pricing]], [[OpenAI]], [[Anthropic]], [[$GOOGL]], [[$ADBE]], [[$MSFT]], [[$CRM]], [[$MNDY]], [[$CHGG]], [[$WIX]], [[$TRIP]], [[$FIG]], [[$NET]], [[$DDOG]], [[$SNOW]], [[infra-software]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-02
file-updated-at:: 2026-12-02

- ## Andrew Wilkinson: "Software Ate the World. Now It's Starving to Death." With My Reply
	- **Source**: Andrew Wilkinson ([@awilkinson](https://x.com/awilkinson)), [X article](https://x.com/awilkinson/status/2127434438682542350), November 30, 2026, with about 3.3M views. Wilkinson has spent twenty years building, buying and holding profitable, "unglamorous" software businesses. The company examples, figures and forecasts are Wilkinson's claims and were not independently checked. Also my [reply](https://x.com/hzhu_/status/2128244035651526964) (December 2, 2026).
	- **Thesis (Wilkinson's view)**: software won't disappear. There will be far more of it. But its **margins, moats and fortunes** are dying. OpenAI, Anthropic and Google will "eat software" by generating tools inline in the prompt box, so users never switch to a competitor because they never leave the chat. Software ends up like e-commerce and aluminum foil: a near-zero-margin business, except for giants with cheap compute at scale and firms with real-world assets, proprietary networks or distribution that doesn't depend on an AI gatekeeper.
	- **My view (reply)**: single-user, client-side software is dead. Multi-user services that must run reliably and keep data safe are less certain. Infrastructure software may thrive, because AI agents and AI-written software need its primitives. See the last section.
	- Related: [[2026-12-01-stratechery-eero-enterprise-ai-software-paradigm-middle-way]], [[2026-11-11-horizontal-saas-build-vs-buy-in-the-ai-era]], [[2026-07-27-vibe-coding-demand-destruction-vs-saas-operating-cost]], [[2026-07-15-ibm-mainframe-moat-ai-migration-saas-readthrough]] and [[2026-11-09-saas-turf-wars-incumbents-invading-adjacent-markets]].
- ## Wilkinson's Argument
	- **The test**: Brad Gerstner's rule, "own businesses that get better as the models get smarter." Wilkinson struggles to name software businesses that pass it among "95% of the software industry." Holdouts such as zombie subscriptions, Fortune 500 bloatware, compliance niches and mainframe code survive the way record shops did, with much smaller fortunes.
	- **"Feature, not a product"**: Wilkinson's list of companies and categories that frontier-lab features have already hurt:
		- | Casualty | What replaced it (per Wilkinson) |
		  | --- | --- |
		  | Stack Overflow: monthly questions down **99%**, from 200K+ to about 1,400 | Developers stay in their coding agents |
		  | AI coding startups: Windsurf broken up, Rocket shut down | Claude Code (over half of enterprise AI coding spend) and Codex |
		  | Chegg: **99%** of a \$14B market cap lost, two-thirds of staff laid off | ChatGPT |
		  | Character.ai: bankruptcy | ChatGPT Voice, Memory and custom personas |
		  | Tome (AI slides), Jasper (\$1.5B valuation) and Notion Mail | Artifacts, Canvas, Projects, and agents that manage email directly |
		  | SaaS stocks: **\$285B** of market cap lost in 48 hours | Claude Cowork plus 11 open-source plugins, after a filmed 10-minute monday.com clone |
		  | Research wrappers (Huxe and others), and Webflow and Wix in Wilkinson's own portfolio | Long context, Deep Research, ChatGPT sites and Vercel |
	- **Moving up the stack**: engineer Brandon Thomas used Claude to build open-source Rust clones of **seven Adobe apps in about ten days** (the ArtCraft project). They include Photoshop, which opens layered .psd files and is wired for agents to drive. Clones of Word, Excel and PowerPoint followed. Wilkinson: one person recreated "sixty percent" of Adobe in ten days.
	- **Clones are a three-year bridge**: an open-source clone still requires users to switch, and inertia protects incumbents. The real threat is the AI generating the tool inline, as Google did with flights in search results. Fable 5.2 reportedly rebuilt a working Excel with formulas and pivot tables in about **50 hours** (via Matthew Berman). If that keeps improving at the same rate, Wilkinson projects 7 hours in 2027, 57 minutes in 2028, 8 minutes in 2029, 1 minute in 2030 and **8 seconds in 2031**. Wilkinson also asks whether the threat will reach Vercel, Supabase, PostHog and Stripe.
	- **Focus no longer protects small companies**: small software firms survived Big Tech because talent and attention were scarce. Google built vertical products on high-traffic searches (hotels, which hurt TripAdvisor) but couldn't spare engineers for niches like dry cleaners. Once engineers, product managers and designers become "unlimited background compute," labs can run "ten thousand autonomous product teams." Ask for the best CRM and the model builds one, migrates your data and runs it "for pennies on the dollar."
	- **Per-seat pricing implodes**: one manager supervising five agents can replace a 30-person team, so a customer that keeps its Zendesk or Salesforce contract still cancels 29 seats. Most enterprise UI is menus over SQL for human eyes, and agents don't need it.
	- **"Agent-friendly APIs" won't save vendors**: rational agents buy from the lowest-cost provider, or skip the vendor and write the code themselves.
	- **The aluminum analogy**: aluminum went from a metal kings ate off to disposable foil. The industry grew enormously, but the artisans vanished, and profits went to owners of cheap electricity and industrial scale. Wilkinson expects even design taste to be absorbed into the models.
	- **The moat was never the code**: SaaS moats, and the thesis behind software roll-ups, rested on switching costs, data migration and lock-in. AI that rebuilds the product inline and migrates the data removes those. And the labs "own the prompt box," so they reach the customer first.
- ## My Reply: Three Kinds of Software
	- | Category | My view | Examples given |
	  | --- | --- | --- |
	  | **Single-user, client-side apps** | **Dead.** AI can code these on demand for end users, even complicated ones. | Photoshop |
	  | **Services for large user bases, especially high-stakes ones** | **Not so sure.** These must run reliably 24/7 and keep user data safe and durable. | **Figma**, which rose by supporting coordinated work among designers, something Adobe's products didn't handle well. CRM may also fit here. |
	  | **Infrastructure software** | **May thrive.** AI agents and AI-coded software need the primitives these companies provide: app hosting, web search, OLTP, OLAP, monitoring and communication. Even OpenAI and Anthropic use them. | **Cloudflare, Datadog, Snowflake** |
	- **Where the two views differ**:
		- **Infrastructure**: Wilkinson asks whether the threat will reach infrastructure such as Vercel, Supabase and Stripe. My reply treats infrastructure as a beneficiary, because the generated software runs on it.
		- **Collaboration and reliability**: Wilkinson lists Adobe's suite as cloneable. My reply separates Adobe's single-user apps from Figma's multi-user collaboration, where the hard part is operating a reliable, data-safe service rather than writing the code.
