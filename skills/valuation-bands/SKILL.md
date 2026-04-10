---
name: valuation-bands
description: "Create a forward valuation multiple bands analysis sheet within an existing financial statement Excel workbook. Shows historical stock prices overlaid against implied price bands at various EV/EBITDA or P/E multiples. MANDATORY TRIGGERS: any mention of 'valuation bands', 'multiple bands', 'EV/EBITDA bands', 'P/E bands', 'football field', 'implied price', 'forward multiples', 'valuation overlay', or requests to visualize where a stock trades relative to historical or target multiples. Also trigger when the user asks to add a valuation sheet to an existing financial workbook."
---

# Valuation Multiple Bands Skill

## Overview

Create a forward valuation multiple bands analysis sheet that shows historical stock prices overlaid against implied price bands at various multiples. Supports EV/EBITDA and P/E band types.

## Pipeline Position

**Step 4 of 5.** Requires a workbook with historical data from `financial-statements` (Step 1) and forecast columns from `forecast-model` (Step 3). Run before `price-target`.

Full pipeline: `financial-statements` (1) → `guidance-research` (2) → `forecast-model` (3) → `valuation-bands` (4) → `price-target` (5)

---

## Prerequisites

The workbook MUST contain:

- **Income Statement** sheet with quarterly columns (Q1 through Q12+) and annual columns (FY columns), including:
  - Revenue (for EV/EBITDA mode)
  - Adj. EBITDA row (for EV/EBITDA mode)
  - EPS Diluted row (for P/E mode)
  - Diluted Shares Outstanding row
- **Balance Sheet** sheet with quarterly columns matching the IS, including:
  - Cash and cash equivalents
  - Current maturities of long-term debt
  - Long-term debt, net of current maturities
  - Non-controlling interests / minority interest

The user should also have Excel's Stocks data type available (or be willing to manually paste historical prices).

## Inputs to Determine

Before building, determine the following from the user or infer from context:

| Input | How to Determine |
|-------|-----------------|
| Band type | Ask user: `EV/EBITDA` or `P/E`? Default to EV/EBITDA if unclear. |
| Ticker | Read from workbook title/header or ask user. |
| Company name | Read from workbook title/header or ask user. |
| Quarter range | Scan the IS quarterly column headers (e.g., "Q1 2023" through "Q4 2025"). Use all available actuals. |
| Annual FY columns | Identify the annual summary columns on the IS (e.g., "FY 2023", "FY 2024", etc.). Map each quarter to its FY+1 and FY+2 annual column. |
| Multiple levels | **Dynamic by default.** Compute 5 bands centered on the MEDIAN of the computed forward FY+1 multiples across all quarters. Spacing defaults to 2x turns (editable yellow cell). Bands = ROUND(median - 2*spacing, 0) through ROUND(median + 2*spacing, 0). Never hardcode band levels — they must adapt to the stock's actual trading range. See "Dynamic Band Configuration" section below. |
| Row references | CRITICAL: Read the IS and BS to find exact row numbers for each line item. Do NOT assume fixed row numbers -- they vary by workbook. |

---

## Row Discovery (CRITICAL)

Never hardcode row numbers. Always scan column A of the Income Statement and Balance Sheet to find the correct row for each line item. Search for these labels (or close variants):

### Income Statement rows needed:

| Line Item | Common Labels |
|-----------|--------------|
| Diluted Shares Outstanding | "Shares outstanding - Diluted", "Diluted shares", "Weighted average shares - diluted" |
| Adj. EBITDA (EV/EBITDA mode) | "Adjusted EBITDA", "Adj. EBITDA", "EBITDA (Adjusted)" |
| Adjusted Diluted EPS (P/E mode, preferred) | "Adjusted Diluted EPS", "Adj. Diluted EPS", "Non-GAAP Diluted EPS" |
| EPS Diluted (P/E mode, fallback) | "EPS - Diluted", "Diluted EPS", "Earnings per share - diluted" |

**P/E EPS row priority:** When in P/E mode, first search for an Adjusted Diluted EPS row. If found, use it as the earnings input for all forward multiple and implied price calculations. Only fall back to GAAP Diluted EPS if no Adjusted row exists. Adjusted EPS is what the street uses for P/E valuation — it strips out non-cash intangible amortization and one-time items that distort earnings power.

### Balance Sheet rows needed (EV/EBITDA mode only):

| Line Item | Common Labels |
|-----------|--------------|
| Cash | "Cash and cash equivalents", "Cash & equivalents" |
| Current debt | "Current maturities of long-term debt", "Current portion of long-term debt", "Short-term debt" |
| Long-term debt | "Long-term debt, net of current maturities", "Long-term debt", "LT debt" |
| Minority interest | "Non-controlling interests", "Minority interest", "NCI" |

