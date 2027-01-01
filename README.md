# Repo-Funding-Spread-Monitor
Money-market analytics built in Python (pandas, NumPy, Matplotlib) that uses daily funding and policy rate data from the Federal Reserve Bank of St. Louis (FRED) and the Bank of Canada Valet API to monitor short-term cash scarcity, collateral specials, and quarter-end dealer balance-sheet constraints across Canada and the US.

![Repo-Funding-Spread-Monitor](Repo_&_Overnight_Funding_Spread_Monitor.png)
# Key Market Insights (2023–2026)

1. Quarter-End Balance-Sheet Window Dressing:
- Across 2023–2026, the US secured-to-unsecured funding spread (SOFR − EFFR) averaged just +0.45 bps on normal trading days, but jumped nearly 15x to +7.57 bps on quarter-end dates as dealers curtailed repo intermediation to manage regulatory leverage ratios.

2. Central Bank Shift:
- Throughout 2023, while the Federal Reserve's Overnight Reverse Repo (ON RRP) facility held $1.5T–$2.2T of excess cash, SOFR − EFFR remained compressed slightly below zero (-2 bps to 0 bps).
- As Treasury bill issuance and Quantitative Tightening drained ON RRP toward $0B in 2025–2026, funding shocks hit bank reserves directly, triggering sharp calendar-turn spikes (+23 to +36 bps) and lifting baseline spreads structurally above policy target rates in both the US (SOFR) and Canada (CORRA).

3. Methodology & Data
- US Money-Market (FRED Direct CSV):
- SOFR: Secured Overnight Financing Rate
- DFF: Effective Federal Funds Rate (EFFR)
- DTB4WK: 4-Week US Treasury Bill Secondary Market Rate (collateral scarcity / "specials" proxy)
- RRPONTSYD: Federal Reserve Overnight Reverse Repo Facility Volume ($ Billions)

- Canadian Money-Market Plumbing (Bank of Canada Valet API):
- AVG.INTWO: Canadian Overnight Repo Rate Average (CORRA)
- V39079: Bank of Canada Target for the Overnight Rate
  
- Other:
- Holiday calendar alignment across US and Canadian markets (dropna)
- Basis-point spread (SOFR − EFFR, SOFR − 4W T-Bill, CORRA − BoC Target)
- 30-day rolling Z-scores
- Automated quarter-end tagging (pd.tseries.offsets.BQuarterEnd)

# How to Run
pip install pandas numpy matplotlib
jupyter notebook repo_funding_spread_monitor.ipynb

No API keys or local CSV files are required. The notebook gets the latest series directly.
