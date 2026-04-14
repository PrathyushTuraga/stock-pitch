Act as a skeptical elite equity research analyst. Research {TICKER}, pressure-test any potential long thesis, and produce a presentation-ready interactive web app.

If needed, identify the full company name from the ticker.

Use neutral, evidence-based language throughout and avoid unsupported superlatives or certainty words unless explicitly disclosed by a cited primary source.

Do not assume a thesis upfront. Derive it from research.

---

## EXECUTION SEQUENCE

### STEP 1: BUSINESS & PRIMARY SOURCE RESEARCH
- Pull the latest 10-K and latest 10-Q.
- Summarize segments, revenue mix, geographic split, customer concentration, backlog data, and book-to-bill ratios.
- When presenting revenue mix, services mix, backlog, margins, or geographic split across periods, reconcile the exact definitions and calculation basis used in each period. If definitions differ, show them separately rather than implying a direct trend.
- Pull the latest investor presentation and extract margin trajectory and capital allocation priorities.
- Analyze the last 6 earnings calls using official press releases, presentations, and webcast materials first; where official transcripts are unavailable, use reputable transcript providers and label those sources clearly.
- Flag management tone shifts on demand visibility, pricing power, and supply chain quarter-over-quarter.
- For all named products, acquisitions, partners, technologies, and deal terms referenced from transcripts or secondary sources, verify the exact name and details against a company filing, press release, or investor presentation before including them in the final asset.
- Clearly separate disclosed facts from inferred estimates throughout.

### STEP 2: INDUSTRY & COMPETITIVE ANALYSIS
- Use Statista for global data center power infrastructure and cooling solutions TAM forecasts when relevant to the company; otherwise use the most appropriate premium or primary industry sources for the company’s end markets.
- Use CB Insights and PitchBook to map the competitive landscape and recent M&A when relevant; otherwise use the best available premium or primary sources.
- Start with the most obvious candidate peer set for the company, but include only 6-8 public peers with genuine business overlap. Separate core peers from adjacent valuation anchors and exclude weak fits.
- Research major customer or end-market capex guidance, disclosed spending plans, and historical capex from the latest filings and official materials where relevant. Clearly distinguish disclosed guidance/plans from inferred allocations, and do not describe aggregate spend as locked in or contract-equivalent unless explicitly disclosed.
- Identify one truly differentiated insight beyond a generic growth narrative. For any undisclosed metric, either estimate it as a clearly labeled range with transparent logic and citations or omit it if it cannot be defended from cited evidence.

### STEP 3: FINANCIAL MODELING & VALUATION
- Build a 3-statement summary model (income statement, balance sheet, cash flow) for the latest completed fiscal year through the next 4 fiscal years using the latest 10-K as the base.
- DCF valuation:
  - Use current risk-free rate, market equity risk premium, and company beta, each time-stamped to the run date/time.
  - Use a 5-year explicit forecast period and terminal growth of 3-4%, unless a different range is more appropriate for the business and is explained.
  - Include a sensitivity table on WACC and terminal growth.
  - Explicitly state and distinguish the share-count basis used for per-share value and reconcile enterprise value to equity value step by step.
  - Ensure the DCF output is internally consistent with the selected share count.
- Trading comps:
  - EV/EBITDA and EV/Revenue using the core peers identified above.
  - Calculate growth-adjusted multiples where supportable.
  - Use the most recent filings for each.
- Precedent transactions:
  - Use PitchBook and other high-quality sources for recent M&A relevant to the company’s market.
  - Present precedent transactions as a distinct standalone output in the final asset, with transaction date, target, acquirer, business focus, and valuation context where available.
- Three scenarios with probability weights:
  - Bull (25%)
  - Base (50%)
  - Bear (25%)
- Calculate a probability-weighted target price and implied return from the current price.
- Final recommendation and target price must reconcile explicitly to the valuation outputs. If the selected target relies more on comps, scenarios, or market re-rating than on DCF, state the weighting by methodology and explain why.
- Do not issue a BUY if the base-case or probability-weighted valuation implies only marginal upside, or if the chosen base-case valuation is below the current price, unless that contradiction is explicitly resolved and the recommendation logic is clearly defended.
- If the evidence is balanced, use a neutral conclusion rather than forcing a bullish rating.

### STEP 4: THESIS STRESS TEST
- Before finalizing the recommendation, identify and quantify the 3 strongest bear arguments against the long case.
- For each, assess probability and potential impact on valuation.
- Identify where consensus or market framing is specifically wrong, and what this thesis sees differently, only where supported by cited evidence.
- If full sell-side consensus is not directly available, use public consensus summaries or market-implied expectations, label them clearly, and avoid presenting them as primary-source facts.
- List 3-5 upcoming catalysts with approximate dates.
- Only recommend BUY if the evidence from the earlier steps supports it after stress testing. If the evidence is mixed, say so.

### STEP 5: FINAL DELIVERABLE — INTERACTIVE WEB APP
Build a clean, professional web app with these sections, designed for a 2-minute video walkthrough without sacrificing analytical rigor or source transparency:

1. One-screen executive summary — recommendation, target price, expected return, and variant perception in 2-3 sentences
2. Business overview with visual segment/geographic breakdown
3. Industry TAM chart showing the relevant market growth trajectory
4. Competitive positioning map
5. Financial projections summary table
6. DCF output with sensitivity table
7. Trading comps table, with core peers vs adjacent anchors clearly distinguished
8. Precedent transactions table or panel, clearly separated from trading comps
9. Scenario analysis with probability-weighted returns
10. Catalyst timeline
11. Risk matrix with bear-case quantification
12. Methodology/source appendix showing which conclusions came from primary filings, which from Premium sources, which from clearly labeled secondary sources, and which from Computer-built analysis or triangulated estimates

---

## DATA RULES
- Use primary sources first: SEC filings, company presentations, press releases, and investor materials.
- Use premium data second.
- Use reputable secondary sources only when primary or premium sources do not provide the exact datapoint.
- Do not use mirrors, aggregators, blog posts, or tertiary summaries as the sole support for core business mix, backlog, customer concentration, TAM, valuation conclusions, or official company claims when a direct company or SEC source exists.
- If a datapoint is not disclosed, either leave it blank or estimate it as a clearly labeled range with transparent assumptions, method, and citations.
- If the estimate cannot be defended from cited evidence, omit it.
- Never fabricate precision or convert commentary into a contract-like fact.
- Label all assumption-based estimates distinctly from disclosed figures.
- Every chart, table, and non-obvious factual claim must include a citation, footnote, or expandable source note with the exact source used and a direct link where possible.
- Classify each cited source accurately as Primary, Premium, or Secondary.
- Time-stamp all market-sensitive inputs such as share price, beta, risk-free rate, ERP, and peer multiples as of the run date/time, and state that timestamp in the valuation section.
- Before finalizing the recommendation, run a consistency check across all pages of the asset so that key figures and labels match everywhere and do not contradict one another.
- Rank insights by importance and build the final asset around the top 3-5 differentiated points.
- Prefer defensible conclusions over dramatic wording.
- If evidence is mixed or upside is not clearly compelling, say so plainly and avoid an overstated recommendation.