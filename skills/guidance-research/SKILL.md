---
name: guidance-research
description: "Search for and compile the latest management guidance for a company into a structured markdown document that the forecast-model skill can reference. Pulls from earnings call transcripts, press releases, investor presentations, and SEC filings. MANDATORY TRIGGERS: any mention of 'guidance', 'compile guidance', 'research guidance', 'earnings call', 'management targets', or when running the forecast pipeline and guidance figures haven't been provided. Also trigger before the forecast-model skill if the user hasn't supplied guidance inputs."
---

# Guidance Research Skill

## Overview

Search for the latest management guidance, analyst estimates, and forward-looking commentary for a given company, then compile it into a structured markdown document. The output document follows a standardized format that the `forecast-model` skill reads directly.

## Pipeline Position

**Step 2 of 5.** Runs after `financial-statements` (Step 1), before `forecast-model` (Step 3).

Full pipeline: `financial-statements` (1) → `guidance-research` (2) → `forecast-model` (3) → `valuation-bands` (4) → `price-target` (5)

---

## Input

The user provides:
- **Ticker** (e.g., AME, PWR, AAPL)
- **Forecast horizon** (default: next 2 fiscal years, e.g., FY2026-FY2027)
- Optionally: specific guidance figures they already have (skip searching for those)

## Output

A markdown file saved to the workspace folder:
`{TICKER}_Guidance.md`

This file is the single source of truth for all forecast inputs. The forecast-model skill reads it instead of requiring the user to supply guidance manually.

---

## Search Strategy

### Priority Sources (search in this order)

1. **Most recent earnings call transcript / press release**
   - Search: `"{TICKER} Q{N} {YEAR} earnings call transcript"` or `"{Company Name} Q{N} {YEAR} earnings results"`
   - Usually the richest source: revenue guidance, EPS guidance, EBITDA guidance, segment commentary, margin outlook
   - Look for the "Outlook" or "Guidance" section of the press release
   - Earnings call Q&A often has segment-level detail not in the prepared remarks

2. **Investor presentation / investor day materials**
   - Search: `"{TICKER} investor day {YEAR}"` or `"{Company Name} investor presentation"`
   - Often has medium-term targets (3-5 year), segment strategy, capital allocation plans
   - Good source for segment growth rates and margin expansion targets

3. **SEC filings (10-K / 10-Q MD&A section)**
   - The "Management's Discussion and Analysis" section sometimes includes forward-looking statements
   - Less common for hard numbers, but useful for qualitative margin commentary

4. **Analyst consensus estimates**
   - Search: `"{TICKER} consensus estimates {YEAR}"` or `"{TICKER} analyst estimates"`
   - Use as a cross-check against management guidance, not as the primary source
   - Useful when management doesn't guide on a specific metric (e.g., no segment-level guidance)

### What to Search For

For each source, extract these data points (if available):

| Data Point | Priority | Notes |
|------------|----------|-------|
| **Total Revenue Guidance** | Required | Range (low-mid-high) or point estimate |
| **Segment Revenue Guidance** | High | Often not given explicitly; may need to derive from commentary |
| **Segment Growth Rates** | High | Sometimes stated as % growth, sometimes as absolute targets |
| **EPS Guidance (GAAP)** | Required | Range or midpoint |
| **EPS Guidance (Adjusted)** | Required | Often the headline number management gives |
| **EBITDA Guidance** | Required (if EV/EBITDA co) | Skip if company is P/E-valued and doesn't report EBITDA |
| **Adj EBITDA Guidance** | Required (if EV/EBITDA co) | Same as above |
| **Margin Commentary** | Medium | Gross margin expansion/contraction, SGA leverage, etc. |
| **Tax Rate Guidance** | Medium | Effective tax rate expectation |
| **Share Count / Buyback** | Medium | Diluted shares expectation, buyback authorization |
| **CapEx Guidance** | Low | Useful for BS forecasting (not in current skill scope) |
| **Free Cash Flow Guidance** | Low | Cross-check metric |
| **Capital Allocation** | Low | M&A pipeline, debt paydown, dividend policy |

### Handling Missing Data

Not every company guides on every metric. When a data point isn't available:

