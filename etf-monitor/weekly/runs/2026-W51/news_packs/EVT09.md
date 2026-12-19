# Week pack EVT09: Deposit-week calendar and market dislocations (week 2026-W51)

## Scope (pillars v3)
The agent lists the deposit-week events: FOMC, US CPI and payrolls, ECB, BoE and BoJ meetings, index rebalance days, option expiries, ex-dates of held distributing lines, and US, UK and UAE holidays. It adds any ETF dislocation, exchange outage, or bitcoin ETP gap after a large weekend move.
It recommends the order day and session (LSE 14:30-16:15 London; US 10:00-15:30 New York), given MAC03's state. It may delay an order by at most 1 week, and every delay is logged in REC05. It never skips a deposit or triggers a sale.
Per-group execution score on the -2..+2 scale, limited to -1 or 0: -1 when the group due an order this month has a conflict in its order window, otherwise 0. It is logged in news_log.csv but kept out of N and out of REC08's primary test, because it forecasts order-day friction, not 1-3 month returns. It is tested against realised entry cost in REC05.

Sources: Web search; central-bank, index-provider and exchange calendars; MAC03 readings.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
global_equity, us_large_broad, tech_ai_semis

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| global_equity | VT | 0.0 | 0.0 | 0.0 | 0.0 |  |
| us_large_broad | SPY | 1.49 | 2.62 | 0.9 | 0.79 | YES |
| tech_ai_semis | QQQ | 4.07 | 2.74 | 6.47 | 2.17 | YES |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

Deposit window: the first LSE trading days of next month after the AED arrives; this month's planned order: [{"sleeve": "world", "ticker": "VWRA.L", "units": 3, "price_usd": 180.86, "cost_usd": 544.28, "gap_before_usd": 420.86}]

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.71% (3m +1.01); Baa-10y 1.65 (ON); MAC03 VIX 17.8, VIX/VIX3M 0.87 (off); MAC04 10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 83.3 USD, 3m -36.3% (ON); MAC08 NFCI -0.43 (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +4.2% (off); MAC10 5 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Execution score for the VWRA.L December order. Verified Cboe closes give VIX/VIX3M of 0.918 (Dec 1), 0.899 (Dec 2), 0.909 (Dec 3), 0.961 (Dec 4): all below the 1.05 trigger and the engine's 1.00 flag (lead's Dec 1-2 VIX quotes were wrong but the conclusion holds). VWRA RNS in window were NAV-only. FOMC Dec 9 / CPI Dec 10 / ECB-BoE Dec 17 / BoJ Dec 18 fall after the order window. Residual risk is AED funding timing. Verifier: confidence capped low (pillar unsaturated).", "falsifier": "AED deposit not credited at IBKR by Dec 4 so the order slips into Dec 7-11 (FOMC Dec 9, CPI Dec 10) -> -1; or an LSE/IBKR outage or Vanguard notice dated Dec 1-4; or VIX/VIX3M above 1.05 on a delayed order day.", "fact_ids": ["EVT09:W49:R1:MAC:F1", "EVT09:W49:R1:MAC:F2", "EVT09:W49:R1:MAC:F3", "EVT09:W49:R1:MAC:F4", "EVT09:W49:R1:MAC:F5", "EVT09:W49:R1:MAC:F6", "EVT09:W49:R1:MAC:F7", "EVT09:W49:R1:CAL:F5", "EVT09:W49:R1:CAL:F7", "EVT09:W49:R1:CAL:F8", "EVT09:W49:R1:CAL:F9", "EVT09:W49:R1:ISS:F1"], "n_sources": 6}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No S&P 500 order due this month, so no order-window conflict. Verified BLS: payrolls -6k with -78k revisions, making the Dec 9 FOMC (SEP) and Dec 10 CPI two-sided risks for later orders. IRS Notice 2026-61 (verified) removes the end-2026 871(m) cliff for synthetic S&P UCITS lines; no in-window withholding or estate-tax change. Verifier: confidence capped low (pillar unsaturated).", "falsifier": "December order switches to SPXS.L or CSPX.L, an S&P 500 UCITS line shows a confirmed outage or premium/discount dislocation in its order window, or S&P DJI announces an off-cycle rebalance inside the window.", "fact_ids": ["EVT09:W49:R1:CAL:F1", "EVT09:W49:R1:CAL:F3", "EVT09:W49:R1:CAL:F5", "EVT09:W49:R1:CAL:F6", "EVT09:W49:R1:TAX:F1", "EVT09:W49:R1:TAX:F4"], "n_sources": 4}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No Nasdaq-100 order due, so no execution conflict; EVT09 scores are execution-only (-1..0). NVDA adverse news (verified NT 10-Q, ICFR non-reliance, export-control review) is carried as a line severity, not a group score. CNDX RNS routine. NDX reconstitution (~Dec 11/21) outside window, unverified. Verifier: confidence capped low (pillar unsaturated).", "falsifier": "Order moves to XNAS.L in December, Nasdaq announces a special NDX rebalance inside the window, or a T2-confirmed SEC/DOJ/BIS action against NVDA reprices the tech sleeve in an order window.", "fact_ids": ["EVT09:W49:R1:NVDA:F1", "EVT09:W49:R1:NVDA:F2", "EVT09:W49:R1:NVDA:F3", "EVT09:W49:R1:NVDA:F4", "EVT09:W49:R1:ISS:F2", "EVT09:W49:R1:TAX:F3"], "n_sources": 4}], "open_threads": ["AED funding and VWRA.L fill status Dec 1-4 (UAE National Day 2-3 Dec; fill needs owner's IBKR records). Slip into Dec 7-11 = FOMC/CPI conflict, possible -1 global_equity.", "NVDA: 10-Q due within the 12b-25 extension (~Dec 9); T2 coverage; any SEC/DOJ/BIS step; identity and size of the Form 144 filed Dec 7.", "Fed testimony selloff (~Dec 2-3) and Dec 9 hike pricing unverified; no testimony on the Fed's official list.", "Venue and issuer checks for SPXS.L, EQQU.L, XNAS.L, CSPX.L, FWRA.L, LSE/IBKR outages and UCITS premium/discount unverified.", "Index calendar (NDX reconstitution ~Dec 11/21, S&P rebalance, Dec 18 quad witching, FTSE GEIS Dec 21) unverified; low priority.", "Engine fix (not news): align ^VIX and ^VIX3M by date in v3/engine_v3.py line 174 and set flag to the plan's 1.05.", "871(m): watch Federal Register for the applicability-date amendment; next review late 2028."]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
