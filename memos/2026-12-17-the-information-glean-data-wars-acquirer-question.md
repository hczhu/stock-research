tags:: [[Glean]], [[enterprise-search]], [[context-layer]], [[ontology]], [[enterprise-AI]], [[data-access]], [[$CRM]], [[Slack]], [[$GOOGL]], [[Google-Workspace]], [[$MSFT]], [[$NOW]], [[$TEAM]], [[Databricks]], [[Anthropic]], [[OpenAI]], [[M&A]], [[The-Information]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-17
file-updated-at:: 2026-12-17

- ## Glean: copied by everyone, squeezed by the "data wars," and an open question about who buys it
	- **Source**: The Information, "Dealmaker" newsletter, by Kevin McLaughlin, December 17, 2026. The investor supplied the text. The headline wasn't supplied.
	- **The story**: Glean pioneered AI search and automation over a company's own data, and now Anthropic, OpenAI and most major software firms offer something similar. At the same time, the apps that hold customers' data are making it harder and costlier for Glean to reach it. That raises the question of where, "or in whose arms," Glean ends up.
	- Related:
		- [[2026-07-19-feeling-the-elephant-ai-assistant-data-silos]]: the argument that AI assistants' moat shifts to the platforms that own the data.
		- [[2026-12-11-x-post-walrath-saas-renewal-leverage-threat-of-ai-replacement]]: AI replacement as a threat to SaaS incumbents, the flip side of incumbents gating their data.
		- [[Atlassian-TEAM-thesis]]: Atlassian's Rovo and Teamwork Graph, a direct Glean competitor. Atlassian offered to buy Glean in 2023.
		- [[ServiceNow-NOW-thesis]], [[Google-GOOGL-thesis]].
- ## The Data Wars
	- **The problem**: software firms that control major apps are making it harder for other applications to tap the data stored in them.
	- | Gatekeeper | Move | Effect on Glean |
	  | --- | --- | --- |
	  | **Google (Gmail, Workspace)** | Outside AI agents must reach Gmail and other Workspace apps through a **new gateway starting in February**. The heaviest users will be **charged starting in April** | Could raise Glean's operating costs, per a Glean employee |
	  | **Salesforce (Slack)** | Last year, changed Slack's terms of service to **bar outside firms from indexing and storing Slack messages long term**, even when customers allowed it. Salesforce said the change protects customer data | Glean redesigned its search product. It now reaches Slack through a **Salesforce-approved API that prevents indexing** |
	  | **Salesforce, Microsoft, ServiceNow and many others** | Charging, or planning to charge, customers when they use external AI tools such as Claude or Glean to access their accounts | Few have actually started charging yet |
	- **Why it hits Glean hardest (my framing)**: Glean's product is the index. It builds its enterprise graph by indexing documents, conversations and records across more than 250 apps. Every gatekeeper that blocks indexing or charges for access weakens the product, raises its cost, or both.
- ## Competition and Deal Talk
	- **Copycats**: "Few companies in AI inspired more copycats than Glean." Anthropic, OpenAI and most major software firms now offer similar products.
	- **Databricks**: held informal talks earlier this year about buying Glean, which went nowhere, per a person familiar. Databricks has since launched a product resembling Glean's. Databricks had previously made an equity investment in Glean.
	- **Other suitors**: two people close to Glean said some large software firms had expressed informal interest, which doesn't mean a buyout is likely.
	- **Precedent**: in late 2023, Atlassian made a multibillion-dollar offer to acquire Glean, as The Information reported earlier.
	- **Possible buyers**: software firms or newer enterprise AI entrants, "including SpaceX and Meta."
	- Glean declined to comment. Databricks didn't immediately respond.
- ## The Business
	- | Metric | Figure |
	  | --- | --- |
	  | Age | Nearly 8 years |
	  | Last private valuation | **\$7B**, in a round 18 months ago |
	  | ARR | **~\$400M**, up about **30% in six months**, per two people with direct knowledge |
	  | Monthly revenue | Around \$30M |
	  | Employees | More than **1,500**, per CEO Arvind Jain, a former Google search engineer |
	  | Model | Mainly subscriptions, with some features billed on usage |
	  | Customers | Popular with tech companies such as Booking.com, Ericsson, Harvey and Duolingo |
	- **Growth in context**: solid, but Cognition, Perplexity and Sierra have been growing faster lately.
	- **Costs**: "probably not a cheap company to run." Besides the headcount, Glean uses AI models from some of its competitors to run its products.
	- **Memo calculations (my math)**:
		- ARR was about \$308M six months ago. Thirty percent in six months annualizes to about **69%** growth.
		- The \$7B valuation is about **17.5x** current ARR.
		- ARR per employee is under about **\$267K**.
- ## What Glean Is Good At
	- **The context layer**: Glean indexes a customer's data and builds an **enterprise graph, or ontology**, a term Palantir popularized. It learns how each business works from documents, conversations and records across **more than 250** enterprise apps and databases, then helps customers run AI to automate tasks on that data.
	- **Permissions and ownership**: by mapping employees to data, Glean knows which manager owns a project and which employees may see which data when they use its AI.
	- **Agents**: around-the-clock AI agents, such as one that aims to do the work of an on-call support engineer.
	- **Price**: Glean claims its AI tools are significantly cheaper for customers to run than rivals' tools, such as Anthropic's.
- ## Read-Through (my framing)
	- **Data access is becoming a toll road**: owning the system of record now means owning the AI context. Slack shows the extreme case, where indexing is banned outright and an outside tool falls back to live API calls. That is likely slower and less complete for search, which is the core of Glean's product (*my inference*).
	- **Incumbents gain a defense and a revenue line**: \$CRM, \$MSFT, \$NOW and \$GOOGL can charge for access or favor their own assistants (Agentforce, Copilot, Now Assist, Gemini). That counters the "AI replaces SaaS" fear in the Walrath memo, though it risks customer pushback, since customers expect to reach their own data.
	- **A double margin squeeze for Glean**: Glean pays model providers that are also competitors, and may now pay data tolls to app vendors that are also competitors (*my inference*).
	- **Why an exit makes sense**: ~\$400M ARR growing ~69% annualized is a real business, but the moat depends on access Glean doesn't control. For a data platform such as Databricks or Snowflake, or an app vendor with its own graph, the indexing and permissions know-how is worth more combined with data it owns (*my inference*).
	- **\$TEAM**: Atlassian's Rovo and Teamwork Graph do the same job on data Atlassian owns. The data wars favor Rovo over standalone players like Glean, at least on Jira and Confluence data.
	- **What to watch**: Google's gateway pricing from April, whether Salesforce, Microsoft and ServiceNow actually start charging, customer or regulatory pushback on access fees, and any Glean deal.
	- **Caveats**: unnamed sources on the deal talks and financials, and the "February" and "April" start dates are presumably 2027 but the article doesn't give the year.
