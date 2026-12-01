## Customers served
- Per row: Use the provider's reported value. If it's missing, estimate it as customers affected / % out, treating <5% as 5%. 
- Town-level providers (NY only): Use the provider's county baseline, or else the sum of the towns reported at that timestamp.
- Per county: SAIDI and SAIFI do this differently:
  - SAIFI: Max per provider, then summed across providers (see process.py).
  - SAIDI: The largest single row in the county, not summed across providers (see metrics.py).
  - No reports that day: SAIFI uses the stored historical value, or -1 if there isn't one, which makes SAIFI NaN.

## Customers affected
Providers report how many customers are out at each timestamp. In our data pipeline, we use the following rules in the calculation:
- SAIDI: sum(customers out in every row) × 0.25 h, assuming 15-minute intervals (see metrics.py)
- SAIFI: Rows are grouped into events, and a gap of more than 59 minutes starts a new event. Each event gets three estimates, which are summed over the day. 

Estimate | Calculation
-- | --
Lower | Peak customers out
Upper | Sum of the increases, starting from 0
Middle (the dashboard's SAIFI) | (lower + upper) / 2

For example, with 100, 150, 120, 140 out of 1,000 served, lower = 150, upper = 100 + 50 + 20 = 170, and middle = 160. SAIFI is 0.16 and SAIDI is 510 × 0.25 / 1000 = 0.1275.