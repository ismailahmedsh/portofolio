# Week pack EVT06: Tax and legal regime for a UAE resident (week 2026-W48)

## Scope (pillars v3)
The agent sets severity only when a primary source confirms a change. It watches:
- US estate tax for non-resident aliens: the US$60,000 exemption equivalent (IRC 2102, US$13,000 credit) and situs rules (IRC 2104);
- US withholding: 30% under 871(a) and 1441, the 871(k) exemptions, 871(m), 1446(f), W-8BEN rules, and any surcharge on foreign holders;
- the Ireland-US treaty rate of 15%, and the Irish fund regime;
- the Canada-US treaty estate credit, which needs Canadian residence and so does not apply to the owner;
- Canadian residency and departure rules (s.128.1, s.94.1);
- UAE personal and corporate tax, CRS and the crypto reporting framework (CARF);
- Indian tax on foreign portfolio investors;
- PRIIPs/KID access rules.
Severity 2 or more freezes sales (S6), except S1 and S8 switches that reduce US-situs exposure, and re-runs TAX01, TAX03, CST10 and FIT12. A confirmed change to the estate threshold updates FIT12's constants after the owner confirms it.
Group or wrapper score from -2 to +2:
- an adverse change gives -1/-2/-2 by severity for the groups or wrapper sets it hits. Examples: a US surcharge on foreign holders is -2 for US-listed lines in every group; a rise in Indian FPI tax is -1 for india;
- a favourable change confirmed by T1 plus T2 sources (for example a higher estate exemption, or a US-UAE treaty) gives +1, or +2 if material.

Sources: Web search. Primary sources: IRS (the nonresident estate-tax page fetched and confirms US$60,000, data test 5), Treasury, Federal Register, Revenue.ie, UAE MoF and FTA, CRA, OECD, the European Commission, FCA.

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

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window change to US, Irish, UAE or Canadian regimes touching VT/ACWI or VWRA/FWRA/ACWD. Verified in-window T1 nulls: FR IRS (7 docs) and Treasury (14 docs) queries, Revenue eBrief 167/26, MoF forum release (CDec 209/2025 only), Treasury press index. CARF circular located: obligations sit with crypto service providers, effective 2027. Vanguard Investor Choice is governance-only. Confidence capped low: pillar unsaturated.", "falsifier": "In-window Section 899-style revival or US action on Ireland treaty access; Revenue change to fund-level US dividend treatment; VWRA fee/index/delisting notice; UAE Cabinet decision imposing personal tax or individual reporting duty.", "fact_ids": ["A-F1", "A-F4", "B-F4", "B-F5", "C-F1", "C-F2", "C-F3", "D-F1", "H-F1"], "n_sources": 6}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "FR IRS/Treasury in-window checks show no rule on 871(a)/1441, 871(k)/(m), 1446(f), W-8BEN or estate situs; only part-1 rule is a 1.36B-2 correction. Treasury press index has no treaty or Section 899 item. W-8BEN unchanged (Oct 2021 rev), $60k 706-NA threshold unchanged. SPXS swap fee 0.07% confirmed from T1 factsheet but is pre-window cost data, not regime. Capped low (unsaturated).", "falsifier": "IRS/Treasury rule or advancing bill altering NRA withholding or estate situs; Section 899 revival; Invesco SPXS structure or swap notice in window.", "fact_ids": ["A-F1", "A-F2", "A-F4", "B-F4", "B-F5", "D-F1", "D-F2", "G-F1", "G-F2"], "n_sources": 5}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Same in-window US regime nulls apply to QQQ/QQQM; 871(m) relief runs through 2028 (background). Irish treaty and fund regime unchanged. Xtrackers XNAS/CNDX/EQQU notice pages still not checked, so confidence low.", "falsifier": "Xtrackers notice changing XNAS index, fee, LSE line or status; any in-window NRA withholding or surcharge measure.", "fact_ids": ["A-F1", "A-F2", "A-F4", "B-F4", "B-F5", "D-F1"], "n_sources": 4}], "open_threads": ["Xtrackers XNAS/CNDX/EQQU and Invesco notice pages not checked in window", "LSE RNS for VWRA/SPXS/XNAS not checked", "US year-end legislation on nonresident estate tax (congress.gov not checked)", "UAE CARF Cabinet Decision (target 1 Jan 2027) not yet published; CRS 2.0 adoption unconfirmed", "India CBDT/PIB FPI tax not checked (incometaxindia 403); SEBI shows no FPI tax circular", "Irish Finance (No.2) Bill 2026 late amendments on non-resident declarations", "Section 899 / Ireland treaty: T1 Treasury null confirmed, T2 press coverage not checked"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
