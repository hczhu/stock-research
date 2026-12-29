tags:: [[AI]], [[LLM]], [[tokenomics]], [[token-pricing]], [[tokenizer]], [[inference]], [[agents]], [[reasoning-models]], [[OpenAI]], [[thsottiaux]], [[X-post]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-29
file-updated-at:: 2026-12-29

- **Source**: Tibo (@thsottiaux), an OpenAI employee, [X post](https://x.com/thsottiaux/status/2137718503365054966), December 28, 2026 (about 148K views). This is a vendor's view: OpenAI sells by the token and benefits if buyers compare cost per task. Token counts were checked with OpenAI's open-source `tiktoken` library (memo calculation).
	- Related: [[2026-07-13-benedict-evans-token-pricing-commodity-infrastructure]], [[2026-08-26-ainews-nvidia-q2-hf-confirmed-glm53-flash-economics]], [[2026-10-28-anthropic-s1-hacker-news-demand-product-moat-field-notes]], [[2026-11-30-expert-call-enterprise-token-optimization-claude-displacement-open-weight]], [[2026-12-21-the-circuit-aws-reinvent-enterprise-inference-neoclouds]].
- ## The argument: price per million tokens is the wrong unit
	- **There is no universal token.** Each model family splits text with its own tokenizer, so the same text costs a different number of tokens on different models. Comparing prices per million tokens across models compares different units.
	- **Tokens per task vary even more.** On the same problem, one model may use 1,000 tokens, another 10,000. A third may use 500, get it wrong, and force a retry. Reasoning, tool calls, retries and runaway agent loops widen the gap.
	- **The author's conclusion**: Buyers should ask what it costs to *successfully complete a task*, not what a token costs.
- ## The example: "Happy birthday" in Japanese
	- お誕生日おめでとう is 9 characters and **27 bytes** in UTF-8.
	- | Tokenizer | Models | Japanese tokens | "Happy birthday." tokens |
	  |---|---|---|---|
	  | r50k / p50k | GPT-3 | **14** | 3 |
	  | cl100k | GPT-4, GPT-3.5 Turbo | **9** | 3 |
	  | o200k | GPT-4o and later | **8** | 3 |
	- *Memo calculation*: GPT-4's tokenizer needs **36% fewer** tokens than GPT-3's for the Japanese text, and GPT-4o's needs 43% fewer. The post's "almost half" overstates the GPT-3 to GPT-4 drop. The English version is 3 tokens on all three.
	- *Memo's reading*: Tokenizer differences fall hardest on non-English text, so a per-token price comparison can mislead more for non-English workloads.
