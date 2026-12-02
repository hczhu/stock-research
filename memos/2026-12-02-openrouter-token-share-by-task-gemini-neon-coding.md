tags:: [[OpenRouter]], [[$GOOGL]], [[Gemini]], [[Gemini-Neon]], [[OpenAI]], [[Anthropic]], [[$ANT]], [[coding-agents]], [[token-demand]], [[model-usage-mix]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-02
file-updated-at:: 2026-12-02

- ## OpenRouter: 77% of Gemini 4 Neon's tokens go to coding, more than any OpenAI or Anthropic model shown
	- **Source**: OpenRouter chart "77% of Gemini 4 Neon tokens are being used in coding / software tasks," showing share of tokens by task category for selected models on OpenRouter, **November 18–29, 2026** (user-provided image; [openrouter.ai/data](https://openrouter.ai/data)). The categories are OpenRouter's classification of requests.
	- **Thesis (OpenRouter's data)**: Google's **Gemini 4 Neon** is now mainly a coding model on OpenRouter. **77%** of its tokens are software tasks.
		- **Other frontier models**: OpenAI's GPT-6.2 Sol has **71%** and GPT-6.2 Astra **65%**. Anthropic's **Claude Opus 5.5** has **59%**.
		- **Google's other models** are used mostly for other work. **Gemini 4 Argon** and **Gemini 3.8 Flash** spend only 28% and 20% on software and are dominated by **writing and creative** tasks (33–37%).

- ## The data
	- | Lab | Model | Software | Writing / Creative | Data | Information | Other |
	  | --- | --- | --- | --- | --- | --- | --- |
	  | Google | **Gemini 4 Neon** | **77%** | ~3% (unlabeled; memo estimate) | 6% | 9% | 5% |
	  | Google | Gemini 4 Carbon | **65%** | 10% | 10% | 12% | ~3% (unlabeled; memo estimate) |
	  | Google | Gemini 4 Argon | 28% | **33%** | 18% | 11% | 10% |
	  | Google | Gemini 3.8 Flash | 20% | **37%** | 20% | 10% | 14% |
	  | OpenAI | **GPT-6.2 Sol** | **71%** | ~2% (unlabeled; memo estimate) | 10% | 9% | 8% |
	  | OpenAI | GPT-6.2 Astra | **65%** | ~4% (unlabeled; memo estimate) | ~4% (unlabeled; memo estimate) | **19%** | 8% |
	  | Anthropic | **Claude Opus 5.5** | **59%** | 5% | 9% | 12% | **15%** |
	- **Unlabeled segments**: estimated as 100% minus the labeled segments, with bar widths as a check. They are approximate.

- ## Memo calculations
	- **Coding rank**: Neon (77%) > GPT-6.2 Sol (71%) > Gemini 4 Carbon and GPT-6.2 Astra (65%) > Claude Opus 5.5 (59%). Neon's coding share is **18 points** above Opus 5.5's.
	- **Opus 5.5's non-coding share**: **41%**, the most among the frontier models shown. Neon's is 23%, Sol's 29% and Astra's 35%.
		- **Largest non-coding categories for Opus**: "Other" (15%) and "Information" (12%).
		- **Astra**: has the largest "Information" share (19%), consistent with research and search-style use of OpenAI's top model.
	- **Google's lineup splits by task**: Neon and Carbon average about **71%** software. Argon and 3.8 Flash average about **24%** software and about **35%** writing.

- ## Memo's reading
	- **Developers are adopting Neon for coding**: the high share fits the early coding enthusiasm for Neon:
		- **DHH**: his agent-harness experiment ([[2026-11-23-dhh-gemini-4-neon-coding-agent-harness]]).
		- **Rauch**: his personal comparison with Opus ([[2026-11-23-google-gemini-neon-vs-opus-rauch-personal-eval]]).
		- **SemiAnalysis**: its finding that Neon leads some GDPx domains ([[2026-11-27-semianalysis-gdpx-gemini-neon-behavior-not-intelligence-caching]]).
		- **Implication**: OpenRouter developers are routing coding work to Neon. That is the share-shift risk to Anthropic's coding position the gateway data flagged ([[2026-11-25-ai-gateway-model-mix-spend-vs-tokens-databricks-vercel-openrouter]]).
	- **Shares aren't volumes**: these are task **mixes** within each model, not the models' shares of total tokens or spend.
		- **Higher share, not more tokens**: a 77% coding share for Neon doesn't mean Neon handles more coding tokens than Claude. Claude's base on OpenRouter is much larger, and Anthropic held about 67% of proprietary-model spend there in mid-November.
		- **Breadth, not loss**: Opus's lower coding share may reflect broader use (agents, research, "other"), not lost coding usage.
	- **OpenRouter's audience is skewed**: its users are mostly developers and app builders, so coding shares are high for every model. Anthropic's enterprise and Claude Code usage, much of it direct or through the cloud providers, isn't captured.
	- **For Alphabet**: Google now has a model that developers choose mainly for coding, the highest-value API use case. Its cheaper models (Argon, Flash) serve writing and creative work at volume. That two-tier mix resembles Anthropic's (Opus/Sonnet for code, Haiku for volume) and positions Google to compete for coding spend, not just cheap tokens.
