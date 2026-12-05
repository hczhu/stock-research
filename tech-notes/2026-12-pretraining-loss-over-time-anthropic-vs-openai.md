tags:: [[pretraining]], [[scaling-laws]], [[LLM]], [[frontier-models]], [[Anthropic]], [[$ANT]], [[OpenAI]], [[Claude]], [[Claude-Mythos]], [[Claude-Fable]], [[GPT-6]], [[code-loss]], [[ai-model:Opus5.5]], [[ai-effort:high]]
file-created-at:: 2026-12-05
file-updated-at:: 2026-12-05

- # Pretraining Loss Over Time: Anthropic vs. OpenAI
- **Source**: a two-panel chart titled "Pretraining loss over time," supplied by the user as an image on Dec 5, 2026. The publisher isn't shown. Each panel plots a lab's models by date against **loss on that lab's own codebase**, on a log scale. The chart's footnote: "Datasets and units differ, so heights are not comparable between OpenAI and Anthropic." The values below are *my readings* from pixel positions on the log axes, accurate to about ±0.002 for Anthropic, ±0.005 for OpenAI, and about ±1 month for dates.
- **One-liner**: both labs' pretraining loss improved slowly from 2023 to 2025, then fell much faster in 2026. Anthropic's rate of improvement roughly doubled, and OpenAI's went from nearly flat to the steepest drop on either chart. Both labs show unreleased internal models below their best released model.

- ## What the chart measures
	- **Pretraining loss** is the next-token prediction error of a model's pretrained base. Lower means the model predicts held-out text better. Here the held-out text is each lab's own source code, a dataset the lab controls and can keep out of training.
	- **Log scale**: equal vertical distances are equal percentage changes, so the slope shows the rate of improvement.
	- **Flat segments** (*my inference*): several releases share the same loss. That fits releases built on the same pretrained base and improved through post-training, which this metric doesn't capture.

- ## Anthropic data points (*read*)
	- Legend: solid = released, lowest loss so far; hatched = other released models; ringed = internal models.
	- | Model | Date (approx.) | Loss | Marker |
	  | --- | --- | --- | --- |
	  | Claude 1 | Mar 2023 | 0.313 | Solid |
	  | Claude 2 | Jul 2023 | 0.308 | Solid |
	  | Claude 3 Opus | Mar 2024 | 0.295 | Solid |
	  | 3.5 Sonnet | Jun 2024 | 0.279 | Solid |
	  | 3.6 Sonnet | Oct 2024 | 0.279 | Solid |
	  | 3.7 Sonnet | Feb 2025 | 0.279 | Solid |
	  | Opus 4 | May 2025 | 0.269 | Solid |
	  | (unlabeled) | Jul–Aug 2025 | 0.269 | Solid |
	  | Sonnet 4.5 | Sep 2025 | 0.269 | Hatched |
	  | Opus 4.5 | Nov 2025 | 0.264 | Solid |
	  | (unlabeled) | Jan 2026 | 0.264 | Solid |
	  | Mythos Preview | Mar–Apr 2026 | 0.250 | Solid |
	  | (unlabeled, two points) | Apr–May 2026 | 0.259, 0.258 | Hatched |
	  | (unlabeled) | May–Jun 2026 | 0.250 | Solid |
	  | Opus 5 | Jul 2026 | 0.255 | Hatched |
	  | Fable 5.1 | Aug 2026 | 0.248 | Solid |
	  | Opus 5.5 | Sep 2026 | 0.243 | Solid |
	  | Fable 5.2 | Sep 2026 | **0.237** | Solid |
	  | Internal model 1 | Aug 2026 | 0.238 | Ringed |
	  | Internal model 2 | Sep 2026 | 0.230 | Ringed |
	  | Internal model 3 | Nov 2026 | **0.225** | Ringed |
	- **Gaps between labeled releases**: Mythos Preview's loss (0.250) is below the later hatched Opus 5 (0.255). The Mythos line stayed below the Opus line until Fable 5.1 and Opus 5.5 caught up.

