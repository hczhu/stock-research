tags:: [[OpenAI]], [[GPT-6.2]], [[GPT-6.3]], [[ChatGPT]], [[ARR]], [[advertising]], [[OpenRouter]], [[GitHub]], [[Jane-Street]], [[$GOOGL]], [[Gemini-Neon]], [[$MSFT]], [[$ORCL]], [[$CRWV]], [[$NVDA]], [[Anthropic]], [[$ANT]], [[IPO]], [[model-switching]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-11
file-updated-at:: 2026-12-11

- ## WSJ: OpenAI missed November targets in nearly every segment after GPT-6.2 Astra flopped, and is betting on GPT-6.3 Astra
	- **Source**: Wall Street Journal, Berber Jin, Meghan Bobrowsky and Maxwell Zeff, "OpenAI Financials Show Just How Much It Has Riding on New Model Launches," December 11, 2026. The investor supplied the text. It is based on internal figures seen by the WSJ, plus an OpenAI press briefing and an on-record spokesman. (News Corp, the WSJ's owner, has a content-licensing partnership with OpenAI.)
	- **Thesis (WSJ)**: in November OpenAI trailed its Q4 revenue targets in **nearly every segment**: consumer subscriptions, enterprise sales and advertising. The main cause was the poorly received **GPT-6.2 Astra**. OpenAI is counting on **GPT-6.3 Astra**, released Friday, December 11, to reaccelerate growth.
	- **Follow-up to**: [[2026-12-04-wsj-openai-trails-q4-revenue-targets-arr-flat-50b]], the WSJ's report a week earlier that annualized revenue stalled at about \$50B in October and November. This article adds the segment breakdown and the customer data behind it.
- ## November Data Points
	- | Item | Figure (per the WSJ) |
	  | --- | --- |
	  | **Business product vs. internal Q4 goal** | **42% behind** |
	  | **Advertising vs. Q4 target** | **Almost 20% behind** |
	  | Other segments | Behind target in "nearly every segment," including consumer subscriptions and enterprise sales |
	  | **Growth, October → November** | Corporate sales **+1%**, consumer **+6%**, overall **+3%**. A "sharp slowdown" from the summer and early fall |
	  | **Revenue mix, November** | Enterprise is **roughly half** of total revenue, mostly models sold directly through the **API** |
	  | **Consumer mix** | **More than half** of consumer revenue comes from **ChatGPT Plus** (\$20/month) |
	  | **GitHub, Jane Street and OpenRouter** | Nearly two weeks after launch, they were collectively spending **95% less** on GPT-6.2 Astra (the premium version) than on its predecessor shortly after that model's launch |
	  | Share of the Astra shortfall from those three | **Roughly half** |
	  | **Compute contracts** | **Roughly \$750B** signed through the end of the decade |
	  | **IPO timing** | As early as **H1 2027** |
	- **Consistency check (my math)**: with enterprise and consumer each about half, 1% and 6% growth average to about 3.5%, in line with the reported ~3%.
	- **A possible tension with last week's report**: last week's article had annualized revenue roughly flat from the end of September to the end of November. A +3% October-to-November gain would imply October dipped, or the two articles use different measures (monthly revenue vs. annualized run rate). The article doesn't say.
- ## What Went Wrong
	- **GPT-6.2 Astra**: released in mid-November, it "failed to boost spending on OpenAI products across the board." Some users found it difficult to work with.
		- **Sam Altman**: "Clearly, there was stuff people didn't like about 6.2. We worked very hard to address that feedback."
		- **Tibo Sottiaux**, head of core products, called it a "rough diamond that needed some polishing."
	- **Top API customers switched away fast**: the 95% drop at GitHub, Jane Street and OpenRouter shows how easily top AI spenders move between providers "at a moment's notice."
	- **Share lost to Google**: OpenRouter's third-party data suggests OpenAI lost share to **Gemini 4 Neon**, undoing some of the gains it made over the summer.
	- **Price cuts**: cuts introduced earlier in the year slowed revenue growth.
	- **Advertising**: OpenAI struggled to turn large advertisers' budgets into actual spending and to keep smaller advertisers.
- ## OpenAI's Response
	- **GPT-6.3 Astra**: shipped quickly to address customers' concerns. A spokesman said it gives "people and businesses a faster, more capable model for coding, design and professional work."
	- **3× usage**: ChatGPT Plus, Pro and Business subscribers get **three times** the GPT-6.3 Astra usage they had on GPT-6.2 Astra, at no added cost, to make it their "daily driver."
	- **The spokesman's counterpoints**: the consumer business is "enabling the fastest-growing ads platform in history," and the business revenue run rate **doubled in Q3**.
	- **The IPO pitch**: in meetings with investors, executives emphasize a portfolio of future growth bets, from a **custom chip** to a **personal device**.
- ## Market Context (WSJ)
	- **Last week's report** that revenue stalled set off a sharp global selloff in tech stocks and revived fears about the AI ecosystem, much of which depends on OpenAI.
	- **Exposed suppliers**: even periodic OpenAI slowdowns have triggered large selloffs in chip and cloud companies tied to it, including **Oracle** and **CoreWeave**.
	- **The pressure**: OpenAI has to grow revenue fast enough to pay for about \$750B of compute contracts ([[2026-12-04-wsj-openai-compute-spending-750b-through-2030-georgia-camellia]]).
- ## Memo Calculations (my math)
	- **Rough segment sizes**, applying the article's mix to last week's ~\$50B annualized revenue:
		- **Enterprise**: about **\$25B**, most of it API.
		- **Consumer**: about **\$25B**, of which ChatGPT Plus is **more than ~\$12.5B**.
		- **Plus subscribers implied**: \$12.5B ÷ \$240 a year is **more than ~52M** paying Plus subscribers. This ignores regional pricing and discounts, so treat it as an order of magnitude.
	- **The 3× usage offer**: same price, three times the usage of the premium model. Unless GPT-6.3 Astra is much cheaper to serve, that raises compute cost per subscriber. It trades margin for engagement and retention (*my inference*).
	- **Customer concentration**: three customers' cutback explains about half the Astra shortfall. API revenue on a new premium model is concentrated in a few large buyers who can move quickly.
- ## Read-Through (my framing, not the WSJ's)
	- **OpenAI: revenue moves with each model, in both directions**: GPT-6 lifted sales in September, GPT-6.2 stalled them in November, and GPT-6.3 now has to win customers back. Lab revenue tracking the latest release matches Anthropic's S-1 ([[2026-10-26-anthropic-s1-notes]]). Low switching costs mean one weak release can cost a quarter.
	- **\$GOOGL**: Gemini 4 Neon is taking coding share on OpenRouter, consistent with [[2026-12-02-openrouter-token-share-by-task-gemini-neon-coding]]. The unverified insider notes in [[2026-12-10-google-insider-notes-gemini-api-arr-tpu-allocation-seats]] also describe Neon as Google's coding model.
	- **\$ANT**: OpenAI's share of business spend on OpenRouter, measured against Anthropic, was back to about 36% in Q4 after peaking at 58% in September ([[2026-12-04-openrouter-business-spend-share-openai-vs-anthropic-2026]]).
	- **\$MSFT**: GitHub, Microsoft's own unit, is one of the three customers that cut spending on GPT-6.2 Astra. Microsoft's products route to whichever model performs best, even at the expense of its OpenAI partner.
	- **\$ORCL, \$CRWV and \$NVDA**: their OpenAI-linked backlog depends on OpenAI's month-to-month revenue, which now visibly depends on each model release.
	- **Advertising**: a near-20% miss and trouble keeping smaller advertisers fit the earlier evidence that advertiser returns on ChatGPT lag Google Search ([[2026-11-07-chatgpt-ads-advertiser-returns-vs-google-search]]).
	- **What to watch**: whether GPT-6.3 Astra wins back GitHub, Jane Street and OpenRouter spending in December, and OpenAI's share on OpenRouter.
	- **Caveats**: one month of internal figures seen by one newspaper. The targets themselves aren't disclosed. GPT-6.3 Astra's reception is unknown.
- ## My X reply: bearish for Anthropic too; OpenAI should refocus on consumer
	- **Source**: my [X reply](https://x.com/hzhu_/status/2131541687457783882) (2026-12-11) to [@jukan05](https://x.com/jukan05/status/2131533716837249419)'s summary of this WSJ article.
	- **Read-across to [[$ANT]]**: this should be a bearish sign for Anthropic. Enterprise customers face no barriers to switching between models from different frontier labs, so a lukewarm model release is disruptive to the business.
	- **OpenAI**: should refocus on its consumer business, which takes much longer to scale but has moats.
