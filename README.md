# Dataset: Global Geopolitical Impact on Financial Markets (2024–2025)

**Prepared by:** SP Jain Global — Investment Analysis Assignment  
**Report Period:** March 2024 – March 2025  
**Last Updated:** April 2025  
**Author:** Student, SP Jain School of Global Management

---

## Overview

This dataset supports the Investment Memo: *"Current Global Geopolitical Impact on Financial Markets."*  
It tracks real-world financial and geopolitical indicators across 8 categories covering equities, commodities, currencies, bonds, defense/energy sectors, geopolitical risk scores, trade flows, and macroeconomic indicators.

---

## File

| File | Description |
|------|-------------|
| `geopolitical_market_dataset.csv` | Main dataset — all indicators |
| `Investment_Report_Geopolitical_Markets.docx` | Full Investment Memo (Word Document) |
| `README.md` | This file |

---

## Dataset Structure

**File:** `geopolitical_market_dataset.csv`

| Column | Type | Description |
|--------|------|-------------|
| `Category` | String | Asset class or theme group |
| `Asset/Index` | String | Name of the instrument or indicator |
| `Region` | String | Geography of primary exposure |
| `Value_Mar2024` | Float | Value as of March 2024 (baseline) |
| `Value_Sep2024` | Float | Value as of September 2024 |
| `Value_Jan2025` | Float | Value as of January 2025 |
| `Value_Mar2025` | Float | Value as of March 2025 (latest) |
| `YTD_Change_Pct` | Float | % change from Jan 2025 to Mar 2025 |
| `Notes` | String | Analyst commentary on key drivers |

---

## Categories

| Category | # Records | Key Instruments |
|----------|-----------|-----------------|
| Equity Index | 12 | S&P 500, DAX, Hang Seng, SENSEX, Nikkei |
| Commodity | 11 | Crude oil, Gold, Copper, Wheat, Lithium |
| Currency | 8 | EUR/USD, USD/JPY, DXY, USD/INR |
| Bond Yield | 6 | US Treasury, Bunds, JGB, India G-Sec |
| Defense Sector | 5 | Rheinmetall, BAE, Lockheed, Saab |
| Energy Sector | 5 | ExxonMobil, Shell, Aramco, Equinor |
| Geopolitical Risk | 6 | GPR Index, VIX, Red Sea, Taiwan Strait |
| Trade & Supply Chain | 4 | Shipping costs, FDI flows, defense spend |
| Macro Indicator | 8 | CPI, PMI, Central bank rates |

---

## Key Geopolitical Themes Captured

1. **Russia-Ukraine Conflict** — Defense stocks, European energy prices, grain supply
2. **US-China Trade War (Tariff 2025)** — Tech sector, supply chain reshoring, CNY pressure
3. **Middle East Tensions** — Red Sea disruption, oil price volatility, shipping cost inflation
4. **Taiwan Strait Escalation** — Semiconductor supply risk, TSMC dependencies
5. **NATO Expansion & EU ReArm** — European defense spending surge (ReArm Europe initiative)
6. **OPEC+ Dynamics** — Oil supply management vs. demand slowdown
7. **Global De-dollarization** — Central bank gold buying, BRICS currency discussions

---

## Data Sources & Methodology

> **Note:** This dataset is assembled for academic analysis purposes. Values are drawn from publicly available financial data sources as of the report date.

- Equity & Commodity prices: Bloomberg Terminal (reference), Yahoo Finance, Investing.com
- Geopolitical Risk Index (GPR): Caldara & Iacoviello GPR Index (Federal Reserve)
- Macro Indicators: IMF World Economic Outlook, Central Bank publications
- Trade & Supply Chain: Drewry Shipping Index, UNCTAD FDI Monitor
- Defense Sector: Company filings, NATO statistics

---

## How to Use This Dataset

### Quick Analysis (Excel / Google Sheets)
1. Open `geopolitical_market_dataset.csv`
2. Filter by `Category` to analyze a specific asset class
3. Use `YTD_Change_Pct` for a quick performance ranking
4. Cross-reference `Notes` column for qualitative context

### Python Analysis
```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv('geopolitical_market_dataset.csv')

# Filter defense stocks
defense = df[df['Category'] == 'Defense Sector']
print(defense[['Asset/Index', 'YTD_Change_Pct']].sort_values('YTD_Change_Pct', ascending=False))

# Correlation: Gold vs VIX
risk = df[df['Category'].isin(['Commodity', 'Geopolitical Risk'])]
```

---

## Key Findings Summary

| Theme | Signal | Direction |
|-------|--------|-----------|
| European Defense Stocks | Rheinmetall +42%, Saab +53% YTD | OVERWEIGHT |
| Gold | +14.8% YTD, all-time highs | BULLISH |
| Japanese Yen | BOJ normalization path | STRENGTHENING |
| Chinese Equities | Hang Seng +16.8% YTD | CAUTIOUS POSITIVE |
| Oil (Brent) | -3.9% YTD despite conflicts | NEUTRAL |
| US Tech (NASDAQ) | -8.8% YTD | UNDERWEIGHT near-term |
| Shipping Costs | Elevated on Red Sea rerouting | INFLATIONARY |

---

## Disclaimer

This dataset and the accompanying report are prepared solely for academic purposes as part of an SP Jain Global MBA assignment. Nothing herein constitutes financial advice or an offer to buy/sell securities. All forward-looking projections are the author's own analytical views.

---

*SP Jain School of Global Management | Finance & Investment Analysis | 2025*
