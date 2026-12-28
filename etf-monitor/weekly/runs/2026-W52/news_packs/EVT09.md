# Week pack EVT09: Deposit-week calendar and market dislocations (week 2026-W52)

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
| us_large_broad | SPY | -0.04 | -0.07 | 1.5 | 1.18 |  |
| tech_ai_semis | QQQ | -1.2 | -0.74 | 4.28 | 1.32 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

Deposit window: the first LSE trading days of next month after the AED arrives; this month's planned order: [{"sleeve": "world", "ticker": "VWRA.L", "units": 3, "price_usd": 183.32, "cost_usd": 551.66, "gap_before_usd": 310.13}]

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.82); Baa-10y 1.58 (off); MAC03 VIX 14.8, VIX/VIX3M 0.79 (off); MAC04 10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 93.0 USD, 3m -19.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -5.8% from high (-5.8% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +2.5% (off); MAC10 3 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Execution score for the January VWRA.L order (3 units), the only sleeve due. The T1 calendar is confirmed: LSE shut 25 Dec, 28 Dec and 1 Jan with half days 24 and 31 Dec; the UAE is off Fri 1 Jan; payrolls 8 Jan, CPI 13 Jan, BoJ 21-22 Jan, FOMC 26-27 Jan, ECB and BoE 4 Feb. A 4-7 Jan London-afternoon order has no scheduled conflict. Cboe VIX/VIX3M was 0.857 on 18 Dec (verifier-confirmed), far below the 1.05 trigger. Investegate shows unbroken VWRA NAV RNS through 21 Dec with no dealing notice (verifier-confirmed). Confidence is capped low because the pillar is unsaturated.", "falsifier": "AED crediting at IBKR slipping past about 7 Jan (pushing the order into the 8 Jan payrolls or 13 Jan CPI window); VIX/VIX3M above 1.05 on the order day; an LSE or IBKR outage; or a Vanguard dealing or suspension notice for VWRA.L. Any of these would move the score to -1.", "fact_ids": ["CAL:F1", "CAL:F2", "CAL:F3", "CAL:F4", "CAL:F5", "CAL:F6", "CAL:F7", "CAL:F8", "CAL:F9", "CAL:F10", "CAL:F11", "EVT09:W51b:R2:CUT:F1", "EVT09:W51b:R2:CUT:F2", "EVT09:W51b:R2:RNS:F1", "EVT09:W51b:R2:RNS:F2", "EVT09:W51b:R1:DIST:F1", "TAX:F7", "TAX:F8"], "n_sources": 13}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No S&P 500 order is due, so there is no execution conflict. The 17-18 Dec surge was positioning: oversold short-covering, slowing tax-loss selling and a record quad witching (about $7.6-8.3T), against a 4.99% 10-year yield and expected 2027 hikes. It is pre-window background. The S&P 500 rebalance effective 21 Dec is T1-confirmed and routine. No IRS or Federal Register change to NRA withholding, the estate tax or 871(m) was found; Notice 2026-61 is favourable.", "falsifier": "An outage, an issuer or swap-counterparty notice on SPXS.L or CSPX.L, or a Treasury, IRS or Federal Register change to the 30% NRA dividend withholding or the US$60k estate exemption. Any of these would move the score to -1.", "fact_ids": ["SURGE:F1", "SURGE:F2", "SURGE:F6", "SURGE:F7", "SURGE:F8", "SURGE:F10", "EVT09:W51b:R1:SPX:F1", "EVT09:W51b:R1:SPX:F2", "EVT09:W51b:R1:SPX:F3", "EVT09:W51b:R1:SPX:F4", "EVT09:W51b:R1:DIST:F2", "TAX:F2", "TAX:F4", "TAX:F5", "TAX:F6"], "n_sources": 9}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No Nasdaq-100 order is due. EDGAR shows no NVIDIA 8-K since 9 Dec and no charge, penalty or self-report. Singapore opened a statutory Megaspeed inspection on 20 Dec (NBC, T2, verifier-confirmed). NBC's report that Commerce blacklisted another affiliate on 18 Dec is not yet in the Federal Register: no BIS Entity List rule appeared 10-21 Dec (T1, verifier-confirmed). Regulatory headline risk is live but there is no T1 adverse event. The NDX reconstitution is mechanical; the T1 Nasdaq release was not re-fetched.", "falsifier": "An NVIDIA 8-K, or a T1 BIS, DOJ or SEC action naming NVIDIA (including a Federal Register Entity List rule tied to Megaspeed that implicates Nvidia supply); a disclosed material fine; or an XNAS.L tracking or premium/discount dislocation after the reconstitution. Any of these would move the score to -1.", "fact_ids": ["NVDA:F1", "NVDA:F2", "NVDA:F3", "NVDA:F4", "EVT09:W51b:R2:BIS:F1", "EVT09:W51b:R2:BIS:F2", "EVT09:W51b:R2:BIS:F5", "EVT09:W51b:R2:BIS:F6", "SURGE:F5", "SURGE:F6", "SURGE:F9", "EVT09:W51b:R1:DIST:F3"], "n_sources": 8}], "open_threads": ["IBKR deposit crediting and UAE bank year-end cut-offs for AED wires, 28 Dec-7 Jan (could move global_equity to -1); the IBKR page returned 403.", "NVDA: whether the NBC-reported 18 Dec Megaspeed-affiliate Entity List addition appears in the Federal Register; any 8-K, self-disclosure, or DOJ/SEC action.", "LSE/IBKR outages and issuer notices for SPXS.L, XNAS.L, FWRA.L and CSPX.L. VWRA.L was checked via Investegate, which may filter some announcement types.", "Low priority: re-fetch the Nasdaq-100 reconstitution T1 release; the 21 Dec Cboe close; the rest of the 21 Dec Federal Register public-inspection list."]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
