---
name: financial-statements
description: "Pull company financial statements (Income Statement, Balance Sheet, Revenue Segments, Cash Flow) directly from SEC EDGAR 10-Q and 10-K filings and consolidate them into a single formatted Excel file. MANDATORY TRIGGERS: any mention of 'financial statements', 'earnings', '10-Q', '10-K', 'quarterly financials', 'income statement', 'balance sheet', 'revenue segments', 'pull financials', 'earnings filings', or any request to gather financial data for a company ticker into a spreadsheet. Also trigger when the user names a stock ticker and a date range in the context of financial data. This skill handles the full pipeline: SEC EDGAR filing lookup, HTML parsing of each filing, data extraction, quarter mapping, and Excel output. Always use this skill even if the user just says something like 'pull AAPL financials' or 'get me Tesla's quarterly data'."
---

# Financial Statement Extraction — SEC EDGAR Direct Pipeline

This skill automates pulling financial statements from SEC EDGAR 10-Q and 10-K filings and consolidating them into a formatted Excel workbook. Every number comes directly from the company's own filings, not from third-party aggregators.

## Pipeline Position

**Step 1 of 5.** This is the foundation skill. Run this first.

Full pipeline: `financial-statements` (1) → `guidance-research` (2) → `forecast-model` (3) → `valuation-bands` (4) → `price-target` (5)

**Pipeline split rule:** When running the full pipeline, ALWAYS split into two sessions:
- **Session 1:** Steps 1-2 (extraction + guidance). End by presenting verification results for user review.
- **Session 2:** Steps 3-5 (forecast + valuation bands + price target). Only start after user confirms extraction accuracy.

This prevents context window pressure from degrading extraction accuracy, which is the most critical step.

---

## Why Direct SEC Extraction

Third-party sites (stockanalysis.com, macrotrends, etc.) sometimes have inaccurate or delayed data, and WebFetch is blocked for most of them. By going straight to SEC EDGAR, every number is source-verified from the company's actual filing HTML. The tradeoff is more extraction work, but the data is authoritative.

## Input

The user provides:
- **Company ticker** (e.g., AAPL, MSFT, TSLA)
- **Date range** (e.g., "Q1 2023 to Q1 2026", "last 3 years", "FY2022-FY2024")
- **Statements requested** (default: IS + BS + Revenue Segments; Cash Flow only if requested)

## Output

Excel workbook saved to the workspace folder:
`{TICKER}_Financial_Statements_{START}_{END}.xlsx`

Sheets: one per statement type. Columns: quarterly (oldest→newest left to right), then annual. Formatting per the xlsx skill standards (read the xlsx SKILL.md before building).

---

## Company Profile Registry

