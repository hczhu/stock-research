tags:: [[$GOOGL]], [[search]], [[advertising]], [[YouTube]], [[Google-Cloud]], [[TPU]], [[Gemini]], [[Waymo]], [[AI]], [[agents]], [[$GOOG]], [[Google]], [[$UBER]], [[Uber]], [[$TSLA]], [[Tesla]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-17
file-updated-at:: 2026-12-13

- **Company**: Alphabet / Google ($GOOGL, $GOOG)
- **Date**: 2026-11-17 (converted from the owner's Google Doc "Google \$GOOG - investment thesis", exported as PDF)
  
  ---
- ## References
	- | | |
	  |---|---|
	  | [Google numbers spreadsheet](https://docs.google.com/spreadsheets/d/1TE6fU4a31u2hcZTMG9Fv5WJcgQJPLgXxhE6Roe54rZM/edit?gid=1632231292#gid=1632231292) | [Earnings call notes](https://github.com/hczhu/stock-research/tree/main/earnings/GOOG) |
	  | [Patents (the doc's link still searches Facebook, Inc.)](https://patents.google.com/?assignee=Facebook%2c+Inc.) | [PDFs from .gov sites (the doc's link still searches Microsoft)](https://www.google.com/search?q=filetype%3APDF+site%3A.gov+microsoft) |
	- The doc's charts are transcribed as text in the appendices. Values read off a chart rather than printed on it are marked "≈".
	  
	  ---
- ## Main Narrative
	- What the business will look like in 5–10 years, quality-wise, with the doc's confidence level for each narrative.
	- | Narrative | Confidence | Notes |
	  |---|---|---|
	  | **AI compute provider**. Google is both an AI model provider and an AI compute provider thanks to its TPUs, and has secured 3.5GW of TPU demand commitments from Anthropic. Whether Google Cloud or Anthropic wins enterprise AI, Google benefits. It is also a strategic way to contain OpenAI's threat to Google Search, since OpenAI has to dedicate significant effort to building out its 2B business | Not rated | See the Anthropic TPU deal in the Data Points appendix |
	  | **Integrate AI into its wide array of consumer products** — Search, Gmail, Photos, etc. "There has been this idea in the background from Jeff Dean, Larry, and Sergey that maybe we could have the entire internet in memory and serve from there. I think that would be pretty amazing. The question is the retrieval speed of that." | High | 2026-03: Gemini integrated into Maps |
	  | **AI workloads lift up GCP**: incredible models, unmatched infrastructure, and a data advantage (YouTube, search clicks, crawler) | Mid | Google is weak at customer service |
	  | **YouTube is a phenomenal asset with futuristic implications no one is thinking through yet**: massive private training data for video generation, and much better ad creatives from AI models, which improves ad monetization | High | |
	  | **Google eats Microsoft's productivity software market**: Google Workspace now holds ≈50% of the productivity software market by domain count vs. Microsoft 365 at ≈45% | Not rated | |
	  | **Foundation AI + applications**: Waymo, [robotics](https://www.youtube.com/watch?v=4MvGnmmP3c0&ab_channel=GoogleDeepMind) | Mid | |
	  | **Successfully transition from a search engine to an AI answer engine** | Mid | The investor's view: AI Mode sends fewer but higher-converting clicks, which is good for Google, users and advertisers. See "Less traffic to websites is good for Google" under Key Value Drivers |
	  
	  ---
- ## Napkin Math
	- Not yet filled in. For a reference point, BOND estimates Alphabet needs **18.3% annual revenue growth over the next five years** to justify its Nov 2025 market cap (see the Breakeven Growth appendix).
	  
	  ---
- ## Key Value Drivers
	- | Driver | Notes | Metrics |
	  |---|---|---|
	  | YouTube eats TV markets | YouTube tops time spent across devices and TV, and half of that time is on TV | 9M YouTube TV customers as of 2025 |
	  | Search revenue growth reaccelerates (AI Mode and AI Overviews) | See the argument below | Search revenue growth, AI Mode ad coverage |
	  | TPU system sales into customers' data centers | See the accounting flow below | **Inventory balance**: \$2.4B (Dec 2025) → \$10.0B (Jun 2026) → \$13.3B (Sep 2026) |
	- **Search revenue reacceleration (2026Q3)**: Google Search, including AI Mode and AI Overviews, has a reasonable chance of reaccelerating revenue growth over the next few quarters. On the 2026Q3 call, CBO Philipp Schindler gave four supporting factors ([[GOOG-2026-Q3]]):
		- 1. **Incremental demand**: AI Mode queries are largely incremental to traditional Search.
		  2. **Upper-funnel opportunity**: AI Mode queries tend to be upper-funnel searches with high-value commercial intent, while traditional Search skews to the lower funnel. This could make AI Mode ads more like Meta's ads.
		  3. **Competitive click-through rates**: sponsored product listings get click-through rates similar to organic listings.
		  4. **Expanding ad coverage**: Google is showing AI Mode ads to more users and across more queries.
		- **Source**: my [X post](https://x.com/hzhu_/status/2117413934550651176) (2026-11-02).
		- **Follow-up replies (2026-11-03)**:
			- To [@iguptapankaj](https://x.com/iguptapankaj/status/2117450107381751918), who said upper-funnel AI Mode queries reward ads that help users compare options: "Exactly. It's expanding Google ad TAM." ([reply](https://x.com/hzhu_/status/2117656170181841049))
			- To [@SnowballlNotes](https://x.com/SnowballlNotes/status/2117542733598658628), who compared today's AI-search worries with Facebook's post-IPO scare that mobile screens couldn't fit as many ads: an apt analogy. Facebook went through another, similar monetization lag when Instagram Stories didn't have enough ads for a time, which Ben Thompson highlighted recently. ([reply](https://x.com/hzhu_/status/2117657136012702052))
		- **Follow-up reply (2026-11-22)** ([link](https://x.com/hzhu_/status/2124591439850148257)), to [@siyul](https://x.com/siyul/status/2124552497088065950)'s "Today's Google might be Microsoft 20 years ago": Google is not Microsoft 20 years ago; Azure wasn't even announced then. Google has a booming new business line in AI cloud + AI hardware and a promising long shot in Waymo, while its "legacy" businesses still grow double digits. Search revenue will very likely reaccelerate over the next few quarters once ads roll out in AI Overviews and AI Mode.
	- **Less traffic to websites is good for Google (the investor's take, 2026-12-11)**: an unpopular view. Google sending less traffic to websites is good for Google, users and advertisers. The only losers are low-value websites whose owners have been complaining.
		- **The journey for a monetizable query, before and after AI Mode**:
		  | Step | Before AI Mode | With AI Mode |
		  |---|---|---|
		  | **1. Low-value clicks** | The user often clicks through a few low-value sites that somehow rank at the top of the SERP. Many just want 30 seconds of attention to monetize through annoying, low-quality ads | Removed |
		  | **2. Research** | The user finds a few high-value sites, including advertisers' sponsored ones, clicks through their pages and does some research | More efficient and comprehensive, with no clicking through multiple sites |
		  | **3. Action** | The user signs up or buys. The site, or the advertiser if the result was sponsored, gets a conversion | A higher conversion rate for advertisers |
		- **Everyone who matters wins**:
			- **Users** save time.
			- **High-value websites** get higher-value traffic and more conversions.
			- **Advertisers** get a higher conversion rate.
			- **Google** keeps users on the SERP longer, and higher ad conversion rates lift ad prices.
		- **The side effect**: less traffic to low-value websites, and to some degree to high-value ones. But what high-value websites really want is conversions (sign-ups or purchases), not visits.
		- **Precedent: OTAs and the Flight Box (2011)**: Google's top-of-SERP Flight Box caused a similar shift. Consumers were the clear winners, with faster price comparison and more competition among airlines and OTAs. Google still makes billions a year from the major OTAs, and leaders like Expedia ([[$EXPE]]) and Booking ([[$BKNG]]) have thrived since, delivering fat returns to shareholders.
		- **Counter to the Pre-Mortem risk**: this is the investor's answer to the "search gets disrupted" risk below. Fewer clicks out don't mean less monetization, as long as conversions and ad prices rise.
		- **Source and follow-ups** (market share vs. market size, and whether content sites keep allowing Google to crawl): [[2026-12-11-x-post-google-ai-mode-less-traffic-good-for-google]].
	- **TPU system "resale" business (2026Q3)**: Google sells TPU systems to large customers and deploys them in the customers' own data centers. A TPU system is hardware, system software and compilers, plus optical networking and other components, assembled as one system. Per the owner's X post summarizing the CFO's explanation, Google fronts the cash to build these systems **as inventory for sale** rather than keeping them as its own cloud infrastructure:
		- 1. **Signed agreement**: added to backlog, not revenue.
		  2. **Build the systems**: inventory rises and cash goes out.
		  3. **Transfer control to the customer**: recognize hardware and software revenue, and the associated inventory cost.
		  4. **Collect payment**: the receivable becomes cash. Installation, support and warranty are recognized as service revenue as delivered.
		- **What to monitor**: inventory on the balance sheet. Alphabet's inventory rose from **\$2.44B** at Dec 31, 2025 to **\$9.99B** at June 30, 2026 and **\$13.31B** at Sep 30, 2026 (10-Q filings). The owner reads this as a business that is, at minimum, multibillion-dollar. Management expects the vast majority of TPU system revenue in 2027.
		- Related: Google's conditional TPU repurchase rights in [[2026-10-29-google-tpu-repurchase-guarantees]].
		- **Source**: my [X post](https://x.com/hzhu_/status/2117687946983989275) (2026-11-03).
	  
	  ---
- ## Secular Trends as Tailwinds
	- | Trend | Metrics |
	  |---|---|
	  | Internet TV eats cable TV (cord-cutting) | YouTube TV has more than 9M customers as of 2025-03. The doc expects YouTube to be bigger than Comcast and Charter within two years |
	  
	  ---
- ## Innovative Culture
	- | Aspect | Examples |
	  |---|---|
	  | AI and infrastructure innovations | The transformer model, TPU |
	  
	  ---
- ## Competition Landscape
	- Not yet filled in. Comparable data on Gemini vs. ChatGPT (downloads, time per visit, traffic share) and on AI chip ownership is in the Data Points appendix.
	  
	  ---
- ## Durable and Unfair Competitive Advantages
	- Not yet filled in. Google's own framing at Cloud Next 2026 of why GCP is unique:
		- 1. **The whole AI stack**. Doing agents well needs a model that takes all the customer journeys into the harness and "hill climbs" every hour of every day. Enterprise journeys are more complex than consumer ones because of the many systems, conditions and flows.
		  2. **Infrastructure**: both classical compute and TPUs.
		  3. **Data processing**: Knowledge Catalog, "your global dictionary for all information within the company."
	  
	  ---
- ## Pre-Mortem — What Can Go Wrong?
	- | Risk | Metrics |
	  |---|---|
	  | Search gets disrupted by AI chatbots and agents | Search revenue growth |
	- **The investor's counter-view on falling referral traffic**: fewer clicks to websites is not, by itself, a sign of disruption. What matters is whether conversions and ad prices rise, as the Flight Box precedent with OTAs suggests. Metrics to watch: search revenue growth, AI Mode ad coverage and paid-click pricing, not referral traffic. See "Less traffic to websites is good for Google" under Key Value Drivers.
	  
	  ---
- ## Friendly to Shareholders?
	- Not yet filled in.
	  
	  ---
- ## Anecdotes & Opinions
	- | Date | Source | Anecdote / Opinion | Signal direction |
	  |---|---|---|---|
	  | 2026-11-18 | My [X post](https://x.com/hzhu_/status/2123171617161539656), quoting [@julia_n_daniel](https://x.com/julia_n_daniel/status/2123119690549715431) on a Waymo blocking the shallowest lane of a flooded SF street | A rough edge case for autonomous driving. Achieving human-level autonomy in all conditions still requires general intelligence and a human-level understanding of the physical world. Tagged [[$UBER]], [[$GOOG]], [[$TSLA]] | cautious (full autonomy, Waymo) |
	  | 2026-03 | Unnamed research note (translated from Chinese) | Google TPU demand is strong and 2027 capacity is already sold out. Shipment demand far exceeds the 6M units the note's earlier report expected, with upside from external sales through the Broadcom project | bullish |
	  | 2026-02 | Ben Thompson, Stratechery | See the quote below | bullish (resilience) |
	  | Before 2026-05 | The owner's own Gemini use | Asked "Find my two cars' license plate numbers," Gemini found both plates from the owner's personal data, noticed one car's registration was due on May 2, 2026, and offered to set a calendar reminder | bullish (personal-context agent) |
	  | 2025-11 | VictoriaMetrics CTO | AWS HDD disks (st1 EBS) are much worse than Google's (pd-standard) at a slightly higher price, \$45/TB vs. \$40/TB: IOPS per TB 40 vs. 750, throughput 40 vs. 120 MB/s per TB, max size 16TB vs. 64TB. Over eight years the CTO saw many broken st1 disks and no broken pd-standard disks | bullish (GCP infrastructure) |
	- **Ben Thompson, 2026-02**: "Google, I've had the hardest time understanding Google, in part because I think Google does a lot of stuff suboptimally… I think it's Google's lack of optimization that actually makes them maybe the most resilient of all the tech companies because they never get so exactly doing what they should do and they have all this extra fluff and doing things and gazillion science projects, but because their core business model is so good and throws off so much cash, they can just sort of like be sort of very flexible… And they're like the slime, and if they're coming in your direction… it might take them a really long time to get there, but when they get there, you're doomed."
	  
	  ---
- ## Appendix — Earnings Notes by Quarter
	- Converted from the doc's "Earnings & Filings & Proxies & Events" section. See [[GOOG-2026-Q2]] and [[GOOG-2026-Q3]] for the full notes.
	- ### 2026Q3
		- **AI Mode query monetization**: see the Search reacceleration argument under Key Value Drivers.
		- **Agentic experiences for businesses and consumers**: Google will build ad models for agentic use cases and go beyond them with subscriptions and other payment methods.
		- **Users**: YoY query growth is the highest in five years. 32B tokens per minute, +40% QoQ and 4× YoY.
		- **TPU**: meaningful TPU system revenue ramp in 2027. A TPU system combines hardware, system software, compilers and optical networking, assembled as a system. TPU systems will be available in customers' data centers. 100+ TPU customers.
	- ### 2026Q1
		- Strongest quarter ever for consumer AI plans, driven by Gemini App adoption. Paid subscriptions reached **350M**, with YouTube and Google One the key drivers.
		- Waymo surpassed **500K riders per week**. Search queries are at an all-time high. About 20% of search queries trigger ads, with upside.
		- Google will begin delivering TPU hardware to a select group of customers in their own data centers, with the vast majority of revenue in 2027.
	- ### Google Cloud Next 2026
		- **New TPU markets**: trading firms (e.g. Citadel) found that model inference performs better than traditional numerical computing for algorithmic trading. HPC demand from energy modeling, computational fluid dynamics and solid-state work.
		- First-party models process **more than 23T tokens per day via direct API**, up from 14T the prior quarter. For comparison, OpenAI generated 10T tokens per day in 2025.
	- ### 2025Q4
		- **2026 capex guidance raised to \$185B from \$175B**, funding Gemini for consumer services (Search AI Mode, YouTube AI creation, YouTube Ask), AI-improved ad quality and advertiser tools (including ads in AI Mode), and GCP AI demand.
		- **Consumers**: 325M paid subscriptions across consumer services. Gemini App at **750M MAU** vs. ChatGPT at 800M. People search more with AI, with longer, more conversational queries. 1 in 6 AI Mode queries is non-text (voice or images).
		- **Enterprise**: 8M paid Gemini Enterprise seats. Antigravity reached 1.5M WAU two months after launch. 10B tokens per minute through first-party model APIs (6B for OpenAI). In December alone, nearly 350 customers each processed more than 100B tokens.
	  
	  ---
- ## Appendix — Data Points & Facts
	- ### YouTube — the largest media company (MoffettNathanson, 2025)
		- | Data point | Value | Context |
		  |---|---|---|
		  | Media company rank | #1 (2025) | MoffettNathanson analysis; the platform model has surpassed legacy media |
		  | Total revenue | ≈\$62B | Ads plus subscriptions |
		  | Estimated standalone value | ≈\$500–560B | Analyst estimate |
		  | Global audience | ≈2.7B monthly active users | |
		  | Share of US TV viewing | ≈12–13% | Nielsen distributor rankings; equivalent to a top "TV network" |
		  | Revenue growth | ≈14% YoY | Still double-digit at scale |
	- ### YouTube ads and subscription revenue (Mobile Dev Memo estimates from company disclosures)
		- | Quarter | Ads revenue (actual) | Subscription revenue (estimated) | Total |
		  |---|---|---|---|
		  | Q2 2022 | \$7.3B | \$3.0B | \$10.3B |
		  | Q4 2022 | \$8.0B | \$3.0B | \$11.0B |
		  | Q4 2023 | \$9.2B | \$3.5B | \$12.7B |
		  | Q4 2024 | \$10.5B | \$4.4B | \$14.9B |
		  | Q3 2025 | \$10.3B | \$5.2B | \$15.4B |
		  | Q4 2025 | \$11.4B | \$4.9B | \$16.3B |
		- Ads fell from 74.1% to 67.3% of trailing-twelve-month YouTube revenue over the period.
	- ### YouTube on the TV screen
		- **Share of US TV viewing time by distributor (Nielsen, Oct 2024–2025)**: YouTube rose from ≈10.6% to ≈12.5% and is #1. Disney ≈11.7% → ≈10.7%; NBCUniversal and Paramount ≈8%; Netflix ≈7.5%.
		- **YouTube global viewing by device (Tubular Labs)**: TV rose from ≈34% in early 2023 to ≈44% in 2025, overtaking mobile (≈47% → ≈40%) in 2023. Desktop ≈8%, tablet ≈6%, game console ≈2%.
		- **US daily social media hours (Emarketer, Epyllion analysis)**: total average daily hours of use across Facebook, Instagram, YouTube and TikTok grew from 295M (2019) to 359M (2020), 398M (2021), 440M (2022), 472M (2023), 499M (2024) and 500M (2025). That is 122M more hours per day than in 2020/21, about 21 minutes for each of 341M people. YouTube is the largest block at ≈220M hours per day in 2025, and TikTok's growth has not come at its direct competitors' expense.
		- **US platform reach (Pew, survey of 5,022 adults, Feb–Jun 2025)**: share of US adults who ever use YouTube 84%, Facebook 71%, Instagram 50%, TikTok 37%, WhatsApp 32%, Reddit 26%, Snapchat 25%, X 21%, Threads 8%, Bluesky 4%, Truth Social 3%.
	- ### Gemini vs. other chatbots
		- **Cumulative worldwide downloads of generative AI apps since Jan 2023 (Sensor Tower, Dec 2025)**: ChatGPT ≈1.55B, Gemini ≈0.5B, then Doubao, DeepSeek, Adobe Acrobat Reader, Perplexity, Nova, Microsoft Copilot, Grok and ChatOn, each ≈0.2B or less.
		- **Average minutes per visit, desktop and mobile web (FT, to Oct 2025)**: Gemini climbed from ≈4.7 in early 2025 to ≈7.5 in late 2025, overtaking ChatGPT (≈6.5) and Claude (≈6.0).
		- **Generative AI web traffic share (Similarweb, 12 months to the chart date)**: OpenAI fell from ≈87% to ≈72%, while Gemini rose from ≈5% to ≈13%, the largest gain.
	- ### TPU, Anthropic and AI compute
		- **Anthropic and TPUs**: in 2024/11 Anthropic named AWS its "primary cloud and training partner" and said it works with AWS's Annapurna Labs on future Trainium chips. In 2025/10 it announced access to up to 1M Google Cloud TPU chips for training and serving Claude. In 2026-04 it agreed to access about **3.5GW of TPU-based compute starting in 2027**, as part of a commitment for multiple gigawatts. Anthropic had reached a \$30B revenue run rate.
		- **What 3.5GW is worth**: a 1GW AI data center costs \$35–80B, so 3.5GW is about \$120B. Cost breakdown per GW:
			- | Component | Share of cost | Notes |
			  |---|---|---|
			  | Compute and IT equipment | ≈40–50% | 1GW runs about 1M modern GPUs (GB200 or Rubin); hardware alone costs \$15–30B+ |
			  | Networking | ≈10–13% | Switches, optical interconnects, InfiniBand or Ethernet fabrics; \$3.5–5B |
			  | Power infrastructure | ≈10% | Transformers, UPS, backup generators |
			  | Construction and real estate | ≈10% | |
			  | Cooling | ≈4–5% | Liquid cooling for 1,000W+ chips; ≈\$1.5B |
		- **Major AI cloud contracts (sell-side comparison)**: the GCP–Anthropic deal (\$42.0B contract value, TPU v7) has an estimated year-1 EBIT margin of 37.5%, or 44.0% with 6-year depreciation. GB200/GB300-based neocloud deals for Microsoft, Meta and OpenAI (IREN, CoreWeave, Nebius, Nscale) are at ≈17–25%, and OCI–OpenAI (\$300B) at 37.1%.
		- **AI chip ownership, cumulative compute in H100 equivalents (2025Q4)**: Google ≈5.0M (≈3.8M of it TPUs), Microsoft ≈3.4M, Amazon ≈2.45M (≈1.0M Trainium), Meta ≈2.3M, Oracle ≈1.15M, China ≈1.1M (≈0.7M Huawei Ascend), xAI ≈0.55M, other ≈5.25M. Nvidia totals count sales from 2022 onward and TPU totals from 2023 onward.
	- ### Waymo — physical-world AI (BOND, citing YipitData)
		- Waymo went from 0% to **27% of San Francisco rideshare gross bookings** in 20 months (8/2023–4/2025). Uber fell from ≈65% to ≈55% and Lyft from ≈35% to ≈18%.
		- Co-CEO Tekedra Mawakana (1/2025): Waymo is creating "an end-to-end, very, very robust, and large end-to-end system that's multi-modal in its foundation so that perception planning and prediction can become even more robust than it is today."
		- Co-CEO Dmitri Dolgov (3/2025): "What we've done in San Francisco is prove to ourselves – and to the world – that not only does autonomy work, but it works at scale in a market and can be a viable commercial product."
	- ### Breakeven growth (BOND, market caps as of 2025-11-20)
		- Revenue growth needed over the next five years to justify each market cap, assuming an 8–9% cost of equity:
		- | Company | Market cap | Revenue growth, last 5 years | Growth needed, next 5 years |
		  |---|---|---|---|
		  | Alphabet | \$3.62T | 10.6% | **18.3%** |
		  | Meta | \$1.50T | 12.6% | 15.2% |
		  | TSMC | \$1.14T | 20.1% | 11.8% |
		  | Apple | \$4.01T | 2.4% | 20.0% |
		  | Microsoft | \$3.51T | 12.3% | 20.5% |
		  | Amazon | \$2.36T | 10.1% | 22.5% |
		  | NVIDIA | \$4.35T | 62.4% | 25.8% |
		  | Broadcom | \$1.61T | 20.4% | 39.8% |
		  | Tesla | \$1.30T | 15.5% | 86.4% |
		- Alphabet's other inputs: LTM revenue \$385.5B, net margin 32.2%, ROE 38.2%, breakeven revenue \$637B (\$893B with a 5-year wait).
