# Week pack EVT09: Deposit-week calendar and market dislocations (week 2026-W49)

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
| us_large_broad | SPY | -0.16 | -0.28 | -0.81 | -0.71 |  |
| tech_ai_semis | QQQ | -0.78 | -0.52 | -1.41 | -0.47 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

Deposit window: the first LSE trading days of next month after the AED arrives; this month's planned order: [{"sleeve": "world", "ticker": "VWRA.L", "units": 3, "price_usd": 180.7, "cost_usd": 543.8, "gap_before_usd": 420.9}]

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "VWRA.L order (3 units, ~US$545) due; no conflict confirmed in Dec 1-4. MAC03 VIX/VIX3M 1.00 at Nov 27 close (Cboe, verified), below 1.05. FTSE GEIS December changes effective Dec 21 (notice verified), MSCI review at Nov 30 close: both outside window. FOMC Dec 8-9, CPI Dec 10, ECB/BoE/BoJ Dec 16-18 outside. Residual risk: UAE private-sector holiday Dec 2-3 and IBKR 1-4 business-day AED SWIFT crediting could push funding to Dec 4 or later.", "falsifier": "Cboe VIX/VIX3M close on Dec 1 > 1.05; AED wire not credited at IBKR by Dec 4; or a Vanguard/LSE notice of a fund or venue event on Dec 1-4.", "fact_ids": ["MAC03:W48:F1", "MAC03:W48:F2", "MAC03:W48:F4", "CAL:W48:F1", "CAL2:W48:F1", "CAL2:W48:F2", "CAL2:W48:F3", "CAL2:W48:F4", "IDX:W48:F1", "IDX:W48:F4", "UAE:W48:F1", "UAE:W48:F4", "ISS:W48:F2", "ISS:W48:F3"], "n_sources": 9}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No S&P 500 order due, so no execution conflict possible. SPY tracked ACWI over the week (IBKR data, T3). Hot October core PCE (3.3%) points to event risk at the Dec 8-9 FOMC and Dec 10 CPI, both after the order week. NYSE Thanksgiving thin trading caused no reported dislocation.", "falsifier": "The order switches to SPXS.L, or an S&P 500 UCITS line shows a confirmed outage or premium/discount dislocation on Dec 1-4.", "fact_ids": ["PX:W48:F1", "CAL:W48:F1", "CAL2:W48:F1", "CAL2:W48:F3", "CAL2:W48:F6", "ISS:W48:F1"], "n_sources": 4}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No Nasdaq-100 order due. NVDA reinstated Huang Nov 23 (press release verified; 8-K on EDGAR); investigation and government inquiries remain open with no T2 coverage. NDX reconstitution (Dec 11) after window.", "falsifier": "Order moves to XNAS.L in December, Nasdaq announces a special rebalance, or T2 reports an SEC/DOJ enforcement step against NVDA.", "fact_ids": ["PX:W48:F1", "NVDA1:W48:F1", "NVDA1:W48:F2", "NVDA1:W48:F3", "NVDA2:W48:F1", "NVDA2:W48:F2"], "n_sources": 3}], "open_threads": ["MAC03 close on Dec 1 (VIX/VIX3M vs 1.05) is the carried -1 trigger for global_equity; re-pull Cboe CSVs Dec 1-2.", "CBUAE/UAEFTS official National Day closure notice still unconfirmed (only T3 press on MOHRE private-sector dates).", "Engine date alignment: Cboe VIX has a Nov 26 row VIX3M lacks; check MAC03 join in v3/data_v3.py.", "T2 coverage of NVDA reinstatement and any SEC/DOJ step.", "No in-window LSE/IBKR outage or UCITS ETF dislocation search result; issuer RNS for Invesco/iShares lines not checked.", "Section 871(m) transition relief expires end-2026 unless extended."]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