Before starting any extraction, check `references/company_profiles.json` (relative to this skill's directory). This file stores company-specific metadata discovered during previous extractions: CIK, fiscal calendar, IS/BS label mappings, segment keywords, and parsing notes.

**On every extraction request:**
1. Read `company_profiles.json`
2. If the ticker exists: use the cached profile. Skip discovery. Go straight to Step 2 (filing list fetch) and Step 4 (batch parse using known labels).
3. If the ticker is new: run the full pipeline including discovery. After successful extraction, **automatically save** a new profile entry to `company_profiles.json` before delivering the file.

**What goes in a profile:**
- `cik` — SEC CIK number (zero-padded to 10 digits)
- `name` — company legal name
- `fiscal_year_end_month` — integer (9 for September, 12 for December, etc.)
- `quarter_map` — which calendar months map to Q1/Q2/Q3/Q4
- `is_labels` — mapping of standard keys (total_revenue, net_income, etc.) to the exact text the company uses in their filings
- `bs_labels` — same for balance sheet line items
- `segment_keywords.product` — array of product/service segment names
- `segment_keywords.geographic` — array of geographic segment names
- `segment_identification` — keywords to find the right tables in the filing HTML
- `backlog.reported` — boolean: does this company report backlog/RPO?
- `backlog.location` — where in the filing it appears: "table_mda", "table_notes", or "inline_text"
- `backlog.search_terms` — text patterns to find the backlog data (e.g., "Funded backlog", "Remaining Performance Obligations")
- `backlog.categories` — line items to extract (e.g., ["Funded", "Unfunded", "Total"])
- `backlog.notes` — any parsing quirks specific to this company's backlog reporting
- `parsing_notes` — company-specific quirks discovered during extraction
- `last_extracted` — date of most recent extraction
- `verified_benchmarks` — known revenue figures for spot-checking

**Updating profiles:** If an extraction reveals that labels have changed (companies occasionally rename segments or restructure their IS), update the profile entry. Always preserve existing parsing_notes and append new ones.

---

## The Pipeline (7 Steps)

### Step 1: Set Up Chrome MCP

Get the Chrome tab context and navigate a tab to any sec.gov page. All JavaScript fetches to SEC EDGAR APIs must run from a sec.gov domain page due to CORS restrictions. This is non-negotiable — fetch() calls to data.sec.gov will fail from any other domain.

```
tabs_context_mcp (createIfEmpty: true)
navigate tab to https://www.sec.gov/
```

### Step 2: Look Up CIK and Filing List

From the sec.gov tab, run JavaScript to:
1. Get the company's CIK number from the ticker
2. Fetch the full filing list from the submissions API
3. Filter to 10-Q and 10-K filings

```javascript
(async () => {
  // Ticker → CIK lookup
  const tickerMap = await fetch('https://www.sec.gov/files/company_tickers.json');
  const tickers = await tickerMap.json();
  let cik = null;
  for (const key of Object.keys(tickers)) {
    if (tickers[key].ticker === '{TICKER}') {
      cik = String(tickers[key].cik_str).padStart(10, '0');
      break;
    }
  }
  // Get filing list
  const subResp = await fetch(`https://data.sec.gov/submissions/CIK${cik}.json`);
  const subData = await subResp.json();
  const recent = subData.filings.recent;
  const filings = [];
  for (let i = 0; i < recent.form.length; i++) {
    if (recent.form[i] === '10-Q' || recent.form[i] === '10-K') {
      filings.push({
        form: recent.form[i],
        filingDate: recent.filingDate[i],
        reportDate: recent.reportDate[i],
        accessionNumber: recent.accessionNumber[i],
        primaryDocument: recent.primaryDocument[i]
      });
    }
  }
  return JSON.stringify({cik: subData.cik, name: subData.name, filings});
})()
```

### Step 3: Determine Which Filings to Fetch

This is where the quarter-mapping logic lives. Understanding it is critical.

**10-Q filings** contain:
- Income Statement: "Three Months Ended" with 2 columns — current quarter and same quarter prior year
- Balance Sheet: 2 columns — current quarter-end and prior fiscal year-end
- Segments: same structure as IS (current quarter + year-ago quarter)

So each 10-Q gives you **2 quarters of IS/segment data** and **1 quarter of BS data**.

**10-K filings** contain:
- Income Statement: 3 columns — current FY, prior FY, 2-year-ago FY
- Balance Sheet: 2 columns — current FY-end and prior FY-end
- Segments: 3 years of annual data (with interspersed change % columns — see Step 4)

**Q4 handling depends on the company.** During discovery, check whether the 10-K reports Q4 as a standalone column or only the full fiscal year:
- **Q4 reported standalone:** Some companies (especially those with Dec FY-end, or companies that include a Q4 column in their 10-K) report Q4 directly. In this case, treat Q4 like any other quarter — extract it from the 10-K's Q4 column.
- **Q4 implicit in annual only:** Most companies' 10-K only reports the full fiscal year. In this case, derive Q4: `Q4 = FY_annual - Q1 - Q2 - Q3`. You still need the 10-K to get the FY annual figure for the derivation.

Record which pattern applies in the company profile as `"q4_reporting": "standalone"` or `"q4_reporting": "derive_from_annual"`.

**CRITICAL: Q4 derivation applies ONLY to flow statements (IS, Segments, EBITDA).** The Balance Sheet is a point-in-time snapshot. Q4-end = FY-end (same date), so BS Q4 values equal the FY year-end values from the 10-K. NEVER compute BS Q4 as FY - Q1 - Q2 - Q3 — that produces garbage (negative numbers).

**FY annual columns are always SUM formulas.** Regardless of whether Q4 is standalone or derived, the FY column in Excel should always be `=SUM(Q1:Q4)` — not a hardcoded annual figure from the 10-K. This makes the spreadsheet auditable and internally consistent. The 10-K annual figure is used only as an intermediate value when Q4 needs to be derived; it never appears directly in the final output.

**Planning which filings to fetch:**

Given a requested range like "Q1 2023 to Q1 2026", work backwards:
1. List all 10-Q and 10-K filings in the range
2. For each quarter you need, identify which filing provides it (current column or prior-year comparison column)
3. Build a mapping: `{quarter_label: (filing_id, array_index)}`
4. For Q4 quarters: if `q4_reporting` is "standalone", map to the 10-K's Q4 column. If "derive_from_annual", mark as 'derive' (computed from FY annual minus Q1-Q3)

Example mapping for a company where Q4 is derived (e.g., Apple):
```python
q_source = {
    'Q1 2023': ('Q1_2024', 1),  # from Q1_2024 filing's prior-year column
    'Q2 2023': ('Q2_2023', 0),  # from Q2_2023 filing's current column
    'Q3 2023': ('Q3_2023', 0),
    'Q4 2023': 'derive',         # FY2023 - Q1 - Q2 - Q3
    'Q1 2024': ('Q1_2024', 0),
    # ... etc
}
# 10-K annual values used only for Q4 derivation, not hardcoded into output
fy_annual = {
    'FY 2023': ('FY_2023', 0),
    'FY 2024': ('FY_2024', 0),
    'FY 2025': ('FY_2025', 0),
}
```

For the Balance Sheet, each quarter's data comes from that quarter's own filing (point-in-time snapshot), and FY-end quarters come from the 10-K:
```python
bs_q_source = {
    'Q2 2023': 'Q2_2023',
    'Q3 2023': 'Q3_2023',
    'Q4 2023': 'FY_2023',  # FY-end = Q4-end
    'Q1 2024': 'Q1_2024',
    # ... etc
}
```

**Fiscal year calendars matter.** Apple's FY ends in September (Q1=Oct-Dec, Q2=Jan-Mar, Q3=Apr-Jun, Q4=Jul-Sep). Microsoft's ends in June. Tesla's ends in December (standard). Always check the reportDate from the filing list to determine the fiscal calendar.

### Step 4: Batch-Fetch and Parse All Filing HTMLs

This is the most complex step. Fetch all needed filing HTMLs in a single JavaScript execution using DOMParser, then extract IS, BS, and segment tables from each.

The filing URL pattern is:
```
https://www.sec.gov/Archives/edgar/data/{CIK}/{ACCESSION_DASHES}/{PRIMARY_DOC}
```
Where `{ACCESSION_DASHES}` = accessionNumber with dashes removed (e.g., `0000320193-25-000079` → `000032019325000079`).

**Batch fetch pattern** (run from sec.gov tab):

```javascript
(async () => {
  const filings = [
    {id: 'Q2_2023', url: 'https://www.sec.gov/Archives/edgar/data/...'},
    {id: 'Q3_2023', url: '...'},
    // ... all filings
  ];

  const results = {};
  for (const f of filings) {
    const resp = await fetch(f.url);
    const html = await resp.text();
    const doc = new DOMParser().parseFromString(html, 'text/html');
    const tables = doc.querySelectorAll('table');

    // Extract IS, BS, and segment tables
    // ... (see extraction patterns below)

    results[f.id] = {is: isData, bs: bsData, prodSeg: prodData, geoSeg: geoData};
  }
  return JSON.stringify(results);
})()
```

**Important:** 10-Q/10-K HTML files are large (1-5MB). If you have many filings, batch them in groups of 3-4 to avoid Chrome tab memory issues. The JavaScript execution may need to be split across multiple calls.

#### Extraction Patterns

**Finding the right tables:** Search all `<table>` elements by their text content for identifying keywords:
- IS table: contains "Total net sales" (or "Total revenue") AND "Cost of sales" AND "Net income"
- BS table: contains "Total assets" AND "Total liabilities"
- Product segments: contains company-specific product names (e.g., "iPhone", "Mac", "iPad" for Apple)
- Geographic segments: contains region names (e.g., "Americas", "Europe", "Greater China")

**Parsing table cells:** SEC filing HTML splits numbers across multiple `<td>` cells — the `$` sign is often in its own cell, and negative numbers use parentheses. Clean each row:

```javascript
function parseRow(row) {
  const cells = row.querySelectorAll('td, th');
  const label = cells[0]?.textContent.trim();
  const values = [];
  for (let i = 1; i < cells.length; i++) {
    let t = cells[i].textContent.trim().replace(/[\s,$]/g, '');
    if (!t || t === '—' || t === '%') continue;
    if (t.startsWith('(') && t.endsWith(')')) {
      t = '-' + t.slice(1, -1);
    }
    const num = parseFloat(t.replace(/,/g, ''));
    if (!isNaN(num)) values.push(num);
  }
  return {label, values};
}
```

**10-K segment tables have interspersed change percentages.** The table looks like:
```
iPhone | $209,586 | 4% | $201,183 | —% | $200,583
```
After cleaning, you get 6 values: `[209586, 4, 201183, 0, 200583]` (or similar). For annual values only, extract positions 0, 2, 4 (skipping the percentages):

```javascript
function cleanFYSeg(values) {
  // For 10-K segment tables: values alternate between amounts and change %
  // Pattern: [amount, change%, amount, change%, amount]
  // Extract just the amounts at positions 0, 2, 4
  if (values.length >= 5) return [values[0], values[2], values[4]];
  if (values.length >= 3) return [values[0], values[2]];
  return values;
}
```

**Label-based matching is essential for Balance Sheets.** Row order changes between filings (e.g., "Inventories" and "Vendor non-trade receivables" swap positions in older vs. newer filings). Never rely on row index — always match by label text. Use `includes()` for flexible matching, but watch for substring collisions:
- "Total liabilities" matches both "Total liabilities" and "Total liabilities and shareholders' equity"
- Fix: check the longer pattern first with an explicit if/elif chain

**10-Q value arrays:** Q1 filings have 2 values `[current, year_ago]`. Q2/Q3 filings may have 4 values `[quarterly_current, quarterly_year_ago, YTD_current, YTD_year_ago]`. Only use indices [0] and [1] for quarterly data.

#### Extraction Completeness Check (MANDATORY — do this DURING Step 4, not after)

The #1 source of incomplete workbooks is silently dropping rows that don't match profile labels. To prevent this:

**1. Extract ALL rows from each table first.** Do NOT filter by profile labels during parsing. Parse every `<tr>` in the IS/BS/segment table and store the full result:

```javascript
// WRONG — filters during parsing, drops unknown rows silently
const isData = {};
for (const row of rows) {
  const {label, values} = parseRow(row);
  if (profileLabels.includes(label)) {  // ← THIS DROPS ROWS
    isData[labelToKey(label)] = values;
  }
}

