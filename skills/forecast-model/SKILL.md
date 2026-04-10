---
name: forecast-model
description: "Add a 2-year quarterly forecast overlay to an existing financial statement Excel file produced by the financial-statements extraction skill. Builds an Assumptions sheet, models revenue bottom-up from segments, waterfalls through IS to net income, forecasts EBITDA if applicable, and annotates cells with management guidance comments. MANDATORY TRIGGERS: any mention of 'forecast', 'model', 'projections', 'forward estimates', 'growth model', 'build a forecast', 'add projections', or requests to extend an existing financial workbook with estimated future quarters. Also trigger when the user mentions guidance, earnings call assumptions, or segment growth rates in the context of an existing extraction file."
---

# Forecast Model Overlay — Generalized Skill

This skill adds a 2-year quarterly forecast to an existing financial statement Excel file produced by the `financial-statements` extraction skill. Every forecast cell is a formula referencing editable assumptions on a dedicated Assumptions sheet. The user can change any yellow cell and the entire model recalculates.

## Pipeline Position

**Step 3 of 5.** Requires a completed extraction workbook from `financial-statements` (Step 1) and a guidance document from `guidance-research` (Step 2).

Full pipeline: `financial-statements` (1) → `guidance-research` (2) → `forecast-model` (3) → `valuation-bands` (4) → `price-target` (5)

---

## Prerequisites

- A completed extraction workbook (from the `financial-statements` skill) with these sheets:
  - Income Statement (IS)
  - Balance Sheet (BS)
  - Revenue Segments
  - Backlog (if applicable)
  - EBITDA section on IS (if applicable)
- The company's profile in `company_profiles.json` (for segment structure, EBITDA config, units)
- A completed guidance document (`{TICKER}_Guidance.md`) from the `guidance-research` skill

## Input

The user provides:
- **Ticker** (identifies the extraction file, company profile, and guidance document)
- **Forecast horizon** (default: 2 fiscal years of quarters, e.g., FY2026-FY2027)

## Output

The same Excel file, updated in-place with:
- **Assumptions sheet** (inserted as first tab) with all editable inputs highlighted yellow
- **8 forecast quarterly columns + 2 forecast annual columns** added to IS and Revenue Segments
- **Column layout shift**: historical annual columns moved right to make room
- **Cell comments** on key forecast cells linking back to guidance sources
- **Cross-check section** on Assumptions comparing model output to management guidance
- Balance Sheet and Backlog get the column layout shift (for visual consistency) but no forecast values

---

## Architecture Overview

### Column Layout

The extraction skill produces:
```
[12 Hist Q cols] [3 Hist A cols]
 cols 2-13        cols 14-16
```

After forecast overlay:
```
[12 Hist Q] [8 Fcst Q] [gap] [3 Hist A] [2 Fcst A]
 cols 2-13   cols 14-21  col22  cols 23-25  cols 26-27
```

### Formula Chain (Revenue to Net Income)

```
Assumptions Sheet (editable yellow cells)
    |
    v
Revenue Segments: Segment Rev = FY_base * (1 + growth_rate) * Q_weight
    |
    v
Revenue Segments: Consolidated Rev = SUM(all segments)
    |
    v
Income Statement: Revenue = 'Revenue Segments'!consolidated_row
    |
    v
IS: COGS = Revenue * COGS%
IS: Gross Profit = Revenue - COGS
IS: SGA = Revenue * SGA%
IS: Amortization = Revenue * Amort%
IS: Equity in Earnings = Revenue * EqE% (if applicable)
IS: Operating Income = GP + EqE - SGA - Amort (company-specific formula)
    |
    v
IS: Pre-Tax Income = OI - Revenue * Interest/Other%
IS: Tax = PreTax * Tax Rate
IS: Net Income (total) = PreTax - Tax
IS: NCI = NI_total * NCI% (if applicable)
IS: Net Income (attr) = NI_total - NCI
    |
    v
IS: EPS = NI / Shares (from Assumptions; FY EPS = FY NI / FY Shares, NOT sum of quarterly)
    |
    v
EBITDA: Depreciation = Revenue * Depr%
EBITDA: Total D&A = Depreciation + Amortization (from IS)
EBITDA: EBITDA = OI + Total D&A
EBITDA: Adj EBITDA = EBITDA * adjustment factor
```

