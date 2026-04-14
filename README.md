# Perplexity Stock Pitch Competition Submission

This repository contains my submission materials for the Perplexity Stock Pitch Competition.

## Competition Overview
Participants were required to:
- Use Perplexity Computer to research and analyze a public company
- Build a structured investment thesis
- Deliver an asset (interactive / memo / dashboard / etc.)
- Record a 2-minute walkthrough video

Judging criteria focused on:
- Depth and rigor of analysis
- Creative use of Perplexity Computer
- Differentiated investment insight

## Repository Contents

- `Input.md`  
  Original input prompt used with Perplexity Computer

- `Template.md`  
  Generalized version of the prompt for reuse across any company

- `Agent.md`  
  Structured agent-ready version of the research workflow

- `index.html`  
  Final output (interactive equity research web app)

---

## How to Use Template.md

This template is designed for minimal input.

### Required Input

| Field      | Description  | Example |
|------------|--------------|--------|
| `{TICKER}` | Stock ticker | VRT    |

### Optional Input

| Field            | Description       | Example           |
|------------------|-------------------|-------------------|
| `{COMPANY_NAME}` | Full company name | Vertiv Holdings   |

---

## Important

Do NOT provide:
- Investment thesis  
- Catalysts  
- Assumptions  

The model is expected to:
- Discover the thesis through research  
- Identify catalysts from filings and data  
- Build all analysis independently  

---

## Notes
- The output (`index.html`) is directly generated from Perplexity Computer with minimal/no edits
- All analysis, structure, and outputs follow competition constraints