// RIGHT — extract everything, map later
const allRows = [];
for (const row of rows) {
  const {label, values} = parseRow(row);
  if (label && values.length > 0) {
    allRows.push({label, values});
  }
}
```

**2. Count and report extraction coverage.** After parsing each table, compare what you got vs. what the profile expects:

```javascript
// Count total rows with numeric data in the table
const totalTableRows = allRows.filter(r => r.values.length > 0).length;

// Map to profile keys
const mapped = {};
const unmapped = [];
for (const row of allRows) {
  const key = findProfileKey(row.label, profileLabels);
  if (key) {
    mapped[key] = row.values;
  } else {
    unmapped.push(row.label);
  }
}

console.log(`BS: ${Object.keys(mapped).length}/${totalTableRows} rows mapped to profile keys`);
if (unmapped.length > 0) {
  console.log(`BS UNMAPPED ROWS: ${unmapped.join(', ')}`);
}
```

**3. STOP if coverage is below threshold.** Before proceeding to Step 5:
- IS: If fewer than 80% of table rows are mapped, STOP. The profile labels are incomplete.
- BS: If fewer than 70% of table rows are mapped, STOP. The profile labels are incomplete.
- Segments: If fewer than 60% of table rows are mapped, STOP.

When stopped: examine the unmapped rows, update `is_labels`/`bs_labels` in `company_profiles.json` with the missing labels, and re-run the extraction.

**4. Include ALL mapped rows in the output.** The Excel workbook should contain every row that was successfully mapped to a profile key, not just a hardcoded subset. If the filing's BS has 22 line items and 20 map to profile keys, the Excel BS sheet should have 20 data rows — not 10.

**5. Log unmapped rows in the extraction report (Step 8d).** Even if coverage is above threshold, record which filing rows were NOT matched so the profile can be improved over time.

### Step 5: Build Data Grids

After extraction, organize the raw data into grids keyed by (line_item, quarter).

**IS/Segments grid building** — uses the q_source mapping:
```python
def get_val(key, quarter, raw_data, q_source, fy_source):
    src = q_source.get(quarter) or fy_source.get(quarter)
    if src == 'derive':
        year = quarter.split()[1]
        fy = get_val(key, f'FY {year}', raw_data, q_source, fy_source)
        q1 = get_val(key, f'Q1 {year}', raw_data, q_source, fy_source)
        q2 = get_val(key, f'Q2 {year}', raw_data, q_source, fy_source)
        q3 = get_val(key, f'Q3 {year}', raw_data, q_source, fy_source)
        if all(v is not None for v in [fy, q1, q2, q3]):
            return fy - q1 - q2 - q3
        return None
    if src is None:
        return None
    filing_id, idx = src
    vals = raw_data.get(filing_id, {}).get(key)
    if vals and isinstance(vals, list) and idx < len(vals):
        return vals[idx]
    return None
