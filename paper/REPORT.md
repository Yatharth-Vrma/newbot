# Paper trading report: 2026-12-09

Fake money, real NSE prices. Nifty 50 column = what the same capital would be worth in a Nifty index fund since 2026-10-27.

| Bot | Start capital | Equity now | Return | Nifty 50 same period |
|---|---|---|---|---|
| swing | ₹100,000 | ₹90,355 | -9.65% | +14.00% |
| momentum | ₹500,000 | ₹509,108 | +1.82% | +14.00% |
| intraday | ₹100,000 | ₹102,674 | +2.67% | +14.00% |
| etf (Rs 3,000/month SIP) | invested ₹9,000 | ₹8,882 | -1.31% | same SIP in NIFTYBEES: ₹9,792 (+8.80%) |

## Today

**swing**: killed
- SELL TCS x3 (AMO limit 2640.4)
- SELL BHARTIARTL x4 (AMO limit 2013.45)
- SELL AXISBANK x6 (AMO limit 1412.7)

**momentum**: ok
- regime: invest 100%: bull: index > 200-DMA, breadth 53%
- holding 20: ACUTAAS, AEGISLOG, AETHER, ANANDRATHI, ATHERENERG, CPPLUS, CUPID, DIVISLAB, GLAND, HFCL, LAURUSLABS, LENSKART, PVRINOX, SAILIFE, SANSERA, SONACOMS, STLTECH, SYRMA, WELCORP, WELSPUNLIV

**intraday**: ok
- mode: ACTIVE (learning period (19/40 trades))
- day P&L ₹0

**etf**: ok
- pick: LIQUIDBEES | scores (blended 3/6/12-month return): 
- holding: 8 x LIQUIDBEES

Files: `paper/history.csv`, `paper/swing/journal_paper.csv`, `paper/momentum/state.json`, `paper/intraday/journal.csv`.
