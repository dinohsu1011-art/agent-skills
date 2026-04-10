---
name: price-target
description: "Add a Valuation sheet to an existing financial statement Excel workbook that derives an implied share price from a configurable EV/EBITDA or P/E multiple applied to forecast earnings. Includes current price input, upside/downside calculation, sensitivity table, and bull/base/bear scenarios. MANDATORY TRIGGERS: any mention of 'price target', 'target price', 'valuation tab', 'implied share price', 'what is it worth', 'upside/downside', 'sensitivity analysis', 'bull bear case', or requests to calculate what a stock should trade at based on earnings multiples. Also trigger when the user asks to derive a share price from EBITDA or EPS forecasts."
---

# Price Target Derivation Skill

## Overview

Add a "Valuation" sheet to an existing financial workbook that takes forecast EBITDA or EPS, applies a target multiple, and derives an implied share price. Includes a current price input cell, upside/downside calculation, a sensitivity table across multiples and growth scenarios, and bull/base/bear case summary.

This is a static, forward-looking valuation tool. For historical multiple band visualization over time, use the `valuation-bands` skill instead.

## Pipeline Position

**Step 5 of 5.** Final skill in the pipeline. Requires forecast columns from `forecast-model` (Step 3) and optionally runs after `valuation-bands` (Step 4).

Full pipeline: `financial-statements` (1) → `guidance-research` (2) → `forecast-model` (3) → `valuation-bands` (4) → `price-target` (5)

---

## Prerequisites

The workbook MUST already contain:

- **Income Statement** with forecast annual columns (FY+1, FY+2) including:
  - Adj. EBITDA (for EV/EBITDA mode) OR Diluted EPS (for P/E mode)
  - Diluted Shares Outstanding
- **Balance Sheet** with the most recent quarter including (EV/EBITDA mode only):
  - Cash and cash equivalents
  - Total debt (current + long-term)
  - Non-controlling interests (if applicable)
- **Assumptions sheet** (from forecast-model skill) with growth rates and guidance references

If the workbook has a forecast overlay (from the `forecast-model` skill), use the forecast FY columns. If it only has historical data, use the most recent FY actuals and note that estimates are backward-looking.

## Inputs to Determine

| Input | How to Determine |
|-------|-----------------|
| Valuation method | Ask user: `EV/EBITDA` or `P/E`? Default to EV/EBITDA for industrials/infra, P/E for tech/consumer. Check `company_profiles.json` -- if `ebitda.reported = true`, default to EV/EBITDA. |
| Target year | Default to FY+1 (one year forward). User can specify FY+1 or FY+2. |
| Target multiple | Ask user or default to sector median. Common ranges: EV/EBITDA industrials 12-18x, tech 20-30x. P/E industrials 18-25x, tech 25-35x. |
| Current share price | Ask user to provide, or leave as an editable input cell (yellow). |
| Bull/Bear multiples | Default: Bull = Target + 3x, Bear = Target - 3x. User can customize. |

---

## Row Discovery (CRITICAL)

Same as all other skills: never hardcode row numbers. Scan column A of each sheet.

### Income Statement rows needed:

| Line Item | Search Labels |
|-----------|--------------|
| Adj. EBITDA | "Adjusted EBITDA", "Adj. EBITDA", "Adj EBITDA" |
| EBITDA | "EBITDA" (without "Adjusted") |
| Adjusted Diluted EPS (P/E preferred) | "Adjusted Diluted EPS", "Adj. Diluted EPS", "Non-GAAP Diluted EPS" |
| Diluted EPS (P/E fallback) | "Diluted EPS", "EPS - Diluted", "Earnings per share - diluted" |

**P/E EPS row priority:** When in P/E mode, first search for an Adjusted Diluted EPS row. If found, use it for all valuation calculations (implied price, sensitivity, scenarios). Only fall back to GAAP Diluted EPS if no Adjusted row exists. This mirrors how the street values P/E names — on adjusted earnings that strip out non-cash amortization and one-time items.
| Diluted Shares | "Weighted avg shares - Diluted", "Diluted shares", "Shares outstanding - Diluted" |
| Net Income | "Net income attributable", "Net income attr" (fallback: "Net income") |
| Revenue | "Revenue", "Net sales", "Total net sales" |

### Balance Sheet rows needed (EV/EBITDA mode):

