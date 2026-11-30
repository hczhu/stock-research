tags:: [[$NET]], [[Cloudflare]], [[Anthropic]], [[$ANT]], [[accounting]], [[revenue-recognition]], [[gross-vs-net]], [[channel-partners]], [[cloud-marketplaces]], [[$AMZN]], [[$MSFT]], [[$GOOGL]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-11-30
file-updated-at:: 2026-11-30

- ## Cloudflare vs. Anthropic: who books the channel partner's cut, and where
	- **Sources**:
		- Cloudflare's FY2025 [10-K](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000016/cloud-20251231.htm) (filed February 26, 2026) and Q3 2026 [10-Q](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000061/cloud-20260930.htm) (filed November 5, 2026).
		- Anthropic's final prospectus ([424B4](https://www.sec.gov/Archives/edgar/data/2130357/000162828026074944/anthropicpbc-424b4.htm), November 19, 2026), as summarized in [[2026-10-26-anthropic-s1-notes]].
	- **Thesis**: the two companies use opposite treatments for revenue sold through partners.
		- **Anthropic** reports cloud-marketplace sales **gross**, at the full price the end customer pays, and **expenses** the cloud provider's fee (about 35% of marketplace revenue in 2026) in sales, marketing and partnerships.
		- **Cloudflare's** channel policy points to **net** treatment: revenue is what the partner pays Cloudflare, so the partner's margin **never appears in revenue or expenses**.
		- **Why it matters**: neither puts the partner's cut in cost of revenue, but they produce very different revenue, gross margin and operating-expense lines for the same economics (see the example below).
		- **Not disclosed**: Cloudflare's filings don't mention cloud marketplaces such as Azure or AWS at all, so its marketplace treatment specifically is unknown.

- ## Partner relationships
	- | | **Cloudflare** | **Anthropic** |
	  | --- | --- | --- |
	  | Main indirect channel | **Channel partners**: managed service providers, resellers, distributors and global system integrators, plus hosting partners for self-serve plans | **Cloud providers**: AWS (Bedrock), Google Cloud and Microsoft Azure (Foundry), under a **joint go-to-market** approach. Also systems integrators and software partners |
	  | Other channels | Direct inside and field sales for Enterprise plans; web self-service for pay-as-you-go | Direct enterprise sales; self-serve API; consumer subscriptions |
	  | Who holds the end-customer contract | The partner typically places its own order: "Channel partners generally receive an order from an end-customer prior to placing an order with the Company" | Anthropic: it "establish[es] **direct contractual relationships with our customers** while paying a fee to each CSP" |
	  | Who sets the end price | Not stated. In a reseller model the partner normally sets its resale price | Anthropic: pricing control is one of the reasons it gives for being the principal |
	  | Credit and collection risk | "Payment from channel partners is **not contingent on the partner's collection from end-customers**": the partner carries collection risk | The CSPs "bill end customers, collect payments on our behalf, and remit such amounts to us, **net of applicable platform and other fees**." Receivables are concentrated with the CSPs (52% of net receivables at September 30, 2026) |
	  | Size of the channel | Not quantified in the filings | **44%** of 9M 2026 revenue through CSP marketplaces (47% in 2025) |
	  | Partner as competitor | Some cloud providers compete with Cloudflare's network and security products | All three CSPs sell competing models (Gemini, Nova, Azure OpenAI and in-house models), and Amazon and Google are large shareholders |

- ## Accounting treatment
	- | Item | **Cloudflare** | **Anthropic** |
	  | --- | --- | --- |
	  | Revenue through partners | **Net (memo's reading of the policy)**: recorded "at the net sales price, which is the transaction price," and the partner's order is the contract | **Gross**: Anthropic is the **principal**. It has a direct customer contract, primary responsibility for the service, and pricing control, and the CSPs "never take control of the service" |
	  | Partner's cut | Not in revenue or expenses | Expensed in **sales, marketing, and partnerships**. Channel-partner fees drove a **\$4.8B** increase in 9M 2026 |
	  | Effect on gross margin | Measured on the smaller net revenue base. With the same delivery cost, the margin is **lower** than under gross reporting | The fee sits below gross profit, and the margin is measured on the larger gross base, so it looks **higher** |
	  | Effect on revenue | Lower reported revenue (the partner's margin is excluded) | Higher reported revenue (the full end-customer price) |
	  | Effect on operating expenses | No partner-fee expense | Sales and marketing is mostly channel fees: at least about 73% of functional S&M in 9M 2026 |
	  | Cash vs. revenue | Cash roughly equals revenue | Revenue is gross, but cash arrives **net of the CSP fee** |
	  | Sales commissions to employees | Commissions to **its own salespeople** on direct and channel deals are capitalized and amortized into sales and marketing over about three years (initial contracts) | Personnel costs are in Personnel (by-type view) or the functional lines in Note 8 |
	  | Other channel-related costs | **Credit card fees** are in cost of revenue | **Payment processing and platform fees** are in other operating and administrative |
	  | Marketplace fees specifically | **Not disclosed**: Cloudflare's filings don't mention cloud marketplaces | Disclosed as channel-partner fees |
	- **What Cloudflare's sales and marketing contains** (10-K): employee costs, sales commissions, marketing programs, certificate-authority costs and bandwidth and co-location costs for **free** customers, travel and overhead. **No partner-fee line**, which fits the net treatment.

- ## The same deal under both treatments (memo calculation, illustrative)
	- **Example**: an end customer pays **\$100** through a partner that keeps **\$35**. Delivering the service costs **\$15**.
		- | Line | Gross (Anthropic-style) | Net (Cloudflare-style) |
		  | --- | --- | --- |
		  | Revenue | **\$100** | **\$65** |
		  | Cost of revenue | \$15 | \$15 |
		  | Gross profit | \$85 | \$50 |
		  | **Gross margin** | **85%** | **77%** |
		  | Partner fee in sales and marketing | \$35 | — |
		  | Profit after cost of revenue and partner fee | **\$50** | **\$50** |
		  | Profit as % of revenue | 50% | 77% |
	- **The point**: the cash and the profit are identical. But gross reporting shows **54% more revenue** and a **higher gross margin**, offset by much heavier sales and marketing. Net reporting shows less revenue but higher margins **below** gross profit.
	- **Comparing them**:
		- **Revenue multiples**: Anthropic's are inflated by gross reporting compared with a net reporter.
		- **Sales and marketing as % of revenue**: these aren't comparable; Anthropic's is mostly a pass-through fee.
		- **Gross margin**: comparable in concept, but Anthropic's is on a larger revenue base. This is why "Channel-Adjusted Margin" in [[2026-10-26-anthropic-s1-notes]] restates Anthropic's revenue net of fees (roughly \$13.5–14.3B vs. \$16.3B reported for H1 2026).

- ## Why the treatments differ (memo's reading)
	- **The accounting follows the contract**: under ASC 606, the question is who controls the service before it reaches the end customer.
		- **Anthropic** keeps the customer contract and the price even inside a cloud marketplace, so it's the principal. The CSP is a billing and distribution agent paid a fee.
		- **Cloudflare's** channel partners buy and resell, so the partner is Cloudflare's customer.
	- **The size of the cut drives how much it matters**:
		- **Cloudflare**: standard cloud-marketplace fees for SaaS listings are low, about **3%** at Azure and AWS for most transactable listings (industry norm, not from Cloudflare's filings; private-offer terms vary). So even gross treatment with an expensed fee would barely move its margins.
		- **Anthropic**: the CSP fee is about **35%** of marketplace revenue, and marketplaces are about 44% of revenue. That moves revenue by roughly **15% of the total** (memo calculation: 35% × 44%).
	- **Different bargaining power**: a ~35% take, against the ~3% typical for SaaS listings, reflects more than billing. The CSPs supply field sales teams, committed-spend drawdown, data residency inside the customer's cloud, and the compute itself ([[2026-11-04-expert-call-aws-bedrock-sales-motion-anthropic-economics]]). Cloudflare's partners mostly add services and regional reach.
	- **What to check**: whether Cloudflare sells meaningfully through cloud marketplaces, and on what terms. Its filings don't say. Its investor relations team or earnings-call Q&A would be the place to ask. The repo's NET earnings notes ([[NET-2026-Q3]]) don't cover it.
