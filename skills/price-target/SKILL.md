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

### Section 2: Key Forecast Metrics Table (Rows 5-18)

This table is the single source of truth for all valuation inputs. Every formula in the build-up, sensitivity table, and scenarios references cells here — NOT directly from the Income Statement. This makes it easy to see what you're valuing and to override individual cells if needed.

Two data columns: **FY+1** and **FY+2**.

**EV/EBITDA mode:**

```
Row 5:  "KEY FORECAST METRICS" [bold, section header fill #D9E1F2]
Row 6:  Headers: "" | "FY+1" | "FY+2"  [bold, blue fill #D9E1F2]
Row 7:  "Revenue"                | ='Income Statement'!{fy1_col}{rev_row}   | ='Income Statement'!{fy2_col}{rev_row}
Row 8:  "EBITDA"                 | ='Income Statement'!{fy1_col}{ebitda_row} | ='Income Statement'!{fy2_col}{ebitda_row}
Row 9:  "Adj. EBITDA"            | ='Income Statement'!{fy1_col}{adj_ebitda_row} | ='Income Statement'!{fy2_col}{adj_ebitda_row}  [bold, primary valuation metric]
Row 10: "EBITDA Margin"          | =B8/B7    | =C8/C7   [0.0%]
Row 11: "Adj. EBITDA Margin"     | =B9/B7    | =C9/C7   [0.0%]
Row 12: (blank)
Row 13: "Net Income (attr.)"     | ='Income Statement'!{fy1_col}{ni_row}    | ='Income Statement'!{fy2_col}{ni_row}
Row 14: "Diluted EPS"            | ='Income Statement'!{fy1_col}{eps_row}   | ='Income Statement'!{fy2_col}{eps_row}   [$#,##0.00]
Row 15: "Net Margin"             | =B13/B7   | =C13/C7  [0.0%]
Row 16: (blank)
Row 17: "Diluted Shares"         | ='Income Statement'!{fy1_col}{shares_row} | ='Income Statement'!{fy2_col}{shares_row}
Row 18: (blank separator)
```

**P/E mode:**

```
Row 5:  "KEY FORECAST METRICS" [bold, section header fill #D9E1F2]
Row 6:  Headers: "" | "FY+1" | "FY+2"  [bold, blue fill #D9E1F2]
Row 7:  "Revenue"                | ='Income Statement'!{fy1_col}{rev_row}   | ='Income Statement'!{fy2_col}{rev_row}
Row 8:  "Net Income (attr.)"     | ='Income Statement'!{fy1_col}{ni_row}    | ='Income Statement'!{fy2_col}{ni_row}
Row 9:  "GAAP Diluted EPS"       | ='Income Statement'!{fy1_col}{eps_row}   | ='Income Statement'!{fy2_col}{eps_row}   [$#,##0.00]
Row 10: "Adj. Diluted EPS"       | ='Income Statement'!{fy1_col}{adj_eps_row} | ='Income Statement'!{fy2_col}{adj_eps_row}  [$#,##0.00, bold, primary valuation metric — omit row if no Adjusted EPS exists]
Row 11: "Net Margin"             | =B8/B7    | =C8/C7   [0.0%]
Row 12: (blank)
Row 13: "Diluted Shares"         | ='Income Statement'!{fy1_col}{shares_row} | ='Income Statement'!{fy2_col}{shares_row}
Row 14: (blank separator)
```

**The primary valuation metric row** (Adj. EBITDA in EV/EBITDA mode; Adj. Diluted EPS or GAAP EPS in P/E mode) should have a light yellow fill and bold font so it's visually clear what the build-up is keying off. Add a cell comment: "This cell is the input to the valuation build-up below."

**All downstream formulas reference this table.** Example: if Row 9 Col B is Adj. EBITDA FY+1, the build-up uses `=B9` not `='Income Statement'!Z15`.

---

### Section 3: Price Target Summary (Rows 20-28)

This is the headline output -- user sees the answer immediately.

