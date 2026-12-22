tags:: [[OpenAI]], [[ChatGPT-Wallet]], [[Dots]], [[agentic-commerce]], [[payments]], [[$JPM]], [[JPMorgan]], [[$V]], [[Visa]], [[$MA]], [[Mastercard]], [[$AXP]], [[Stripe]], [[Stripe-Link]], [[$META]], [[Muse]], [[Instinct]], [[$GOOGL]], [[Gemini]], [[AP2]], [[$SHOP]], [[tokenization]], [[virtual-cards]], [[The-Information]], [[ai-model:Opus5.6]], [[ai-effort:medium]]
file-created-at:: 2026-12-21
file-updated-at:: 2026-12-21

- ## Agentic payments: five ways to let an AI agent pay, and OpenAI's bet on a wallet built with the card industry
	- **Main source**: Yueqi Yang, "JPMorgan in Talks With AI Firms to Integrate Card Payments by Personal Agents," The Information, December 7, 2026. The investor supplied the text. Other sources are linked where used.
	- **Thesis**: the approaches differ mainly in **whose credential the agent pays with**, which decides who can see the purchase, who approves it and who controls the customer. Stripe leads today with virtual cards that sit between the shopper's card and the merchant. **OpenAI went the other way: its ChatGPT Wallet was built with Chase, Visa, Mastercard and American Express, uses the shopper's own card, and leaves the sale with the merchant.** Volumes are still tiny.
	- Related:
		- [[2026-11-19-stratechery-eric-seufert-agentic-commerce]]: who controls discovery and checkout, and why percentage fees are hard to charge.
		- [[2026-07-09-mad-podcast-emily-sands-stripe-agentic-commerce-token-fraud]]: Stripe's own pitch for Link as the agent wallet.
		- [[2026-10-13-businessweek-meta-muse-openai-dots-agent-business-models]]: how Muse and OpenAI's dots plan to make money.
		- [[2026-07-17-ai-liability-agents-google-visa-carrier-publisher]]: who is liable for an agent's mistakes.
