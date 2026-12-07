# Week pack EVT07: Sanctions, capital controls and market access (gate) (week 2026-W49)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No listed FTSE All-World constituent was designated by OFAC (18-23 Nov), OFSI (Yemen GL only) or UAE EOCN, and the EU 22nd package is only a proposal. Verifier-added counter-fact: BIS listed Apex Enterprise Solutions, Alibaba's Singapore subsidiary, on the Entity List effective 23 Nov (T1 FR plus T2 Reuters). This hits the subsidiary, not the listed parent's trading access, and Alibaba disputes it. It is offset by MOFCOM's T2-confirmed two-month rollover of the No. 46 suspension to 27 Jan 2027. Net 0. Access to VWRA.L is evidenced by an existing holding on the account.", "falsifier": "An adopted EU 22nd-package annex, or an OFAC, 1260H, NS-CMIC or Entity List action, that names a listed China/HK parent; an MSCI or FTSE sanctions deletion; a MOFCOM countermeasure over the IFR; a UAE FATF or CBUAE measure that blocks transfers.", "fact_ids": ["EVT07-R1T2-F1", "EVT07-R1T2-F2", "EVT07-R1T2-F7", "EVT07-R1T2-F10", "EVT07-R1T2-F11", "EVT07-R1T1-F2", "EVT07-R1T1-F5", "EVT07-R2T2-F2", "EVT07-R2T3-F1", "EVT07-R2T3-F3", "EVT07-R2T3-F6", "EVT07-R2T1-F3"], "n_sources": 8}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No S&P 500 issuer appears in any in-window OFAC or OFSI action. GL 131L (Lukoil) is background. US venues followed the scheduled Thanksgiving calendar. Section 301 friction is a watch item only. Section 899 and NRA withholding are background-only (2025/2026 pages); no in-window press search. The SPXS.L line resolves on LSEETF and traded normally on 27 Nov. Verifier capped confidence at low.", "falsifier": "A revived Section 899-style tax or NRA estate-situs change; Chinese retaliation hitting US mega-caps; an SPXS.L, CSPX.L or VUAA.L closure, merger or index notice.", "fact_ids": ["EVT07-R1T2-F1", "EVT07-R1T2-F2", "EVT07-R1T2-F3", "EVT07-R1T1-F4", "EVT07-R1T4-F1", "EVT07-R1T4-F2", "EVT07-R1T4-F3", "EVT07-R2T1-F4"], "n_sources": 5}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Mixed. Negative: BIS put Megaspeed (an NVIDIA customer) and six affiliates, including Alibaba's Apex in Singapore, on the Entity List with a presumption of denial, effective 23 Nov (T1 FR plus T2 Reuters and Semafor). MOFCOM's 17 Nov countermeasure warning is still open. Positive: no MOFCOM countermeasure in window; No. 46 suspension rolled to 27 Jan 2027 (T1 plus T2 Reuters); KL-arrangement extension signalled; NVDA CEO reinstated. Both January cliffs are live. A lean-negative 0; the verifier flags the Entity List action as the main counter-fact that the lead's rationale omitted.", "falsifier": "A MOFCOM UEL or export-control countermeasure tied to the IFR, or the 10 Jan affiliates-rule stay or rare-earth No. 58 lapsing (towards -1); a full-year renewal of both (towards +1); an Entity List, 1260H or NS-CMIC listing of a Nasdaq-100 chip name or key customer beyond Megaspeed.", "fact_ids": ["EVT07-R1T1-F1", "EVT07-R1T1-F2", "EVT07-R1T1-F3", "EVT07-R1T1-F5", "EVT07-R1T1-F6", "EVT07-R2T2-F2", "EVT07-R2T3-F1", "EVT07-R2T3-F3", "EVT07-R2T3-F5", "EVT07-R2T3-F9"], "n_sources": 7}], "open_threads": ["IBKR trading permission for SPXS.L and XNAS.L (buyable gate)", "US-China 10 Jan and 27 Jan 2027 cliffs; KL extension; Xi-Trump G20 Miami 14-15 Dec", "MOFCOM countermeasure over BIS remote-access IFR", "Further Entity List actions on Megaspeed-type diversion networks; Alibaba legal challenge", "EU 22nd package adoption and annex", "Irish Finance Bill Seanad stage (8-16 Dec); RNS for SPXS.L/XNAS.L", "FATF primary list and CBUAE status (pages 403)", "Broadcom 9 Dec results commentary on IFR", "NVDA independent investigation"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