```
Row 20: "PRICE TARGET SUMMARY" [bold, section header fill #D9E1F2]
Row 21: "Current Share Price"          | {user_input}     [yellow fill, $#,##0.00, EDITABLE]
Row 22: "Target Multiple"              | {user_input}     [yellow fill, 0.0x, EDITABLE]
Row 23: (blank)
Row 24: "Implied Share Price"          | {formula}        [bold, green fill #E2EFDA, $#,##0.00, 16pt font]
Row 25: "Upside / (Downside)"          | {formula}        [bold, conditional color, +0.0%;-0.0%]
Row 26: "Upside / (Downside) $"        | {formula}        [bold, $#,##0.00]
Row 27: (blank, bottom border on row 26)
```

**Formulas — reference the metrics table, not IS directly:**

EV/EBITDA mode (B9 = FY+1 Adj. EBITDA from metrics table; debt/cash from BS; shares from metrics table):
```
Implied Price = (Target_Multiple * B9 - Total_Debt + Cash - NCI) / B17
Upside % = (Implied_Price / Current_Price) - 1
Upside $ = Implied_Price - Current_Price
```

P/E mode (B10 = FY+1 Adj. EPS from metrics table, or B9 if no Adjusted row):
```
Implied Price = Target_Multiple * B10
Upside % = (Implied_Price / Current_Price) - 1
Upside $ = Implied_Price - Current_Price
```

