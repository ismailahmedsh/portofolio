# Week pack EVT06: Tax and legal regime for a UAE resident (week 2026-W51b)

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
| us_large_broad | SPY | 2.01 | 3.52 | 1.43 | 1.25 | YES |
| tech_ai_semis | QQQ | 4.37 | 2.91 | 6.77 | 2.25 | YES |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
none mapped

All MAC readings: MAC03 VIX 17.7, VIX/VIX3M 0.87 (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.09 (ON); MAC07 oil 81.0 USD, 3m -15.4% (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +3.6% (off); MAC10 2 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window primary source changes the tax treatment of, or access to, VWRA for a UAE-resident non-Irish holder: Revenue eBriefs 183-199/26 contain nothing on investment undertakings; TDM 27-01A-02 still dated January 2026 with the clearing-system exemption intact; IRS Ireland treaty page unchanged (15% fund-level US dividend WHT). UAE CARF/CRS items are reporting-only. Follow-up checks found no Section 899 revival in Ways and Means output and only NAV notices on VWRA's RNS feed. Finance (No. 2) Act enactment text still unverified.", "falsifier": "The enacted Finance (No. 2) Act 2026 amends s.739B(1)(III), s.739D(6) or clearing-system treatment for non-residents; a Section 899-style surcharge advances; Treasury acts on the Ireland treaty; or Vanguard issues a VWRA circular.", "fact_ids": ["IRL-F1", "IRL-F3", "IRL-F4", "NRA-F1", "NRA-F2", "NRA-F5", "RES-F1", "RES-F3", "RES-F4", "S899-F2", "RNS-F1", "FIN2-F2"], "n_sources": 8}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "IRS, Treasury and IRS newsroom outputs for 5-18 Dec contain nothing on 871/1441/1446(f)/W-8; the in-window OMB notices are routine renewals or administrative (CWA e-payments) and do not touch W-8BEN, 1042-S or 706-NA. NRA estate threshold unchanged at US$60,000. W51 SPY outperformance was a chip-led rebound after a month of losses; no Supreme Court tariff ruling; the 9 Dec FOMC hike is macro and a headwind. Ways and Means year-end package carries no international tax provision.", "falsifier": "A year-end bill with Section 899-style surcharges or Treasury NRA withholding guidance before 31 Dec; a W-8BEN/1042-S/706-NA change; or a confirmed SPXS swap-counterparty or fee change.", "fact_ids": ["NRA-F1", "NRA-F2", "NRA-F3", "NRA-F4", "OMB-F1", "OMB-F2", "OMB-F5", "S899-F1", "S899-F2", "USO-F1", "USO-F2", "USO-F5", "USO-F6", "USO-F11"], "n_sources": 9}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "QQQ's W51 gain came mostly on 16-17 Dec (NVDA, AMD +11%) on the Apple-Micron deal and Trump-Xi chip-export comments; no BIS rule in force. Anthropic's Nasdaq-100 inclusion on 21 Dec is a holdings change with no tax effect. NVDA EDGAR shows one in-window 8-K (item 5.02, executive pay) and a 10-Q with 24.0bn shares and the $0.25 dividend unchanged: no split or special dividend. NVDA's material-weakness and probe disclosures are issuer/legal risk for other pillars, not a tax-regime change.", "falsifier": "An NVDA split, special dividend or share-level 8-K; a BIS chip-export rule in force in the window; or an amendment specific to Irish NDX trackers in the enacted Finance Act.", "fact_ids": ["ISS-F1", "ISS-F3", "USO-F5", "USO-F6", "USO-F8", "USO-F9", "EDGAR-F1", "EDGAR-F5", "NRA-F4", "IRL-F4"], "n_sources": 8}], "open_threads": ["Ireland Finance (No. 2) Act 2026 enactment, signing date and final s.739B/739D(6)/s.739DA text (primary sites 403)", "Revenue post-enactment eBrief and TDM 27-01A-02 revision (likely W52 or January)", "SPXS swap-counterparty circular and LSE RNS checks on SPXS, XNAS, CSPX, VUAA and other held lines", "T2 wire (Reuters/Bloomberg/Tax Notes) check on Section 899 to complement the Ways and Means primary check", "UBL UAE 311 final rule timing (comments close 4 Jan 2027)", "UAE CARF/CRS 2.0 implementing Cabinet Decision number", "BIS chip-export rule after Trump-Xi call (tech/trade pillars unless a rule is in force)", "NVDA material-weakness and DOJ/SEC/Commerce probes (issuer risk; belongs to single-stock pillar)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
