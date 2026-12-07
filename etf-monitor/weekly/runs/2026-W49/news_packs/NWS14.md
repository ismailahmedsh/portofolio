# Week pack NWS14: Fund flows and positioning (week 2026-W49)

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
| us_large_broad | SPY | -0.16 | -0.28 | -0.81 | -0.71 |  |
| tech_ai_semis | QQQ | -0.78 | -0.52 | -1.41 | -0.47 |  |
| em_broad | EEM | -1.0 | -0.51 | -0.57 | -0.15 |  |
| govt_bonds | IEF | 0.78 | 0.33 | 4.08 | 0.87 |  |
| credit_bonds | LQD | 0.59 | 0.27 | 3.38 | 0.76 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "ICI world equity inflows +$17.6bn combined / +$21.5bn ETFs (week to Nov 18): dip-buying, not shown as record. AAII bearish 45.4% and unofficial F&G 25 (Fear) are mildly contrarian-positive. BofA FMS cash 3.6% unverified. No extreme; 0.", "falsifier": "T2 (Reuters/Bloomberg/FT) in-window confirmation of FMS cash <=4% plus Lipper/EPFR record global equity inflows -> -1; heavy EPFR redemptions with extreme-fear gauges -> +1.", "fact_ids": ["NWS14-W48-E02", "NWS14-W48-E03", "NWS14-W48-S01", "NWS14-W48-S02", "NWS14-W48-S04"], "n_sources": 2}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Domestic equity +$38.2bn combined / +$53.3bn ETFs (ICI, week to Nov 18), not shown as record; ICI releases share one origin. AAII spread -8.3. Oct margin debt -2.1% (background). Nov 24 CFTC E-mini data not yet out. 0.", "falsifier": "Lipper/Reuters record US equity ETF inflows week to Nov 25 plus T2-confirmed FMS cash sell signal -> -1; large SPY/VOO redemptions with extreme fear -> +1.", "fact_ids": ["NWS14-W48-E01", "NWS14-W48-E02", "NWS14-W48-E03", "NWS14-W48-S01", "NWS14-W48-S02", "NWS14-W48-E06"], "n_sources": 2}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "TQQQ $29.8bn vs SQQQ $1.5bn are levels, not flows. Leveraged funds were adding Nasdaq-100 shorts as of Nov 17 (background), against one-sided froth. FMS semis crowding unverified. 0.", "falsifier": "Record TQQQ/SOXL/NVDL creations Nov 21-27 (issuer/T2) plus T2-confirmed FMS semis crowding -> -1.", "fact_ids": ["NWS14-W48-T01", "NWS14-W48-T02", "NWS14-W48-T03"], "n_sources": 2}, {"group": "em_broad", "score": 0, "confidence": "low", "rationale": "Only single-date EEM/IEMG snapshots in window (no flow direction). IIF October -$33.8bn is pre-window background. No EPFR data. 0.", "falsifier": "In-window EPFR/IIF sustained EM equity outflows with EEM/IEMG/VWO redemptions -> -1; return to inflows with dollar reversal -> +1.", "fact_ids": ["NWS14-W48-M01", "NWS14-W48-M02", "NWS14-W48-M03"], "n_sources": 2}, {"group": "govt_bonds", "score": 0, "confidence": "low", "rationale": "Verifier-confirmed Treasury curve: 10Y 4.92%->4.94% in window; IEF price flat (+0.01%). The engine's IEF -5.69% relative move is a VT rebound from the Nov 20 crash-day base. SOFR drifted up 3bp, SRF took $23bn on Nov 27 (month-end), no T2 basis-unwind report. ICI bond outflows steady. 0.", "falsifier": "Nov 24 COT showing a large drop in leveraged 10Y shorts with T2 basis-unwind or SOFR spike reports -> -1; confirmed record IEF/TLT weekly outflow -> contrarian +1.", "fact_ids": ["NWS14-W48-R01", "NWS14-W48-R02", "NWS14-W48-R04", "NWS14-W48-R06", "NWS14-W48-C07", "NWS14-W48-P01", "NWS14-W48-P07"], "n_sources": 4}, {"group": "credit_bonds", "score": 0, "confidence": "low", "rationale": "Verifier-confirmed IG OAS flat 0.98-0.99 and HY ~3.77; LQD +0.30% absolute, so its relative lag is the world-leg effect. ICI taxable bond MF outflows offset by ETF inflows; not capitulative. CCC OAS 14.17% is tail stress (spreads, not flows). 0.", "falsifier": "Lipper/EPFR multi-billion HY/IG redemptions with spreads gapping wider -> contrarian +1; T2 default/downgrade wave spreading from CCC into BB/BBB -> -1.", "fact_ids": ["NWS14-W48-C01", "NWS14-W48-C02", "NWS14-W48-C03", "NWS14-W48-C04", "NWS14-W48-C05", "NWS14-W48-C06", "NWS14-W48-P03"], "n_sources": 3}], "open_threads": ["CFTC TFF positions as of Nov 24 (release Nov 30 vs Dec 4 unresolved): leveraged 10Y/Ultra shorts, E-mini and Nasdaq-100 positioning", "ICI week to Nov 25 (~Dec 2), incl. government-bond split", "Week-on-week share-count diffs for LQD/HYG/JNK/EEM/IEMG/VWO/TQQQ using the Nov 27 snapshots", "BofA Global FMS November 2026: T2 confirmation of cash 3.6%, long-semis crowding 39%, tech OW 12% (still unverified)", "LSEG Lipper / EPFR weekly flows to Nov 25-26 as an independent second flow source", "FINRA mid-November short interest figures (published Nov 24), not retrieved", "IIF November tracker (early Dec) equity/debt split", "Cause of CCC spread widening (defaults, distressed exchanges)", "SOFR/SRF month-end pressure into Dec 1; T2 check for basis-trade unwind"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
