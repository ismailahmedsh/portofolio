# Week pack NWS14: Fund flows and positioning (week 2026-W48)

## Scope (pillars v3)
Explorer rounds on ETF and mutual-fund flows by group (ICI, issuer and exchange flow reports), CFTC positioning, fund-manager and AAII surveys, margin debt, short interest, spot bitcoin ETF flows, and the assets and launches of leveraged, single-stock and other information-only ETFs, read here as a gauge of froth. The sign rule is pre-registered as contrarian at extremes. A group gets -1 or -2 only when a cited series is at a historical extreme (top 5% for inflows, bullishness or crowding), and +1 for capitulation outflows; otherwise it scores 0.
Two parts:
- agent part: web search, verified, runs now;
- code part: group share-count flows from the REC02 snapshot store, which does not exist yet. Until it has 52 weekly snapshots, NWS14 scores from the agent part only and is logged with the flag partial.

Sources: Web search: ICI, CFTC Commitments of Traders, AAII, FINRA margin statistics, issuer flow pages (verified). Code: yfinance and iShares shares outstanding through the REC02 snapshot store (not yet created).

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
global_equity, us_large_broad, tech_ai_semis, em_broad, govt_bonds, credit_bonds

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| global_equity | VT | 0.0 | 0.0 | 0.0 | 0.0 |  |
| us_large_broad | SPY | -0.12 | -0.21 | -0.31 | -0.27 |  |
| tech_ai_semis | QQQ | 1.29 | 0.86 | -2.09 | -0.7 |  |
| em_broad | EEM | 2.21 | 1.14 | -1.05 | -0.27 |  |
| govt_bonds | IEF | -5.69 | -2.55 | 3.04 | 0.68 | YES |
| credit_bonds | LQD | -5.4 | -2.57 | 2.92 | 0.7 | YES |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "govt_bonds", "score": 0, "confidence": "low", "rationale": "ICI flows to Nov 11 (released in window) show bond ETF inflows offsetting mutual fund outflows: mixed, modestly positive, no extreme. CFTC as of Nov 17 shows 10Y/Ultra basis-trade positions growing (verified on page), but NY Fed SOFR/SRF data show orderly repo with no funding stress, which argues against forced deleveraging. IEF -4.5% week is a price move without a flow cause.", "falsifier": "In-window T1+T2 evidence of capitulative bond fund/ETF outflows (+1), or T2 reports of forced basis-trade unwind / repo squeeze (-1).", "fact_ids": ["bond:F1", "bond:F2", "bond:F3", "bond:F4", "bond:F5", "repo:F1", "repo:F2"], "n_sources": 3}, {"group": "credit_bonds", "score": 0, "confidence": "low", "rationale": "Only aggregate taxable bond flows to Nov 11 from one source family (ICI, verifier got HTTP 403). No LQD/HYG data. Fewer than 2 valid dated sources: 0, low.", "falsifier": "Confirmed multi-billion LQD/HYG/VCIT redemptions Nov 14-20 with HY spread widening from issuer plus T2 (+1 if capitulative).", "fact_ids": ["bond:F1", "bond:F2", "bond:F3"], "n_sources": 1}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "AAII bears 42.2% on Nov 18, down from 51.4%: above average, not extreme (AAII unconfirmed by verifier, HTTP 403). CFTC ES as of Nov 17 (confirmed) shows leveraged-fund short covering and big asset-manager net long, not capitulation. FINRA Oct margin debt -2.1% m/m (confirmed), below June peak: no froth. Confidence capped at low because the pillar is unsaturated.", "falsifier": "Record SPY/VOO/IVV outflows with extreme-fear sentiment from 2 dated sources (+1), or record inflows / bullish extreme (-1).", "fact_ids": ["eq:F1", "eq:F2", "eq:F4", "tech:F1", "tech:F2"], "n_sources": 3}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window VT/ACWI, EPFR or BofA FMS data obtained. Only US-centric gauges, which are not extreme. No basis to leave default.", "falsifier": "BofA Nov FMS cash >=6% (+1) or <4% sell signal (-1) with independent T2 confirmation.", "fact_ids": ["eq:F1", "eq:F4"], "n_sources": 2}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Leverage gauges cooled: FINRA Oct margin debt down m/m (confirmed), NQ leveraged funds swung to ~10.9k net short as of Nov 17 (confirmed on CFTC page), consistent with hedging into Nvidia earnings. TQQQ $23.7bn net assets (confirmed) is a snapshot only, so no record test.", "falsifier": "Issuer or T2 data showing TQQQ/SOXL/NVDL assets or inflows at records in window, or FMS naming long Mag 7/AI most crowded at an extreme with T2 confirmation (-1).", "fact_ids": ["tech:F1", "tech:F2", "tech:F4", "tech:F5", "tech:F6"], "n_sources": 3}, {"group": "em_broad", "score": 0, "confidence": "low", "rationale": "No in-window EM flow data. IIF October outflows are background, and the IEMG/EEM share counts are single snapshots with no change. Fewer than 2 valid dated sources: 0, low.", "falsifier": "EPFR or ETF data for the week to Nov 19 showing top-5% EM inflow (-1) or capitulative outflow (+1), from 2 independent dated sources.", "fact_ids": ["em:NWS14-EMF-01", "em:F1", "em:F2"], "n_sources": 1}], "open_threads": ["BofA November 2026 Global FMS (cash, crowded trade) not covered.", "EM equity flows week to Nov 19 (EPFR, IEMG/EEM/VWO creations) not obtained.", "SPY/VOO/IVV and VT/ACWI weekly flows, LSEG Lipper week to Nov 19 not obtained.", "Leveraged/single-stock ETF froth around Nvidia earnings (TQQQ/SOXL/NVDL history) unresolved.", "Single-ticker bond ETF flows (TLT/IEF/LQD/HYG) and T2 press on basis trade not obtained.", "Second sentiment gauge (CNN F&G, II, NAAIM) not obtained.", "ICI week ended Nov 18 and mid-Nov short interest publish ~Nov 24-25: W48 background only.", "ICI and AAII pages returned HTTP 403 to the verifier; their quotes remain unconfirmed.", "IIF October EM outflow figure is summarizer-sourced and unchecked."]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
