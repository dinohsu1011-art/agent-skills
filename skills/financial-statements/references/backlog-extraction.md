# Backlog / Remaining Performance Obligations (RPO) Extraction

Many companies report backlog or remaining performance obligations (RPO) — not just industrials, but also SaaS/software (Salesforce, ServiceNow, Workday), defense/aerospace (RTX, LMT, GD), telecom (T, VZ), energy services (SLB, BKR), healthcare equipment, and any business with long-term contracts or subscription revenue. This data lives in the same filing HTML we're already fetching, but finding it requires a different approach than financial statement tables.

## Where Backlog Lives

Backlog is not in the standardized financial statements. It appears in one of three places, depending on the company:

1. **A standalone table in MD&A.** Best case — structured data, easy to parse. Look for tables near text containing "backlog" or "remaining performance obligations." Common in defense contractors (RTX, LMT, GD, NOC, HII).

2. **A table in the Notes to Financial Statements.** Usually under "Revenue Recognition" or "Contract Assets/Liabilities." Common in companies that adopted ASC 606 RPO disclosures.

3. **Inline text in MD&A.** Worst case — a sentence like "As of March 31, 2025, our backlog was approximately $42.3 billion." Requires text extraction, not table parsing. Common in smaller industrials or companies that don't break backlog into subcategories.

## Discovery Process (New Company)

During the first extraction for a company, after parsing IS/BS/segments, do an additional pass on the filing HTML:

```javascript
// Search for backlog-related content
const bodyText = doc.body.textContent;
const hasBacklog = /backlog|remaining performance obligation|unfilled order/i.test(bodyText);

if (hasBacklog) {
  // Check tables first (preferred)
  const tables = doc.querySelectorAll('table');
  tables.forEach((table, idx) => {
    const text = table.textContent.toLowerCase();
    if (text.includes('backlog') || text.includes('remaining performance obligation')) {
      // Extract and return this table's data
    }
  });

  // If no table found, search for inline mentions
  // Look for patterns like "$XX.X billion" near "backlog" text
}
```

**What to record in the profile after discovery:**

```json
"backlog": {
  "reported": true,
  "location": "table_mda" | "table_notes" | "inline_text",
  "search_terms": ["backlog", "Funded backlog", "Unfunded backlog"],
  "categories": ["Funded", "Unfunded", "Total"],
  "table_markers": ["backlog", "Total backlog"],
  "unit": "millions",
  "notes": ["Company breaks out Funded vs Unfunded backlog", "10-K shows 3 years, 10-Q shows 2 quarters"]
}
```

If the company doesn't report backlog at all, record `"reported": false` so future runs don't waste time searching.

## Common Reporting Patterns by Sector

**Defense/Aerospace (RTX, LMT, GD, NOC, HII, BA):**
- Usually a table in MD&A with "Funded backlog," "Unfunded backlog," "Total backlog"
- Often broken out by business segment
- 10-K shows current + prior year, 10-Q shows current + prior quarter or year-ago

**SaaS/Software (CRM, NOW, WDAY, DDOG, SNOW):**
- "Remaining Performance Obligations" per ASC 606, typically in Notes
- Often split into "Current RPO" (to be recognized within 12 months) vs "Total RPO"
- Some also report "cRPO" (current RPO) as a key operating metric in MD&A

**Diversified Industrials (HON, GE, MMM, EMR, ITW):**
- "Remaining Performance Obligations" or "Backlog" — varies by company
- May include a maturity schedule (expected within 1 year vs. beyond)
- Sometimes only in Notes, not MD&A

**Construction/Engineering/HVAC (JCI, CARR, TT, OTIS):**
- "Backlog" or "Order backlog" in MD&A
- May be reported by segment

**Telecom/Energy Services (T, VZ, SLB, BKR, HAL):**
- Usually "Remaining Performance Obligations" in Notes
- Energy services often report "Order backlog" in MD&A by business line

**If the company doesn't report backlog:** Some companies only disclose RPO in aggregate without a table, and some don't report it at all. Record `"reported": false` in the profile so future runs skip the search entirely.

## Backlog Sheet Structure

```
Row 1: "{Company} - Backlog" (Title)
Row 2: "Amounts in millions" (Subtitle)
Row 3: "Source: SEC EDGAR 10-Q / 10-K filings (direct extraction)"
Row 4: (empty)
Row 5: Column headers (Q1 2023, Q2 2023, ..., FY 2023, FY 2024, ...)
Row 6+: Backlog line items (e.g., Funded, Unfunded, Total)
```

If the company reports backlog by segment, add segment-level rows with a Total row using SUM formula, same pattern as Revenue Segments.

**Point-in-time vs. flow:** Backlog is a point-in-time figure (like BS), not a flow figure (like IS). Each quarter's backlog comes from that quarter's filing directly. NEVER derive backlog Q4 as FY - Q1 - Q2 - Q3. Instead, Q4 backlog = FY backlog (same date, same snapshot).

**Q4 = FY mapping (CRITICAL):** Since backlog is point-in-time, Q4-end and FY-end are the same date. When building the data dicts, you MUST create Q4 entries that copy FY entries for ALL backlog dicts: total backlog AND every segment-level backlog dict. A common bug is mapping Q4=FY only for the consolidated total but forgetting segment-level backlogs, which leaves Q4 columns blank for segment rows. Apply the mapping universally:
```python
for yr in ['2023','2024','2025']:
    for bkl_dict in [bkl_total, bkl_seg1, bkl_seg2, bkl_seg3]:
        if f'FY_{yr}' in bkl_dict:
            bkl_dict[f'Q4_{yr}'] = bkl_dict[f'FY_{yr}']
```

**FY columns in the Excel output:** Since both FY and Q4 keys now exist in every dict, the rendering loop can look up the period key directly without special-casing FY vs Q4. Keep the rendering logic uniform across total and segment backlogs.