### Annual column discovery:

Scan the header row for annual columns. They typically appear after all quarterly columns and follow patterns like "FY 2023", "FY2023", "2023A", "FY 2023A".

### FY+1 / FY+2 mapping:

For each quarter, determine which fiscal year it falls in, then:
- FY+1 = the annual column one year ahead
- FY+2 = the annual column two years ahead

Example for a calendar-year company:
- Quarters in 2023: FY+1 = FY 2024, FY+2 = FY 2025
- Quarters in 2024: FY+1 = FY 2025, FY+2 = FY 2026
- Quarters in 2025: FY+1 = FY 2026, FY+2 = FY 2027

---

## Build Steps

### Step 1: Create the Sheet

Create a new worksheet named based on band type:
- EV/EBITDA: `"EBITDA Bands"`
- P/E: `"P/E Bands"`

### Step 2: Title and Headers (Rows 1-4)

```
Row 1: "{Company} ({Ticker}) -- Forward {EV/EBITDA | P/E} Multiple Bands" [bold, 14pt]
Row 2: "All figures in thousands ($000s) except share price and multiples" [italic, gray]
Row 3: (reserved for Stocks data type -- leave empty, user will place ticker here)
Row 4: "Quarter" | Q1 20XX | Q2 20XX | ... | QN 20XX | "Current" [bold, blue header fill #D9E1F2]
```

The **"Current" column** is always the final column after all historical quarters. It uses today's live price rather than a quarter-end snapshot, so the chart always shows where the stock trades right now relative to the bands. See Step 5b for full details.

### Step 3: Quarter-End Dates (Row 5)

Write `=DATE(year, month, day)` formulas for the last trading day of each quarter:
- Q1: ~March 31 (use 31; the INDEX/MATCH with match_type=1 handles weekends)
- Q2: ~June 30
- Q3: ~September 30
- Q4: ~December 31

