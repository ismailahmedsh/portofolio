# Week pack NWS03: US equities and earnings (week 2026-W48)

## Scope (pillars v3)
Explorer rounds on the US earnings season (beat rate, guidance and estimate revisions), margins, buybacks, breadth, small and mid caps, value against growth, and US regulation affecting profits. Trade and fiscal policy belongs to NWS17. Scores us_large_broad (the S&P 500 group), us_small_mid_value, us_factor_dividend and consumer from -2 to +2 against the world. It also scores the S&P 500 options-income group against its underlying. Each earnings fact must cite the company release, an SEC 10-Q or 8-K, or a tier-2 report of it.

Sources: Web search. Primary sources: SEC EDGAR filings and company releases, S&P DJI. Tier 2: Reuters, Bloomberg, WSJ.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
us_large_broad, us_small_mid_value, us_factor_dividend, global_equity

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| us_large_broad | SPY | -0.12 | -0.21 | -0.31 | -0.27 |  |
| us_small_mid_value | IJR | -0.17 | -0.11 | 1.92 | 0.61 |  |
| us_factor_dividend | SCHD | -0.6 | -0.29 | 2.83 | 0.67 |  |
| global_equity | VT | 0.0 | 0.0 | 0.0 | 0.0 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Fundamentals firm (verified FactSet Nov 20: 84% EPS beat rate, Q3 growth 32.9%, CY27 16.4% and rising; forward P/E de-rated to 17.1; Nvidia beat with $130bn Q4 guide, verified on EDGAR). Offsets: smallest aggregate surprise since Q4 2022, Mag 7 miss, NDX bear market, net equity issuance (verified, Acadian 3.1% of cap), unresolved Nvidia governance, December hike fully priced (verified). Net neutral vs world (~65-70% overlap). Confidence capped low: pillar unsaturated.", "falsifier": "-1 if FactSet/LSEG show Q4 or CY27 EPS cut in December or an SEC probe into Nvidia is confirmed in an 8-K/10-Q; +1 if forward EPS keeps rising with VIX <22 and the Nov 23 rebound holds.", "fact_ids": ["E4.F1", "E4.F3", "E4.F4", "E4.F5", "E4.F6", "E4.F7", "E4.F9", "E4.F11", "E1.F1", "E1.F3", "E1.F4", "E3.F1", "E5.F3", "E5.F6"], "n_sources": 7}, {"group": "us_small_mid_value", "score": 0, "confidence": "low", "rationale": "Forward policy-rate channel firmed in window: 100% December-hike pricing (CNBC, verified), Waller floated 50bp (verified), Cook skeptical one hike is enough (Fed T1, verified), Jefferson says stronger reaction warranted if expectations unanchor (Fed T1, verified); real yields ~2.9% (verified). Weighs on floating-rate small-cap balance sheets over 1-3 months. Not based on the weekly price move (nominal yields fell ~25bp). No small-cap revision data; equal-weight has outperformed. [Cross-pillar synthesis W47: set to 0 as a duplicate event; see verifier_changes.]", "falsifier": "Dec 8-9 FOMC delivers 25bp framed as last hike, real yields fall below 2.6%, or S&P 600/Russell 2000 Q4/CY27 revisions hold or rise -> 0.", "fact_ids": ["E3.F1", "E3.F2", "E3.F3", "E3.F4", "E3.F5", "E3.F9", "E3.F7"], "n_sources": 3}, {"group": "us_factor_dividend", "score": 0, "confidence": "low", "rationale": "SCHD's W47 loss explained by energy weighting (energy worst sector Nov 18, verified) plus broad risk-off. No dividend-specific change. Home Depot modest beat but ~2% adj EPS growth guide and CEO transition (T1, verified); Lowe's raised comps outlook, trimmed margin. Higher real yields (headwind) vs defensive rotation (tailwind) roughly cancel.", "falsifier": "Negative: oil keeps falling or holdings cut dividends, or sharp tech rebound reverses defensive rotation. Positive: sustained growth-to-value rotation with stable oil.", "fact_ids": ["E3.F5", "E3.F6", "E3.F7", "E2.F1", "E2.F2", "E2.F3", "E2.F5"], "n_sources": 4}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Yardstick, neutral by construction. US AI/Nvidia shock passes through to VWRA at diluted weight; US revisions still positive (verified FactSet) while prices de-rate. No in-window evidence of ex-US earnings deteriorating differently. Confidence capped low: pillar unsaturated.", "falsifier": "Not applicable as relative score; for absolute sizing watch HY spreads widening sharply or ex-US EPS revisions turning negative.", "fact_ids": ["E4.F4", "E4.F5", "E4.F9", "E4.F12", "E4.F13", "E1.F13"], "n_sources": 3}], "open_threads": ["Dec 8-9 FOMC 25bp vs 50bp and dots: key driver of small-cap -1; owned by macro pillar, cross-check there.", "Nvidia SEC accounting probe: T1 confirmation (8-K or delayed Q3 FY27 10-Q legal proceedings) and scope; FT source unfetchable by verifier.", "Durability of Nov 23 Huang reinstatement and +30% rebound while independent investigation and CCO search continue.", "Nasdaq-100 / S&P DJI index-inclusion decisions for ANT (fast-entry date, weight, float treatment of Class N).", "Small-cap (S&P 600/Russell 2000) Q4/CY27 EPS revisions and floating-rate debt exposure.", "Second independent source on S&P 500 forward EPS (LSEG I/B/E/S) and S&P DJI Q3 buybacks.", "Tariff-refund one-off margin boost for retailers fading in 2027 comps (NWS17/consumer).", "SCHD holdings-level drivers (energy names, dividend cuts) and value-vs-growth rotation after Nov 23 rebound."]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