- ## The Competing Approaches
	- | Approach | Who uses it | What the agent pays with | Main advantage | Main problem |
	  | --- | --- | --- | --- | --- |
	  | **1. Shopper gives the agent a card number** | Any agent | The real card number | Works without any integration | Least secure. JPMorgan has been **declining** these transactions when it detects them |
	  | **2. Virtual card (Stripe)**, the prevailing method | Meta's Muse and Instinct, through Stripe Link or Shopify's Shop Pay | A **single-use card issued by Stripe**, funded by the shopper's real card | Works today, and the agent never sees the real card | **Two cards for one purchase**. The shopper's bank sees a charge from Stripe (the descriptor names the merchant), which complicates fraud checks, disputes and category rewards |
	  | **3. Network tokens (Visa, Mastercard)** | Authorized agents. Adoption is still low among merchants, AI companies and some banks | A **digital substitute for the shopper's own card** | One card and one transaction, so the bank and network keep their view | Needs many parties to adopt. JPMorgan **hasn't allowed** Visa and Mastercard to tokenize Chase cards for agents |
	  | **4. Direct bank integration (JPMorgan)** | OpenAI is the first. JPMorgan is in talks with several other leading AI firms | The Chase card, linked and verified in **Chase's own app** | The bank controls identity checks and authorization | Has to be negotiated agent by agent |
	  | **5. AI company's own wallet** | **OpenAI** (ChatGPT Wallet); **Google** (Gemini with Google Pay) | Tokens tied to the shopper's card | The AI company owns the approval step and the shopper relationship | Depends on banks, networks and merchants' bot defenses |
	- **The categories overlap**: OpenAI's wallet combines 3, 4 and 5. Stripe isn't tied to virtual cards either: [its Link tool for agents](https://github.com/stripe/link-cli) can return a Visa, Mastercard or American Express agent token **or** a single-use virtual card.
- ## OpenAI's Role and Approach
	- **OpenAI has changed models**, from hosting the checkout to supplying the wallet:
		- | | Instant Checkout (September 2025) | ChatGPT Wallet (November 13, 2026) |
		  | --- | --- | --- |
		  | **Where the purchase happens** | Inside ChatGPT | On the **merchant's existing checkout page**, filled in by the user's dot (OpenAI's personal agent) |
		  | **Built with** | Stripe, using their Agentic Commerce Protocol (ACP) | American Express, Chase, Mastercard and Visa |
		  | **Merchant work** | Integrate with the protocol | None required, though firewalls and fraud tools can block the agent |
		  | **OpenAI's cut** | A merchant fee, reportedly 4% per Eric Seufert | **None at launch** |
		  | **Outcome** | Scaled back in March 2026. OpenAI said it was ["moving to Apps"](https://www.digitalcommerce360.com/2026/03/06/openai-shifts-checkout-plans-agentic-commerce-strategy/) run by merchants | Early rollout |
	- **How a purchase works** ([OpenAI's announcement](https://openai.com/index/introducing-chatgpt-wallet/)):
		- **Add a card once.** Chase customers verify their identity and approve the link in the Chase app.
		- **Approve every purchase.** The user reviews the items, total and card, then confirms with Face ID or a fingerprint.
		- **Pay with a token.** After approval, the card network supplies a substitute card number, security code and expiration date. Neither the agent nor the merchant sees the real card details.
	- **What OpenAI takes on, and what it doesn't** ([wallet terms](https://openai.com/policies/chatgpt-wallet-terms/), [privacy notice](https://openai.com/policies/chatgpt-wallet-privacy-notice/)):
		- **The merchant is the seller and merchant of record.** OpenAI says it is not a bank, issuer, network or merchant, and doesn't hold funds.
		- **OpenAI disclaims liability** for purchases and payments. Unauthorized charges go to the card issuer, and refunds go to the merchant.
		- **It keeps the evidence.** OpenAI records the items the user approved and can share that with the issuing bank in a dispute. This addresses the banks' main complaint about virtual cards, that they can't see what was bought.
		- **It sees the purchase data**: merchant, items, amount and order status. It says it doesn't sell wallet data or share it for targeted advertising.
	- **The next step is autonomy**: OpenAI expects users to be able to delegate purchases entirely within set spending limits, categories or time periods. It gave no date. Today's Chase setup requires explicit approval of each purchase, so full delegation would need Chase to loosen that rule (*my inference*).
	- **Limits today**:
		- US only, for ChatGPT Plus and Pro users who have a dot. It launched for Pro only. Chase debit cards and virtual cards aren't supported.
		- **OpenAI's [help page](https://help.openai.com/en/articles/20001654-making-purchases-with-chatgpt-wallet) says the wallet is "temporarily unavailable"** (seen December 21, 2026). It gives no reason or return date.
	- **An open question on Chase cards**: OpenAI says the card network supplies the token, while The Information says JPMorgan hasn't let Visa and Mastercard tokenize Chase cards for agentic payments. Neither explains how Chase cards are handled in the wallet.
- ## How the Others Are Positioned
	- **JPMorgan**: the biggest US credit card issuer wants to verify the cardholder and authorize the purchase itself. Saad Khatri, managing director of payments, leads the effort. The bank still bans outside agents from accessing Chase **bank accounts**, and customers who share logins bear the losses.
	- **Stripe**: has the lead in usage because its method works on today's card rails. It is also testing a way for AI companies to earn money: merchants that opt in would pay the agent's developer a referral fee of **up to 50%** of the purchase price ([Dealroom, citing The Information](https://dealroom.co/news/183785-stripe-tests-50-referral-fees-as-agents-spend-20m-via-link/)). This is a private preview.
	- **Visa and Mastercard**: a person familiar with Mastercard's thinking said virtual cards could let Stripe **route payments over another network and divert fees**, and give it sway over standards. Mastercard says the methods can coexist but expects tokens to win. Stripe says it consulted the networks ([Dealroom, citing The Information](https://dealroom.co/news/info-voizvi-stripes-ai-shopping-lead-puts-card-giants-on-edge/)).
	- **Meta (Muse) and Instinct**: both rely on wallets run by others. A direct JPMorgan link would make payments smoother and reduce their dependence on Stripe.
	- **Google**: the closest match to OpenAI. [Gemini buys through Google Pay](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) using its Agent Payments Protocol (AP2) and Mastercard and Visa tokens, with American Express coming. Google already allows **pre-approval and a hard spending cap**, which OpenAI has only said it plans.
- ## Volumes Are Still Tiny
	- Stripe Link processed **\$20M** of agent purchases from Black Friday to Cyber Monday 2026. Stripe's total volume in the same period of 2025 was **\$40B**, so agents were about **0.05%** of that (*my math*, comparing different years).
	- The \$20M covers Link only, not all agent shopping.
- ## What to Watch
	- Whether Meta, Instinct or others sign with JPMorgan, and whether other big issuers follow.
	- Whether JPMorgan opens Chase cards to Visa and Mastercard agent tokens. That would remove a large gap in the networks' approach.
	- When ChatGPT Wallet returns, whether OpenAI adds spending limits without per-purchase approval, and whether it starts charging a fee.
	- Who pays when an agent buys the wrong thing. OpenAI's terms leave that to the shopper, the issuer and the merchant.