```

**BS grid building** — simpler since each quarter maps to exactly one filing:
```python
def get_bs_val(key, quarter, bs_data, bs_q_source):
    filing_id = bs_q_source.get(quarter)
    if filing_id is None:
        return None
    val = bs_data.get(filing_id, {}).get(key)
    if isinstance(val, list):
        return val[0]  # Current period is always first
    return val
```

### Step 6: Build the Excel Workbook

Read the **xlsx SKILL.md** first for formatting guidelines. Then use openpyxl.

**Formatting standards:**
- **Black font for everything** — all data values, formulas, totals. No blue/green/red color coding.
- Bold for subtotals/totals with top border
- SUM formulas for segment totals (not hardcoded sums)
- Arial 10pt, number format `#,##0` for millions
- Header row: bold, centered, gray fill (F2F2F2), bottom border
- Column A width ~42, data columns width ~14
- Freeze panes at B6 (or B7 for segments)
- EPS uses `#,##0.00` format

**Sheet structure:**
```
Row 1: "{Company} Inc. - {Statement Title}" (Title font, merged)
Row 2: "Amounts in millions (except per share data...)" (Subtitle, italic gray)
Row 3: "Source: SEC EDGAR 10-Q / 10-K filings (direct extraction)" (Source, small gray)
Row 4: (empty)
Row 5: Column headers (Q1 2023, Q2 2023, ..., FY 2023, FY 2024, ...)
Row 6+: Data rows
```

