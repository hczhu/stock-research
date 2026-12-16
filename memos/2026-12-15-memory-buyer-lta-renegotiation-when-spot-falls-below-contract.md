tags:: [[DRAM]], [[memory-cycle]], [[LTA]], [[procurement]], [[spot-price]], [[contract-price]], [[DDR5]], [[HBM]], [[$MU]], [[Micron]], [[SK-hynix]], [[Samsung]], [[X-post]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-16
file-updated-at:: 2026-12-16

- ## A former memory buyer: when spot prices fall below the LTA, buyers renegotiate, so LTAs don't guarantee ASPs or margins
	- **Source**: X post by Sirin ([@SupplyRadarX](https://x.com/SupplyRadarX), "供应链雷达," Supply Chain Radar), December 15, 2026, about 18K views, written in Chinese and translated here. The post's own link wasn't supplied. Chinese version: [[2026-12-15-memory-buyer-lta-renegotiation-when-spot-falls-below-contract-zh]]. It answers [@ShanghaoJin](https://x.com/ShanghaoJin) (Herman Jin), who wrote that DRAM spot prices were falling "terrifyingly" fast, asked whether buyers would renegotiate now that LTA prices are above spot, and said they never understood why memory makers sell a commodity under LTAs. The investor supplied the text, including replies.
	- **Who Sirin is**: someone who has been through several memory cycles on the **purchasing side**, per the post. The employer isn't named.
	- **Thesis (Sirin's)**: "I wouldn't assume that because the memory makers have signed a lot of LTAs, ASPs and gross margins for the next few quarters are guaranteed." When supply and demand change, "many previously agreed commercial terms can be brought back to the negotiating table."
	- Related:
		- [[2026-11-26-samsung-sk-hynix-lta-advance-payments-contract-liabilities]]: whether Samsung's and SK hynix's LTAs are really more binding, judged from their balance sheets.
		- [[2026-11-05-veteran-investor-memory-pe3-not-cheap-lta-skepticism]]: another LTA skeptic.
		- [[2026-06-03-memory-two-tier-market-and-ltas]]: the case that LTAs turn memory into a two-tier, supply-security market.
		- [[2026-11-25-memory-cycle-top-three-consensus-blindspots-bear-case]]: the memory-cycle bear case.
		- [[DRAM-memory-ssd-index-thesis]]: LTA coverage as a re-rating driver.
- ## What an LTA Actually Locks (Sirin)
	- **Not necessarily price**: an LTA often locks **capacity, purchase volume and supply priority** rather than price. It depends on the contract's terms.
- ## How a Buyer Responds as Spot Falls Below the LTA Price (Sirin)
	- | Stage | What the buyer does |
	  | --- | --- |
	  | **Spot slightly below the LTA** | Usually does **not** ask for a price cut right away. The memory maker supported the buyer with capacity and deliveries during the shortage, and a long-term partnership has to weigh both sides' interests. "Fortunes turn," and with only a few memory makers, the buyer's options are limited anyway |
	  | **Spot keeps falling and the gap widens** | Collects quotes from every memory maker, distributor and the spot market. Raises the gap with the maker's sales and account managers: here is the market price for the same spec, here is yours, shouldn't the difference be considered? |
	  | **Market falls further** | Opens a formal **cost-down negotiation** on the LTA price |
- ## The Toolkit for Recovering the Price Gap (Sirin)
	- **Future POs**: new purchase orders use the renegotiated price.
	- **Open POs**: orders placed but not yet delivered are repriced.
	- **Rebates or credit notes**: compensate for part of the gap.
	- **Price support elsewhere**: if the maker can't easily cut one part's price, it offers **special prices on other parts** or **price support on new projects**.
	- **Quarterly terms**: renegotiate quarterly prices, volumes and pickup schedules.
	- **Shift allocation**: within what the contract allows, move volume between memory makers.
	- **The buyer's goal**: lower *total* purchasing cost. The buyer doesn't need the LTA price itself rewritten if other ways get there.
- ## What Decides How Much the Buyer Wins (Sirin)
	- The LTA's original terms.
	- The buyer's purchase volume and importance to the memory maker.
	- The buyer's alternative suppliers.
	- **The maker's own incentive**: if a customer pays above market for long, its end products can't compete. If it loses projects as a result, the memory maker loses future shipments and market share.
- ## What Matters More Than LTAs (Sirin)
	- Actual supply and demand.
	- Inventory levels at memory makers and in the channel.
	- Capacity utilization.
	- Real end demand.
- ## Replies (selected)
	- **Why DDR5 is slowing (Sirin, in a reply)**: not only seasonality.
		- Earlier price increases were so large they started to suppress demand.
		- PC OEMs and module makers have built up inventory and face year-end destocking.
		- Demand for phones and other consumer electronics has fallen a lot, especially in H2. Mobile DRAM inventory keeps building, so memory makers may adjust their product mix (the reply is cut off).
	- **@ChenForrest (agrees, from experience)**: for standard products, an LTA mainly lets both sides justify decisions internally and reduce near-term uncertainty. If prices rise a lot and the LTA volume is large, the memory maker also goes back to raise prices, unless the two sides have decided to stop working together.
	- **Pushback: this cycle is different**:
		- **@suntech779041**: spot-market parts can't be used in high-performance AI servers, and high-density memory isn't available on spot. That is the new demand absorbing makers' capacity.
		- **@xulandi1**: "How do you cut the price of HBM when there's no spot market for it?"
		- **@Danwlfn** (translated from Korean): the argument may hold for LTAs on products that trade on spot, but differs for products that don't.
		- **@hoho0601**: isn't the spot price still well above the futures price?
	- **Advance payments (@5T2L81VDVeeO9x7, translated from Korean)**: what's new this cycle is **upfront payment**. A buyer that pays it and then walks away forfeits it, so memory makers can plan with more confidence. If LTAs are 50% of business from 2027 to 2030, makers can plan accordingly (the reply is cut off).
	- **Others**: "99% of analysts have never worked in purchasing."
- ## Read-Through (my framing)
	- **LTAs are softer than "contracted revenue" suggests**: by Sirin's account, buyers can claw back price through open-PO repricing, rebates, credit notes and price support on other parts, without the headline LTA price changing. Reported LTA prices could therefore overstate realized ASPs in a downturn.
	- **Where this applies, and where it doesn't**: the argument is strongest for **standard DRAM and NAND that trade on spot** (DDR5 for PCs, mobile DRAM). It is weakest for **HBM** and high-density server parts, which have no spot market, and for LTAs with large **advance payments**, where walking away has a cost. This matches the repliers' pushback and the balance-sheet test in [[2026-11-26-samsung-sk-hynix-lta-advance-payments-contract-liabilities]].
	- **Signals to watch**:
		- the gap between spot and contract prices;
		- channel and module-maker inventory;
		- memory makers' gross margin against contract-price trackers;
		- disclosures of rebates, credit notes or changes in contract liabilities;
		- the product mix shifting toward server and HBM.
	- **The DDR5 slowdown cause matters**: Sirin points to demand destruction from high prices and consumer-electronics inventory, not just seasonality. If so, the consumer segment weakens first while AI server demand holds, splitting the memory market further.
	- **Caveats**: one buyer's experience from earlier cycles. Sirin doesn't name an employer or contract sizes, and this cycle's LTAs, with prepayments and AI-server demand, may differ from the ones Sirin negotiated.