**Conditional formatting on Upside row:**
- Positive (upside): green font (#008000)
- Negative (downside): red font (#FF0000)

### Section 4: Valuation Build-Up (Rows 29-43)

Show the full calculation so the user can audit every step. **All metric references point to the Key Forecast Metrics table above.**

**EV/EBITDA mode:**

```
Row 29: "VALUATION BUILD-UP" [bold, section header fill #D9E1F2]
Row 30: (blank)
Row 31: "Earnings Metric"
Row 32: "FY+1 Adj. EBITDA"           | =B9   [reference to metrics table, #,##0, bold]
Row 33: "Target EV/EBITDA Multiple"   | =B22  [reference to Target Multiple input, 0.0x]
Row 34: "Implied Enterprise Value"    | =B32*B33  [#,##0, bold, bottom border]
Row 35: (blank)
Row 36: "Bridge to Equity"
Row 37: "(-) Total Debt"             | ='Balance Sheet'!{last_q_col}{curr_debt_row}+'Balance Sheet'!{last_q_col}{lt_debt_row}  [#,##0]
Row 38: "(+) Cash & Equivalents"     | ='Balance Sheet'!{last_q_col}{cash_row}  [#,##0]
Row 39: "(-) Non-Controlling Interest"| ='Balance Sheet'!{last_q_col}{nci_row}  [#,##0]
Row 40: "Implied Equity Value"        | =B34-B37+B38-B39  [#,##0, bold, bottom border]
Row 41: (blank)
Row 42: "Diluted Shares Outstanding"  | =B17  [reference to metrics table, #,##0]
Row 43: "Implied Share Price"         | =B40/B42  [$#,##0.00, bold, 14pt, green fill]
```

Row 43 should equal Row 24 (cross-check).

**P/E mode (simpler):**

```
Row 29: "VALUATION BUILD-UP" [bold, section header fill #D9E1F2]
Row 30: (blank)
Row 31: "Earnings Metric"
Row 32: "FY+1 Adj. Diluted EPS"      | =B10  [reference to metrics table, $#,##0.00, bold]
Row 33: "Target P/E Multiple"         | =B22  [reference to Target Multiple input, 0.0x]
Row 34: "Implied Share Price"         | =B32*B33  [$#,##0.00, bold, 14pt, green fill]
```

Row 34 should equal Row 24 (cross-check).

**Row 32 EPS source:** Reference the Adj. Diluted EPS row from the metrics table if it exists. If not, reference the GAAP EPS row and label as "FY+1 Diluted EPS".

### Section 5: Bull / Base / Bear Scenarios (Rows 45-52)

```
Row 45: "SCENARIO ANALYSIS" [bold, section header fill #D9E1F2]
Row 46: (blank)
Row 47: Headers: "" | "Multiple" | "Implied Price" | "Upside/Downside"
Row 48: "Bull Case"   | {target+3x}  | {formula}  | {formula}   [green background #E2EFDA]
Row 49: "Base Case"   | =B22         | =B24       | =B25        [white background]
Row 50: "Bear Case"   | {target-3x}  | {formula}  | {formula}   [red background #FCE4EC]
Row 51: (blank, bottom border on row 50)
```

Bull and Bear multiples should be editable (yellow fill). The implied price formulas mirror the build-up logic but reference the metrics table.

EV/EBITDA: `=(scenario_mult * B9 - B37 + B38 - B39) / B17`
P/E: `=scenario_mult * B10` (or `B9` if no Adjusted EPS row)

### Section 6: Sensitivity Table (Rows 53-63)

A 2D sensitivity matrix showing implied price across:
- **Rows**: Different multiples (e.g., 8x through 30x in 2x increments for EV/EBITDA, or 15x through 35x for P/E)
- **Columns**: Different FY+1 EBITDA or EPS estimates (e.g., -10%, -5%, base, +5%, +10% of the forecast value)

```
Row 53: "SENSITIVITY TABLE: Implied Share Price" [bold, section header fill #D9E1F2]
Row 54: "Multiple \ EBITDA (or Adj. EPS)"  | -10%  | -5%   | Base  | +5%   | +10%
Row 55: {mult_1}x  | {formula} | {formula} | {formula} | {formula} | {formula}
...
Row 63: {mult_9}x  | ...
```

**Column headers (Row 54) — reference the metrics table primary metric cell:**

EV/EBITDA (B9 = FY+1 Adj. EBITDA from metrics table):
- Col B: `=B9*0.90` (label: "-10%")
- Col C: `=B9*0.95` (label: "-5%")
- Col D: `=B9`      (label: "Base")
- Col E: `=B9*1.05` (label: "+5%")
- Col F: `=B9*1.10` (label: "+10%")

P/E (B10 = FY+1 Adj. EPS from metrics table, or B9 if no Adjusted row):
- Col B: `=B10*0.90`, Col C: `=B10*0.95`, Col D: `=B10`, Col E: `=B10*1.05`, Col F: `=B10*1.10`

**Cell formulas:**

EV/EBITDA: `=({row_multiple}*{col_ebitda} - B37 + B38 - B39) / B17`
P/E: `={row_multiple}*{col_eps}`

**Conditional formatting:** Shade cells green where implied price > current share price, red where implied < current.

Format all cells as `$#,##0.00`.

### Section 7: Cross-Check (Rows 65-68)

```
Row 65: "CROSS-CHECK" [bold, section header fill #D9E1F2]
Row 66: "Implied P/E at Target Price"        | =B24/B14   [if EV/EBITDA mode — shows what P/E the target implies; B14=FY+1 EPS from metrics table]
Row 67: "Implied EV/EBITDA at Target Price"  | =(B24*B17+B37-B38+B39)/B9  [if P/E mode — shows what EV/EBITDA the target implies]
Row 68: (blank)
```

This lets the user see: "If I'm paying 20x EBITDA, what P/E does that imply?" and vice versa. Only show the relevant cross-check row for the mode in use.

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

- Summary implied price (Section 3) equals the build-up implied price (Section 4) — they must match
- Key Forecast Metrics table (Section 2) shows correct FY+1 and FY+2 values pulled from IS
- The primary valuation metric row (Adj. EBITDA or Adj. EPS) has yellow fill and a cell comment
- Changing the yellow "Target Multiple" cell cascades through build-up, scenarios, and sensitivity table
- Changing the yellow "Current Share Price" cell updates upside/downside
- Build-up references the metrics table cells, not IS directly — verify no `='Income Statement'!` references in the build-up rows
- Bull/Base/Bear implied prices are ordered correctly (Bull > Base > Bear)
- Sensitivity table center column header equals the metrics table primary metric cell
- Cross-check row (Section 7) is in a reasonable range for the sector
- All IS/BS cell references in the metrics table resolve (no #REF! errors)
- Units are consistent (if IS is in $000s, equity value and shares must also be in $000s)

---

## Final Step: Update Manifest

After completing this skill, update `_MANIFEST.md` in the project root folder. Find the row for this ticker in the Tier 2 table and update the **Pipeline Progress** column to reflect that all 5 steps are complete.

Example: After running the price-target skill for ETN, change its row from:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | Steps 1-4 complete |`
to:
`| ETN_Financial_Statements_Q1_2023_Q4_2025.xlsx | ETN | Extraction done | All 5 steps done |`

This keeps the manifest current so future sessions know exactly where each ticker stands in the pipeline and that it is ready for publication or review.