**Revenue Segments sheet** has two sections separated by a blank row:
1. "Revenue by Product" with SUM formula for Total
2. "Revenue by Geography" with SUM formula for Total

Both totals should match each other and the IS Total Revenue for each period. Minor differences (up to ~1% for FY annual) can occur due to 10-K reclassifications between the IS and segment note — this is normal and reflects how companies restate categories at year-end.

**Adjusted EPS rows in IS sheet**: For P/E-valued companies, add Adjusted (non-GAAP) EPS rows directly below the GAAP EPS and Shares rows. Place them after a blank row separator with the label "Non-GAAP Measures". Include:
- Adjusted Diluted EPS (primary — used for valuation)
- Adjusted Basic EPS (optional, include if readily available)

Adjusted EPS is a non-GAAP measure found in the **earnings press release (8-K filing)** or the **non-GAAP reconciliation table in 10-Q/10-K MD&A**. It is NOT in the standard GAAP financial statements.

**Where to find Adjusted EPS:**
1. **Preferred: 8-K earnings release** — Most companies issue an 8-K with an earnings press release exhibit (usually Ex-99.1) that contains an "Adjusted EPS" or "Non-GAAP EPS" reconciliation table. This is the most reliable source because it's published for every quarter.
2. **Alternative: 10-Q/10-K MD&A** — Some companies include a non-GAAP reconciliation in the MD&A section. Check the company profile's `adjusted_eps.location` field.
3. **Alternative: XBRL tags** — Some companies tag Adjusted EPS in XBRL (e.g., custom namespace tags like `eme:AdjustedDilutedEarningsPerShare`), but this is unreliable across companies.

**Extraction approach for Adjusted EPS:**
- Check `company_profiles.json` for the `adjusted_eps` field which specifies the source filing type, table markers, and label patterns.
- For 8-K sourced data: fetch the 8-K filing list from submissions API, filter to form type "8-K" filed around each quarter's earnings date, then parse the press release exhibit for the adjusted EPS table.
- For 10-Q/10-K sourced data: search the filing HTML you already fetched for the non-GAAP reconciliation table.
- Q4 Adjusted EPS: derive from FY Adjusted EPS if available, or extract directly from Q4 earnings release.
- FY Adjusted EPS: hardcode from 10-K or annual earnings release (do NOT sum quarterly values — Adjusted EPS is per-share and not additive).