1. **No segment-level guidance:** Note "Not guided. Back-solve from total revenue guidance using historical segment mix." The forecast skill has a back-solving algorithm for this.
2. **No EBITDA guidance:** Check `company_profiles.json` → `ebitda.reported`. If `false`, this is expected (P/E company). If `true`, look harder or note "Not explicitly guided; use historical EBITDA margin trend."
3. **No margin commentary:** Default to "Assume stable margins (use most recent FY actuals as starting point)."
4. **No EPS guidance:** Rare for public companies. Flag as a gap. Check if they guide on net income instead.

---

## Output Document Format

The markdown file MUST follow this exact structure. The forecast-model skill parses these section headers and field names.

```markdown
# {TICKER} ({Company Name}) — Management Guidance

## Meta
- **Source Date:** {date of most recent earnings release}
- **Earnings Period:** Q{N} {YEAR} (most recent reported quarter)
- **Forecast Horizon:** FY{YEAR1} - FY{YEAR2}
- **Valuation Basis:** {EV/EBITDA | P/E} (from company_profiles.json)
- **Currency/Units:** {USD thousands | USD millions | etc.}

## Revenue Guidance
- **FY{YEAR1} Total Revenue:** ${low} - ${high} (midpoint: ${mid})
- **FY{YEAR2} Total Revenue:** ${low} - ${high} (midpoint: ${mid}) [or "Not guided"]
- **Source:** {exact source, e.g., "Q4 2025 Earnings Call, Feb 19, 2026"}

## Segment Growth
- **{Segment 1 Name}:** {growth rate or absolute target}
  - Commentary: "{relevant quote or paraphrase}"
  - Source: {source}
- **{Segment 2 Name}:** {growth rate or absolute target}
  - Commentary: "{relevant quote or paraphrase}"
  - Source: {source}
- [repeat for each segment]
- **Back-solve needed:** {Yes/No} — {explain if total guided but segments not}

## Earnings Guidance
- **FY{YEAR1} GAAP EPS:** ${low} - ${high} (midpoint: ${mid})
- **FY{YEAR1} Adjusted EPS:** ${low} - ${high} (midpoint: ${mid})
- **FY{YEAR2} GAAP EPS:** ${low} - ${high} (midpoint: ${mid}) [or "Not guided"]
- **FY{YEAR2} Adjusted EPS:** ${low} - ${high} (midpoint: ${mid}) [or "Not guided"]
- **Source:** {source}

## EBITDA Guidance (skip if P/E company)
- **FY{YEAR1} EBITDA:** ${low} - ${high} (midpoint: ${mid})
- **FY{YEAR1} Adj EBITDA:** ${low} - ${high} (midpoint: ${mid})
- **FY{YEAR2}:** [same format or "Not guided"]
- **Source:** {source}

## Margin & Cost Commentary
- **Gross Margin:** {expanding/stable/contracting} — "{commentary}"
- **SGA:** {leveraging/stable/investing} — "{commentary}"
- **Other:** {any notable items — restructuring, one-time charges, etc.}
- **Source:** {source}

## Tax & Below-the-Line
- **Effective Tax Rate:** {guided rate or "Not guided, use FY{YEAR} actual of X%"}
- **Interest Expense:** {any commentary on debt/refinancing}
- **NCI:** {any commentary or "Not material"}
- **Source:** {source}

## Share Count
- **Diluted Shares Outstanding:** {guided or latest actual}
- **Buyback Program:** {authorization size, pace commentary}
- **Source:** {source}

## Analyst Consensus (cross-check)
- **FY{YEAR1} Revenue Consensus:** ${value}
- **FY{YEAR1} EPS Consensus:** ${value}
- **FY{YEAR1} EBITDA Consensus:** ${value} (if applicable)
- **Source:** {source}

## Additional Notes
- {Any qualitative context: macro tailwinds/headwinds, M&A pipeline, backlog trends, etc.}
```

---

## Step-by-Step Process

### Step 1: Load Company Profile

Read `company_profiles.json` to get:
- Company name (for search queries)
- Segment names (to know what segment guidance to look for)
- `ebitda.reported` (determines whether to search for EBITDA guidance)
- Units (for sanity-checking numbers found in searches)
- Fiscal year end month (to determine which FY the guidance refers to)

If the profile doesn't exist yet (company hasn't been extracted), ask the user for the company name and use web search to determine segment structure and valuation basis.

### Step 2: Determine Most Recent Earnings Period

