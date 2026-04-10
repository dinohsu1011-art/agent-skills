# EBITDA / Adjusted EBITDA Extraction

Many companies — especially industrials, infrastructure, and any company valued on EBITDA multiples — report EBITDA and Adjusted EBITDA reconciliations in their filings. This is a non-GAAP measure that sits outside the standard financial statements but is critical for valuation.

## When to Extract EBITDA

During discovery (first extraction for a company), check whether the filing contains an EBITDA reconciliation table:

```javascript
// Search for EBITDA reconciliation table
const tables = doc.querySelectorAll('table');
for (let i = 0; i < tables.length; i++) {
  const txt = tables[i].textContent;
  if (txt.includes('EBITDA') && txt.includes('Net income') && txt.includes('Depreciation')) {
    // Found EBITDA reconciliation table
  }
}
```

If found, record `"ebitda": {"reported": true, ...}` in the company profile. If not found, record `"ebitda": {"reported": false}` so future runs skip the search.

**Common sectors that report EBITDA:**
- Industrials / Infrastructure (PWR, EME, MTZ, PRIM, GEV, FLR)
- Telecom (T, VZ, TMUS)
- Media / Entertainment (DIS, WBD, PARA)
- REITs (uses FFO/AFFO instead, similar concept)
- Energy / Utilities (many report Adjusted EBITDA)
- Technology (some SaaS companies report non-GAAP EBITDA)

**Companies that typically do NOT report EBITDA:** Banks (use NII/PPNR), Insurance (uses combined ratio), Consumer staples (some do, some don't), Big Tech (AAPL, MSFT, GOOGL generally don't, though they report D&A separately).

## Where EBITDA Lives in Filings

EBITDA reconciliation tables are found in **MD&A** (Management's Discussion and Analysis), usually under a section titled "Non-GAAP Financial Measures" or similar. The table starts from Net Income and adds back:

1. Interest expense (and sometimes subtracts interest income)
2. Provision for income taxes
3. Depreciation expense
4. Amortization of intangible assets
5. (Sometimes) D&A from equity method investments

= **EBITDA**

Then Adjusted EBITDA adds back various items:
- Non-cash stock-based compensation
- Acquisition/integration costs
- Restructuring charges
- Gain/loss on asset sales
- Foreign currency impacts
- Fair value changes on contingent consideration
- Other one-time or non-cash items

= **Adjusted EBITDA**

## Extraction Pattern

```javascript
// Key labels to match in EBITDA table rows
// EBITDA line: contains "EBITDA" but NOT "adjusted", "interest", "depreciation", "stock", "equity"
// Adjusted EBITDA line: contains "adjusted ebitda" or "Adjusted EBITDA"
// Depreciation: contains "depreciation expense" but NOT "amortization of"

const line = cells.join(' ').toLowerCase();
if (line.includes('ebitda') && !line.includes('adjusted') && !line.includes('interest')
    && !line.includes('depreciation') && !line.includes('amortization')
    && !line.includes('stock') && !line.includes('equity')) {
  data.EBITDA = nums;
}
if (line.includes('adjusted ebitda')) {
  data.AdjEBITDA = nums;
}
if (line.includes('depreciation expense') && !line.includes('amortization of')) {
  data.Depr = nums;
}
```

**Q2/Q3 10-Q filings:** EBITDA tables in Q2/Q3 have 4 columns (quarterly current, quarterly prior, YTD current, YTD prior). Use index [0] for the current quarter only.

**10-K filings:** EBITDA table has 2 columns (current FY, prior FY). Use index [0].

## EBITDA in the Excel Output

Add an EBITDA section at the bottom of the Income Statement sheet (after a 2-row gap below margins):

```
Row: "EBITDA Reconciliation (Non-GAAP)" — section header
Row: "Source: Company-reported..." — subtitle
(blank)
Row: Depreciation expense — quarterly hardcodes, FY as =SUM(Q1:Q4)
Row: Total D&A — formula: =Depreciation + Amortization_row (from IS above)
(blank)
Row: EBITDA — quarterly hardcodes, FY as =SUM(Q1:Q4), underline
Row: Adjusted EBITDA — quarterly hardcodes, FY as =SUM(Q1:Q4), underline
(blank)
Row: EBITDA margin — formula: =EBITDA/Revenue
Row: Adjusted EBITDA margin — formula: =AdjEBITDA/Revenue
```

**Q4 derivation:** Same as IS flow items: Q4 = FY - Q1 - Q2 - Q3.

**EPS and Shares rule also applies:** FY EBITDA/Adj EBITDA uses SUM formula (these are flow items, so summing is correct).

## Company Profile Fields for EBITDA

```json
"ebitda": {
  "reported": true,
  "location": "MD&A non-GAAP section",
  "table_markers": ["EBITDA", "Net income", "Depreciation"],
  "adjusted_items": ["stock-based comp", "acquisition costs", "restructuring", "..."],
  "notes": "Any parsing quirks"
}
```
