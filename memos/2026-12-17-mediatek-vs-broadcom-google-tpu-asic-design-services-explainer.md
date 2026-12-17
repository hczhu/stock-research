tags:: [[$2454.TW]], [[MediaTek]], [[$AVGO]], [[Broadcom]], [[$GOOGL]], [[TPU]], [[ASIC]], [[custom-silicon]], [[ASIC-design-services]], [[turnkey]], [[chiplets]], [[SerDes]], [[$TSM]], [[Alchip]], [[GUC]], [[KYEC]], [[Morgan-Stanley]], [[Ming-Chi-Kuo]], [[YouTube]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-17
file-updated-at:: 2026-12-17

- ## MediaTek vs. Broadcom for Google's TPU: MediaTek can win this round, but it must re-earn its share every generation
	- **Source**: 矽說台灣 (Silicon Talk Taiwan), "[Google砍博通TPU，大摩估聯發科上看700億美元，接得住嗎？帶你看懂ASIC設計服務](https://www.youtube.com/watch?v=ByHeQMyFUjM)" ("Google cuts Broadcom's TPU, Morgan Stanley sees MediaTek reaching \$70B: can it deliver? A guide to ASIC design services"), YouTube. The video's date wasn't given. It previews Broadcom's December 9 earnings as upcoming, so it predates them. The investor supplied a summary with timestamps.
	- **The trigger**: Ming-Chi Kuo's November 20, 2026 report that Google cut 2027 orders for Broadcom's TPU variant by about **1 million units (~20%)** and shifted share toward MediaTek ([00:00](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=0)). See [[2026-11-20-kuo-google-cuts-2027-tpu-8i-shifts-to-8t]].
	- **The host's verdict**: MediaTek can execute and win this round, but its long-term share is never guaranteed ([10:01](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=601)).
		- **For**: MediaTek has the technology (its own high-speed interconnects) and delivered its first TPU on schedule in September 2026 ([10:05](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=605)).
		- **Against**: Google holds the leverage and may unbundle future generations further, so MediaTek has to re-earn its slice of every TPU generation ([10:13](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=613)).
	- Related:
		- [[2026-11-23-mediatek-google-tpu-v10-confidence-disaggregated-cost-model]]: Morgan Stanley and Bernstein on TPU v10 and Google's disaggregated cost model.
		- [[2026-11-15-google-tpu-openai-anthropic-orders-2029-mediatek-quillfish]]: Kuo's prior TPU plan through 2029.
		- [[2026-06-23-mediatek-google-tpu-v9-336g-serdes-broadcom-displacement]]: MediaTek's SerDes edge for TPU v9.
		- [[2026-11-02-mediatek-emib-yield-tsmc-backstop-second-asic-customer]]: MediaTek's packaging risk.
		- [[2026-09-05-circuit-broadcom-custom-asic-unmodelable-2027-peak-constraint]]: Broadcom's custom-ASIC outlook.
		- [[MediaTek-MTK-thesis]], [[TSMC-TSM-thesis]], [[Google-GOOGL-thesis]].
- ## What Google Pays an ASIC Contractor For
	- **The analogy**: Google is the owner who draws the architectural blueprint (how the compute units are arranged). Broadcom and MediaTek are general contractors who turn it into physical silicon ([01:19](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=79)).
	- | Capability | In the analogy | What it means |
	  | --- | --- | --- |
	  | **Physical design** | Construction drawings | Laying out, wiring and verifying tens of billions of transistors. This is what "Broadcom-designed" or "MediaTek-designed" refers to ([01:50](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=110)) |
	  | **Foundry clout** | Sourcing materials | Securing scarce TSMC wafer and advanced-packaging capacity. Large TSMC customers like Broadcom and MediaTek have more pull in the allocation queue ([02:12](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=132)) |
	  | **High-speed interconnects** | Plumbing and wiring | Interfaces linking the TPU to memory and to thousands of other TPUs. Without them, fast compute sits idle ([02:28](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=148)) |
	- **Why ASIC revenue looks so big**: in a **turnkey** model, the contractor pays TSMC for wafers and packaging up front and bills Google for the finished chip. Much of the revenue is pass-through material cost ([02:48](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=168)).
- ## Why Google Cut Broadcom Now
	- **Strategic: scale breaks single-sourcing**: for a decade TPUs were internal-only, and one contractor, Broadcom, was enough ([03:27](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=207)). Once Google began selling TPU capacity to outside customers at scale, such as Anthropic, a single source gave Broadcom too much pricing power and exposed Google to one vendor's engineering and capacity bottlenecks ([03:40](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=220)).
	- **Why a second contractor rather than doing it in-house**: building physical-design and high-speed I/O teams from scratch takes too long. A second contractor creates price competition and a second supply line right away ([03:56](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=236)).
	- **Why MediaTek qualified**: a decade building rare high-speed interconnect IP (**224G SerDes**), deep TSMC ties, and lower prices than Broadcom. Google split the 8th-generation TPU between the two ([04:20](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=260)).
	- **Tactical trigger: power and supply**: per Kuo, data-center power limits and tight supply chains led Google to prioritize frontier model R&D. It trimmed the pricier, high-end Broadcom variant and changed the mix rather than cutting total TPU demand ([04:49](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=289)).
	- **Broadcom isn't out**: it signed a long-term deal running through **2031** in April 2026, but its exclusivity is gone ([05:16](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=316)).
- ## The Numbers: Revenue Up, Gross Margin Down, Operating Margin Up
	- **MediaTek's TPU revenue** ([06:01](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=361)):
		- | Period | TPU revenue | Note |
		  | --- | --- | --- |
		  | Q4 2026 | ~\$2.5B | ~30% of quarterly revenue |
		  | 2027 | ~\$16B | Projected before the latest order shift |
		  | 2028 | \$48B | Morgan Stanley estimate |
		  | 2029 | \$70B | Morgan Stanley estimate, more than 3x MediaTek's current annual revenue |
	- **The gross-margin trap**:
		- **Gross margin falls by design**: pass-through TSMC wafer and packaging costs inflate revenue, so MediaTek's Q4 gross-margin guidance slipped from **46.3% to ~45%** just as TPU shipments began ([06:42](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=402)).
		- **Operating margin and profit dollars are what matter**: once physical design is done, R&D is spread across millions of chips, so the ASIC operating margin is above MediaTek's corporate average. The video expects company operating margin to rise from **16.1% (Q3 2026) to over 20% in 2027** ([07:05](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=425)).
		- **Alchip (世芯) as proof**: in Q3, Alchip's revenue more than **tripled** quarter over quarter while gross margin fell from **35% to 18%** on turnkey pass-through, yet operating profit more than **doubled** ([08:25](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=505)).
- ## The Real Risk: Disaggregation and Customer Leverage
	- **Dependence on Google's roadmap** is the real cost of the boom ([07:27](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=447)).
	- **From turnkey to self-managed (COT)**: Morgan Stanley projects that by **TPU v10**, Google may buy directly from TSMC and split the TPU into chiplets. Google would handle the core compute die itself and limit MediaTek mainly to the **I/O interconnect die** ([07:34](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=454)).
	- **What that does**: without pass-through materials, revenue per chip falls. That is already in Morgan Stanley's \$70B forecast. Every generation also reopens the negotiation over which pieces Google keeps and which it outsources ([07:54](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=474)).
- ## The Supply Chain: Contractors vs. Picks and Shovels
	- | Company | Role | Position |
	  | --- | --- | --- |
	  | **Alchip (世芯)** | ASIC contractor | Similar single-customer risk: Amazon projected at 80%+ of 2028 revenue ([08:21](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=501)) |
	  | **GUC (創意)** | TSMC-backed ASIC designer | Gains new entry points if Google slices TPU v10 into smaller chiplets and packaging pieces ([08:53](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=533)) |
	  | **TSMC** | Wafers and packaging | Wins regardless of who wins the design contract ([09:16](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=556)) |
	  | **KYEC (京元電)** | Testing | Wins regardless. More complex chips need longer test times; TPU projected to rise from **<2% to ~7%** of KYEC revenue in two years ([09:16](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=556)) |
- ## Two Signals to Watch (per the video)
	- **Broadcom's December 9 earnings**: if Broadcom keeps its guidance to double AI revenue, Google is still scaling total spend and only shifting the mix. A Broadcom cut without a MediaTek raise would signal real end-demand weakness ([10:22](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=622)).
	- **MediaTek's second-generation AI chip (Q1 2028 ramp)**: its largest die is reportedly already **2–3 weeks behind schedule**. Whether MediaTek closes that gap will decide whether it keeps its next-generation share ([10:40](https://www.youtube.com/watch?v=ByHeQMyFUjM&t=640)).
- ## Read-Through (my framing)
	- **\$2454.TW**: judge the TPU ramp on operating profit dollars, not gross margin. A falling gross margin during the ramp is the expected result of turnkey pass-through, as Alchip's Q3 shows.
	- **A tension with the November 23 memo**: Morgan Stanley there expected MediaTek's revenue per chip to *rise* as its role expands. Here, a COT shift by TPU v10 would *lower* revenue per chip, with MediaTek mainly on the I/O die. The two can both hold if MediaTek takes more pieces while losing pass-through materials, but per-chip revenue and per-chip profit should be tracked separately (*my inference*).
	- **\$AVGO**: the loss is exclusivity and pricing power on Google, not the account. The 2031 deal keeps Broadcom in, but every TPU generation is now a competitive bid.
	- **Follow-up**: this memo doesn't include Broadcom's December 9 results. Check them against the first signal above.
	- **Caveats**: a YouTube explainer built on Kuo's survey and Morgan Stanley estimates, neither supplied directly. The schedule slip on MediaTek's second-generation die is reported, not confirmed.