| Line Item | Search Labels |
|-----------|--------------|
| Cash | "Cash and cash equivalents" |
| Current debt | "Current maturities", "Short-term borrowings", "Current portion of long-term debt" |
| Long-term debt | "Long-term debt, net", "Long-term debt" |
| NCI | "Non-controlling interests", "Minority interest" |

### Column discovery:

- **Forecast annual columns**: Scan header row for "FY 2026", "FY 2027", etc. (orange-filled headers from forecast skill)
- **Last historical quarter**: The rightmost quarterly column with actual data (for BS references)
- **Last historical annual**: The rightmost blue-filled annual header (for backward-looking fallback)

---

## Sheet Layout

### Sheet Name: "Valuation"

### Section 1: Header (Rows 1-4)

```
Row 1: "{Company} ({Ticker}) -- Implied Share Price Valuation" [bold, 14pt]
Row 2: "Method: {EV/EBITDA | P/E} | Target Year: {FY+1}" [italic, gray 11pt]
Row 3: "All figures in thousands ($000s) except share price, EPS, and multiples" [italic, gray 9pt]
Row 4: (blank separator)
```

### Section 2: Price Target Summary (Rows 5-12)

This is the headline output -- user sees the answer immediately.

```
Row 5:  "PRICE TARGET SUMMARY" [bold, section header fill #D9E1F2]
Row 6:  "Current Share Price"          | {user_input}     [yellow fill, $#,##0.00, EDITABLE]
Row 7:  "Target Multiple"              | {user_input}     [yellow fill, 0.0x, EDITABLE]
Row 8:  (blank)
Row 9:  "Implied Share Price"          | {formula}        [bold, green fill #E2EFDA, $#,##0.00, 16pt font]
Row 10: "Upside / (Downside)"          | {formula}        [bold, conditional color, +0.0%;-0.0%]
Row 11: "Upside / (Downside) $"        | {formula}        [bold, $#,##0.00]
Row 12: (blank, bottom border on row 11)
```

**Formulas:**

EV/EBITDA mode:
```
Implied Price = (Target_Multiple * FY+1_Adj_EBITDA - Total_Debt + Cash - NCI) / Diluted_Shares
Upside % = (Implied_Price / Current_Price) - 1
Upside $ = Implied_Price - Current_Price
```

P/E mode (use Adjusted EPS row if available, else GAAP EPS):
```
Implied Price = Target_Multiple * FY+1_Adjusted_EPS  (or FY+1_EPS if no Adjusted row)
Upside % = (Implied_Price / Current_Price) - 1
Upside $ = Implied_Price - Current_Price
```

