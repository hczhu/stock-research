tags:: [[AI]], [[AI adoption]], [[enterprise-AI]], [[AI-productivity]], [[GenAI Adoption Tracker]], [[OpenAI]], [[Anthropic]], [[$MSFT]], [[$GOOGL]], [[ai-model:GPT-6.2 Sol]], [[ai-effort:high]]
file-created-at:: 2026-12-15
file-updated-at:: 2026-12-15

- ## GenAI Adoption Tracker: US Workplace Penetration and Usage Depth
	- **Source**: [GenAI Adoption Tracker — Share of work hours using genAI](https://www.genaiadoptiontracker.com/?tab=hoursShare&view=overall). Interactive dashboard from the Harvard Project on Workforce and economists Alexander Bick, Adam Blandin and David J. Deming. The underlying dataset is the Real-Time Population Survey (RPS), a nationally representative, weighted online survey of US adults aged 18–64, with quarterly GenAI survey waves since August 2024.
	- **Source for future research**: [Harvard's tracker introduction and methodology](https://pw.hks.harvard.edu/post/the-generative-ai-adoption-tracker) and the paper [The Rapid Adoption of Generative AI, Management Science (2026)](https://doi.org/10.1287/mnsc.2025.02523). The dashboard tracks workplace and non-work adoption by frequency, share of work hours using GenAI, time savings, and comparisons with historical PC and internet adoption. It also provides breakdowns by industry, occupation, education and earnings, depending on the metric.
	- **Investor's observation**: Workplace penetration remains relatively low and adoption depth remains shallow. Even with GenAI already reaching a large portion of the population, there is considerable room for both more workers to adopt it and existing users to integrate it more deeply into their work.

- ## Quarterly Adoption and Work-Hour Share
	- The three pasted charts depict two distinct metrics: weekly adoption (the adoption chart is shown twice) and the share of work hours spent actively using GenAI. The figures below use the underlying FRED data, rounded to one decimal place, rather than visual approximations. Dates are the survey months; the work-hour series begins in November 2024.
	- | Survey wave | Any purpose: used in last week | For work: used in last week | Outside work: used in last week | Work hours actively using GenAI |
	  |---|---:|---:|---:|---:|
	  | Aug 2024 | 36.1% | 28.2% | 28.7% | Not available |
	  | Nov 2024 | 38.2% | 26.4% | 32.0% | 4.1% |
	  | Feb 2025 | 40.4% | 29.3% | 34.4% | 4.7% |
	  | May 2025 | 44.0% | 30.6% | 38.3% | 4.9% |
	  | Aug 2025 | 46.8% | 32.0% | 41.9% | 5.7% |
	  | Nov 2025 | 47.8% | 35.0% | 42.8% | 5.6% |
	  | Feb 2026 | 50.4% | 37.3% | 44.2% | 6.0% |
	  | May 2026 | 54.2% | 39.2% | 47.9% | 6.3% |
	  | **Aug 2026** | **53.8%** | **34.8%** | **48.7%** | **5.3%** |
	- **Downloadable data / FRED series**: [Any purpose](https://fred.stlouisfed.org/series/RPSGENAIUSAGESHARELWALL), [weekly workplace usage](https://fred.stlouisfed.org/series/RPSGENAIUSAGESHARELWWORK), [weekly non-work usage](https://fred.stlouisfed.org/series/RPSGENAIUSAGESHARELWNONWO), [work hours assisted](https://fred.stlouisfed.org/series/RPSGENAIASSISTWRKHRSALL). Results are quarterly, not seasonally adjusted.
	- **Denominators**: Work-related adoption rates are percentages of employed adults; any-purpose and non-work adoption rates are percentages of all working-age adults. Work and non-work usage can overlap, and their rates cannot simply be added or subtracted to obtain user counts. The work-hour measure includes non-users (zero AI-assisted hours) as well as users; it is based on self-reported days and time brackets, not direct activity logs.

- ## Adoption Breadth vs. Depth
	- **Breadth**: As of August 2026, roughly 65% of employed respondents had not used GenAI for work in the previous week. The broader, any-frequency workplace adoption rate was 40.5%, and [only 11.5% of employed adults](https://fred.stlouisfed.org/series/RPSGENAIUSAGESHAREEDLWWOR) used it every workday in the preceding week.
	- **Depth**: The 5.3% work-hour share corresponds to roughly 2.1 hours in a 40-hour week across the workforce, including non-users. This measures active human use, not the share of tasks that could be automated or compute consumed by autonomous agents.
	- **Recent deceleration**: Between May and August 2026, weekly work adoption fell by 4.4 percentage points and the share of work hours using GenAI by 1.0 point. Non-work adoption still increased by 0.8 points. Both workplace measures remained above their levels a year earlier; a single quarterly decline does not establish a lasting reversal.
	- **Productivity**: Respondents estimated that GenAI saved 2.1% of total work hours in August 2026 ([FRED time-savings series](https://fred.stlouisfed.org/series/RPSGENAITSALL)). This is a reported counterfactual time saving, not a measured economy-wide productivity gain.
	- **Uneven penetration**: Harvard reports that any-frequency use at work was substantially higher in Information (77.0%), Management of Companies and Enterprises (69.3%) and Finance and Insurance (63.9%) in August 2026. These rates illustrate the difference between knowledge-intensive industries and the aggregate workforce.
