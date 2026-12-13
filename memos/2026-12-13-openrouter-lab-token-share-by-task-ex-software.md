tags:: [[OpenRouter]], [[model-usage-mix]], [[token-demand]], [[coding-agents]], [[OpenAI]], [[Anthropic]], [[$ANT]], [[$GOOGL]], [[Gemini]], [[DeepSeek]], [[Z.ai]], [[Tencent]], [[Xiaomi]], [[MiniMax]], [[Moonshot]], [[Qwen]], [[Alibaba]], [[$META]], [[Perplexity]], [[Voyage-AI]], [[TypeSafe]], [[open-weight-models]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-13
file-updated-at:: 2026-12-13

- ## OpenRouter: what each lab's tokens are used for, with and without software
	- **Source**: OpenRouter, [State of AI 2026](https://openrouter.ai/state-of-ai/2026?v=2#ch-1), chart "What each lab's tokens are used for: Share of each lab's tokens by task," data through November 30, 2026. The investor supplied the image and link. The start of the time window isn't shown on the chart. The task categories are OpenRouter's classification of requests.
	- **Headline**: software is the largest use for most labs, and the most coding-heavy are Chinese labs and Meta: Moonshot **72%**, Xiaomi and Meta **67%**, MiniMax **61%**, DeepSeek **60%**. The general-purpose labs with the *least* software share are **Google (17%)**, **Qwen (33%)** and **OpenAI (36%)**. **OpenAI's largest category is data (38%)**, not software.
	- **Specialists**: TypeSafe (99%) and Perplexity (97%) are almost entirely data, and Voyage AI is 100% retrieval.
	- Related:
		- [[2026-12-02-openrouter-token-share-by-task-gemini-neon-coding]]: the same breakdown by *model* for Google, OpenAI and Anthropic frontier models (November 18–29).
		- [[2026-12-04-openrouter-business-spend-share-openai-vs-anthropic-2026]]: OpenAI vs. Anthropic share of business spend on OpenRouter.
		- [[2026-12-11-wsj-openai-november-segment-misses-gpt-6-2-astra-gpt-6-3]]: OpenAI losing OpenRouter share to Gemini 4 Neon.
- ## Table 1: Share of Each Lab's Tokens by Task (as charted)
	- | Lab | Software | Data | Information | Assistance | Writing | Creative | Retrieval | Media | Other |
	  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
	  | **DeepSeek** | 60% | 9.6% | 12% | 6.4% | 3.9% | 5.7% | 0.1% | 1.3% | 0.7% |
	  | **OpenAI** | 36% | 38% | 12% | 6.4% | 4.2% | 0.6% | 1.3% | 1.2% | 0.9% |
	  | **Z.ai** | 56% | 15% | 13% | 6.3% | 3.5% | 4.8% | 0.1% | 0.8% | 0.7% |
	  | **TypeSafe** | 0% | 99% | 0% | 0% | 0% | 0% | 0% | 0% | 0.6% |
	  | **Anthropic** | 51% | 13% | 13% | 12% | 5.0% | 2.8% | 0.1% | 2.2% | 0.7% |
	  | **Google** | 17% | 31% | 10% | 9.1% | 9.0% | 21% | 0.9% | 2.2% | 0.4% |
	  | **Tencent** | 48% | 9.2% | 13% | 4.5% | 21% | 1.5% | 0.1% | 2.1% | 0.5% |
	  | **Xiaomi** | 67% | 3.5% | 7.4% | 7.3% | 2.8% | 12% | 0.0% | 0.5% | 0.3% |
	  | **MiniMax** | 61% | 5.9% | 11% | 6.1% | 4.0% | 0.6% | 1.4% | 0.5% | 8.8% |
	  | **Moonshot** | 72% | 6.4% | 11% | 5.1% | 2.8% | 1.3% | 0.0% | 0.4% | 0.8% |
	  | **Qwen** | 33% | 26% | 12% | 6.2% | 3.7% | 3.2% | 14% | 0.5% | 0.7% |
	  | **Meta** | 67% | 5.3% | 8.3% | 7.2% | 4.2% | 2.1% | 0.0% | 5.5% | 0.4% |
	  | **Perplexity** | 0.0% | 97% | 0.2% | 0.0% | 0.0% | 0.0% | 1.4% | 0.0% | 1.5% |
	  | **Voyage AI** | 0% | 0% | 0% | 0% | 0% | 0% | 100% | 0% | 0.2% |
	- **Rounding**: rows sum to 99.3–100.8% because the chart rounds each cell.
- ## Table 2: Non-Software Tokens, Renormalized (my math)
	- **Method**: drop the software column and divide each remaining cell by the sum of that row's eight non-software cells, so each row sums to 100%. The "Non-software share" column is that sum, as charted. Values of 10% or more are rounded to whole percents.
	- | Lab | Non-software share | Data | Information | Assistance | Writing | Creative | Retrieval | Media | Other |
	  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
	  | **DeepSeek** | 39.7% | 24% | 30% | 16% | 9.8% | 14% | 0.3% | 3.3% | 1.8% |
	  | **OpenAI** | 64.6% | **59%** | 19% | 9.9% | 6.5% | 0.9% | 2.0% | 1.9% | 1.4% |
	  | **Z.ai** | 44.2% | 34% | 29% | 14% | 7.9% | 11% | 0.2% | 1.8% | 1.6% |
	  | **TypeSafe** | 99.6% | 99% | 0% | 0% | 0% | 0% | 0% | 0% | 0.6% |
	  | **Anthropic** | 48.8% | 27% | 27% | **25%** | 10% | 5.7% | 0.2% | 4.5% | 1.4% |
	  | **Google** | 83.6% | 37% | 12% | 11% | 11% | **25%** | 1.1% | 2.6% | 0.5% |
	  | **Tencent** | 51.9% | 18% | 25% | 8.7% | **40%** | 2.9% | 0.2% | 4.0% | 1.0% |
	  | **Xiaomi** | 33.8% | 10% | 22% | 22% | 8.3% | **36%** | 0% | 1.5% | 0.9% |
	  | **MiniMax** | 38.3% | 15% | 29% | 16% | 10% | 1.6% | 3.7% | 1.3% | **23%** |
	  | **Moonshot** | 27.8% | 23% | **40%** | 18% | 10% | 4.7% | 0% | 1.4% | 2.9% |
	  | **Qwen** | 66.3% | 39% | 18% | 9.4% | 5.6% | 4.8% | **21%** | 0.8% | 1.1% |
	  | **Meta** | 33.0% | 16% | 25% | 22% | 13% | 6.4% | 0% | **17%** | 1.2% |
	  | **Perplexity** | 100.1% | 97% | 0.2% | 0% | 0% | 0% | 1.4% | 0% | 1.5% |
	  | **Voyage AI** | 100.2% | 0% | 0% | 0% | 0% | 0% | 100% | 0% | 0.2% |
	- **Bold**: the cell that stands out most for each general-purpose lab, relative to its peers.
- ## What the Renormalized Table Shows (my math)
	- **Each lab's non-software niche**:
		- **OpenAI**: data dominates, at **59%** of non-software tokens, the most of any general-purpose lab.
		- **Anthropic**: the most even split: data 27%, information 27%, **assistance 25%**. Assistance is the highest of any lab; Xiaomi and Meta are next at 22%.
		- **Google**: data 37% and **creative 25%**, the second-highest creative share after Xiaomi.
		- **Tencent**: **writing 40%**, by far the highest.
		- **Xiaomi**: **creative 36%**.
		- **Moonshot**: **information 40%**, the highest.
		- **Qwen**: **retrieval 21%**, the only general-purpose lab with meaningful retrieval. Data is 39%.
		- **MiniMax**: **"other" 23%**, unusually high.
		- **Meta**: **media 17%**, the highest.
		- **DeepSeek** and **Z.ai**: data and information lead, with no single standout.
	- **Information is broad**: it is 12–40% of non-software tokens for every general-purpose lab.
	- **The coding-heavy labs**: for Moonshot, Meta, Xiaomi, MiniMax and DeepSeek, less than 40% of tokens are non-software. Their non-software mix rests on a small base.
- ## Read-Through (my framing)
	- **Labs vs. their frontier models**: in the model-level chart two weeks ago, frontier models were 59–77% software (Claude Opus 5.5 59%, GPT-6.2 Sol 71%, Gemini 4 Neon 77%). At the lab level, OpenAI is only 36% software and Google 17%. The lab totals likely include smaller, cheaper models used for data processing and creative work, which pull the software share down (*my inference*). The time windows also differ.
	- **\$GOOGL**: Google's tokens on OpenRouter are mostly data, creative and writing. That fits the earlier finding that Gemini 4 Argon and 3.8 Flash are used mainly for writing and creative tasks, while Neon is a coding model.
	- **OpenAI**: data (38%) is its largest use, ahead of software. Bulk data tasks are usually price-sensitive and easy to move between providers, consistent with the quick switching described in the WSJ article (*my inference*).
	- **\$ANT**: Anthropic has the most even use mix among the large labs, and the highest assistance share. Coding is still half of its tokens.
	- **Most Chinese labs are coding models on OpenRouter**: Moonshot, Xiaomi, MiniMax, DeepSeek and Z.ai all put 56–72% of their tokens into software, so they compete there mainly as cheaper coding models. Tencent (48%) and Qwen (33%) are the exceptions.
	- **Caveats**:
		- **Shares, not volumes**: the chart shows each lab's mix, not how many tokens each lab processes, so it can't compare labs' size in any category.
		- **Tokens, not dollars**: coding tokens are often on pricier models, so spend mixes may differ.
		- **One gateway**: OpenRouter skews toward developers and startups, and doesn't reflect direct API or first-party app use.
		- **Categories**: OpenRouter's classifier, not defined on the chart. "Data" likely covers extraction and processing, but that isn't stated.