- ## OpenAI data points (*read*)
	- Legend: grey = released models (no "lowest so far" distinction); ringed = unreleased internal model. The x-axis is "release or evaluation date."
	- | Model | Date (approx.) | Loss |
	  | --- | --- | --- |
	  | GPT-3.5 | Mar 2022 | 0.986 |
	  | GPT-4 | Mar 2023 | 0.913 |
	  | GPT-4 Turbo | Nov 2023 | 0.910 |
	  | GPT-4o / o1 | May 2024 | 0.904 |
	  | GPT-4.5 | Feb 2025 | 0.876 |
	  | GPT-4.1 / o3 | Apr 2025 | 0.902 |
	  | GPT-5 / 5.1 | Aug 2025 | 0.893 |
	  | GPT-5.2 | Dec 2025 | 0.888 |
	  | GPT-5.3-Codex / 5.4 | Feb 2026 | 0.871 |
	  | GPT-5.5 | Apr 2026 | 0.848 |
	  | GPT-5.6 Sol | Jul 2026 | 0.828 |
	  | GPT-6 Astra | Sep 2026 | 0.783 |
	  | GPT-6.2 Astra | Nov 2026 | **0.761** |
	  | Internal model | Nov 2026 | **0.732** |
	- **GPT-4.5 was an outlier**: its loss (0.876) stayed lower than every later release for about a year, until GPT-5.3-Codex / 5.4 (0.871) in early 2026. GPT-4.1 / o3, two months after GPT-4.5, was back at 0.902.

- ## Rates of improvement (*my math*)
	- Measured as the drop in log loss per year, roughly the percentage decline per year:
	- | Lab | Period | Loss | Decline per year |
	  | --- | --- | --- | --- |
	  | Anthropic | Claude 1 → Opus 4.5 (Mar 2023 → Nov 2025, ~2.7 years) | 0.313 → 0.264 | **~6%** |
	  | Anthropic | Opus 4.5 → Fable 5.2 (Nov 2025 → Sep 2026, ~0.8 years) | 0.264 → 0.237 | **~13%** |
	  | OpenAI | GPT-4 → GPT-5.2 (Mar 2023 → Dec 2025, ~2.7 years) | 0.913 → 0.888 | **~1%** |
	  | OpenAI | GPT-5.2 → GPT-6.2 Astra (Dec 2025 → Nov 2026, ~0.9 years) | 0.888 → 0.761 | **~17%** |
	- **Total change**: Anthropic's loss fell about **24%** from Claude 1 to Fable 5.2, and about **28%** to its best internal model. OpenAI's fell about **17%** from GPT-4 to GPT-6.2 Astra, and about **20%** to its internal model.
	- **Internal models' lead**: Anthropic's best internal model is about **5%** below Fable 5.2. OpenAI's is about **4%** below GPT-6.2 Astra.
	- **Not comparable across labs**: the two labs use different codebases and units, so OpenAI's larger percentage drop doesn't mean its models are better or closer to Anthropic's. Only the shapes can be compared: each lab against its own past.

- ## Patterns in the two curves
	- **2023–2025 plateau** (*my inference*): both curves have long flat stretches. Anthropic's ran from 3.5 Sonnet to 3.7 Sonnet (Jun 2024 → Feb 2025), then from Opus 4 to Sonnet 4.5. OpenAI's ran from GPT-4 to GPT-4o / o1 (Mar 2023 → May 2024). Over this period much of the capability gain came from post-training and reasoning (the o-series), which pretraining loss doesn't capture.
	- **2026 break** (*my inference*): both curves steepen in 2026, starting with Mythos Preview at Anthropic and GPT-5.5 at OpenAI. That is consistent with larger pretraining runs on new compute coming online. The chart itself doesn't state a cause.
	- **More pretraining gains are coming**: both labs have internal models below their best released ones. Anthropic shows three, dated Aug–Nov 2026, with each lower than the one before.

- ## Related
	- [[2026-06-02-microsoft-slide-claude-mythos-training-compute]]: training compute behind Claude Mythos.
	- [[2025-03-01-beren-scaling-laws-are-a-property-of-data]]: why loss curves depend on the dataset, which is why this chart's two panels can't be compared.
	- [[2026-04-10-mad-podcast-felix-rieseberg-claude-cowork-mythos-saas]].
