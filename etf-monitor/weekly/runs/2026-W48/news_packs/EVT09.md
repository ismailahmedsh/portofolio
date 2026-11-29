# Week pack EVT09: Deposit-week calendar and market dislocations (week 2026-W48)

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
| us_large_broad | SPY | -0.12 | -0.21 | -0.31 | -0.27 |  |
| tech_ai_semis | QQQ | 1.29 | 0.86 | -2.09 | -0.7 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

Deposit window: the first LSE trading days of next month after the AED arrives; this month's planned order: [{"sleeve": "world", "ticker": "VWRA.L", "units": 3, "price_usd": 180.98, "cost_usd": 544.64, "gap_before_usd": 420.82}]

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Execution score for the VWRA.L order due in early December. Known frictions can be avoided by scheduling: the UAE National Day holiday on Dec 2-3 (send AED by about Nov 27-30), the NYSE Nov 26-27 closure and half day, and payrolls on Dec 4. LSE runs full sessions Dec 1-4 and Fedwire runs normally. In-window stress is confirmed at T1: VIX closed at 35.89 on 11/20 with VIX/VIX3M at 1.16. It describes the state now, not on the order day. Issuer NAVs on 11/20 show no VWRA dislocation.", "falsifier": "Any of these makes it -1: a 2026 UAE bridge day (Dec 1 or Dec 4) or a CBUAE closure that delays funds past Dec 4; an MSCI/FTSE review, LSE or IBKR outage on Dec 1-4; MAC03 still ON with VIX/VIX3M above 1.05 on Dec 1; or a forced delay into the FOMC (Dec 9) / CPI (Dec 10) week.", "fact_ids": ["MAC03:F1", "MAC03:F2", "MAC03:F4", "CAL:F1", "CAL:F2", "CAL:F3", "CAL:F4", "CB:F1", "CB:F2", "R2:F2", "VWRA:F1"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No S&P 500 order is due this month, so EVT09 cannot score below 0 here. The week was severe and the FOMC minutes are hawkish (confirmed at T1), but return direction belongs to the NWS pillars. SPXS.L shows no structural change. Confidence was capped from medium to low because the pillar is unsaturated.", "falsifier": "This month's order switches to the S&P 500 sleeve while MAC03 is ON or slips into the Dec 7-11 FOMC/CPI week, or an Invesco notice on SPXS.L appears.", "fact_ids": ["NVDA:F7", "NVDA:F10", "CB:F5", "CB:F6", "CB:F7", "CHK:F2"], "n_sources": 4}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No Nasdaq-100 order is due this month, so EVT09's execution score is 0. The explorers' -1 is a fundamental call and out of EVT09 scope. Huang was reinstated on 11-23, and the SEC probe is second-hand. The NVIDIA results (revenue $115.8B, Q4 guide $130B) are confirmed at T1.", "falsifier": "The order plan shifts to XNAS.L in December, the Dec 11 NDX announcement brings a special rebalance, or an issuer notice on XNAS.L appears.", "fact_ids": ["NVDA:F2", "NVDA:F3", "NVDA:F4", "NVDA:F10", "NVDA:F11", "NVDA:F12", "CHK:F3"], "n_sources": 4}], "open_threads": ["UAE 2026 National Day circular, any bridge day (Dec 1 or Dec 4), CBUAE/UAEFTS closures and IBKR USD credit timing.", "MSCI November 2026 review effective date (Nov 30?) and FTSE GEIS December review dates.", "MAC03 state Nov 23-Dec 1 after the Huang reinstatement rally; source of the pack's 29.2/1.11 reading.", "Pack group-move table (QQQ +2.37% vs world, 1w) conflicts with Cboe/CNBC and the repo cache (QQQ about -10.5% vs URTH about -8.4%). Check the packs_v3 window.", "VWRA issuer RNS in the window and LSE/IBKR outage status not verified.", "SEC accounting probe at Nvidia is not confirmed at T1 (NWS scope)."]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
