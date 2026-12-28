# Week pack EVT07: Sanctions, capital controls and market access (gate) (week 2026-W52)

## Scope (pillars v3)
The agent detects sanctions, capital controls, exchange closures, investment bans and delisting risk that affect look-through holdings or the owner's ability to transact. It estimates the affected weight per line and proposes rows for config/restricted_markets.csv, each with a primary-source URL and the quoted text. Code checks each row before CON04 uses it. Severity 3 blocks deposits to the affected lines at once. Weight 0 in X.
Group score from -2 to +2: severity 1/2/3 gives -1/-2/-2 for groups whose look-through weight in the affected market is 2% or more (for example china, em_broad). The lifting of a measure, confirmed by a primary source, gives +1.

Sources: Web search. Primary sources: OFAC, EU, UK OFSI and UAE sanctions lists; index-provider and exchange notices.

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window sanctions, access or tax change reaches VWRA.L. UK list last updated 17 Dec with nothing 18-21 Dec; Treasury shows no in-window sanctions release; the UK oil-product licence expiry (verified, 21 Dec) names no issuer. VWRA filed only NAV RNS; IRS withholding and estate rules unchanged. EU 22nd-package annex, OFAC 19-21 Dec actions, index-provider notices and UAE status remain unverified.", "falsifier": "EU 22nd-package annex or OFAC action naming a China/HK/India/UAE FTSE All-World constituent; a FTSE Russell sanctions deletion; an IBKR restriction on UK-listed UCITS for UAE residents; or an Irish Finance Act change to UCITS treatment.", "fact_ids": ["EVT07-sanc-F1", "EVT07-sanc-F3", "EVT07-sanc-F5", "EVT07-iss-F1", "EVT07-tax-F1", "EVT07-tax-F2", "EVT07-gate-F1"], "n_sources": 5}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "S&P 500 +3.3% on the week on earnings and AI rotation, not an access event (verified on CNBC live blog). 21 Dec rebalance is routine. ~83% January hike pricing (verified) offsets earnings support. All in-window market sources are CNBC. Confidence lowered from medium to low by the unsaturated-pillar cap.", "falsifier": "A soft November PCE on 23 Dec collapsing hike pricing, confirmed by a second independent outlet, would support +1; a confirmed hike or loss of IBKR permission for SPXS.L would support -1.", "fact_ids": ["EVT07-attr-F1", "EVT07-attr-F2", "EVT07-attr-F3", "EVT07-attr-F5", "EVT07-attr-F10", "EVT07-iss-F2", "EVT07-iss-F4"], "n_sources": 4}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Chip-led earnings drove the rebound, while access news is negative but not enacted: the Senate agreed S.6088 (AI Overwatch, Chip Security, MATCH language; verified on CNBC and the Senate floor log) and it sits on the House suspension calendar for the week of 21 Dec. The 18 Dec Entity List rule targets diversion intermediaries, not licensed China sales. No MOFCOM countermeasure, NVDA 8-K or H200 reversal found. Forces roughly offset.", "falsifier": "House passage and signature of S.6088 with material NVDA or semicap revenue impact would support -1 (and severity 2); a MOFCOM rare-earth/gallium/germanium countermeasure would also argue lower; a failed House vote plus AI-led breadth confirmed by Reuters or Bloomberg would support +1.", "fact_ids": ["EVT07-attr-F2", "EVT07-attr-F6", "EVT07-attr-F7", "EVT07-attr-F9", "EVT07-chip-F2", "EVT07-chip-F3", "EVT07-chip-F6", "EVT07-chip-F8", "EVT07-iss-F3", "EVT07-bill-F1", "EVT07-bill-F3"], "n_sources": 6}], "open_threads": ["IBKR permission for SPXS.L, XNAS.L and VWRA.L on a UAE-resident account (gate, unverified for 2 weeks)", "UAE FATF, EU high-risk list (7 Dec delegated regulation) and FinCEN status; CBUAE AED peg", "EU 22nd-package OJ annex names; OFAC 19-21 Dec actions; GL 131M Lukoil International buyer", "FTSE Russell, MSCI and S&P DJI sanctions-related index notices for December 2026", "House suspension vote on S.6088 (AI Overwatch, Chip Security, MATCH) week of 21 Dec", "NVDA H200 China licence status: T2 confirmation", "MOFCOM reaction after 22 Dec Federal Register publication of the Entity List rule", "Origin of the Alibaba/Apex Entity List thread (premise unsupported; close if not traced)", "Issuer notices for CSPX, SPXS, SPY5, XNAS, EQQU, FWRA, XSPU and ACWD; year-end distributions", "Nasdaq-100 December 2026 reconstitution", "Irish Finance Act 2026 signing and fund provisions; Section 899-style status", "November PCE on 23 Dec and January hike pricing; non-CNBC confirmation of rally attribution", "LSE 1 Jan 2027 closure and Nasdaq holiday calendar; venue outages 5-21 Dec"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
