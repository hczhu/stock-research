tags:: [[X-post]], [[$ANT]], [[Anthropic]], [[$AMZN]], [[Amazon]], [[AWS]], [[AI-coding]], [[coding-agents]], [[GPU]], [[CPU]], [[DRAM]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-11
file-updated-at:: 2026-12-11

- ## The Great Rewrite: the second wave of AI coding demand, and what it means for GPU, CPU and memory
	- **Source**: my [X post](https://x.com/hzhu_/status/2131452853499892026) (2026-12-11) quoting [@theinformation](https://x.com/theinformation/status/2130395761875505203). I also shared it in a [reply](https://x.com/hzhu_/status/2131458316199182610) to [@KalshiAI](https://x.com/KalshiAI/status/2130400718754398680).
	- **Context (@theinformation, @KalshiAI)**: Amazon plans to use AI to rewrite most of its software over the next one to two years, moving code from Java to Rust to stretch hardware amid a memory and processor shortage. AWS's Dave Treadwell says some rewritten services cut memory and processor use by **up to 90%**.
	- **Thesis (my post)**: incremental demand for AI coding comes in waves, and the second wave, the Great Rewrite, is starting.
		- **Wave 1, the Claude Code moment** (earlier in 2026): driven mainly by AI-native startups and indie developers building relatively low-stakes apps.
		- **Wave 2, the Great Rewrite**: established enterprises are breaking a classic engineering taboo, rewriting high-stakes software to optimize performance and fix vulnerabilities uncovered by AI.
- ## Implications (my post)
	- | Resource | Short term (during the rewrite) | Long term (after the rewrite) |
	  | --- | --- | --- |
	  | **GPU compute** | Steps up | Steps up: a successful rewrite justifies much higher long-run spending on AI coding |
	  | **CPU compute** | Surges: human code review can't keep pace with coding agents, so engineers build far more tests and checks; rigorous automated testing is the only way to support large-scale rewrites | Could shrink: AI excels at optimizing inefficient legacy code humans wrote over the years (AWS claims up to 90% less CPU) |
	  | **Memory** | Likely follows CPU: up | Likely follows CPU: could shrink |
	- Tickers: [[$ANT]].
- ## Follow-up: rewriting doesn't need a spec
	- **Follow-up reply (2026-12-11)** ([link](https://x.com/hzhu_/status/2131469222727573721)) to [@TheZachSmet](https://x.com/TheZachSmet/status/2131463538472534088), who argued the bottleneck is that nobody at the enterprise can spec what the old code does because those people left years ago.
		- My reply: AI is excellent at rewriting (brownfield development). It doesn't need a spec; it just reads the existing code.
