file-created-at:: 2026-09-14
file-updated-at:: 2026-11-29

# AGENTS.md

Guidance for AI coding assistants (Claude Code, Codex, etc.) working in this repository.

## Repository Overview

Plain-text research memo repository for personal stock investing. No build system, tests, or application code.

## Directory Structure

| Directory | Purpose |
|-----------|---------|
| `memos/` | Research notes — earnings summaries, podcast/report extractions, investment analysis |
| `data/` | CSV files with structured quantitative data (e.g. cost shares, pricing tables by quarter) |
| `earnings/` | Earnings call notes grouped by ticker, one file per company-quarter (e.g. `earnings/MediaTek/MediaTek-2026-Q1.md`) |
| `theses/` | Long-form investment theses and thesis templates |
| `principles/` | The investor's own investing philosophy, frameworks, and durable wisdom — first-party, not third-party research. Use as reference/context when answering investment questions; do not treat as source material to re-extract into memos. |
| `resources/` | One file per external research resource (mostly websites) to check manually on a recurring basis because Feedly can't track it (no RSS, or updates live on a changelog page). Name files `resources/<site>-<resource>.md` with no date prefix. Each file describes what the resource is, why and how to check it, and its key pages, with descriptive tags. |
| `tech-notes/` | Technical and general learning notes (AI/ML, inference, semiconductors, systems, tools, plus occasional non-technical topics). See [Tech Notes](#tech-notes). |

### Tech Notes

- File naming: `tech-notes/YYYY-MM-kebab-case-topic.md` (month granularity; use the source material's date or the creation date, whichever is more meaningful).
- Include a `- **Source**:` line (author, title, venue, date, URL/DOI) when a note is derived from external material, and lead with a `- **One-liner**:` takeaway where it fits.
- Extract key insights, facts and data points rather than transcribing; prefer structured bullets and tables. No images in agent-written notes.
- The same Logseq properties, AI model/effort tags, dual-rendering and dollar-sign rules below apply. Image embeds in older notes point at the Logseq vault's shared assets folder (`../../assets/…`), which is outside this repo, so they don't resolve on GitHub.

## Before Creating a New Memo

**Always check for an existing memo from the same source before writing a new one.**

```bash
# Search by source name, company, or key phrases from the content
grep -ril "<source name or key phrase>" memos/
```

- If a memo already exists that was extracted from the same original content (same PDF, same podcast episode, same earnings call), **do not create a duplicate**. Update or extend the existing file instead.
- Check both the `tags::` line and the `**Source**:` field of candidate files to confirm they share the same origin.
- A memo covering a different angle or topic *from the same source* should be a new section in the existing file, not a separate file, unless the topics are genuinely non-overlapping and the file would become unwieldy.

## File Naming Convention

```
memos/YYYY-MM-DD-kebab-case-description.md
```

Use the date the memo is created or the date of the source material, whichever is more meaningful. Multi-word titles with spaces are acceptable for older files but kebab-case is preferred for new ones.

Earnings notes live under ticker-specific subdirectories:

```
earnings/<Ticker>/<Ticker>-YYYY-QN.md
```

Example: `earnings/SNOW/SNOW-2026-Q1.md`.

## `file-created-at::` Property

Every `.md` file in this repo carries a Logseq page property recording when it was created:

```
file-created-at:: 2024-06-15
```

**Add it whenever you create a new `.md` file**, together with `file-updated-at::` (next section).

- **Placement** — it must sit in the file's *first block*, so Logseq reads it as a page property. In a plain file, that is a bare line at the very top followed by a blank line. When the file already opens with a property block, add it as another bare line of that same block, directly under `tags:: …`. **Page properties must be unbulleted**: Logseq reads only a bare property block at the very top as page properties. A bulleted `- tags:: …` first block is an ordinary block that happens to carry properties — the page gets neither its tags nor `file-created-at`, and page-property queries silently skip it (325 memos had to be converted on 2026-09-29 for this reason). In a file with YAML front matter, it goes just after the closing `---`.
- **Value** — the creation date as `YYYY-MM-DD`. When the filename carries a date (`YYYY-MM-DD-topic.md`), use the **earlier** of the filename date and the file's creation timestamp; otherwise use the creation timestamp.

Backfilled across the repo on 2026-09-23.

## `file-updated-at::` Property

Every `.md` file also carries the date its content last changed, on the line directly under `file-created-at::` in the same unbulleted page-property block:

```
file-created-at:: 2024-06-15
file-updated-at:: 2026-11-12
```

- **Update it whenever you change a file's content**: set it to today's date (`YYYY-MM-DD`) in the same commit. New files get the same date as `file-created-at::`.
- **Purely mechanical edits don't count**: repo-wide tag renames, reformatting or property backfills leave it unchanged.
- **Backfilled on 2026-11-12** from each file's most recent git commit (following renames). Bulk mechanical commits were skipped, and the date never precedes `file-created-at::`.

## AI Model and Effort Tags for New Files

Every new Logseq Markdown file created by an AI assistant must include two separate tags for the model and reasoning effort in its unbulleted `tags::` page-property line:

```markdown
tags:: [[existing-topic]], [[ai-model:__model__]], [[ai-effort:__effort__]]
file-created-at:: YYYY-MM-DD
file-updated-at:: YYYY-MM-DD
```

- Replace the placeholders with the model name and reasoning effort, for example `[[ai-model:GPT-6 Astra]]` and `[[ai-effort:high]]`. Do not combine the two values into one tag.
- Use known runtime values or values explicitly confirmed by the user; do not guess. If either value is unavailable, ask the user before assigning it. An example value is not a universal default for other models or sessions.
- Preserve existing topic tags and add each of these tags only once. If there is no `tags::` line, create it in the first page-property block above `file-created-at::`.
- This requirement applies to all new Logseq Markdown notes, not only stock memos. Do not label an existing file as created by you merely because you edited, staged, committed, or merged it.

## Memo Format

All memos use Logseq outliner Markdown — every line after the page-property block starts with `- ` and nesting uses tabs. The page-property block (`tags::`, `file-created-at::`, `file-updated-at::`) is the one exception: it is **unbulleted**, or Logseq will not treat it as page properties:

```markdown
tags:: [[Ticker]], [[Topic]], [[sector]]
file-created-at:: YYYY-MM-DD
file-updated-at:: YYYY-MM-DD

- ## Section Title
	- Content line
		- Nested content
	- **Bold label**: value
```

**Required elements for new memos:**
- `tags::` line at the top using `[[WikiLink]]` syntax — include ticker symbols, sector (e.g. `[[semiconductor]]`, `[[AI]]`), and topic tags
- `file-created-at::` and `file-updated-at::` directly under `tags::`, both set to the creation date
- A `## Section Title` as the first section
- `**Source**:` attribution where the content comes from a third party

**Optional but common elements:**
- `**Thesis**:` — one-line investment takeaway
- Data tables using standard Markdown table syntax
- `## Key Data Points` or another source-specific section when the evidence warrants it
- `## X Post` section at top when memo is intended for publishing (use `——` as section dividers, single post format for X Premium)

**Disallowed sections:**
- Do **not** write a `## Working conclusion` section in memos. State the investment takeaway once in the `**Thesis**:` line or under a source-specific heading.
- Do **not** write a `## Risks and Caveats` section in memos.
- Do **not** write an `## Investment Implications` section.
- Do **not** write a `## Catalysts` section.
- Do **not** write a `## Risks and Counterarguments` section.
- Do **not** write a `## What to Monitor` section.
- Do **not** write a `## Variant Perception` section.
- Do **not** write a `## Stock Read-Throughs` section.
- Do **not** write a `## Scenario Framework` section.
- Do **not** write a `## Key Tests for the Thesis` section.
- Do **not** write a `## Key Takeaways` section.

## Memo Length and Concision

- Do not add your own takes, opinions, investment judgments, or recommendations to memos unless the user explicitly asks for them. Summarize source findings and clearly attribute source opinions instead.
- Default to a compact memo. Extract the few source-specific facts and insights that can change an investment view; omit generic summaries, obvious restatements, and filler analysis.
- Do not repeat the same datapoint in a summary, a table, and a concluding section. State it once in the clearest location.
- Prefer a one-line `**Thesis**:` followed by a small number of descriptive, source-specific sections. Do not add generic synthesis sections merely to make a memo feel complete.
- For short articles, charts, screenshots, or text blocks, aim for roughly 30-75 lines. For long reports, transcripts, or earnings calls, aim for roughly 75-150 lines. Exceed those ranges only when the source contains enough distinct, investable evidence to justify it or the user explicitly requests exhaustive detail.
- Use tables for genuinely dense quantitative comparisons, but avoid tables that restate a handful of numbers already clear in prose.
- When updating an existing memo, add only the incremental evidence and remove stale or duplicative synthesis rather than layering another recap onto the file.
- Apply an investment-relevance filter to every datapoint. Keep figures that change the view on demand, revenue, pricing, unit economics, adoption, capacity, market share, competitive advantage, risk, or execution; delete figures that merely add color.
- A number is not important merely because it is precise. Omit team size, organization charts, biographies, episode duration, publication metadata, anecdotal dates, illustrative arithmetic, and host estimates unless they directly support an investable conclusion.
- Prefer a smaller set of decision-useful figures over exhaustive extraction. Do not retain a weak datapoint just to make a table look complete, and do not repeat a figure elsewhere after it appears in a table.

## Useful Data Point Selection

- Treat the rows removed from `memos/2026-07-02-mad-podcast-bryan-catanzaro-nvidia-nemotron-open-models.md` as negative examples. Internal organization counts, idea-routing mechanics, review cadence, isolated numeric trivia, publication dates, naming-history details, and executive tenure are not useful merely because the source states them precisely.
- Prioritize data points that have one or more of these characteristics:
  1. Indicate a technology trend.
  2. Indicate a business insight or trend.
  3. Can be monitored consistently over time.
  4. Can be compared horizontally across companies, products, markets, or other relevant entities.
- Prefer data points that satisfy multiple characteristics. A strong figure should help establish a direction, benchmark an entity, or test whether an investment thesis is strengthening or weakening.
- Exclude static facts that lack a meaningful baseline, time series, peer comparison, or connection to business and technology outcomes.

## Input Handling

- **No images**: Never use images in memos. When the input prompt contains images (screenshots, charts, tables), OCR them to extract text and data points, then work from the extracted content.
- **High data-point density**: When a text block contains many data points (metrics, figures, comparisons), structure it as a Markdown table rather than prose or bullet lists.

## Referring to the Repo Owner

- In memos, theses, earnings notes and other repo content, refer to the repo owner as **"the investor"** (e.g., "the investor's view," "the investor's argument"). Do not use "the owner" or "the user" for this purpose.

## Do Not Disclose Positions

Never include the investor's position, holdings, trade sizes, entry prices, or entry dates in thesis files, memos, or any other notes. This means:

- Do not add a `**Position**:` field to thesis headers or templates.
- Do not mention whether the investor is long, short, watching, or holding a name.
- Do not record dollar amounts invested, number of shares, or purchase dates.
- Analytical context (e.g., "Big 3 P/E <10 at the time of writing") is fine; personal position metadata is not.

## GitHub + Logseq Dual Rendering

Memos must render correctly **both** in Logseq (outliner) and on GitHub (CommonMark/GFM). GitHub treats tab-indented lines that are not nested under a list item as **indented code blocks** (monospace boxes) — the most common way an outline file breaks on GitHub.

1. **Headings must be bullets**: write `- ## Section Title`, never a bare `## Section Title` followed by tab-indented children — the children render as a code block on GitHub.
2. **Only tab-indent under a parent bullet** — one tab per nesting level; no free-standing tab-indented text.
3. **Tables hang off a bullet**: start the table on the bullet line (`- | Col | Col |`) and indent subsequent rows with the same tabs plus two spaces so the `|` characters align vertically. A table on bare tab-indented lines (no bullet) becomes a code block on GitHub.
4. Escape currency dollar signs per the rule below.
5. After merging, spot-check the rendered memo on GitHub when it contains new tables or deep nesting.

## Dollar Signs in Markdown

Markdown renderers with LaTeX/MathJax support (GitHub, Logseq math plugin) treat `$...$` as inline math. Two currency dollar signs on the same line — e.g. `$37 ... high-$40s` — silently render as a math block, stripping spaces and garbling the text.

**Rule**: escape currency dollar signs as `\$` whenever two or more `$[digit]` patterns appear on the same line. Examples:

- `~\$37 two weeks before the talk, now high-\$40s`
- `\$220B (2025) → \$890B (2026E)`
- `≈\$47–49B vs ≈\$53B`

Ticker symbols (`$MGM`, `$MU`) and WikiLink tags (`[[$MU]]`) do not need escaping — they are standalone and do not form pairs.

## Tag Conventions

Use canonical tag forms — no duplicates or near-duplicates:

| Use | Not |
|-----|-----|
| `[[DRAM]]` | `[[memory]]` |
| `[[$NVDA]]` (ticker form) | `[[NVIDIA]]`, `[[Nvidia]]` |
| `[[data-center]]` | `[[data center]]`, `[[data centers]]`, `[[data-centers]]` |
| `[[GPU]]` | `[[GPUs]]` |
| `[[inference]]` | `[[AI inference]]`, `[[AI Inference]]` |
| `[[hyperscalers]]` | `[[hyperscaler]]` |
| `[[semiconductor]]` | `[[Semiconductors]]` |
| `[[agents]]` | `[[AI-agents]]` |
| `[[capex]]` | `[[capital-expenditures]]` |
| `[[Michael-Burry]]` | `[[Michael Burry]]` |

Before adding a tag, grep existing memos to confirm the canonical form already in use.

## Workflow Rules

- Never push directly to `main`. Always branch → PR → merge. Always merge pull requests with the GitHub CLI (`gh pr merge`), not through a connected GitHub integration. If GitHub CLI authentication is expired or unavailable, restore CLI authentication before merging. **Exception for cloud environments** (e.g. Claude Code on the web): when the GitHub CLI is unavailable or not permitted there, merge the PR by other available means, such as the GitHub MCP merge tool, rather than leaving it open. After merging, `git checkout main && git pull`.
- **Verify the staged set before every commit**: run `git diff --cached --stat` and confirm it contains exactly the paths you intend. `git commit` commits the whole index, not just the paths passed to the preceding `git add` — and other sessions frequently work in this repo concurrently, so unrelated files may already be staged and will be swept into your commit under your message. To recover: `git reset --soft HEAD~1`, then `git restore --staged <their paths>` to return them to the working tree with content intact, then re-commit.
- **Finish the Git workflow automatically**: immediately `git add` every new file, stage the task's edits, commit, push a branch, create a PR, and merge it without waiting for an explicit commit/merge command or additional confirmation. Do not finish with the task's changes or new files pending only in the local repository. Sync the local default branch after merging and verify the changes are present remotely.
- Keep commits scoped to the task; preserve unrelated user/other-session work and honor explicit instructions to leave particular files uncommitted. Never commit any `* 2.md` file: these are iCloud sync conflict copies, not real memos (they are also gitignored). If authentication, conflicts, required checks, or permissions block completion, report the blocker and exact pending state. Do not bypass required checks or branch protections.
- When searching for context before answering investment questions, `grep` across `memos/`, `earnings/`, and `theses/` by ticker symbol, company name, or topic keyword.
- Structured data in `data/` is CSV; read it directly to answer quantitative questions rather than guessing from memo text.
- When data-point density is relatively high in a paragraph, use a Markdown table instead of dense prose.
- Avoid narrow table columns — every column should render at least as wide as a typical word so headers and values do not wrap mid-word. When a column's values are very short (a bare number, percentage, or ticker), widen them into a short phrase or fold the data into an adjacent column.
- In `earnings/` files, do **not** repeat superficial financial recaps. Avoid headline financial numbers, guidance numbers, and other easily recoverable quarterly boilerplate unless a specific number is itself the insight. Emphasize what changed strategically: customer wins, product direction, go-to-market changes, margin-structure explanations, management tone, competitive read-throughs, and unusual operating signals.

## Content Themes

Memos span: AI infrastructure (GPU, HBM, DRAM, packaging), hyperscaler capex and strategy, SaaS metrics and competitive dynamics, China tech, semiconductor supply chain, and macro. Most memos are based on earnings calls, sell-side research, industry podcasts, or primary source data extracted from screenshots.
