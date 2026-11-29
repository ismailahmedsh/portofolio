# Week pack EVT07: Sanctions, capital controls and market access (gate) (week 2026-W48)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "OFAC 18-20 Nov and UK 17/20 Nov list actions name no listed FTSE All-World constituent (verified OFAC 19 Nov and UK list); restricted look-through weight about 0%. GL 131L (Lukoil) has no index effect. VWRA share class struck a normal NAV on 20 Nov with no notice. MOFCOM's 17 Nov countermeasure warning over the BIS chip rule (verified) raises tail risk to the US-China truce but no action was taken in window; China is about 3% of the index. Confidence capped at low because the pillar did not saturate.", "falsifier": "A dated 14-20 Nov NS-CMIC, 1260H or EU listing of a listed China/HK issuer, an MSCI/FTSE sanctions deletion, an actual MOFCOM countermeasure, or an IBKR/CBUAE measure blocking UAE-resident access to VWRA.L.", "fact_ids": ["R1T2-F1", "R1T2-F2", "R1T2-F3", "R1T2-F4", "R1T2-F5", "R1T3-F1", "R2T2-F8"], "n_sources": 4}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No OFAC or UK action in window touches an S&P 500 issuer. The BIS chip rule effective 19 Nov is a sector-specific headwind to part of the index, limited by the US-headquartered carve-out and BIS's own estimate of about 100 extra licenses a year. SPXS issuer page undated; Section 899, withholding and estate-situs changes unverified (open thread, not a negative). Confidence capped at low.", "falsifier": "A dated Section 899-style retaliatory tax or withholding change, an issuer notice for SPXS.L or substitutes, or the Jan 10, 2027 stays lapsing with Chinese rare-earth retaliation triggering broad risk-off.", "fact_ids": ["R1T2-F1", "R1T2-F2", "R1T2-F3", "R1T1-F5", "R2T2-F7", "R1T3-F2"], "n_sources": 3}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "BIS IFR 2026-23529 (verified: effective 19 Nov 2026; licenses for Indonesia, Malaysia, Singapore, Thailand, Brazil; D:5/Macau remote-compute controls; China presumption of denial) tightens market access, and MOFCOM on 17 Nov (verified, in window) threatened countermeasures. Offsets: AI Diffusion Rule rescinded, compliant US-headquartered firms exempt, BIS expects only about 100 extra licenses a year. No T2 report of revenue impact was found (verifier search budget exhausted), so the -1 bar is not met; lean negative. Both sides' suspensions (BIS Affiliates stay, MOFCOM rare-earth suspension No. 58 of 2026) now end on Jan 10, 2027, a shared cliff inside the horizon.", "falsifier": "A Reuters/Bloomberg/FT report of material revenue or guidance cuts at NVDA/AMD/AVGO from the Southeast Asia licensing, a 1260H or Entity List addition of a listed chip name, or an actual MOFCOM countermeasure (each would mean -1). A full-year renewal of both suspensions would mean +1.", "fact_ids": ["R1T1-F4", "R1T1-F5", "R1T1-F7", "R2T1-F1", "R2T2-F7", "R2T2-F8", "R2T2-F1", "R1T1-F1"], "n_sources": 3}], "open_threads": ["IBKR access for a UAE-resident Canadian citizen to UCITS ETFs on LSE: unverified (403); clear before first deposit", "CBUAE capital controls/AED peg: primary page 403; MAC05 3.6728 vs 3.6725 peg indicates intact", "Jan 10, 2027 shared cliff: BIS Affiliates stay and MOFCOM rare-earth suspension (No. 58 of 2026) both expire; watch renewal talks", "Whether MOFCOM acts on its 17 Nov countermeasure warning over the BIS remote-access rule", "T2 confirmation of revenue impact from the 19 Nov BIS IFR on NVDA/AMD/AVGO", "MSCI November 2026 review and FTSE GEIS sanctions deletions", "DoD 1260H additions and NS-CMIC changes Nov 2026 (only a 10 Nov 1260H delisting found)", "EU sanctions package 14-20 Nov 2026 (Council page 403)", "OFAC 14-17 Nov dated pages returned 404; probably no actions, unconfirmed; names in FR Doc 2026-23456 unverified", "Section 899, US withholding and estate-situs changes; Ireland Finance Bill 2026", "Issuer notices for XNAS.L and substitute lines; LSE venue incidents"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