Format as `yyyy-mm-dd`, small gray font (9pt, #888888). Label A5 = "Quarter-End Date".

### Step 4: Daily Price Data Area (Columns O-P)

Set up a spill zone for STOCKHISTORY:

```
O1: "DAILY PRICE DATA" [bold, header fill]
O2: "Date" [bold]
P2: "Close Price" [bold]
O3: (instruct user to paste formula here)
```

Add a cell comment on O3 with instructions:

```
Select this cell, then type:
=STOCKHISTORY("{TICKER}","1/1/{first_year}","12/31/{last_year}",0,0)
Press Enter. Daily dates & prices will spill into columns O & P.
```

**IMPORTANT:** The `STOCKHISTORY` function is blocked from being written via the API. You MUST instruct the user to type it manually. Do not attempt to write it via `set_cell_range` or `execute_office_js` -- it will error.

### Step 5: Stock Price Row (Row 6)

Write INDEX/MATCH formulas that look up the quarter-end date in the STOCKHISTORY spill range:

```
=IFERROR(INDEX($P$3:$P$800, MATCH({date_cell}, $O$3:$O$800, 1)), "")
```

- MATCH with type `1` (less-than-or-equal) finds the nearest prior trading day, handling weekends/holidays.
- Format: `$#,##0.00`, blue font (#0000FF), bold.
- Label A6 = "Stock Price (Quarter-End)".
- Add a comment on A6: "INPUT: Prices auto-populate from STOCKHISTORY data in column O. Paste the STOCKHISTORY formula in O3 first."

### Step 5b: "Current" Column (Final Column After All Quarters)

The "Current" column is the rightmost data column, placed after the last historical quarter. It bridges the gap between the last quarter-end and today's live market price.

**Header (row 4):** "Current" [bold, green header fill #E2EFDA to distinguish from historical blue]

**Date (row 5):** `=TODAY()` [formatted yyyy-mm-dd]

**Stock Price (row 6):** Link to the live current share price. Look for this on:
- A Valuation sheet (e.g., `=Valuation!B6` if the price-target skill has been run)
- An Assumptions sheet
- Or leave as a yellow editable input cell for the user to enter manually

Do NOT carry forward the last quarter-end price. The whole point of this column is to show where the stock trades *today*, which may differ significantly from the last quarter close.

**EV bridge rows (rows 7-12, EV/EBITDA mode):**
- Shares, Debt, Cash, MI: Reference the latest available quarter's values (the column immediately to the left). Balance sheet data only updates quarterly, so the most recent quarter is the best available.
- Market Cap (row 8): `= Current_Price * Current_Shares`
- EV (row 12): Same formula pattern as other columns: `= MarketCap + Debt - Cash + MI`

**Forward EBITDA/EPS mapping (rows 15-16) -- date-aware logic:**

The FY+1/FY+2 mapping for the "Current" column must be based on `=TODAY()`, not on the last historical quarter:
- Determine the current calendar year from `=YEAR(TODAY())`
- FY+1 = current year + 1
- FY+2 = current year + 2

Example: If today is March 2026:
- FY+1 = FY 2027
- FY+2 = FY 2028

**Edge case:** If FY+2 doesn't exist in the model's annual projections (the forecast doesn't extend far enough), fall back to the furthest available fiscal year and add a cell comment: "FY+2 ({year}) not available in model. Using {fallback year} as best available estimate."

**Forward multiples (rows 19-20):** Same formulas as other columns, using the Current column's EV and forward estimates.

**Band implied prices (rows 23-27):** Same formulas as other columns, using the Current column's debt/cash/MI/shares.

### Step 6: Enterprise Value Bridge (Rows 7-12) -- EV/EBITDA MODE ONLY

| Row | Label | Formula |
|-----|-------|---------|
| 7 | Diluted Shares Outstanding | `='Income Statement'!{col}{shares_row}` |
| 8 | Equity Value (Market Cap) | `={price_cell}*{shares_cell}` |
| 9 | (+) Total Debt | `='Balance Sheet'!{col}{current_debt_row}+'Balance Sheet'!{col}{lt_debt_row}` |
| 10 | (-) Cash & Equivalents | `='Balance Sheet'!{col}{cash_row}` |
| 11 | (+) Minority Interest | `='Balance Sheet'!{col}{nci_row}` |
| 12 | Enterprise Value | `={mktcap}+{debt}-{cash}+{mi}` |

Format rows 7-12 as `#,##0`. Add bottom border on row 12.

### Step 6 (P/E MODE): Skip EV Bridge

For P/E mode, rows 7-12 are not needed. Instead:

| Row | Label | Formula |
|-----|-------|---------|
| 7 | Stock Price | (same as row 6, or just reference row 6) |

The multiple is simply `Price / Forward EPS`, no EV bridge required.

### Step 7: Forward Estimates (Rows 14-16)

Section header row 14: `"Forward {EBITDA | EPS} Estimates"` [bold, header fill]

**EV/EBITDA mode:**

| Row | Label | Formula |
|-----|-------|---------|
| 15 | FY+1 Adj. EBITDA | `='Income Statement'!{fy+1_col}{adj_ebitda_row}` |
| 16 | FY+2 Adj. EBITDA | `='Income Statement'!{fy+2_col}{adj_ebitda_row}` |

**P/E mode:**

| Row | Label | Formula |
|-----|-------|---------|
| 15 | FY+1 EPS | `='Income Statement'!{fy+1_col}{eps_row}` |
| 16 | FY+2 EPS | `='Income Statement'!{fy+2_col}{eps_row}` |

**CRITICAL — which EPS row to reference:** Use the Adjusted Diluted EPS row if it exists in the workbook. Only fall back to GAAP Diluted EPS if no Adjusted row is present. The row labels above (`{eps_row}`) should resolve to the Adjusted row first per the Row Discovery priority.

Format: `#,##0` for EBITDA, `$#,##0.00` for EPS. Bottom border on row 16.

### Step 8: Forward Multiples (Rows 18-20)

Section header row 18: `"Forward {EV/EBITDA | P/E} Multiples"` [bold, header fill]

**EV/EBITDA mode:**

```
Row 19: EV / FY+1 = =IF({price}="","",{EV}/{FY+1_EBITDA})
Row 20: EV / FY+2 = =IF({price}="","",{EV}/{FY+2_EBITDA})
```

**P/E mode:**

```
Row 19: P / FY+1 EPS = =IF({price}="","",{price}/{FY+1_EPS})
Row 20: P / FY+2 EPS = =IF({price}="","",{price}/{FY+2_EPS})
```

Format: `0.0x`. Bottom border on row 20.

### Step 8b: Dynamic Band Configuration (Historical Multiple Summary area)

**Band multiples must be dynamic, not hardcoded.** Place the band configuration in the Historical Multiple Summary area (cols R-T), below the summary stats:

```
R9:  "Band Configuration" [bold, header fill, merged R9:T9]
R10: "Median P/FY+1" (or "Median EV/FY+1")  | S10: =MEDIAN({FY+1_mult_range_incl_current})  [0.0x format]
R11: "Band Spacing"                           | S11: 2  [yellow editable, 0.0 format]
R12: "Band 1 (Low)"   | S12: =ROUND(S10-2*S11, 0)  [colored to match band]
R13: "Band 2"         | S13: =ROUND(S10-1*S11, 0)
R14: "Band 3 (Mid)"   | S14: =ROUND(S10, 0)
R15: "Band 4"         | S15: =ROUND(S10+1*S11, 0)
R16: "Band 5 (High)"  | S16: =ROUND(S10+2*S11, 0)
```

**Why dynamic:** Hardcoded bands (e.g., 15x/20x/25x/30x/35x) are meaningless when a stock actually trades at 10x or 40x. Dynamic bands always center on the stock's actual valuation range, making the chart informative regardless of sector or multiple level.

**Spacing (S11):** Default 2x turns for P/E, 2x turns for EV/EBITDA. User can edit the yellow cell to widen bands (3-4x for volatile stocks) or narrow (1x for stable, range-bound stocks).

**CRITICAL:** All band implied price formulas in Step 9 must reference $S$12:$S$16, NOT hardcoded numbers. The chart data headers must also use `=TEXT($S$12,"0")&"x FY+1"` dynamic labels.

### Step 9: Multiple Band Implied Prices (Rows 22-27)

Section header row 22: `"Multiple Band Reference Lines — Dynamic"` [bold, header fill]

For each band (referencing $S$12 through $S$16):

**EV/EBITDA mode -- implied price from target EV:**

```
=IF({FY+1_EBITDA}="","",($S$12*{FY+1_EBITDA}-{debt}+{cash}-{MI})/{shares})
```
(repeat for $S$13, $S$14, $S$15, $S$16)

**P/E mode -- much simpler:**

```
=IF({FY+1_EPS}="","",{$S$12}*{FY+1_EPS})
```
(repeat for $S$13 through $S$16)

**Band row labels** must also be dynamic: `=TEXT($S$12,"0")&"x P/E"` (not hardcoded "15x P/E").

Format: `$#,##0.00`. Bottom border on the last band row.

### Step 10: Chart Data Area (Rows 30-43, grouped)

Create a chart-ready data block. **Include the "Current" column as the final row** so the chart extends to today's live price.

```
Row 30: "CHART DATA" [bold, header fill]
Row 31: Headers -- "Quarter" | "Stock Price" | "{Mult1}x FY+1" | "{Mult2}x FY+1" | ... | "{Mult5}x FY+1"
Rows 32 to N: Formulas referencing the main table above (one row per historical quarter)
Row N+1: "Current" row — references the Current column from the main table
```

Each column references the corresponding row from the main table:
- Column A: `={quarter_header_cell}` (e.g., `=B4`)
- Column B: `={price_cell}` (e.g., `=B6`)
- Columns C-G: `={band_implied_price_cell}` (e.g., `=B23`, `=B24`, etc.)

The final data row must reference the "Current" column (not the last historical quarter) so the chart's last data point shows the live price and today's implied band values.

Format prices as `$#,##0.00`. Group these rows so they can be collapsed.

### Step 11: Create the Chart

Create a line chart from the chart data range (A31 or equivalent).

Chart configuration:
- Title: `"{Ticker} -- Forward {EV/EBITDA | P/E} Multiple Bands (FY+1 {Adj. EBITDA | Adj. EPS})"`
- Position: Below the chart data area (e.g., A46)
- Legend: Bottom
- Value axis: `$#,##0` format, title = "Share Price ($)"

Series styling:

| Series | Color | Style |
|--------|-------|-------|
| Stock Price | #000000 (black) | Solid line, no markers |
| Band 1 (lowest) | #70AD47 (green) | Line, no markers |
| Band 2 | #4472C4 (blue) | Line, no markers |
| Band 3 | #ED7D31 (orange) | Line, no markers |
| Band 4 | #FF0000 (red) | Line, no markers |
| Band 5 (highest) | #7030A0 (purple) | Line, no markers |

Note: `line.weight` and `dashStyle` properties may error on some Excel versions. If they do, skip those properties -- the distinct colors are sufficient.

### Step 12: Historical Multiple Summary Table (Columns R-T)

Build a small summary table:

```
R1: "Historical Multiple Summary" [bold, header fill, spans R1:V1]
R2: "" | S2: "EV / FY+1" (or "P / FY+1") | T2: "EV / FY+2" (or "P / FY+2") | U2: "% vs Curr (FY+1)" | V2: "% vs Curr (FY+2)" [bold, sub-header fill #E9EDF4]
R3: "Average" | =AVERAGE({mult_row_fy1_range_incl_current}) | =AVERAGE({mult_row_fy2_range_incl_current}) | =S3/$S$7-1 | =T3/$T$7-1
R4: "Median"  | =MEDIAN({mult_row_fy1_range_incl_current}) | =MEDIAN({mult_row_fy2_range_incl_current})   | =S4/$S$7-1 | =T4/$T$7-1
R5: "High"    | =MAX({mult_row_fy1_range_incl_current}) | =MAX({mult_row_fy2_range_incl_current})         | =S5/$S$7-1 | =T5/$T$7-1
R6: "Low"     | =MIN({mult_row_fy1_range_incl_current}) | =MIN({mult_row_fy2_range_incl_current})         | =S6/$S$7-1 | =T6/$T$7-1
R7: "Current" | ={current_col_fy1_mult} | ={current_col_fy2_mult} [yellow highlight #FFFF00] | "—" | "—"
```

**% vs Current columns (U, V):** Show how far each historical stat is from the current multiple. Positive = the historical stat is above where the stock trades now (i.e., stock is cheaper today). Negative = below (stock is more expensive today). This gives the user an instant read on whether today's valuation is rich or cheap relative to history.

**IMPORTANT:** The AVERAGE/MEDIAN/MAX/MIN ranges must extend through the "Current" column (not just the last historical quarter). The "Current" row (R7) must reference the "Current" column's forward multiples specifically, not the last historical quarter's multiples.

Format multiples (S, T) as `0.0x`, center-aligned. Format % vs Current columns (U, V) as `+0.0%;-0.0%` with conditional color: green font (#008000) if positive, red font (#FF0000) if negative. Apply thin borders to the full table, medium bottom border under the header row. Bold row labels.

---

## Formatting Standards

| Element | Format |
|---------|--------|
| Title | 14pt, bold |
| Subtitle | 11pt, italic, #666666 |
| Section headers | Bold, fill #D9E1F2 |
| Sub-headers | Bold, fill #E9EDF4 |
| Quarter headers | Bold, centered, fill #D9E1F2 |
| Date helper row | 9pt, #888888, yyyy-mm-dd |
| Price input row | Bold, blue #0000FF, $#,##0.00 |
| Dollar amounts (000s) | #,##0 |
| Share prices | $#,##0.00 |
| Multiples | 0.0x |
| EPS | $#,##0.00 |
| Column A width | ~210pt |
| Data columns width | ~90pt |
| Section separators | Thin bottom borders |
| Current multiple highlight | Yellow fill #FFFF00 |

---

## P/E Mode Differences Summary

When band type is P/E instead of EV/EBITDA:

1. **No EV bridge needed** -- skip rows 7-12 (debt, cash, MI, EV calculation). The multiple is simply Price / EPS.
2. **Forward metric = Adjusted EPS (preferred) or GAAP EPS (fallback)** -- rows 15-16 reference the Adjusted Diluted EPS row if it exists, otherwise the GAAP Diluted EPS row. Adjusted EPS is the standard earnings metric for P/E valuation.
3. **Multiple formula is simpler** -- Implied Price = Multiple x FY+1 EPS (no debt/cash/MI adjustment).
4. **Default band levels** -- 15x, 20x, 25x, 30x, 35x (P/E multiples tend to be higher than EV/EBITDA).
5. **Labels change** -- "EV / FY+1 Adj. EBITDA" becomes "P / FY+1 Adj. EPS" (or "P / FY+1 EPS" if using GAAP), etc.
6. **Summary table headers** -- "EV / FY+1" becomes "P / FY+1", "EV / FY+2" becomes "P / FY+2".

---

## Verification Checklist

After building, verify:

- All IS/BS row references resolve correctly (no #REF! errors)
- FY+1/FY+2 mapping is correct for each quarter's calendar year
- Band implied prices are reasonable (stock price should fall within or near the band range)
- Summary table multiples are in a sensible range for the sector
- Chart renders with all 6 series (price + 5 bands) and distinct colors
- Instruct user to paste STOCKHISTORY formula in O3 if prices are blank
- Grouped chart data rows collapse cleanly

---

## Final Step: Update Manifest

After completing this skill, update `_MANIFEST.md` in the project root folder. Find the row for this ticker in the Tier 2 table and update the **Pipeline Progress** column to reflect that Steps 1-4 are complete.

Example: After running the valuation-bands skill for ETN, change its row from:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Steps 1-3 complete |`
to:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Steps 1-4 complete |`

This keeps the manifest current so future sessions know exactly where each ticker stands in the pipeline.
