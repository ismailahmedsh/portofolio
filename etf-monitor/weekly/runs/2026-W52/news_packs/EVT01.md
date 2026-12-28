# Week pack EVT01: Fund corporate actions (week 2026-W52)

## Scope (pillars v3)
The agent scans held lines, shortlisted lines and same-index substitutes, in every wrapper, for:
- closure, merger, liquidation or trust termination;
- share-class conversion, delisting, ISIN or ticker change, share split;
- loss of the USD or primary-exchange line;
- a fund converting into a leveraged or single-stock product.
For US funds this includes SEC 497 supplements and N-14, N-8F and 8-K filings; for ETPs, issuer redemption notices.
Output 1, line severity: 0 none, 1 watch, 2 review (confirmed notice), 3 act. Two dated, cited sources are required, and a primary source for severity 2 or more. Penalty-only in the line view (50/40/25/0). Severity 2 or more blocks deposits at once and feeds S1.
Output 2, group score from -2 to +2, in news_log.csv. It comes from the severity of the group's held line, or its CST10-chosen line if none is held, through the map 0/1/2/3 to 0/-1/-2/-2. A group with an eligible substitute ready under DUR06 is scored one step less negative. A confirmed favourable action, such as a merger into a cheaper same-index line, scores +1.

Sources: Web search. Primary sources: issuer notices, investegate.co.uk RNS (daily NAV notices filtered out), SEC EDGAR 497, N-14, N-8F and 8-K filings, and ETP issuer notices.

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

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.82); Baa-10y 1.58 (off); MAC03 VIX 14.8, VIX/VIX3M 0.79 (off); MAC04 10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 93.0 USD, 3m -19.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -5.8% from high (-5.8% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +2.5% (off); MAC10 3 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No corporate action, prospectus supplement or merger for VWRA or VT in window (VWRA RNS feed: NAV notice only on 21 Dec, verified; VT latest 497 is August). The exact 0.0 weekly VT reading is a price-only artifact: VT went ex-div $1.1642 (~0.79%) on 18 Dec and the pipeline cache lacks that dividend. US moves vs world are therefore overstated. Irish Finance Act text remains unconfirmed.", "falsifier": "A fee, structure, index or listing change for VWRA, FWRA, VT or ACWI dated in window; final Irish Finance (No. 2) Act text changing exit tax or withholding for non-residents; withdrawal of VWRA USD line.", "fact_ids": ["W-F1", "W-F2", "M-F11", "M-F12", "T-F1", "T-F2", "EVT01-bench:F1"], "n_sources": 5}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "S&P 500 relative +2.01% is a market relief rally (CNBC S&P +3.3% week, verified; three-day rebound led by semis; quad witching 18 Dec), plus a world-proxy artifact. Not a fund-level event. SPY ex-div ~0.3% is routine. No SPYM filings and no NVDA 8-K in window (EDGAR verified). Forward drivers mixed: ~83% Jan hike odds (verified).", "falsifier": "Second independent in-window source showing sustained US-specific earnings upgrades or flows (bullish); adverse NVDA 8-K 4.02, Nasdaq notice, BIS penalty or indictment, or adverse notice on a held S&P 500 UCITS line (bearish).", "fact_ids": ["N-F1", "S-F1", "S-F2", "M-F5", "M-F8", "M-F9", "M-F13", "T-F3"], "n_sources": 5}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Nasdaq-100 relative +4.37% is a semis rebound (SOX +15% in two days) from NVDA's year low, partly offset by Micron -6%. Senate passed AI OVERWATCH, Chip Security and MATCH Acts on 20 Dec (T1 Senate and T2 CNBC, both verified). That is a real headwind, but House passage and binding effect are pending, so it is not yet a concrete material event for -1. No new NVDA filing or BIS notice in window.", "falsifier": "Quick House passage or enactment of the chip bills, a BIS or Taiwan penalty, or Megaspeed indictments confirmed T1+T2 (toward -1); verified XNAS delisting or merger notice; T1-confirmed re-acceleration of AI capex or earnings (bullish).", "fact_ids": ["N-F1", "N-F2", "M-F3", "M-F4", "M-F7", "M-F10", "M-F14", "B-F3"], "n_sources": 4}], "open_threads": ["XNAS: Xtrackers share-class delisting list, 1 Dec RNS and 16 Dec EGM results", "NVDA: Megaspeed indictments, BIS or Taiwan penalty, Senate Banking hearing date, House action on chip bills", "NVDA weight after 21 Dec Nasdaq-100 reconstitution", "Pipeline fix: add VT 18 Dec dividend to v3_divs_usd cache; fill VWRA.L 18 Dec close; recompute world-relative moves", "Irish Finance (No. 2) Act 2026: signature and final text", "SPXS swap counterparties from T1 Invesco annual report", "FWRA notice text; ACWD/IE0003XN6812 mapping correction", "QQQ December ex-date (likely 21 Dec, in window)", "UCITS RNS for CSPX, VUAA, SPY5, HSPD, XSPU; 497/N-14/8-K for VOO, IVV, SPY by registrant CIK", "FTSE GEIS December review; S&P 500 quarterly rebalance (routine)"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