### FY Annual Columns

All FY forecast columns are `=SUM(Q1:Q4)` for flow items (IS, segments, EBITDA).

**Exception:** EPS and Shares. FY EPS = FY NI / FY Shares. FY Shares = Assumptions value (not summed).

---

## Common Pitfalls

Read these before starting. These are the most frequent failure modes:

1. **Hardcoding row numbers.** Always discover rows dynamically. The IS might have extra rows for items like "Restructuring charges" or "Gain on sale" that shift everything down.

2. **Summing quarterly EPS for FY.** FY EPS = FY NI / FY Shares. Summing quarterly EPS gives a wrong number because shares outstanding change quarter to quarter.

3. **Overwriting historical EBITDA.** The extraction skill populated historical EBITDA with actual filing data. The forecast skill should only write formulas into forecast columns (14-21, 26-27).

4. **Forgetting to shift all sheets.** Even sheets without forecast formulas (BS, Backlog) need the column shift so the visual layout is consistent.

5. **Using wrong base year for Year 2 forecast.** Year 1 grows from last historical FY (col 25). Year 2 grows from forecast FY Year 1 (col 26). Do not use the same base for both years.

6. **Seasonality weights not summing to 1.0.** Due to rounding, weights may sum to 0.9998 or 1.0002. This is acceptable (error < 0.1% of annual revenue). Do NOT force them to sum to 1.0 by adjusting Q4 because that distorts the seasonal pattern.

7. **Operating Income formula varies by company.** PWR: `OI = GP + EqE - SGA - Amort`. AAPL: `OI = GP - R&D - SGA`. Always check the existing IS formulas in the historical columns to determine the correct formula.

8. **Annual column formulas after shift.** Historical annual formulas like `=SUM(B5:E5)` reference quarterly columns that didn't move, so they copy correctly. But if any formula references the old annual column positions (14-16), it will break after the shift. Scan for such formulas and remap.

9. **Segment restructures.** If a company merged or split segments, the seasonality weights and growth rates must use only the years that match the current structure. Check `segment_keywords` in the profile for notes about restructures.

