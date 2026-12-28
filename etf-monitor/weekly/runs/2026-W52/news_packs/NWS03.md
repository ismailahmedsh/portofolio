# Week pack NWS03: US equities and earnings (week 2026-W52)

## Scope (pillars v3)
Explorer rounds on the US earnings season (beat rate, guidance and estimate revisions), margins, buybacks, breadth, small and mid caps, value against growth, and US regulation affecting profits. Trade and fiscal policy belongs to NWS17. Scores us_large_broad (the S&P 500 group), us_small_mid_value, us_factor_dividend and consumer from -2 to +2 against the world. It also scores the S&P 500 options-income group against its underlying. Each earnings fact must cite the company release, an SEC 10-Q or 8-K, or a tier-2 report of it.

Sources: Web search. Primary sources: SEC EDGAR filings and company releases, S&P DJI. Tier 2: Reuters, Bloomberg, WSJ.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
us_large_broad, us_small_mid_value, us_factor_dividend, global_equity

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| us_large_broad | SPY | -0.04 | -0.07 | 1.5 | 1.18 |  |
| us_small_mid_value | IJR | -1.0 | -0.64 | -2.96 | -0.96 |  |
| us_factor_dividend | SCHD | 0.03 | 0.02 | -2.09 | -0.5 |  |
| global_equity | VT | 0.0 | 0.0 | 0.0 | 0.0 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.82); Baa-10y 1.58 (off); MAC03 VIX 14.8, VIX/VIX3M 0.79 (off); MAC04 10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 93.0 USD, 3m -19.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -5.8% from high (-5.8% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +2.5% (off); MAC10 3 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "SPY-over-VT gap is a three-session tech/semis-led relief rally (Nasdaq +5.5% vs Dow +1.2%, VIX 25.4->17.4; R1A.F1-F3, F10) after strong Micron/Broadcom/Oracle results that predate the window. In-window policy leans against: ~83% January hike odds, 10y 4.98%, flat curve (R1A.F5, F6). FactSet Dec 18 shows Q4 EPS revisions still positive but narrow (3 of 11 sectors) and slipping on the week (R2B.F2, F3); no LSEG cross-check. NVDA governance is background with no in-window enforcement step (R2C.F1). Verifier: confidence capped to low (unsaturated).", "falsifier": "+1 if in-window LSEG/FactSet show continued Q4/CY27 upgrades and Nov PCE (Dec 23) collapses January hike odds. -1 if a T2-reported DOJ/BIS/SEC action hits NVIDIA or the AI chip export bills pass the House and semis reverse.", "fact_ids": ["R1A.F1", "R1A.F2", "R1A.F3", "R1A.F4", "R1A.F5", "R1A.F6", "R1A.F10", "R1A.F11", "R1B.F1", "R1B.F3", "R1B.F4", "R1B.F5", "R2B.F2", "R2B.F3", "R2C.F1"], "n_sources": 4}, {"group": "us_small_mid_value", "score": 0, "confidence": "low", "rationale": "Last week's -1 lapses: adverse evidence (bank bear market, 2s10s ~20bp, HY OAS peak 3.91% Dec 15) is all pre-window (R1E.F1, F3). The only in-window support is one CNBC FedWatch read of ~83% January hike odds (R1A.F5), below the two-source bar. Offsets: HY OAS eased to 3.71% and CCC yields to 13.54% by Dec 17 (R1E.F1, F2). No S&P 600/Russell 2000 revision or IWM/IJR flow data (R2A.F1 is a single snapshot).", "falsifier": "Back to -1 on two in-window sources showing negative S&P 600/Russell 2000 EPS revisions, IWM/IJR outflows, or Jan hike odds ~85% with HY OAS back above 3.9%. +1 needs a confirmed January pause plus small-cap inflows and equal-weight outperformance.", "fact_ids": ["R1A.F5", "R1E.F1", "R1E.F2", "R1E.F3", "R1E.F4", "R1E.F5", "R2A.F1"], "n_sources": 1}, {"group": "us_factor_dividend", "score": 0, "confidence": "low", "rationale": "Explicit null check: no S&P DJI dividend note (R1F.F3, R2D.F1) and no in-window SCHD top-holding dividend action; Chevron guidance unreachable (403). SCHD lagged VT 0.96% (z -0.45), within normal range. Fewer than 2 valid dated in-window sources, so 0/low by rule.", "falsifier": "-1 if Chevron or another large SCHD energy holding cuts 2027 capex, buybacks or dividend (T2-reported), or an S&P DJI note shows rising net decreases. +1 on T2-reported, flow-backed value rotation with above-trend dividend raises.", "fact_ids": ["R1F.F3", "R2D.F1"], "n_sources": 0}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "VT lagged SPY ~2pp because the rally was concentrated in US mega-cap tech (R1A.F1, F2). Pre-window ECB/BoE hikes and the yen near 165 (R1A.F12, F15) explain part of ex-US USD drag, but no in-window STOXX/Nikkei/ACWI ex-US weekly data were reached. Yardstick group; nothing justifies a tilt.", "falsifier": "Move off 0 only on a global policy or earnings shock confirmed by T1 plus T2 in-window sources (coordinated hawkish repricing or a global EPS downgrade wave).", "fact_ids": ["R1A.F1", "R1A.F2", "R1A.F12", "R1A.F15"], "n_sources": 2}], "open_threads": ["November PCE on Dec 23 (consensus flat m/m, 3.7% y/y) as swing factor for January hike odds", "AI chip export control bills in the House after Senate passage", "HY OAS prints for Dec 18 and Dec 21 (last 3.71% on Dec 17)", "Regional-bank credit and deposits (H.8, CRE delinquencies)", "In-window small-cap revisions and IWM/IJR weekly flows (need prior-week shares outstanding)", "LSEG I/B/E/S aggregate cross-check for us_large_broad", "Ex-US weekly USD returns to split SPY-VT 2pp gap", "NVIDIA enforcement: DOJ Megaspeed, BIS/Taiwan MOEA fines, SEC action", "Chevron 2027 capex/dividend guidance and S&P DJI dividend note", "Conflicting ANT passive-buying estimates ($18.7bn vs J.P. Morgan $12.7bn)", "General Mills FQ2 / Accenture FQ1 details; JEPI and XYLD December distributions (info only)"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
