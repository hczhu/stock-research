tags:: [[J.P.-Morgan]], [[CIO-survey]], [[enterprise-software]], [[IT-budgets]], [[SaaS]], [[Anthropic]], [[$ANT]], [[OpenAI]], [[$MSFT]], [[$AMZN]], [[AWS]], [[$GOOGL]], [[GCP]], [[$SNOW]], [[Snowflake]], [[Databricks]], [[$PLTR]], [[$NOW]], [[$WDAY]], [[$CRM]], [[$ORCL]], [[$SAP]], [[$ZM]], [[$ADBE]], [[$TWLO]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-11
file-updated-at:: 2026-12-11

- ## J.P. Morgan CIO survey: existing customers plan the biggest 2027 spending increases for frontier AI labs, while Adobe and Twilio fall deepest into contraction
	- **Source**: J.P. Morgan Research, "Application Software and Cloud Spending – Installed Base," page 13 of a CIO survey deck. The question: "Please indicate your organization's 2027 [and 2026] spending plans for the following SOFTWARE providers?" The investor supplied the chart and an accompanying explanation. The survey date and sample size aren't shown.
	- **The metric**: **installed-base net spending intent**, the share of a vendor's *current* customers planning to increase spending minus the share planning to decrease it. Positive means net expansion, negative means net contraction. It is calculated only among current users of each vendor, for each period.
	- **Headline (per the explanation)**: enterprise IT budgets are concentrating incremental dollars in **AI model labs, select AI-leveraged platforms and hyperscalers**. Legacy application software and point solutions are fighting over flat or shrinking budgets.
	- Related:
		- [[2026-12-11-x-post-walrath-saas-renewal-leverage-threat-of-ai-replacement]]: the same day's argument that the threat of AI replacement is squeezing renewals at Salesforce, Workday and Adobe.
		- [[2026-12-11-wsj-openai-november-segment-misses-gpt-6-2-astra-gpt-6-3]]: OpenAI's November misses, for contrast with the labs' lead here.
- ## The Data
	- | Vendor | 2026 plan | 2027 plan | Change (pts) | Chart highlight |
	  | --- | --- | --- | --- | --- |
	  | **Frontier AI Model Labs** | 66% | **76%** | **+10** | Circled in red |
	  | Microsoft | 54% | 55% | +1 | — |
	  | Amazon AWS | 43% | 40% | −3 | — |
	  | Snowflake | 42% | 33% | −9 | Peach |
	  | Databricks | 43% | 33% | −10 | Peach |
	  | Google Cloud Platform | 18% | 21% | +3 | Green |
	  | **Palantir** | 10% | **19%** | **+9** | Circled in red |
	  | ServiceNow | 14% | 17% | +3 | Green |
	  | Workday | 10% | 7% | −3 | Peach |
	  | Salesforce | 9% | 7% | −2 | Peach |
	  | Oracle | −2% | 3% | +5 | — |
	  | **SAP** | −11% | 2% | **+13** | — |
	  | Zoom Video | −13% | −8% | +5 | — |
	  | Adobe | −9% | **−14%** | −5 | — |
	  | **Twilio** | −2% | **−14%** | **−12** | — |
	- **Reading the colors**: J.P. Morgan's highlights roughly group accelerating AI names (red circles), gaining platforms (green) and decelerating data and SaaS leaders (peach). The chart doesn't include a legend for them; the grouping follows the explanation.
- ## The Groups (per the explanation)
	- **AI accelerators**:
		- **Frontier AI model labs** lead the whole survey by a wide margin and are still accelerating.
		- **Palantir** nearly doubles its net intent, the sharpest upturn among named software vendors.
	- **Hyperscalers and resilient platforms**:
		- **Microsoft** is second overall and edges up.
		- **AWS** stays high at 40%, slightly lower than in 2026.
		- **GCP** and **ServiceNow** each gain 3 points.
	- **Decelerating data and SaaS leaders**:
		- **Snowflake and Databricks** still have strong expansion intent, but each loses 9–10 points.
		- **Workday and Salesforce** stay slightly positive but lose momentum.
	- **Legacy rebounds vs. deepening contractions**:
		- **SAP and Oracle** swing from net contraction to slightly positive. SAP's +13 points is the largest rebound.
		- **Zoom** improves but remains in contraction.
		- **Adobe and Twilio** are at the bottom for 2027. Twilio's −12 points is the steepest decline.
- ## Memo Calculations (my math)
	- **Ranking by change**: SAP +13, Frontier labs +10, Palantir +9, Oracle +5, Zoom +5, GCP +3, ServiceNow +3, Microsoft +1, Salesforce −2, AWS −3, Workday −3, Adobe −5, Snowflake −9, Databricks −10, Twilio −12.
	- **Breadth**: 8 of 15 improve and 7 decline. Of the five vendors in net contraction in 2026, SAP and Oracle turn positive, Zoom improves but stays negative, and Adobe and Twilio get worse.
	- **The data-platform decline is shared**: Snowflake and Databricks fall almost identically, to the same 33%. That points to something common to the category (budget shifting toward model labs, or cost optimization after a strong 2026) rather than one vendor losing to the other (*my inference*).
	- **Frontier labs vs. hyperscalers**: the labs' 76% is 21 points above Microsoft and 36 above AWS. Part of the hyperscalers' AI spend runs through the labs' models, so the two aren't fully separate wallets (*my inference*).
- ## Read-Through (my framing, not J.P. Morgan's)
	- **\$ANT and OpenAI**: the labs' 76% shows broad demand, but the survey treats them as one category. OpenAI's November shows that individual labs can still lose share fast within a growing category. Read this as category demand, not as support for any one lab.
	- **\$SNOW**: a 9-point drop to 33% is a deceleration in *intent*, still well above application software. It is worth comparing against Snowflake's next product-revenue guide (see [[Snowflake-SNOW-thesis]]).
	- **\$NOW and \$PLTR vs. \$CRM and \$WDAY**: platforms positioned as AI workflow or decision layers are gaining, while seat-based systems of record are fading. That fits Walrath's renewal-leverage argument for Salesforce and Workday (see [[ServiceNow-NOW-thesis]]).
	- **\$ADBE and \$TWLO**: the deepest contraction, and worsening. Both sell products (creative tools, messaging APIs) that AI could make cheaper or replace with model-native tools (*my inference*).
	- **\$GOOGL**: GCP is accelerating, though from a much lower installed-base intent than Microsoft or AWS (see [[Google-GOOGL-thesis]]).
	- **\$SAP and \$ORCL**: a rebound from net contraction to barely positive. It could reflect ERP and database migration cycles more than AI; the chart doesn't say.
	- **Caveats**:
		- **Different bases**: each vendor's figure is among its own current customers. A small, enthusiastic installed base (likely for frontier labs and Palantir) can produce a high number that represents fewer dollars than a lower figure for Microsoft.
		- **Direction, not size**: net intent counts customers, not dollars. A customer planning a 1% increase counts the same as one planning to double spending.
		- **What "2026 plan" means**: it is unclear whether the 2026 figures come from the same survey or from a year-earlier one.
		- **Unknowns**: sample size, survey timing and respondent mix aren't shown, and the explanation's framing may go beyond what J.P. Morgan wrote.