10. **Pre-existing forecast columns.** If the user runs the forecast skill twice, the second run would find forecast columns already in place. Check whether cols 14-21 already have forecast headers before running the column shift. If they do, clear them and rebuild (don't double-shift).

---

## Step-by-Step Process

### Step 0: Gather Inputs and Determine Valuation Basis

Before writing any code, make two decisions:

**Decision 1: Valuation methodology.** Check `profile['ebitda']['reported']`. If `true`, this is an EV/EBITDA company and needs the full EBITDA forecast section. If `false`, it's likely valued on P/E and the IS waterfall through EPS is the complete model. See the "Valuation Methodology" section under Company-Specific Adaptations for the full decision table.

**Decision 2: Load guidance.** Read the guidance document (`{TICKER}_Guidance.md`) produced by the `guidance-research` skill (Step 2 in the pipeline). This document contains all the inputs needed: revenue guidance, segment growth rates, margin commentary, EPS guidance, EBITDA guidance (if applicable), tax rate, share count, and source citations. If the guidance doc doesn't exist, run the `guidance-research` skill first.

Parse the guidance doc to extract:
1. **Revenue guidance** (total and/or by segment) → from "Revenue Guidance" section
2. **Segment growth rates** → from "Segment Growth" section (may need back-solving if only total is guided)
3. **Margin commentary** → from "Margin & Cost Commentary" section
4. **EPS guidance** → from "Earnings Guidance" section
5. **EBITDA guidance** (if EV/EBITDA company) → from "EBITDA Guidance" section
6. **Share count** → from "Share Count" section
7. **Tax rate** → from "Tax & Below-the-Line" section

All source citations from the guidance doc carry forward into cell comments.

### Step 1: Read Company Profile and Existing Workbook

```python
import json
from openpyxl import load_workbook

# Load company profile
with open('references/company_profiles.json') as f:
    profiles = json.load(f)
profile = profiles[TICKER]

# Load existing workbook
wb = load_workbook(WORKBOOK_PATH)
```

From the profile, determine:
- **Segment names and count** (`segment_keywords`)
- **Whether EBITDA is reported** (`ebitda.reported`)
- **Whether NCI exists** (check IS labels for `nci`)
- **Whether Equity in Earnings exists** (check IS labels for `equity_earnings`)
- **Units** (`units` field: "thousands", "millions", etc.)
- **Fiscal year end month** (for labeling forecast periods)

### Step 2: Discover Row Map from Existing Sheets

**Do NOT hardcode row numbers.** Scan the existing workbook to find where each line item lives:

```python
def discover_row_map(ws, label_patterns):
    """Scan column A to find row numbers for each line item.
    label_patterns: dict of {key: substring_to_match}
    Returns: dict of {key: row_number}
    """
    row_map = {}
    for r in range(1, ws.max_row + 1):
        val = ws.cell(row=r, column=1).value
        if val is None:
            continue
        val_lower = str(val).lower().strip()
        for key, pattern in label_patterns.items():
            if pattern.lower() in val_lower and key not in row_map:
                row_map[key] = r
    return row_map
```

**IS row discovery patterns** (adapt per company):
```python
is_patterns = {
    'revenue': 'revenue',           # or 'total net sales' for Apple
    'cogs': 'cost of',              # 'cost of services', 'cost of sales'
    'gross_profit': 'gross profit',  # or 'gross margin' for Apple
    'sga': 'selling, general',
    'amortization': 'amortization',
    'operating_income': 'operating income',
    'pretax': 'income before',
    'tax': 'provision for income' or 'income tax',
    'net_income_total': 'net income',  # first occurrence
    'nci': 'non-controlling',
    'net_income': 'net income attributable',
    'eps_basic': None,  # handled separately (multiple "Basic" rows)
    'eps_diluted': None,
    'shares_basic': None,
    'shares_diluted': None,
}
```

For EPS and Shares rows, scan for the pattern: a row labeled "Basic" or "Diluted" that appears after Operating Income. There are typically two pairs: EPS pair first, Shares pair second. Disambiguate by checking if nearby rows say "Earnings per share" or "Weighted average shares."

**Segment row discovery:** Scan the Revenue Segments sheet for segment names from the profile.

**EBITDA row discovery:** If EBITDA section exists (rows after margins on IS), scan for "EBITDA", "Adjusted EBITDA", "Depreciation".

### Step 3: Discover Header Row and Validate Column Layout

Find the header row (the row containing "Q1 20XX" labels):

```python
def find_header_row(ws):
    for r in range(1, 10):
        for c in range(2, 20):
            val = ws.cell(row=r, column=c).value
            if val and str(val).startswith('Q1 '):
                return r
    return None

header_row = find_header_row(ws_is)
```

Validate the expected layout: 12 quarterly columns starting at col 2, 3 annual columns immediately after. Count the quarterly headers to confirm.

### Step 4: Compute Assumptions from Historical Data

Extract the most recent FY data to derive cost structure percentages:

```python
# Read the last historical FY annual column (col 16 in original layout)
# This is the base year for computing ratios
last_fy_col = 16  # before column shift
rev_fy = ws_is.cell(row=row_map['revenue'], column=last_fy_col).value
cogs_fy = ws_is.cell(row=row_map['cogs'], column=last_fy_col).value

cogs_pct = cogs_fy / rev_fy
sga_pct = sga_fy / rev_fy
# ... etc for all cost items
```

**Quarterly seasonality weights:**
```python
def calc_seasonality(ws_seg, seg_row, q_cols_by_year, years_to_use):
    """Calculate average quarterly revenue weights for a segment.
    q_cols_by_year: dict of {year: [q1_col, q2_col, q3_col, q4_col]}
    """
    weights = [0, 0, 0, 0]
    for yr in years_to_use:
        cols = q_cols_by_year[yr]
        fy_total = sum(ws_seg.cell(row=seg_row, column=c).value or 0 for c in cols)
        if fy_total > 0:
            for qi in range(4):
                weights[qi] += (ws_seg.cell(row=seg_row, column=cols[qi]).value or 0) / fy_total
    return [w / len(years_to_use) for w in weights]
```

**Which years to use for seasonality:**
- If the segment structure changed recently (e.g., PWR's Renewable merged into Electric in 2025), use only the years with the current structure.
- Otherwise, average the last 2 years for stability.

**Segment OI margins:**
Sum quarterly OI for each segment from Revenue Segments sheet, divide by segment revenue. If the sheet doesn't have OI rows, compute from available data.

### Step 5: Shift Columns and Add Forecast Headers

This is the mechanical step that makes room for forecast columns.

```python
import copy
from openpyxl.styles import Font, PatternFill, Alignment
from openpyxl.comments import Comment
from openpyxl.utils import get_column_letter

# Constants
ORIG_A_START = 14   # First historical annual column
ORIG_A_END = 16     # Last historical annual column
NEW_FCST_Q_START = 14
NEW_FCST_Q_END = 21
NEW_GAP = 22
NEW_HIST_A_START = 23
NEW_FCST_A_START = 26
NEW_FCST_A_END = 27

# Formatting constants
BLUE_FILL = PatternFill(start_color='004472C4', end_color='004472C4', fill_type='solid')
ORANGE_FILL = PatternFill(start_color='00ED7D31', end_color='00ED7D31', fill_type='solid')
YELLOW_FILL = PatternFill(start_color='00FFFF00', end_color='00FFFF00', fill_type='solid')
HEADER_FONT = Font(bold=True, color='FFFFFF', size=10)
BLACK_FONT = Font(color='000000', size=10)
BOLD_BLACK = Font(bold=True, color='000000', size=10)

def setup_sheet_columns(ws, header_row, fcst_q_headers, fcst_a_headers):
    """
    Shift historical annual columns right and add forecast column headers.

    1. Copy cols 14-16 (hist A) to cols 23-25
    2. Clear cols 14-16 (now forecast Q territory)
    3. Write forecast Q headers (orange) at cols 14-21
    4. Write forecast A headers (orange) at cols 26-27
    5. Re-color hist A headers (blue) at cols 23-25
    6. Set gap column width and forecast column widths

    IMPORTANT: Historical annual formulas like =SUM(B5:E5) reference quarterly
    columns that haven't moved, so they can be copied as-is.
    """
    max_row = ws.max_row

    # Copy annual data from cols 14-16 to 23-25
    for r in range(1, max_row + 1):
        for src_col, dst_col in [(14, 23), (15, 24), (16, 25)]:
            src_cell = ws.cell(row=r, column=src_col)
            dst_cell = ws.cell(row=r, column=dst_col)
            dst_cell.value = src_cell.value
            dst_cell.font = copy.copy(src_cell.font)
            dst_cell.fill = copy.copy(src_cell.fill)
            dst_cell.alignment = copy.copy(src_cell.alignment)
            dst_cell.number_format = src_cell.number_format
            dst_cell.border = copy.copy(src_cell.border)
            if src_cell.comment:
                dst_cell.comment = Comment(src_cell.comment.text, src_cell.comment.author)

    # Clear old annual columns
    for r in range(1, max_row + 1):
        for c in [14, 15, 16]:
            cell = ws.cell(row=r, column=c)
            cell.value = None
            cell.font = Font()
            cell.fill = PatternFill()
            cell.comment = None

    # Forecast Q headers (orange)
    for i, hdr in enumerate(fcst_q_headers):
        cell = ws.cell(row=header_row, column=NEW_FCST_Q_START + i)
        cell.value = hdr
        cell.font = HEADER_FONT
        cell.fill = ORANGE_FILL
        cell.alignment = Alignment(horizontal='center')

    # Forecast A headers (orange)
    for i, hdr in enumerate(fcst_a_headers):
        cell = ws.cell(row=header_row, column=NEW_FCST_A_START + i)
        cell.value = hdr
        cell.font = HEADER_FONT
        cell.fill = ORANGE_FILL
        cell.alignment = Alignment(horizontal='center')

    # Hist A headers (blue)
    for col in [23, 24, 25]:
        cell = ws.cell(row=header_row, column=col)
        cell.font = HEADER_FONT
        cell.fill = BLUE_FILL
        cell.alignment = Alignment(horizontal='center')

    # Gap column
    ws.column_dimensions[get_column_letter(NEW_GAP)].width = 2

    # Forecast column widths
    for c in range(NEW_FCST_Q_START, NEW_FCST_A_END + 1):
        if c != NEW_GAP:
            ws.column_dimensions[get_column_letter(c)].width = 15
```

Apply `setup_sheet_columns` to ALL sheets (IS, Revenue Segments, Balance Sheet, Backlog). This ensures consistent column layout even on sheets that don't get forecast formulas.

### Step 6: Build Assumptions Sheet

Create the Assumptions sheet as the first tab. Structure:

```
Row 1: "{TICKER} ({Company Name}) - Forecast Model Assumptions"  [Title, bold 14pt]
Row 2: "Edit yellow cells to change all forecast outputs."  [Subtitle, italic gray]
Row 3: "Guidance Source: {TICKER}_Guidance.md (from guidance-research skill)"  [Source, italic gray]
Row 4: (empty)
Row 5: Headers → col B = "FY {YEAR1}", col C = "FY {YEAR2}"

SECTION: SEGMENT REVENUE GROWTH
  Row: section header (bold 11pt)
  Row per segment: "{Segment Name} Revenue Growth Rate" | growth_yr1 | growth_yr2
    - Yellow fill, PCT format, Comment with guidance source

SECTION: QUARTERLY SEASONALITY (% of Annual Segment Revenue)
  Row: section header
  Row: sub-headers → col B/C/D... = segment names
  Row per quarter: "Q1 Weight" through "Q4 Weight" | weight per segment
    - Yellow fill, PCT format
    - Comment: which years were used to compute the average

SECTION: COST STRUCTURE (% of Total Revenue)
  Row: section header
  Rows: COGS%, SGA%, Amortization%, Equity in Earnings% (if applicable)
    - Yellow fill, same value both years (user can differentiate)
    - Comment: FY actual value and management commentary

SECTION: BELOW THE LINE
  Rows: Interest/Other % of Revenue, Effective Tax Rate, NCI % of NI (if applicable)
    - Yellow fill

SECTION: SEGMENT OPERATING INCOME (if segments have OI data)
  Rows: OI Margin per segment, Corporate/Non-Allocated % of Revenue
    - Yellow fill

SECTION: SHARE COUNT
  Rows: Diluted Shares Outstanding, Basic Shares Outstanding
    - Yellow fill, NUM format

SECTION: DEPRECIATION (if EBITDA is modeled)
  Row: Depreciation % of Revenue
    - Yellow fill

SECTION: ADJUSTED EBITDA (if Adj EBITDA is modeled)
  Row: Adj EBITDA / GAAP EBITDA Factor
    - Yellow fill, computed as avg of last 2 FY ratios

SECTION: MODEL CROSS-CHECK (computed, not inputs)
  Row: Implied Diluted EPS (formula: = IS FY NI / Diluted Shares)
  Row: Mgmt Adj EPS Guidance (midpoint) - hardcoded
  Row: Mgmt Revenue Midpoint - hardcoded
  Row: Mgmt Adj EBITDA Midpoint - hardcoded (if applicable)
  Row: Mgmt Net Income Midpoint - hardcoded (if applicable)
```

**Column width:** A=45, B=18, C=18.

**Track all row numbers** as variables (e.g., `ELEC_GROWTH_ROW`, `COGS_ROW`, `TAX_ROW`) because the formulas in Steps 7-9 reference them via `Assumptions!B{row}` and `Assumptions!C{row}`.

### Step 7: Revenue Segments Forecast

For each segment:

```python
# Quarterly forecast
for qi in range(4):
    for yr_offset, yr in enumerate([YEAR1, YEAR2]):
        col = NEW_FCST_Q_START + yr_offset * 4 + qi
        cl = get_column_letter(col)

        # Growth rate reference: Assumptions!B{growth_row} or C{growth_row}
        growth_col = 'B' if yr == YEAR1 else 'C'
        growth_ref = f"Assumptions!{growth_col}{seg_growth_row}"

        # Seasonality weight reference
        # Each segment gets its own column on Assumptions (B for seg1, C for seg2, etc.)
        weight_ref = f"Assumptions!{seg_weight_col}{SEASON_Q1_ROW + qi}"

        # Base year reference:
        # Year 1 base = last hist FY (col 25)
        # Year 2 base = forecast FY Year 1 (col 26)
        if yr == YEAR1:
            base_ref = f"{get_column_letter(25)}{seg_row}"  # hist FY (last year)
        else:
            base_ref = f"{get_column_letter(26)}{seg_row}"  # fcst FY Year 1

        formula = f"={base_ref}*(1+{growth_ref})*{weight_ref}"
        ws_seg.cell(row=seg_row, column=col).value = formula

# FY forecast = SUM of 4 quarters
for yr_offset in range(2):
    fy_col = NEW_FCST_A_START + yr_offset
    q1_col = NEW_FCST_Q_START + yr_offset * 4
    q_refs = '+'.join(f"{get_column_letter(q1_col+q)}{seg_row}" for q in range(4))
    ws_seg.cell(row=seg_row, column=fy_col).value = f"={q_refs}"
```

**Consolidated Revenue row:** `= SUM(segment rows)` or `= Seg1 + Seg2 + ...` (match the existing formula pattern).

**Segments that no longer exist** (e.g., PWR Renewable Energy merged into Electric): Write "N/A" in gray italic.

**Segment Operating Income (if the sheet has OI section):**
- Segment OI = Segment Revenue * OI Margin (from Assumptions)
- Corporate/Non-Allocated = Consolidated Revenue * Corp% (negative, from Assumptions)
- Consolidated OI = SUM(segment OI rows + corporate row)

### Step 8: Income Statement Forecast

**Revenue:** Pull from Revenue Segments consolidated row.
```python
# = 'Revenue Segments'!{col}{consolidated_row}
```

**Cost items (COGS, SGA, Amortization, EqE):** Each = Revenue * percentage from Assumptions.
```python
# = {col}{rev_row} * Assumptions!{B or C}{cost_pct_row}
```

**Computed items:**
```python
# Gross Profit = Revenue - COGS
# Operating Income = GP + EqE - SGA - Amort  (adapt per company's IS structure)
# Pre-Tax = OI - Revenue * Interest/Other%
# Tax = PreTax * Tax Rate
# NI Total = PreTax - Tax
# NCI = NI_Total * NCI%  (skip if company has no NCI)
# NI Attr = NI_Total - NCI  (or just NI_Total if no NCI)
```

**EPS:**
```python
# Quarterly: = NI / Assumptions!{col}{shares_row}
# FY: = FY_NI / Assumptions!{col}{shares_row}  (NOT sum of quarterly EPS)
```

**Shares:**
```python
# All forecast periods: = Assumptions!{col}{shares_row}
# FY: same (NOT summed)
```

**Margins (if margin rows exist at bottom of IS):**
```python
# Gross Margin = GP / Revenue
# Operating Margin = OI / Revenue
# Net Margin = NI / Revenue
```

**FY columns for flow items:** Always `=SUM(Q1:Q4)` of the 4 forecast quarters for that year.

### Step 9: EBITDA Forecast (If Applicable)

Only add if `profile['ebitda']['reported'] == True`.

The EBITDA section sits at the bottom of the Income Statement sheet, after a gap below the margins section.

**Historical EBITDA data** must come from the existing workbook (it was populated by the extraction skill). Do NOT overwrite historical EBITDA values.

**If EBITDA section already exists** (extraction skill added it), find the existing rows:
```python
ebitda_rows = discover_row_map(ws_is, {
    'depr': 'depreciation expense',
    'da_total': 'total d&a',
    'ebitda': 'ebitda',  # match plain "EBITDA" not "Adjusted"
    'adj_ebitda': 'adjusted ebitda',
    'ebitda_margin': 'ebitda margin',
    'adj_ebitda_margin': 'adjusted ebitda margin',
})
```

**If EBITDA section does NOT exist** (extraction didn't add it), you need to extract EBITDA data first using the extraction skill's EBITDA process, then add the section.

**Forecast formulas:**
```python
# Depreciation = Revenue * Depr% (from Assumptions)
# Total D&A = Depreciation + Amortization (from IS amort row)
# EBITDA = Operating Income + Total D&A
# Adj EBITDA = EBITDA * Adj Factor (from Assumptions)
# EBITDA Margin = EBITDA / Revenue
# Adj EBITDA Margin = Adj EBITDA / Revenue
```

**Preserving historical data:** Only write formulas into forecast columns (14-21 and 26-27). Historical quarterly columns (2-13) and historical annual columns (23-25) must remain untouched.

### Step 10: Cell Comments

Add comments on key forecast cells to make the model auditable. Every comment should cite a specific source.

**Where to add comments:**

1. **Assumptions sheet:** Every editable input gets a comment explaining the rationale and source.
2. **Revenue Segments:** Q1 of each forecast year for each segment. Explain the growth driver.
3. **IS Revenue:** FY forecast columns. State total revenue guidance and how bottom-up segments reconcile.
4. **IS COGS:** Q1 of first forecast year. State the margin assumption and management commentary.
5. **IS Net Income:** FY forecast column. State NI guidance for comparison.
6. **IS EPS:** FY forecast column. State EPS guidance (distinguish GAAP vs Adjusted).
7. **EBITDA:** FY forecast column. State EBITDA guidance.

**Comment format:**
```python
from openpyxl.comments import Comment
cell.comment = Comment(
    'Electric Power quarterly forecast: FY2025 base x (1+19% growth) x seasonal weight. '
    'Growth driven by data center, grid modernization, renewable integration demand. '
    'Source: Q4 2025 Earnings Call.',
    'Financial Model'  # author
)
```

### Step 11: Balance Sheet and Backlog — Column Shift Only

Apply `setup_sheet_columns()` to BS and Backlog sheets so they have the same column layout. Do NOT add forecast formulas to these sheets. BS forecasting requires a different methodology (working capital ratios, debt scheduling) that is outside the scope of this skill.

### Step 12: Cross-Check Section on Assumptions

Add formulas that let the user compare model output to management guidance:

```python
# Implied Diluted EPS
ws_a.cell(row=crosscheck_row, column=2).value = (
    f"='Income Statement'!{get_column_letter(NEW_FCST_A_START)}{ni_row}/B{shd_row}"
)

# Guidance values (from {TICKER}_Guidance.md)
ws_a.cell(row=crosscheck_row+1, column=2).value = mgmt_adj_eps_midpoint
ws_a.cell(row=crosscheck_row+2, column=2).value = mgmt_rev_midpoint
```

### Step 13: Save and Verify

```python
wb.save(WORKBOOK_PATH)

# Run formula recalculation
import subprocess
subprocess.run(['python', '/path/to/recalc.py', WORKBOOK_PATH])
```

**Verification checklist:**
1. Open the file and check that historical data in columns 2-13 and 23-25 is unchanged
2. Forecast revenue FY column should be close to management guidance midpoint
3. Forecast EPS should be in the right ballpark vs guidance
4. All margin percentages should be reasonable (no negative gross margins, etc.)
5. EBITDA forecast (if present) should be in the right range vs guidance
6. Changing a yellow cell on Assumptions should cascade through all forecast cells

---

## Company-Specific Adaptations

See **`references/company-adaptations.md`** for IS structure variants, segment variants, valuation methodology (EV/EBITDA vs P/E vs EV/Revenue), cross-check section templates by valuation type, and EBITDA section variants.

---

## Formatting Standards

- **Orange fill** on forecast column headers (both Q and A)
- **Blue fill** on historical annual column headers (after shift to cols 23-25)
- **Yellow fill** on all editable Assumptions cells
- **Black font** for all data values (no color coding by type)
- **Bold** for subtotals and totals (Revenue, GP, OI, NI, EBITDA, Adj EBITDA)
- **Number format:** `#,##0` for financial values, `0.0%` for percentages, `#,##0.00` for EPS
- **Thin gray border** (`D9D9D9`) on data cells
- **Medium border** (bottom) on key total rows (OI, NI, EBITDA, Adj EBITDA)
- **Comment author:** "Financial Model"
- **Gap column (22):** width = 2, no data

---

## Quick Reference: Column Constants

```python
# After column shift (used in all formula construction)
HIST_Q_COLS = list(range(2, 14))     # B-M: 12 historical quarters
FCST_Q_COLS = list(range(14, 22))    # N-U: 8 forecast quarters
GAP_COL = 22                          # V: visual separator
HIST_A_COLS = [23, 24, 25]           # W-Y: 3 historical FY
FCST_A_COLS = [26, 27]               # Z-AA: 2 forecast FY
ALL_DATA_COLS = HIST_Q_COLS + FCST_Q_COLS + HIST_A_COLS + FCST_A_COLS
```

## Quick Reference: Assumptions Sheet Row Template

These row numbers are examples. The actual rows depend on how many segments and cost items the company has. Always use variables, never hardcode.

```
Row 7:  SEGMENT REVENUE GROWTH (section header)
Row 8:  Segment 1 Growth Rate
Row 9:  Segment 2 Growth Rate
Row 10: Segment N Growth Rate (if more segments)
Row 12: QUARTERLY SEASONALITY (section header)
Row 13: Sub-headers (segment names)
Row 14: Q1 Weight
Row 15: Q2 Weight
Row 16: Q3 Weight
Row 17: Q4 Weight
Row 19: COST STRUCTURE (section header)
Row 20: COGS %
Row 21: SGA %
Row 22: Amortization %
Row 23: Equity in Earnings % (if applicable)
Row 24: Depreciation % (if EBITDA modeled)
Row 26: BELOW THE LINE (section header)
Row 27: Interest/Other %
Row 28: Tax Rate
Row 29: NCI % (if applicable)
Row 31: SEGMENT OI (section header)
Row 32: Segment 1 OI Margin
Row 33: Segment 2 OI Margin
Row 34: Corporate %
Row 36: SHARE COUNT (section header)
Row 37: Diluted Shares
Row 38: Basic Shares
Row 40: EBITDA (section header, if applicable)
Row 41: Adj Factor
Row 43: CROSS-CHECK (section header)
Row 44: Implied EPS (formula)
Row 45: Mgmt EPS Guidance
Row 46: Mgmt Revenue Guidance
Row 47: Mgmt EBITDA Guidance
```

---

## Detailed Edge Cases and Patterns

See **`references/edge-cases.md`** for detailed implementation patterns including back-solving segment growth from total guidance, segment restructuring artifacts, seasonality column layout, EBITDA depreciation % integration, adjusted EBITDA factor calculation, zero-division guards, interest/other expense pattern, NCI chain, cross-check EBITDA references, and idempotency/re-run detection.

---

## Final Step: Update Manifest

After completing this skill, update `_MANIFEST.md` in the project root folder. Find the row for this ticker in the Tier 2 table and update the **Pipeline Progress** column to reflect that Steps 1-3 are complete.

Example: After running the forecast-model skill for ETN, change its row from:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Steps 1-2 complete |`
to:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Steps 1-3 complete |`

This keeps the manifest current so future sessions know exactly where each ticker stands in the pipeline.
