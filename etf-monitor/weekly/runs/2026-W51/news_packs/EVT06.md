# Week pack EVT06: Tax and legal regime for a UAE resident (week 2026-W51)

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
| us_large_broad | SPY | 1.49 | 2.62 | 0.9 | 0.79 | YES |
| tech_ai_semis | QQQ | 4.07 | 2.74 | 6.47 | 2.17 | YES |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.71% (3m +1.01); Baa-10y 1.65 (ON); MAC03 VIX 17.8, VIX/VIX3M 0.87 (off); MAC04 10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 83.3 USD, 3m -36.3% (ON); MAC08 NFCI -0.43 (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +4.2% (off); MAC10 5 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window change to the tax or access position of VWRA.L for a UAE resident: the Irish Finance (No. 2) Bill 2026 was not enacted in the window and its s.739D(6) change only adds an Irish individual-investment-account category; the exit-tax cut applies to Irish residents only; no Revenue eBrief on funds; the IRS Ireland treaty page (reviewed 4 Dec) shows no new protocol or termination; VWRA RNS in window are routine NAVs only. CARF (effective 1 Jan 2027) and PRIIPs (awaiting Council) are background. Confidence capped low because the pillar stopped unsaturated and no T2 press check on Section 899 was run.", "falsifier": "An in-window US move to revive a Section 899-style surcharge or terminate/renegotiate the Ireland-US treaty; a Government amendment to s.739D(6) non-resident or clearing-system treatment; a VWRA/FWRA/ACWD notice on TER, domicile or distribution policy dated 28 Nov-4 Dec; or a UAE personal income tax measure.", "fact_ids": ["EVT06-R1-US-F1", "EVT06-R1-US-F5", "EVT06-R1-IE-F1", "EVT06-R1-IE-F3", "EVT06-R1-IE-F5", "EVT06-R1-IE-F7", "EVT06-R1-UAE-F4", "EVT06-R1-UAE-F6", "EVT06-R1-EU-F1", "EVT06-R2-TRT-F1", "EVT06-R2-RNS-F1"], "n_sources": 8}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Federal Register (zero IRS items, verifier-confirmed), IRS newsroom and Treasury releases show no in-window change to 871(a)/1441 30% withholding, 1446(f), W-8BEN or the Ireland treaty 15% fund-level rate SPXS.L relies on; IRS Ireland treaty page unchanged (reviewed 4 Dec). VUAA, CSPX/CNDX and HSPD RNS were routine NAVs. Invesco Markets plc (SPXS) circulars remain unverified and no T2 press check was run; confidence capped low (unsaturated).", "falsifier": "An Invesco Markets plc circular moving SPXS from swap to physical replication or changing its counterparty; a Section 899-style or lame-duck NRA withholding provision moving in Congress in the window; or a US step against the Ireland treaty.", "fact_ids": ["EVT06-R1-US-F1", "EVT06-R1-US-F3", "EVT06-R1-US-F4", "EVT06-R1-IE-F1", "EVT06-R1-IE-F7", "EVT06-R1-ISS-F2", "EVT06-R2-TRT-F1", "EVT06-R2-RNS-F2", "EVT06-R2-RNS-F3"], "n_sources": 7}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "NVIDIA newsroom in the window shows only GTC DC items, no dividend or corporate action. Direct NVDA dividends stay at 30% US withholding (no UAE-US treaty); US$60k Form 706-NA threshold unchanged (IRS page of 23 Nov, pre-window). No Irish or US change affecting XNAS, EQQU or CNDX. Xtrackers and Invesco Markets II plc notices unverified; confidence capped low (unsaturated).", "falsifier": "An NVIDIA split or dividend change in the window; an Invesco Markets II plc (EQQU) or Xtrackers (XNAS) structural notice; or a US bill or regulation changing NRA withholding or estate treatment of US shares.", "fact_ids": ["EVT06-R1-ISS-F1", "EVT06-R1-US-F1", "EVT06-R1-US-F4", "EVT06-R1-US-F6", "EVT06-R1-IE-F3", "EVT06-R2-RNS-F3"], "n_sources": 5}], "open_threads": ["T2 press check on a Section 899 revival, the Ireland-US treaty and lame-duck NRA bills (not run)", "Invesco Markets plc / II plc circulars for SPXS and EQQU (unverified)", "Ticker RNS for FWRA, ACWD, CSPX, SPY5, XSPU and XNAS (ACWD/XSPU tables empty, unverified); VWRA, VUAA, CNDX, HSPD NAV-only", "Finance (No. 2) Bill 2026 Seanad stages from 8 Dec and signing (W50-W51)", "Revenue post-enactment eBriefs and TDM 27-01a-02 update (after signing)", "UAE CARF/CRS 2.0 Cabinet Decision number and text (uaelegislation.gov.ae returned 403); reporting only", "Canada NRT/departure-tax follow-up (no in-window item)", "FCA CCI regime timeline (FCA pages 404); information only", "India CBDT/PIB FPI tax changes (outside map, information only)", "FinCEN 311 United Bank Limited UAE: scope for UAE retail USD correspondent flows", "Council first-reading adoption of PRIIPs KID / RIS omnibus and application date"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