**Adjusted EPS row formatting:**
- Same blue font for hardcoded inputs, `#,##0.00` number format
- Label: "Adjusted Diluted EPS" / "Adjusted Basic EPS"
- FY column: hardcoded from annual source (not SUM formula)
- Q4: derived as FY_adj_eps × FY_shares / Q4_shares approximation, or directly from Q4 earnings release

**Downstream pipeline usage of Adjusted EPS:**
- **Forecast model (Step 3):** Must include an Adjusted Diluted EPS forecast row. Project the non-GAAP add-back (e.g., after-tax intangible amortization) as a separate assumption, then compute Adjusted EPS = GAAP Diluted EPS + add-back per share.
- **PE Bands (Step 4) and Price Target (Step 5):** For P/E-valued companies with Adjusted EPS, use the Adjusted Diluted EPS as the earnings input — NOT GAAP Diluted EPS. The street values these names on adjusted earnings.
- **Exception:** If a company's Non-GAAP adjustments are immaterial (e.g., EME where GAAP ≈ Non-GAAP), use GAAP EPS for valuation.

**Backlog / RPO sheet**: If the company profile has `backlog.reported: true`, add a "Backlog" sheet with the same column structure (quarterly + annual). See the Backlog Extraction section below for details.

**After saving, run formula recalculation:**
```bash
python /path/to/xlsx/skills/scripts/recalc.py output.xlsx
```

### Step 7: Automated Verification (MANDATORY)

**Do not deliver the workbook until verification passes.**

Run the generic verification script from the project root:

```bash
python verify.py {TICKER}
```

This script automatically reads the company profile and checks **five phases**:

1. **Sheet Existence** — Are IS, BS, Revenue Segments sheets present? (Optional: EBITDA, Backlog based on profile)
2. **Row Completeness** — Does every label key in `is_labels`/`bs_labels` from the profile have a matching row in the sheet? This catches incomplete balance sheets and missing IS line items.
3. **Cell Completeness** — Does every expected row have numeric values in all quarterly data columns? Blank cells in core rows (revenue, total assets, net income) are errors. Blank cells in sparse items (gain on sales, impairment, etc.) are expected.
4. **Mathematical Relationships** — Cross-footing: GP = Rev - COGS, TA = TL + TE, Q1+Q2+Q3+Q4 = FY, segment total = IS revenue, plus any company-specific rules from `verification_rules` in the profile.
5. **Benchmark Validation** — Spot-checks extracted values against `verified_benchmarks` in the profile (e.g., FY2023 revenue).

**If verification fails:**
1. Read the specific errors in the report output
2. Fix the extraction data or update the profile labels
3. Re-run `python verify.py {TICKER}`
4. Repeat until exit code 0 (PASSED)

