tags:: [[Anthropic]], [[$ANT]], [[Claude]], [[OpenAI]], [[DeepSeek]], [[$META]], [[AI training]], [[model scaling]], [[regulation]], [[ai-model:GPT-6.2 Sol]], [[ai-effort:high]]
file-created-at:: 2026-12-04
file-updated-at:: 2026-12-04

- ## Anthropic: Putting 10²⁶ Training FLOPs in Context
	- **Source**: [Anthropic co-founder Sam McCandlish, December 4, 2026](https://x.com/Sam_McCandlish/status/2128885908955160845), model technical reports, and Epoch AI.
	- McCandlish said that most Claude models released in 2026, including some that pushed the capability frontier, were trained with **less than 10²⁶ FLOPs**. In many cases, they used considerably less. This memo treats the statement as referring to **pre-training only**; McCandlish did not give an exact figure for any named model.
	- The statement is about the number of released models, not the share of Anthropic’s total compute. It does not establish the size of its largest run or the split between pre-training, post-training, and serving customers.

- ## Published Runs and Third-Party Estimates
	- Ratios compare each number with **10²⁶ FLOPs**, not with the undisclosed compute of any Claude model. Developer disclosures are stronger evidence than parameter-based approximations or third-party estimates for closed models.
	- | Model and release year | Training FLOPs | Relative to 10²⁶ FLOPs | Basis |
	  |---|---:|---:|---|
	  | GPT-3 175B (2020) | 3.14 × 10²³ | 0.31% of reference | Authors’ estimate in [GPT-3 paper, Appendix D](https://arxiv.org/html/2005.14165#A4) |
	  | Chinchilla 70B (2022) | ~6 × 10²³ | ~0.6% of reference | [DeepMind paper](https://arxiv.org/html/2203.15556); roughly the same compute budget as Gopher |
	  | DeepSeek-V3 (2024) | ~3.3 × 10²⁴ | ~3.3% of reference | Derived from 37B active parameters and 14.8T tokens; [DeepSeek reports 2.664M H800-hours for pre-training](https://arxiv.org/html/2412.19437) |
	  | DeepSeek-V4-Pro (2026) | ~9.7 × 10²⁴ | ~9.7% of reference | [Epoch AI estimate](https://epoch.ai/models/deepseek-v4-pro), consistent with 49B active parameters and 33T tokens in the [technical report](https://arxiv.org/html/2606.19348) |
	  | GPT-4 (2023) | ~2.1 × 10²⁵ | ~21% of reference | [Epoch AI estimate](https://epoch.ai/data-insights/longest-training-run); [OpenAI withheld training compute](https://cdn.openai.com/papers/gpt-4.pdf) |
	  | Llama 3.1 405B (2024) | 3.8 × 10²⁵ | 38% of reference | [Meta’s reported pre-training compute](https://arxiv.org/html/2407.21783) for 405B parameters and 15.6T tokens |
	  | GPT-4.5 (2025) | ~3.8 × 10²⁶ | ~3.8× reference | [Epoch AI estimate](https://epoch.ai/models/gpt-4-5) |
	  | Grok 4 (2025) | ~5.0 × 10²⁶ | ~5× reference | [Epoch AI estimate](https://epoch.ai/models/grok-4) |
	  | GPT-6 Astra (2026) | ~9.4 × 10²⁶ | ~9.4× reference | [Epoch AI estimate](https://epoch.ai/models/gpt-6-astra) |
	- The DeepSeek approximations use **6 × active parameters × training tokens**. This is a rule of thumb, not measured FLOPs; it does not account for all model-specific operations. The phase boundaries of closed-model estimates are not independently confirmed.
	- **Hardware equivalent**: At the sustained ~400 trillion FLOP/s per H100 that Meta reported for one Llama 3 configuration, 10²⁶ FLOPs would represent ~69 million H100-hours, or ~29 days on 100,000 H100s at that same sustained rate. This is an illustration, not an estimate of Anthropic’s hardware use or cost. FLOPs count operations; FLOP/s measures throughput.

- ## Pacing and Compute-Based Regulation
	- McCandlish’s point: progress in model capabilities does not require each new release to set a pre-training compute record. A published precedent is [Chinchilla](https://arxiv.org/html/2203.15556), which outperformed Gopher on a similar compute budget by using fewer parameters and roughly four times as many training tokens.
	- [California’s SB 53](https://www.cdt.ca.gov/initiatives/transparency-in-frontier-ai-act/) defines a frontier model using a threshold of **more than 10²⁶ integer or floating-point operations**. The law includes qualifying later training and modifications, so being below that number in pre-training alone does not establish whether a release is outside scope.
	- [Anthropic’s policy proposal](https://www.anthropic.com/policy-on-the-ai-exponential) would set the cutoff at **more than 10²⁵ FLOPs** for developers with more than \$500M in AI-related revenue or more than \$1B in AI R&D spending. That is one-tenth of California’s numerical cutoff, not current law.
