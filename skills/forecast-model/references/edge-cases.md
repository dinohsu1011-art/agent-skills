# Detailed Edge Cases and Patterns

## Back-Solving Segment Growth from Total Revenue Guidance

When management gives total revenue guidance but no segment breakdown, use the growth-driver allocation pattern:

```python
# Example: PWR guided $33.5B total, Electric is the growth driver
total_rev_guide = 33500000  # in company's units (thousands for PWR)
elec_fy_base = sum(seg_elec[f'Q{q}_2025'] for q in [1,2,3,4])
under_fy_base = sum(seg_under[f'Q{q}_2025'] for q in [1,2,3,4])

# Assign the growth driver a rate based on management commentary
elec_growth = 0.19  # "unprecedented demand" from data center, grid

# Back-solve the other segment
implied_elec = elec_fy_base * (1 + elec_growth)
implied_under = total_rev_guide - implied_elec
under_growth = (implied_under / under_fy_base) - 1
```

Always document the back-solve in the Assumptions comment so the user knows this wasn't directly guided.

## Segment Restructuring and Q4=FY Artifacts

When a company restructures segments mid-period (e.g., PWR merged Renewable Energy into Electric in 2025), the historical data has artifacts:

1. **10-K restates prior years to new structure.** FY2023 and FY2024 Electric values are restated (include Renewable) but quarterly 10-Q data for those years used the old 3-segment structure.
2. **Q4 derivation (FY - Q1 - Q2 - Q3) produces inflated Q4 values** when the FY is restated but Q1-Q3 are old-structure.
3. **Seasonality weights must use only post-restructure years.** For PWR Electric, use FY2025 weights only.

```python
if segment_had_restructure:
    weights = calc_seasonality(ws_seg, seg_row, {2025: q_cols_2025}, [2025])
else:
    weights = calc_seasonality(ws_seg, seg_row, q_cols_by_year, [2024, 2025])
```

## Seasonality Weight Column Layout on Assumptions

Each segment gets its own column for seasonality weights:
- Segment 1 weights: column B (rows Q1-Q4)
- Segment 2 weights: column C (rows Q1-Q4)
- Segment N weights: column N+1 (rows Q1-Q4)

Formula for segment 1 quarterly revenue references `Assumptions!B{weight_row}`, segment 2 references `Assumptions!C{weight_row}`. Do NOT put all segments in column B.

## EBITDA Depreciation % Integration

The Depreciation % assumption forecasts the depreciation component of D&A for the EBITDA calculation. It is separate from the Amortization % in Cost Structure.

```python
depr_pct = actual_fy_depreciation / actual_fy_revenue

# On IS (EBITDA section), forecast Depreciation row:
# = Revenue * Assumptions!{col}{DEPR_PCT_ROW}
# Then Total D&A = Depreciation + Amortization (from IS amort row above)
# Then EBITDA = OI + Total D&A
```

## Adjusted EBITDA Factor Calculation

Compute the adjustment factor as the average ratio of Adj EBITDA to GAAP EBITDA over the last 2 fiscal years:

```python
adj_factor = (
    adj_ebitda_fy_last / ebitda_fy_last +
    adj_ebitda_fy_prev / ebitda_fy_prev
) / 2

# Example: PWR FY2025 ratio = 2876282/2560056 = 1.1235
#          PWR FY2024 ratio = 2331126/2123290 = 1.0979
#          Average = 1.1107
```

## EBITDA Historical Data: Hardcode from Extraction, Don't Estimate

Historical EBITDA values (Depreciation, EBITDA, Adj EBITDA) must come from actual SEC filing data. They are hardcoded values, not formulas. Only forecast columns get formulas.

If the EBITDA section doesn't exist yet in the workbook, run the EBITDA extraction from the financial-statements skill FIRST.

Q4 derivation: `Q4 = FY - Q1 - Q2 - Q3`.

```python
for yr in ['2023','2024','2025']:
    for d in [depr, ebitda, adj_ebitda]:
        fy = d.get(f'FY_{yr}')
        q123 = sum(d.get(f'Q{q}_{yr}', 0) for q in [1,2,3])
        if fy is not None:
            d[f'Q4_{yr}'] = fy - q123
```

## Zero-Division Guards in Margin Formulas

```python
formula = f'=IF({cl}{rev_row}=0,"-",{cl}{ebitda_row}/{cl}{rev_row})'
```

Apply to all margin rows (EBITDA Margin, Adj EBITDA Margin, and IS margins where revenue cells may be empty).

## Interest/Other Expense Pattern

Model the gap between OI and Pre-Tax as a percentage of revenue:

```python
int_other_pct = (fy_oi - fy_pretax) / fy_revenue  # positive means drag

# PreTax = OI - Revenue * Interest/Other%
formula = f"={cl}{oi_row}-{cl}{rev_row}*Assumptions!{a_col}{int_row}"
```

## NCI (Non-Controlling Interest) Chain

NCI is modeled as a percentage of total Net Income (not revenue):

```python
nci_pct = fy_nci / fy_ni_total
# Formula: NCI = NI_total * NCI%
# NI_attributable = NI_total - NCI
```

Companies without NCI: skip the NCI row entirely; NI = PreTax - Tax.

## Cross-Check Section: EBITDA References

If EBITDA is modeled, the cross-check section should include:
```python
# Row: "Implied EBITDA (from model)" = 'Income Statement'!{fy_col}{ebitda_row}
# Row: "Implied Adj EBITDA (from model)" = 'Income Statement'!{fy_col}{adj_ebitda_row}
# Row: "Mgmt Adj EBITDA Guidance" = hardcoded midpoint
# Row: "Mgmt Net Income Guidance" = hardcoded midpoint
```

## Re-Running the Forecast (Idempotency)

Detect existing forecast columns by checking if col 14 has a forecast header (starts with "Q" and year > last historical year). If so, clear cols 14-27 and rebuild — do NOT run setup_sheet_columns again (would double-shift annuals).

```python
existing_header = ws_is.cell(row=header_row, column=14).value
if existing_header and str(existing_header).startswith('Q') and int(str(existing_header).split()[-1]) > last_hist_year:
    for r in range(1, ws.max_row + 1):
        for c in range(14, 28):
            ws.cell(row=r, column=c).value = None
            # ... clear formatting
```