**For companies with unusual IS structures** (e.g., CEG's OpEx breakdown), add custom `verification_rules` to the company profile:
```json
"verification_rules": [
  {
    "name": "Total OpEx = COGS + O&M + D&A + Taxes",
    "sum_keys": ["cogs", "om", "da", "tax_other"],
    "equals_key": "total_opex",
    "tolerance": 1,
    "severity": "error"
  }
]
```

**For companies with legitimately sparse line items** (items that are blank in some quarters), add `sparse_items` to the profile:
```json
"sparse_items": ["gain_sale", "equity_income", "impairment"]
```

**After all checks pass:** Save to workspace and provide the file link.

---

## Backlog / RPO Extraction

If `profile['backlog']['reported'] == true`, extract backlog data and add a Backlog sheet. See **`references/backlog-extraction.md`** for the full guide: where backlog lives in filings, discovery process, sector patterns, sheet structure, and the critical Q4=FY point-in-time mapping.

---

## EBITDA / Adjusted EBITDA Extraction

If `profile['ebitda']['reported'] == true`, extract EBITDA data and add it to the bottom of the IS sheet. See **`references/ebitda-extraction.md`** for the full guide: when to extract, where it lives in filings, extraction patterns, Excel output structure, and company profile fields.

---

## Self-Evaluation Loop (Post-Extraction)

After every extraction run, perform a structured self-evaluation. This catches problems early and builds institutional memory into the skill so each subsequent run is more reliable.

### Step 8: Self-Evaluate

After Step 7 (Verify and Deliver), run through this checklist:

**8a. Data Integrity Checks**
These should already be PASSED from the mandatory Step 7 automated verification script. Confirm:
- [ ] Step 7 verification script ran and printed "PASSED — All cross-footing checks OK"
- [ ] No manual overrides were needed to pass (if any were, document why in 8b)
- [ ] Backlog figures are monotonically reasonable (not wild swings quarter to quarter unless explained by acquisitions)
- [ ] Backlog Q4 columns are populated for ALL rows (total AND every segment), not just the consolidated total
- [ ] Backlog FY columns match Q4 columns exactly (point-in-time: Q4-end = FY-end)
- [ ] All formula recalculation passed with zero errors

**8b. Extraction Problem Log**
For each problem encountered during this run, document:
1. **What happened** (e.g., "Q1_2024 Tax line not found in IS table")
2. **Root cause** (e.g., "Tax was a benefit that period and displayed differently")
3. **How it was resolved** (e.g., "Derived Tax = PreT - NITot")
4. **Generalizable fix** (e.g., "Always check for missing Tax and derive from PreT - NITot when absent")

**8c. Update Instructions**
If any generalizable fix was identified in 8b:
1. Add it to the company's `parsing_notes` array in `company_profiles.json`
2. If the fix applies across companies (not company-specific), add it to the **Known Gotchas** section of this SKILL.md file
3. If a new extraction pattern was needed, add the JavaScript code pattern to Step 4

**8d. Extraction Report**
At the end of each run, output a brief summary to the user:

```
Extraction complete: {TICKER} {date_range}
- Statements: IS, BS, Segments, Backlog, EBITDA
- Quarters: {N} quarterly + {N} annual columns
- IS extraction coverage: {mapped}/{total_table_rows} rows ({pct}%)
- BS extraction coverage: {mapped}/{total_table_rows} rows ({pct}%)
- Unmapped rows: {list or "None"}
- verify.py result: PASSED / FAILED ({N} errors, {N} warnings)
- Issues encountered: {list or "None"}
- Profile updated: Yes/No
- Skill updated: Yes/No (if new gotcha added)
```

### Why This Loop Matters

Without this loop, the same parsing errors recur across runs and across companies. The loop creates a feedback mechanism where:
- Company-specific quirks get captured in `company_profiles.json` (faster subsequent runs)
- Cross-company patterns get captured in this SKILL.md (better first-time extractions)
- The user sees a transparent summary of what went right and what needed fixing

Over time, the extraction becomes increasingly automated and reliable as the profile registry and skill instructions accumulate discovered patterns.

---

## Sign Conventions (CRITICAL)

SEC filings are inconsistent with signs. Some filings report expenses as positive numbers (meaning "this is a cost"), others use parentheses for expenses. The Excel output must use a consistent convention so that formulas work correctly and Q4 derivation produces correct results.

**Income Statement sign convention:**
- Revenue: positive
- Cost of sales / COGS: positive (it's a cost, shown as positive)
- Gross Profit = Revenue - COGS (formula)
- SGA, R&D, Amortization, Other operating expenses: positive
- Operating Income = Gross Profit - SGA - Other expenses (formula)
- Interest expense: positive means expense, negative means income
- Other income: negative means income (reduces expenses), positive means expense
- Income before taxes: positive
- Income tax provision: positive (it's a cost)
- Net income: positive

**The key rule:** When extracting from SEC HTML, check the context. If a number appears in parentheses in the filing, it's negative. If it's a plain number on a cost line, it's positive. The Excel formulas must produce correct results:
- `Gross Profit = Revenue - COGS` → should be positive
- `Operating Income = GP - SGA - Amort - Other` → should be positive for profitable companies
- `Q4 = FY - Q1 - Q2 - Q3` → should produce values in the same ballpark as other quarters

**During extraction, always verify:** After computing Q4 for each line item, check that Q4 is reasonable. If Q4 Revenue is negative or wildly different from other quarters, the signs are wrong somewhere. Fix the sign on the raw data before writing to Excel.

**Balance Sheet sign convention:**
- Assets: positive
- Liabilities: positive
- Equity components: Retained earnings positive, Treasury stock negative, AOCI can be either
- Total Assets = Total Liabilities + Total Equity (both sides positive)
- **BS is point-in-time, NOT a flow.** Q4 BS = FY year-end BS (same date). NEVER derive BS Q4 as FY - Q1 - Q2 - Q3.

**Segment sign convention:**
- Segment revenues: always positive
- Segment totals should sum to consolidated revenue on the IS

---

## Known Gotchas

**FY reclassification:** A company's 10-K may reclassify some revenue between Products and Services vs. how it was reported in individual 10-Qs. The total revenue will match, but the Products/Services split may differ by a small amount. Since FY columns are SUM formulas (=Q1+Q2+Q3+Q4), and Q4 is derived from the 10-K annual minus Q1-Q3, the FY SUM will tie back to the 10-K annual for total revenue. Sub-line items (Products vs Services) may show minor differences vs the 10-K's restated split — this is expected and acceptable.

**10-K segment extraction errors:** The interspersed change % columns in 10-K segment tables are the #1 source of parsing errors. Always verify that: (a) individual segments sum to the total, and (b) the segment total matches the IS total revenue. If they don't, re-extract from the 10-K with more careful parsing.

**Fiscal calendar:** Never assume calendar year = fiscal year. Check reportDate from the filing list. Common non-December FY-ends: Apple (Sep), Microsoft (Jun), Nike (May), Walmart (Jan).

**Rate limiting:** SEC EDGAR allows 10 requests/second. When batch-fetching, add a small delay if needed. Always include a User-Agent header if making direct HTTP requests (though Chrome MCP fetch() handles this automatically).

**Large companies with many filings:** The submissions API returns ~20 recent filings in `.filings.recent`. For older filings, check `.filings.files` for additional JSON files containing historical submissions.

**Q1 BS edge case:** If the requested range starts at Q1 of a given FY, the BS for that quarter-end may not be available unless the prior year's Q1 filing is in your fetch set (since the Q1 filing's BS shows current + prior FY-end, not the prior Q1). You may need to fetch one additional filing or leave that cell blank.

**Missing Tax line in some 10-Qs:** Some companies don't report a separate income tax provision line in certain quarters (typically when it's a tax benefit). Derive it: `Tax = PreT - NITot`. Always check if Tax is None and back-calculate when possible. Record this in parsing_notes.

**NCI (Non-controlling interest):** Companies with minority interests report Net Income Total before NCI and then subtract NCI to get Net Income Attributable to Common Stock. Always use the attributable figure for NI. The batch extraction pattern should capture NITot, NCI, and NI as separate fields.

**EPS and Shares are NOT summable:** FY EPS must be hardcoded from the 10-K, not computed as =SUM(Q1 EPS:Q4 EPS). Same for weighted average shares. These are period averages and do not sum. Mark them with `fy_hardcode=True` in the Excel builder.

**EBITDA table matching:** The EBITDA label row must be matched carefully — "EBITDA" appears in many adjustment line item descriptions (e.g., "Interest, income taxes, depreciation and amortization included in..."). Use negative matching: the EBITDA total line contains "EBITDA" but does NOT contain "adjusted", "interest", "depreciation", "amortization", "stock", or "equity".

**Segment restructuring:** Companies occasionally merge or split segments between years. The 10-K restates prior years under the new structure, but 10-Q filings from those prior years still show the original structure. Document the change in the profile's `segment_identification.segment_change` field and handle gracefully in the Excel (show historical segments as reported, note the change).

---

## Company-Specific Keyword Guide

See **`references/company-keywords.md`** for segment keyword patterns for common companies (AAPL, MSFT, GOOGL, AMZN, TSLA, META). For companies not listed, examine the first filing fetched to identify segment names, then use those keywords for subsequent filings.

---

## Final Step: Update Manifest

After completing this skill, update `_MANIFEST.md` in the project root folder. Find the row for this ticker in the Tier 2 table and update the **Pipeline Progress** column to reflect that Step 1 is complete.

Example: After running the financial-statements skill for ETN, change its row from:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Step 0 |`
to:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Step 1 complete |`

If the ticker doesn't have a row yet, add one to the Tier 2 table with the extracted Excel filename and "Step 1 complete" in the Pipeline Progress column.

This keeps the manifest current so future sessions know exactly where each ticker stands in the pipeline.
