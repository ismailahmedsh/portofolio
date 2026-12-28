# Week pack EVT04: Index methodology, reclassification and mega-cap events (week 2026-W52)

## Scope (pillars v3)
The agent tracks benchmark switches, provider consultations, capping-rule changes, special rebalances, country reclassifications, changes to the reference index of an options-income fund or to the bitcoin reference rate, and single-company events that move top-10 weights. It also keeps each line's benchmark-change history in the snapshot store.
Any confirmed change triggers an immediate recompute of ELG07 groups, FIT07, FIT08 and CON02 from fresh holdings. A change that takes a line out of its same-index group is severity 2 and opens S1.
Group score from -2 to +2:
- adverse severity 1/2/3 (for example a methodology change that raises concentration, or an index downgrade) gives -1/-2/-2 for the affected groups;
- a confirmed favourable change (for example a capping rule that lowers single-name concentration, or an upgrade into a broad index) gives +1.

Sources: Web search. Primary sources: MSCI, FTSE Russell, S&P DJI, Nasdaq, Cboe and CF Benchmarks announcements, SEC EDGAR. Weekly snapshot of the benchmark field.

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
{"group_scores": [{"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No in-window catalyst confirmed. The three-day chip-led rebound rests on CNBC alone (verifier got HTTP 403, unconfirmed) and partly on opinion. ANT's NDX entry on 21 Dec is a one-off passive flow with unverified weight. Note: the lead's 'no SEC/DOJ probe confirmed' and 'no BIS SE Asia rule' wording overstates absence: NVIDIA's 9 Dec 10-Q (T1) already discloses SEC/DOJ/Commerce investigations, and a BIS Entity List rule effective 18 Dec (verified) hits SE Asian compute firms and a Megaspeed unit. Both are dated just before the window and are background, so they cannot set a score, but they tilt risk negative.", "falsifier": "Two in-window independent sources confirming SEC/DOJ/BIS enforcement action, a quantified material NVDA fine, an Item 4.02 restatement or a CFO/auditor exit would make it -1; a two-source durable catalyst for the 17 Dec chip rally, or an official NDX capping change materially moving top weights, could move it either way.", "fact_ids": ["CAT-F2", "CAT-F3", "CAT-F5", "CAT-F6", "NV-F1", "NV-F2", "NV-F3", "NV-F4", "NV-F7", "NV2-F1", "BIS-F1", "BIS-F2"], "n_sources": 4}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The outperformance in the week to 18 Dec is reported only by CNBC (unconfirmed on re-fetch, 403). Headwinds remain: about 83% odds of a January hike and a record bank losing streak. The 21 Dec S&P 500 rebalance is routine (verified T1, dated 4 Dec, background), and no S&P 500 exception or fast entry appears 17-21 Dec. No in-window NVDA escalation is on EDGAR.", "falsifier": "An in-window S&P DJI fast entry or methodology exception, a Reuters or Bloomberg wrap tying the rally to a durable driver, NVDA charges or a restatement, or a change to US non-resident-alien withholding or estate tax.", "fact_ids": ["CAT-F1", "CAT-F4", "CAT-F5", "CAT-F7", "SPX-F1", "SPX-F2", "SPX-F3", "NV-F1"], "n_sources": 4}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window FTSE All-World review result, GEIS revision or MSCI December consultation was found; these are absence checks. The ANT fast entry is a small internal reweight. The HMRC list update (7 Dec) and the VWRA RNS feed (NAV notices only) show no TER or benchmark change.", "falsifier": "A FTSE or MSCI notice with a large ANT weight or a sizeable reclassification, a Vanguard Funds plc circular changing VWRA's TER or benchmark, or VWRA or FWRA removed from HMRC's reporting-fund list.", "fact_ids": ["IDX-F1", "IDX-F2", "IDX-F3", "TAX-F1", "CAT-F8", "VAN-F1", "FTSE-F1"], "n_sources": 4}], "open_threads": ["Xtrackers 1 Dec RNS on the XNAS.L exclusion: body unread; could set severity 2", "Official NDX post-21 Dec weights and 4.5%/48% capping outcome unverified", "CNBC catalyst pages returned 403 to the verifier; T2 confirmation from a second outlet still needed", "NVDA: in-window SEC/DOJ/BIS action or fine amount; Form 4 cluster after RSU grants", "BIS Entity List rule of 18 Dec (Megaspeed unit, SE Asia compute): scope for NVDA revenue not quantified", "NDAA FY2027 chip-export provisions not enacted as of 18 Dec", "S&P US Style methodology effective 21 Dec still 403", "Vanguard AGM and VWRA TER; per-line HMRC rows; MSCI Indonesia and Greece decisions; GICS 2028 list"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
