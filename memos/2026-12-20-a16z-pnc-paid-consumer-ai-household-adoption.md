tags:: [[consumer-AI]], [[AI-subscriptions]], [[paid-AI-adoption]], [[consumer-spending]], [[OpenAI]], [[ChatGPT]], [[Anthropic]], [[$ANT]], [[Claude]], [[$GOOGL]], [[Gemini]], [[$MSFT]], [[$AAPL]], [[Grok]], [[xAI]], [[ChatGPT-Work]], [[market-share]], [[PNC]], [[a16z]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-20
file-updated-at:: 2026-12-20

- ## PNC card data via a16z: the share of households paying for AI more than doubled in 2026 to 6.1%, ChatGPT has over two-thirds of them, and spending per paying household stayed near \$30 a month
	- **Source**: a16z newsletter chart, "More And More Households Paying For AI," and a second chart, "ChatGPT Has The Largest Share Of Paying Households," both with data from **PNC Economics as of November 30, 2026**, plus a16z's commentary. The investor supplied screenshots. The post's date and full text weren't supplied; the commentary is cut off mid-sentence.
	- **What's measured**: the share of households in PNC's data that pay for AI each month, and their mean monthly AI spending. The chart doesn't say which products count as AI or how PNC identifies them. It is most likely card and bank transactions (*my inference*).
	- **The three lines**:
		- **Paid household adoption** (bars): the share of households paying for AI.
		- **\$ per paying household** (green): average monthly spend among those paying.
		- **\$ per 100 households** (orange): average spend across 100 households, paying or not. a16z calls it "sort of like 'AI spend per capita,'" a single metric that captures both how many pay and how much.
	- **a16z's takeaways**:
		- Spending per paying household "has leveled off (for now) at around \$30/month." The number of payers is growing, but the average payment is not.
		- Spending per 100 households is "just under \$180/m, or roughly 2.5x what it was at the" (cut off; the chart suggests the start of 2026).
	- Related:
		- [[2026-11-19-uk-paid-ai-adoption-consumer-spending]]: the UK equivalent, from 14M bank and card accounts.
		- [[2026-07-04-meta-chatgpt-consumer-ai-monetization-arpu]]: consumer AI monetization against Meta's ARPU.
		- [[2026-11-19-openai-chatgpt-user-growth-search-image-voice]]: ChatGPT user growth.
		- [[2026-08-28-ft-anthropic-openai-run-rates-ramp-ai-index]]: the business-spend side, from Ramp.
		- [[2026-07-30-asymco-apple-15b-paid-subscriptions]]: Apple's paid subscriptions.
- ## Labeled Data Points (from the chart)
	- | Date | Paid household adoption | \$ per paying household (monthly) | \$ per 100 households (monthly) |
	  | --- | --- | --- | --- |
	  | **About January 2026** | **2.7%** | **\$24.96** | **\$67** |
	  | **November 2026** | **6.1%** | **\$29.24** | **\$178** |
	- **Check** (*my math*): adoption × 100 × spend per payer reproduces the orange line. 6.1 × \$29.24 ≈ \$178, and 2.7 × \$24.96 ≈ \$67.
- ## The Full Series, Read Off the Chart
	- These values are **my estimates from the bar heights and line positions**, except the bold ones, which are labeled on the chart. Expect errors of about ±0.1 points and ±\$3.
	- | Date | Paid household adoption | \$ per paying household | \$ per 100 households |
	  | --- | --- | --- | --- |
	  | January 2023 | ~0.1% | ~\$31 | ~\$3 |
	  | July 2023 | ~0.3% | ~\$23 | ~\$7 |
	  | January 2024 | ~0.4% | ~\$23 | ~\$9 |
	  | July 2024 | ~0.6% | ~\$23 | ~\$14 |
	  | January 2025 | ~1.4% | ~\$21 | ~\$29 |
	  | July 2025 | ~2.2% | ~\$23 | ~\$52 |
	  | January 2026 | **2.7%** | **\$24.96** | **\$67** |
	  | July 2026 | ~3.9% | ~\$30 | ~\$112 |
	  | November 2026 | **6.1%** | **\$29.24** | **\$178** |
	- **Shape of the curve**:
		- **2023 to mid-2024**: slow, under 1% of households.
		- **Late 2024**: a step up, from about 0.6% to about 1.3% in a few months.
		- **2025**: steady gains, ending near 2.7%.
		- **2026**: acceleration. Recent months added about **0.4–0.6 points a month** (roughly 4.5% → 4.9% → 5.5% → 6.1%).
	- **Spending per payer**: started near \$31 in early 2023, drifted down to about \$21–23 through 2024 and early 2025, then rose to about \$30 by mid-2026 and has been flat since.
- ## What the Numbers Imply (my math)
	- **2026 so far** (January to November, about 10 months):
		- | Metric | January 2026 | November 2026 | Change |
		  | --- | --- | --- | --- |
		  | Paid adoption | 2.7% | 6.1% | **2.26x** |
		  | \$ per paying household | \$24.96 | \$29.24 | **+17%** |
		  | \$ per 100 households | \$67 | \$178 | **2.66x** |
		- **Where the growth came from**: of the 2.66x rise in spending per 100 households, about **84%** (on a log basis) came from more households paying and about **16%** from each paying more.
	- **Acceleration**: adoption added about 1.3 points in all of 2025 (about 1.4% to 2.7%), and about 3.4 points in the first 10 months of 2026.
	- **Per household per year**: \$178 per 100 households a month is about **\$21 a year** for the average household, paying or not.
	- **Illustrative US scale**: if PNC's sample represented all of about 130M US households, 6.1% would be about **8M paying households**, and spending would run at about **\$2.8B a year**. PNC doesn't claim its sample is representative, and the undercounting issues below make this a floor rather than an estimate.
	- **About one \$20 plan, plus a bit**: \$29 a month is more than one \$20 plan, far below a \$200 tier. The average paying household likely holds one mainstream subscription, with a minority on higher tiers or holding several (*my inference*).
- ## Market Shares: Which AI Vendors Households Pay
	- **What's measured**: the share of *all* observed households paying each vendor during the month. A household paying two vendors counts for both.
	- **November 2026, labeled on the chart**:
		- | Vendor | Households paying (% of all) | Share of paying households (*my math*, ÷ 6.1%) |
		  | --- | --- | --- |
		  | **ChatGPT** (OpenAI) | **4.4%** | **~72%** |
		  | **Gemini** (Google) | **1.1%** | ~18% |
		  | **Claude** (Anthropic) | **0.9%** | ~15% |
		  | **Grok** (xAI) | **0.2%** | ~3% |
		  | **Total paying any AI** | 6.1% | |
		- **Overlap** (*my math*): the four vendors add up to 6.6%, above the 6.1% paying anything, so at least **0.5 points**, about **8% of paying households**, pay more than one of them. Because other AI vendors may be in the 6.1%, real overlap is likely higher.
	- **History, read off the chart** (*my estimates*, about ±0.1 points; bold values are labeled):
		- | Date | ChatGPT | Gemini | Claude | Grok |
		  | --- | --- | --- | --- | --- |
		  | July 2023 | ~0.2% | 0% | 0% | 0% |
		  | January 2024 | ~0.3% | 0% | 0% | 0% |
		  | July 2024 | ~0.5% | 0% (starts late summer) | 0% | 0% |
		  | January 2025 | ~0.8% | ~0.6% | 0% | 0% |
		  | July 2025 | ~1.4% | ~0.7% | ~0.1% | 0% |
		  | January 2026 | ~2.0% | ~0.7% | ~0.1% | 0% |
		  | July 2026 | ~2.6% | ~0.9% | ~0.6% | ~0.1% |
		  | November 2026 | **4.4%** | **1.1%** | **0.9%** | **0.2%** |
		- **Gemini** appeared around August–September 2024, jumped to about 0.6% and stayed near 0.5–0.8% until late 2026. It dipped to about 0.6% in the fall before jumping to 1.1% in November.
		- **Claude** sat near 0.1% from early 2025 until about March 2026, then climbed steadily. It passed Gemini briefly around August 2026.
		- **Grok** shows up around May 2026.
	- **a16z's commentary**:
		- ChatGPT "clearly stands apart, accounting for over two-thirds of paying households (and a lot of the recent acceleration in growth)."
		- Claude, Gemini and Grok have all increased penetration this year, "notable in its own right."
		- ChatGPT had "the most substantial acceleration in July, going from ~2.5% to 4.4% in just a few months." July is when **ChatGPT Work** launched, "which may indicate that consumers are ready and willing to pay for better capabilities, but it's hard to know for sure."
		- "In terms of where the incremental spend went, that too is largely a ChatGPT story." The chart that follows wasn't supplied.
	- **2026 gains by vendor** (*my math*, January to November, from the estimates above):
		- | Vendor | January 2026 | November 2026 | Change | Multiple |
		  | --- | --- | --- | --- | --- |
		  | ChatGPT | ~2.0% | 4.4% | **+2.4 points** | ~2.2x |
		  | Claude | ~0.1% | 0.9% | +0.8 points | **~9x** |
		  | Gemini | ~0.7% | 1.1% | +0.4 points | ~1.6x |
		  | Grok | 0% | 0.2% | +0.2 points | new |
		- ChatGPT added the most households, about 2.4 of the roughly 3.4-point rise in total adoption. Claude grew fastest from a small base. The vendor gains add up to about 3.8 points, more than the 3.4-point total, so overlap grew this year.
- ## Comparison With the UK (my math)
	- The UK study found **5.2%** of adults paying for AI in July 2026, spending about **£31 per payer** a month (£1,600 per 1,000 adults).
	- **Not directly comparable**: PNC counts **households**, the UK study counts **adults**. A household with one paying adult counts as paying, so a household rate should run *higher* than an adult rate. On that basis, US paid adoption in PNC's data doesn't look ahead of the UK's.
	- **Spend per payer** is similar in size: about \$29 per US paying household against about £31 (roughly \$40) per UK paying adult.
	- **Vendor shares, measured differently**: in the UK, Claude's share of direct AI subscription *spending* rose from 7.4% in December 2025 to 29.4% in July 2026, and ChatGPT's fell from 73.5% to 52.5%. In the US PNC data, Claude has only about 15% of paying *households*. If both are right, Claude payers spend far more per head than ChatGPT payers, for example on higher-priced plans (*my inference*).
- ## Read-Through (my framing)
	- **Paid consumer AI is taking off in 2026**: payers more than doubled in 10 months, and monthly additions are speeding up. That supports consumer revenue growth at OpenAI, Anthropic (\$ANT) and Google's Gemini plans (\$GOOGL).
	- **Growth is coming from more payers, not higher prices**: spending per payer is flat near \$30. Pricier tiers (\$100–200 plans) aren't moving the household average yet, so consumer revenue now depends on reaching more households (*my inference*).
	- **Lots of room left**: about 94% of households still don't pay. In the UK study, even IT professionals, the most likely group, were only about 20% paying directly.
	- **The step-up in late 2024** comes before most of the 2025–26 product launches. The chart can't show what caused it (*my inference*).
	- **OpenAI dominates consumer payers**: ChatGPT has about 72% of paying households and added the most of them this year. Consumer AI is still mostly an OpenAI business by household count.
	- **The July inflection may be product-driven**: ChatGPT's jump began around the ChatGPT Work launch. If a work-oriented tier is pulling consumers into paying, it would also explain why spend per payer rose to about \$30 this year (*my inference*). a16z itself says the link is uncertain.
	- **Anthropic is growing fastest from a small base**: Claude went from about 0.1% to 0.9% of households, about 9x. Combined with the UK spending data, Claude's payers look fewer but higher-spending (\$ANT) (*my inference*).
	- **Google is lagging despite distribution**: Gemini has been near 0.5–0.9% for two years despite Android, Search and Workspace. Some Gemini spending may be inside Google One bundles, which this data may not count as AI (\$GOOGL) (*my inference*).
	- **Grok is small**: 0.2% of households.
	- **Undercounting risks** (*my inference*):
		- **App-store billing**: AI subscriptions bought through Apple's or Google's app stores may show up as Apple or Google charges, not AI. The UK study had to estimate these separately because bank statements don't name the product.
		- **Bundles**: AI included in Google One, Microsoft 365 or phone plans may not be counted.
		- **Work spending**: professionals' AI plans paid on personal cards may be counted as household spending.
	- **What to watch**: whether spending per payer breaks above \$30 as higher tiers spread; whether adoption keeps adding 0.5 points a month; whether ChatGPT's post-July pace lasts and Claude keeps climbing; whether Gemini's November jump holds; the incremental-spend chart by vendor; and consumer subscriber disclosures from OpenAI and Anthropic.
	- **Caveats**: PNC's customer base is concentrated in certain US regions and isn't nationally representative. The definitions of "AI" and "household" aren't shown. Most series values here are read off a chart. a16z's commentary is cut off.
