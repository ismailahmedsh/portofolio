# Week pack EVT06: Tax and legal regime for a UAE resident (week 2026-W52)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window change to the Irish s.739D non-resident exemption, the US-Ireland treaty 15% WHT, UAE personal/corporate tax, CARF/CRS 2.0 or a US-UAE treaty. The Finance (No.2) Bill s.28/s.29 changes target Irish residents. Revenue eBriefs up to 199/26 (18 Dec) contain no IU item (verifier re-fetched). The evidence is background only, so the score stays 0. Confidence is capped at low because the pillar is unsaturated.", "falsifier": "The enacted Finance (No.2) Act 2026 or a Revenue eBrief conditions s.739D non-resident treatment for clearing-system holdings; a US-Ireland protocol appears; the UAE introduces PIT.", "fact_ids": ["EVT06-IE-F1", "EVT06-IE-F3", "EVT06-IE-F6", "EVT06-IE-F7", "EVT06-UAE-F1", "EVT06-UAE-F5", "EVT06-NRA-F1"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The SPY move is explained by the AI/chip rebound and earnings (AP), not by tax or law. Only SECURE 2.0 corrections passed. The stopgap carries no tax rider and there is no Section 899 vehicle before March 2027. No IRS NRA guidance or SPXS notice appeared in the window. Confidence is capped at low (unsaturated).", "falsifier": "A T1 bill or Treasury action reviving a Section 899-style NRA dividend surcharge with T2 confirmation, or a 19-21 Dec Invesco SPXS swap/fee RNS.", "fact_ids": ["EVT06-US-F1", "EVT06-US-F3", "EVT06-US-F9", "EVT06-US-F10", "EVT06-NRA-F1", "EVT06-NRA-F5", "EVT06-NRA-F6", "EVT06-ISS-F5"], "n_sources": 8}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "The QQQ move is explained by the NVDA-led rebound and NDX reconstitution flows (effective 21 Dec). The verifier confirmed on EDGAR that NVDA has no 8-K for 17-21 Dec. No BIS rule appeared. The NDAA chip-export package was pending. The Xtrackers 11 Dec notice was verified as organisational with no fee or policy change. Confidence is capped at low (unsaturated).", "falsifier": "The NDAA with AI Overwatch, Chip Security or MATCH is enacted 19-21 Dec (negative), or a BIS relaxation is published (positive).", "fact_ids": ["EVT06-US-F1", "EVT06-US-F5", "EVT06-US-F6", "EVT06-US-F7", "EVT06-US-F8", "EVT06-US-F11", "EVT06-US-F12", "EVT06-US-F13", "EVT06-XIE-F4"], "n_sources": 9}], "open_threads": ["Finance (No. 2) Act 2026 signing date and Act number not confirmed", "Final enacted s.28 clearing-system text vs s.739D(6)/s.739DA", "Revenue post-enactment eBrief / TDM 27-01A-02 revision (expected Jan 2027)", "NDAA FY2027 chip export-control provisions enactment status", "Section 899 T2 wire confirmation and Pillar Two side-by-side durability", "W-8BEN/1042-S/706-NA 2027 draft revisions", "1446(f) PTP guidance (low relevance)", "IEEPA refunds / Section 301 replacement tariffs (macro)", "NVDA board investigation outcome / export-control fines", "H.R. 11373 SECURE 2.0 corrections signing (low relevance)", "Invesco SPXS swap-counterparty/fee RNS (unverified)", "IBKR access for UAE-resident retail (KID/CCI gating)", "Vanguard investor-choice notice and VWRA RNS (HTTP 403)", "LSE 24-hour ETP trading launch date", "FCA CP26/24 policy statement", "UAE CARF Cabinet Decision publication (by 1 Jan 2027)", "UBL UAE 311 final rule; Banque Misr UAE 311 status", "AED/USD peg and India FPI LTCG (info only)"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
