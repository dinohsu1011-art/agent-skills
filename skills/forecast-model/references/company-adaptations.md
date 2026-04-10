# Company-Specific Adaptations

## IS Structure Variants

| Feature | Example Companies | How to Handle |
|---------|------------------|---------------|
| NCI (non-controlling interest) | PWR, GE | Add NCI row; NI_attr = NI_total - NCI |
| No NCI | AAPL, MSFT, AME | Skip NCI; NI = PreTax - Tax |
| Equity in Earnings | PWR | Add EqE row; OI = GP + EqE - SGA - Amort |
| No Equity in Earnings | Most companies | OI = GP - SGA - Amort (or GP - OpEx) |
| R&D separate from SGA | AAPL, tech companies | Model R&D% separately; OpEx = R&D + SGA |
| Single OpEx line | Some industrials | Model total OpEx as % of revenue |
| Interest as separate line | Most companies | Interest/Other = Revenue * pct |
| Other Income separate | AAPL | Model Other Income separately if material |

## Segment Structure Variants

| Pattern | Example | How to Handle |
|---------|---------|---------------|
| 2 segments | PWR (post-2025) | 2 growth rates, 2 seasonality columns |
| 3+ segments | PWR (pre-2025), AME | N growth rates, N seasonality columns |
| Segment restructure mid-period | PWR 2025 | Use only post-restructure years for seasonality; mark old segments as N/A |
| No segment OI data | Some companies | Skip segment OI section; model total OI on IS only |
| Geographic segments only | Some companies | Model geographic segment growth rates instead |

## Valuation Methodology and What to Forecast

Check `profile['ebitda']['reported']` before building. If `false`, skip all EBITDA-related steps and Assumptions rows.

| Valuation Basis | Typical Companies | What to Forecast | What to Skip |
|----------------|-------------------|------------------|--------------|
| **EV/EBITDA** | Industrials (PWR, EME), infrastructure, telecom, media, energy | Full EBITDA + Adj EBITDA section | N/A |
| **P/E** | Tech (AAPL, MSFT), consumer staples, healthcare, financials | EPS is the terminal output; IS waterfall is sufficient | EBITDA section entirely |
| **EV/Revenue** | High-growth SaaS, pre-profit companies | Revenue and gross margin are key | EBITDA, possibly below-OI detail |
| **P/B or NII** | Banks, insurance | Entirely different model (not covered by this skill) | Everything here |

**Cross-check section by valuation type:**

```
P/E company:              EV/EBITDA company:
  Implied Diluted EPS       Implied Diluted EPS
  Mgmt EPS Guidance (GAAP)  Implied EBITDA
  Mgmt Adj EPS Guidance     Implied Adj EBITDA
  Consensus EPS Estimate    Mgmt Adj EBITDA Guidance
  Mgmt Revenue Guidance     Mgmt Adj EPS Guidance
                            Mgmt Revenue Guidance
```

## EBITDA Section Variants

| Pattern | How to Handle |
|---------|---------------|
| EBITDA + Adj EBITDA reported | Full EBITDA section with adjustment factor |
| Only EBITDA reported (no Adj) | Skip Adj EBITDA rows and adjustment factor |
| EBITDA not reported (P/E company) | Skip entire EBITDA section and related Assumptions rows |
| Uses EBITDA as primary metric | Add more EBITDA-related assumptions (e.g., EBITDA margin target) |
