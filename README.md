# Who AI recommends: open data from SourceRank AI

Which firms do AI answer engines name when a US business buyer asks them for a provider? This repository holds the aggregate data behind the study [Who AI recommends](https://sourcerankai.com/research/who-ai-recommends/), published by [SourceRank AI](https://sourcerankai.com). SourceRank AI was founded by Frederik Jakobsen, who also founded the B2B outbound company [Danish Lead Co](https://danishleadco.io).

- 22 B2B categories, from managed IT service providers to sell-side M&A advisors
- 264 buyer questions, 12 per category
- 5 answer engines: ChatGPT, Gemini, Microsoft Copilot, Google AI Mode and Google AI Overviews
- 1,320 engine cells (one question on one engine), 1,249 answers measured
- 2,463 distinct firm names, counted per category
- Measured on 10 October 2026 (first 10 categories) and 11 October 2026 (12 more categories)

The full write-up, with charts and findings per category, is on the [study hub page](https://sourcerankai.com/research/who-ai-recommends/). Each category has its own page; the link is in the `page_url` column of `data/categories.csv`.

## Files

| File | One row per | What it holds |
| --- | --- | --- |
| `data/categories.csv` | category | Run date, batch, answers measured per engine, exclusions, distinct firms, most named firm, answers with sources, link to the page |
| `data/questions.csv` | buyer question | The exact question asked, 12 per category |
| `data/answers.csv` | question on one engine | Status (measured or excluded), whether a firm was named, the firms named and the domains cited in that answer |
| `data/firms.csv` | firm in a category | How many measured answers named the firm, the share of answers, how many engines named it, and the count per engine |
| `data/cited_domains.csv` | cited domain in a category | How many measured answers cited the domain, and its kind (the top 40 per category were classified by hand; the rest are "Not classified") |

All files are UTF-8 CSV with a header row. Lists inside a cell (`firms_named`, `cited_domains`) are separated by `; `. The full answer text is not included.

## Method

1. **Questions.** For each category we wrote 12 questions phrased as a buyer asking for a provider, varied by company size, budget, situation and switching. Example: "Best managed IT service provider for a 200-person company in the US?"
2. **Engines.** Every question was asked once on each of the five engines: ChatGPT, Gemini, Microsoft Copilot, Google AI Mode and Google AI Overviews. One run per category.
3. **Market.** United States, English. Google AI Mode and AI Overviews were queried with a US location. ChatGPT, Gemini and Copilot were not given a location.
4. **Exclusions.** 7 Google searches showed no AI Overview. 64 Microsoft Copilot answers came back written for a buyer outside the United States, a side effect of the third-party service we query Copilot through. Both are excluded, and are marked in the `status` column of `answers.csv`. Every failed engine call was retried; none was left unanswered.
5. **Quality check.** Every answer was checked against the question it was filed under. 18 answers that answered a different question, merged two questions, returned an error or refusal, or returned only a place name were asked again one at a time.
6. **Named.** One language model call per answer listed the provider firms that the answer named, excluding directories, publications, citation labels and software tools. Names were normalised and aliases merged, by rule and by hand. A firm counts once per answer, however often the answer repeats it. The share of answers is answers naming the firm divided by answers measured in that category.
7. **Cited.** A domain counts once per answer if it appears in the source list the engine returned with the answer. Cited sources come from Gemini, Copilot, Google AI Mode and Google AI Overviews. ChatGPT's answers in both runs came back without a machine-readable source list, so ChatGPT has no cited domains in this data.
8. **Accuracy.** Two hand checks of 20 randomly drawn answers each, one per batch, compared the extracted firm list with the raw answer text. First batch: 19 of 20 exactly right, 125 firms extracted, none wrong, 2 missed. Second batch: 17 of 20 exactly right, 150 firms extracted, 1 counted that the answer named only as unsuitable, 3 missed.

**Not measured:** location personalisation for the chat engines, logged-in or personalised sessions, run-to-run variation (the same question asked again can return different firms), and model versions, which change without notice. The two batches were measured a day apart.

We did not contact or pay any firm named here, and no firm saw these results before publication. We left out our own category (AI search, SEO and outbound agencies).

## Licence

The data is released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it for any purpose, including commercial use, if you credit SourceRank AI and link to the source.

## How to cite

> SourceRank AI (2026). Who AI recommends: the firms ChatGPT, Gemini and Google AI name in 22 B2B categories. Measured 10 and 11 October 2026. https://sourcerankai.com/research/who-ai-recommends/

GitHub shows a "Cite this repository" button built from `CITATION.cff`.

## About SourceRank AI

[SourceRank AI](https://sourcerankai.com) measures and improves how often AI answer engines name and cite a company when its buyers ask for a provider. Founder: Frederik Jakobsen, also the founder of [Danish Lead Co](https://danishleadco.io). For a comment, a chart or a category we have not covered, see the [press page](https://sourcerankai.com/press/).