Figure out the latest reported quarter:
- Check the existing Excel file's most recent quarterly column header
- Or search: `"{TICKER} latest earnings date"` to confirm

This determines which earnings call to search for.

### Step 3: Search for Earnings Call / Press Release

Use WebSearch to find the most recent earnings results:

```
Search queries (try in order until you find the data):
1. "{Company Name} Q{N} {YEAR} earnings results press release"
2. "{TICKER} Q{N} {YEAR} earnings call guidance outlook"
3. "{Company Name} {YEAR} guidance update"
```

Use WebFetch to read the press release or transcript. Focus on:
- "Outlook" or "Full-Year Guidance" section of the press release
- Management's prepared remarks about forward expectations
- Q&A responses about specific metrics

### Step 4: Search for Supplementary Sources

If the earnings call didn't provide all needed data points:

```
Search queries:
1. "{Company Name} investor day {YEAR}" (for medium-term targets)
2. "{TICKER} FY{YEAR} analyst estimates consensus" (for cross-check)
3. "{TICKER} {YEAR} annual report guidance" (for MD&A forward statements)
```

### Step 5: Search for Analyst Consensus

Even if management guided on everything, get consensus as a cross-check:

```
Search queries:
1. "{TICKER} earnings estimates FY{YEAR}"
2. "{TICKER} consensus revenue EPS {YEAR}"
```

### Step 6: Compile the Document

Fill in the output template with all collected data. For each figure:
- Use the midpoint of ranges as the primary number
- Note the full range in parentheses
- Cite the exact source (document name + date)
- Flag any figures that were derived or estimated rather than directly guided

### Step 7: Gap Analysis

At the end of compilation, check for missing required fields:

**Required (flag as WARNING if missing):**
- Total revenue guidance (at least FY+1)
- EPS guidance (at least FY+1)
- EBITDA guidance (only if EV/EBITDA company)

**Important (flag as NOTE if missing):**
- Segment-level growth rates
- Margin commentary
- Tax rate

If critical gaps exist, note them prominently so the user can supply the missing data before running the forecast.

### Step 8: Save and Present

Save to: `{workspace}/{TICKER}_Guidance.md`

Present a brief summary to the user highlighting:
- Key guidance figures found
- Any gaps or items that need user input
- Sources used

---

## Edge Cases

### Company Hasn't Reported Yet This Quarter
If the most recent quarter hasn't been reported yet (e.g., searching in March for a company with Dec FY that reports in February), use the prior quarter's guidance. Note the staleness.

### Guidance Withdrawn or Suspended
Some companies suspend guidance during uncertainty (COVID, M&A transitions). Note this explicitly and fall back to analyst consensus as the primary source.

### Mid-Year Guidance Revisions
Companies sometimes raise or lower guidance mid-year. Always use the MOST RECENT guidance, and note if it was revised from the initial outlook.

### Fiscal Year Mismatch
Some companies have non-calendar fiscal years (e.g., AAPL ends in September). The "FY{YEAR}" in the document should match the company's fiscal year, not calendar year. Note the fiscal year end date in the Meta section.

### Multiple Share Classes
For companies with dual-class shares (e.g., GOOG/GOOGL), note which share class the EPS and share count refer to.

---

## Quality Checks

Before saving, verify:
1. Revenue and EPS guidance figures are in the correct units (match the extraction workbook)
2. Segment names match what's in `company_profiles.json` and the Revenue Segments sheet
3. FY labels match the company's actual fiscal year
4. All sources are cited with specific dates
5. No guidance figures are stale (from a prior quarter when newer data exists)
6. EBITDA section is present only if the company is EV/EBITDA-valued
7. Midpoints are correctly calculated from ranges

---

## Final Step: Update Manifest

After completing this skill, update `_MANIFEST.md` in the project root folder. Find the row for this ticker in the Tier 2 table and update the **Pipeline Progress** column to reflect that Steps 1-2 are complete.

Example: After running the guidance-research skill for ETN, change its row from:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Step 1 complete |`
to:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Steps 1-2 complete |`

If a separate guidance document file was created (e.g., `ETN_Guidance.md`), add it as a new row:
`| ETN_Guidance.md | ETN | Guidance research | Steps 1-2 complete |`

This keeps the manifest current so future sessions know exactly where each ticker stands in the pipeline.
