# Week pack EVT06: Tax and legal regime for a UAE resident (week 2026-W49)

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
| us_large_broad | SPY | -0.16 | -0.28 | -0.81 | -0.71 |  |
| tech_ai_semis | QQQ | -0.78 | -0.52 | -1.41 | -0.47 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No change in 21-27 Nov to the regime for a UAE-resident holder of VWRA.L. The Irish Finance (No.2) Bill passed the D\u00e1il on 25 Nov; its 38%->35% exit tax cut applies to Irish residents only and non-resident declaration routes are unchanged (C-F1, C-F3, C-F5; verifier-confirmed in the bill PDF). Revenue eBriefs do not touch funds (C-F6). UAE MoF/FTA and Finance Canada published no measure affecting the owner, and C-43 text leaves s.94.1/s.128.1 alone (D-F1, D-F3, D-F4, J-F1, J-F2). FCA/EC nothing on CCI/PRIIPs (E-F1, E-F3). VWRA OCF 0.14% unchanged and VWRA/Vanguard RNS are NAV-only (B-F2, H-F1, H-F2). Low confidence: pillar unsaturated; T2 press check on US-Ireland treaty not run.", "falsifier": "A T2 report of US action to renegotiate/terminate the Ireland-US treaty or a revived Section 899-style surcharge; a non-NAV RNS on VWRA, FWRA or ACWD; a Seanad amendment to s.739D(6) declarations.", "fact_ids": ["C-F1", "C-F3", "C-F5", "C-F6", "D-F1", "D-F3", "D-F4", "J-F1", "J-F2", "E-F1", "E-F3", "B-F2", "H-F1", "H-F2", "A-F2", "A-F4"], "n_sources": 14}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Federal Register IRS items 21-27 Nov are routine; FR 2026-23782 (late FIRPTA filings) and 2026-24146 read in full show no W-8, 1446(f) or NRA content (A-F2, G-F1, G-F3). IRS newsroom and Treasury press have no NRA or treaty item (A-F4, A-F5); US$60,000 706-NA threshold confirmed (A-F1). Lame-duck bills found carry no estate-tax or foreign-withholding provision (G-F4..G-F6, background). Irish side leaves the 15% treaty route for SPXS.L intact (C-F2, C-F5). HSPD, CSPX and Invesco Markets PLC RNS are NAV-only (H-F3, H-F4, H-F5). Low confidence: SPXS ticker RNS and Invesco notices not retrieved; T2 Section 899 check not run.", "falsifier": "A year-end bill or T2-reported revival of a Section 899-style surcharge on foreign holders; an Invesco notice changing SPXS's swap structure or fee; a non-NAV RNS on CSPX, VUAA, SPY5, HSPD or XSPU.", "fact_ids": ["A-F1", "A-F2", "A-F4", "A-F5", "G-F1", "G-F3", "G-F6", "C-F2", "C-F5", "H-F3", "H-F4", "H-F5"], "n_sources": 12}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Same US nulls apply (A-F1, A-F2, A-F5, G-F3). NVDA $0.25 dividend (record 2 Dec) was announced before the window (B-F1): 30% withholding on a UAE-resident direct holder is structural and immaterial at NVDA's yield. Irish regime for XNAS.L unchanged (C-F2, C-F5, C-F6). Xtrackers notice index shows nothing after 16/11 and none naming Nasdaq 100; XNAS is physically replicated at 0.20% (I-F1, I-F5, background). CNDX RNS NAV-only (H-F3). Low confidence: XNAS ticker RNS not checked by ticker; pillar unsaturated.", "falsifier": "An Xtrackers notice or RNS changing XNAS index, fee, line or domicile; an in-window 871(m)/1446(f) rule; congressional action on NRA estate tax.", "fact_ids": ["A-F1", "A-F2", "A-F5", "G-F3", "B-F1", "C-F2", "C-F5", "C-F6", "H-F3", "I-F1", "I-F5"], "n_sources": 8}], "open_threads": ["T2 press check on Section 899 revival / US action on Ireland-US treaty not run", "SPXS, FWRA, EQQU, XNAS, CSPX, SPY5 RNS not checked by ticker (Investegate fallback); Invesco Markets II plc not checked", "Invesco SPXS/EQQU shareholder notice pages returned 404", "UAE CARF / CRS 2.0 Cabinet Decision unpublished; Official Gazette not searched", "Seanad stages of Irish Finance (No.2) Bill 2026 fall after the window", "Budget 2026 Canada non-resident trust/TCP measures not in C-43; may come in a later bill", "EU RIS/PRIIPs trilogue and FCA CCI timeline status unconfirmed", "India CBDT/PIB FPI tax unverified (outside map, info only)"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