**Conditional formatting on Upside row:**
- Positive (upside): green font (#008000)
- Negative (downside): red font (#FF0000)

### Section 3: Valuation Build-Up (Rows 14-28)

Show the full calculation so the user can audit every step.

**EV/EBITDA mode:**

```
Row 14: "VALUATION BUILD-UP" [bold, section header fill #D9E1F2]
Row 15: (blank)
Row 16: "Earnings Metric"
Row 17: "FY+1 Adj. EBITDA"           | ='Income Statement'!{fy1_col}{adj_ebitda_row}  [#,##0]
Row 18: "Target EV/EBITDA Multiple"   | =B7                                            [0.0x, yellow]
Row 19: "Implied Enterprise Value"    | =B17*B18                                       [#,##0, bold, bottom border]
Row 20: (blank)
Row 21: "Bridge to Equity"
Row 22: "(-) Total Debt"             | ='Balance Sheet'!{last_q_col}{curr_debt_row}+'Balance Sheet'!{last_q_col}{lt_debt_row}  [#,##0]
Row 23: "(+) Cash & Equivalents"     | ='Balance Sheet'!{last_q_col}{cash_row}         [#,##0]
Row 24: "(-) Non-Controlling Interest"| ='Balance Sheet'!{last_q_col}{nci_row}          [#,##0]
Row 25: "Implied Equity Value"        | =B19-B22+B23-B24                               [#,##0, bold, bottom border]
Row 26: (blank)
Row 27: "Diluted Shares Outstanding"  | ='Income Statement'!{fy2_col}{shares_row}      [#,##0]
Row 28: "Implied Share Price"         | =B25/B27                                        [$#,##0.00, bold, 14pt, green fill]
```

Row 28 should equal Row 9 (cross-check).

**P/E mode (simpler):**

```
Row 14: "VALUATION BUILD-UP" [bold, section header fill #D9E1F2]
Row 15: (blank)
Row 16: "Earnings Metric"
Row 17: "FY+1 Adj. Diluted EPS"      | ='Income Statement'!{fy1_col}{adj_eps_row}      [$#,##0.00]
Row 18: "Target P/E Multiple"         | =B7                                             [0.0x, yellow]
Row 19: "Implied Share Price"         | =B17*B18                                        [$#,##0.00, bold, 14pt, green fill]
```

**Row 17 EPS source:** Use the Adjusted Diluted EPS row if it exists (search labels: "Adjusted Diluted EPS", "Adj. Diluted EPS", "Non-GAAP Diluted EPS"). If no Adjusted row exists, fall back to GAAP Diluted EPS and label as "FY+1 Diluted EPS".

### Section 4: Bull / Base / Bear Scenarios (Rows 30-38)

```
Row 30: "SCENARIO ANALYSIS" [bold, section header fill #D9E1F2]
Row 31: (blank)
Row 32: Headers: "" | "Multiple" | "Implied Price" | "Upside/Downside"
Row 33: "Bull Case"   | {target+3x}  | {formula}  | {formula}   [green background #E2EFDA]
Row 34: "Base Case"   | =B7          | =B9        | =B10        [white background]
Row 35: "Bear Case"   | {target-3x}  | {formula}  | {formula}   [red background #FCE4EC]
Row 36: (blank, bottom border on row 35)
```

Bull and Bear multiples should be editable (yellow fill). The implied price formulas mirror the build-up logic but use the scenario multiple instead of B7.

EV/EBITDA: `=(scenario_mult * B17 - B22 + B23 - B24) / B27`
P/E: `=scenario_mult * B17`

### Section 5: Sensitivity Table (Rows 38-48)

A 2D sensitivity matrix showing implied price across:
- **Rows**: Different multiples (e.g., 8x through 30x in 2x increments for EV/EBITDA, or 15x through 35x for P/E)
- **Columns**: Different FY+1 EBITDA or EPS estimates (e.g., -10%, -5%, base, +5%, +10% of the forecast value)

```
Row 38: "SENSITIVITY TABLE: Implied Share Price" [bold, section header fill #D9E1F2]
Row 39: "Multiple \ EBITDA (or Adj. EPS)"  | -10%  | -5%   | Base     | +5%      | +10%
Row 40: {mult_1}x            | {formula}| {formula}| {formula}| {formula}| {formula}
Row 41: {mult_2}x            | ...
...
Row 48: {mult_9}x            | ...
```

**Column headers (Row 39):**
- Column B: `=B17*0.90` (label: "-10%")
- Column C: `=B17*0.95` (label: "-5%")
- Column D: `=B17` (label: "Base")
- Column E: `=B17*1.05` (label: "+5%")
- Column F: `=B17*1.10` (label: "+10%")

For P/E mode, replace EBITDA references with Adjusted EPS (or GAAP EPS if no Adjusted row exists).

**Cell formulas:**

EV/EBITDA: `=({row_multiple}*{col_ebitda}-B22+B23-B24)/B27`
P/E: `={row_multiple}*{col_eps}`

**Conditional formatting:** Highlight the cell closest to the current share price (or shade cells green where implied > current, red where implied < current).

Format all cells as `$#,##0.00`.

### Section 6: Supporting Data (Rows 50-58)

Reference data pulled from other sheets for transparency.

```
Row 50: "SUPPORTING DATA" [bold, section header fill #D9E1F2]
Row 51: (blank)
Row 52: "Revenue (FY+1)"              | ='Income Statement'!{fy1_col}{rev_row}
Row 53: "Net Income (FY+1)"           | ='Income Statement'!{fy1_col}{ni_row}
Row 54: "EBITDA Margin (FY+1)"        | =B17/B52   [if EV/EBITDA mode]
Row 55: "Net Margin (FY+1)"           | =B53/B52
Row 56: (blank)
Row 57: "Implied P/E (cross-check)"   | =B9/{fy1_eps}  [if EV/EBITDA mode, shows what P/E the target implies]
Row 58: "Implied EV/EBITDA (cross)"   | (B9*B27+B22-B23+B24)/B17  [if P/E mode, shows what EV/EBITDA the target implies]
```

This cross-check lets the user see: "If I'm paying 20x EBITDA, what P/E does that imply?" and vice versa.

---

## Formatting Standards

| Element | Format |
|---------|--------|
| Sheet name | "Valuation" |
| Title | 14pt, bold, black |
| Section headers | Bold, fill #D9E1F2 |
| Editable inputs | Yellow fill #FFFF00 |
| Implied share price | Bold, 14-16pt, green fill #E2EFDA, $#,##0.00 |
| Upside (positive) | Green font #008000 |
| Downside (negative) | Red font #FF0000 |
| Dollar amounts (000s) | #,##0 |
| Share prices | $#,##0.00 |
| Multiples | 0.0x |
| EPS | $#,##0.00 |
| Percentages | +0.0%;-0.0% (sign always shown) |
| Column A width | ~210pt |
| Column B width | ~120pt |
| Sensitivity table | $#,##0.00, thin borders, conditional shading |
| Bull case row | Light green fill #E2EFDA |
| Bear case row | Light red fill #FCE4EC |

---

## EV/EBITDA vs P/E Decision Tree

```
Does the company report EBITDA in filings?
  (check company_profiles.json -> ebitda.reported)
  |
  YES -> Default to EV/EBITDA
  |       Does the workbook have Adj. EBITDA row?
  |         YES -> Use Adj. EBITDA
  |         NO  -> Use GAAP EBITDA (warn user it includes one-time items)
  |
  NO  -> Default to P/E
          Does the workbook have an Adjusted Diluted EPS row?
            YES -> Use Adjusted Diluted EPS (preferred for P/E valuation)
            NO  -> Does it have a GAAP Diluted EPS row?
                     YES -> Use GAAP Diluted EPS
                     NO  -> Compute from NI / Diluted Shares
```

Always add the cross-check (Section 6) showing the implied alternative multiple so the user can sanity-check regardless of which method they chose.

---

## Common Pitfalls

1. **Using historical BS data for forward EV bridge.** Debt, cash, and NCI should come from the most recent quarter (last populated BS column), not from a forecast. BS forecasting is out of scope. Document this assumption in a cell comment.

2. **Mixing units.** EBITDA is in thousands (matching the IS), but share price is in dollars. The implied price formula divides equity value (thousands) by shares (thousands), yielding dollars. If shares are in units (not thousands), the result will be off by 1000x. Check the IS -- shares rows are often in thousands for companies reporting in $000s.

3. **Forgetting NCI in EV bridge.** Enterprise Value = Market Cap + Debt - Cash + Minority Interest. Omitting NCI understates EV and overstates the implied price. If the company has no NCI, set that cell to 0.

4. **Using GAAP EBITDA instead of Adjusted.** For companies with significant stock comp, restructuring, or acquisition costs, Adj. EBITDA can be 10-15% higher than GAAP. Use Adjusted when available. The Assumptions sheet from the forecast skill has the adjustment factor.

5. **Using GAAP EPS instead of Adjusted for P/E valuation.** If the workbook has an Adjusted Diluted EPS row, the P/E valuation MUST use it. GAAP EPS includes non-cash intangible amortization (common for serial acquirers like AME) and one-time items that depress reported earnings. Using GAAP EPS would understate the implied price and produce a misleadingly high P/E multiple relative to how the street actually values the stock.

6. **Sensitivity table not centered on the base case.** The current target multiple and base EBITDA/EPS should appear in the middle of the sensitivity range, so the user sees both upside and downside scenarios.

7. **Hardcoding the FY+1 column.** Use the column discovery from the forecast skill. If the workbook only has historical data (no forecast), fall back to the last FY annual column and label it accordingly (e.g., "LTM EBITDA" instead of "FY+1 Adj. EBITDA").

---

## Verification Checklist

After building, verify:

- Row 9 (summary implied price) equals Row 28 (build-up implied price) -- they must match
- Changing the yellow "Target Multiple" cell cascades through all formulas
- Changing the yellow "Current Share Price" cell updates upside/downside
- Bull/Base/Bear implied prices are ordered correctly (Bull > Base > Bear)
- Sensitivity table center cell matches the base case implied price
- Cross-check multiple (Section 6) is in a reasonable range for the sector
- All IS/BS cell references resolve (no #REF! errors)
- Units are consistent (if IS is in $000s, equity value and shares must also be in $000s)

---

## Final Step: Update Manifest

After completing this skill, update `_MANIFEST.md` in the project root folder. Find the row for this ticker in the Tier 2 table and update the **Pipeline Progress** column to reflect that all 5 steps are complete.

Example: After running the price-target skill for ETN, change its row from:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Steps 1-4 complete |`
to:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | All 5 steps done |`

This keeps the manifest current so future sessions know exactly where each ticker stands in the pipeline and that it is ready for publication or review.
