# Week pack EVT07: Sanctions, capital controls and market access (gate) (week 2026-W51)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "In-window sanctions actions (OFAC 2 Dec single Iran-related individual, FinCEN UBL-UAE finding, UK 2 Dec Russia space package of 17 designations, shadow-fleet conference) name no FTSE All-World constituent; EU 22nd package not adopted as of 2 Dec; no scheduled LSE closure. RNS coverage for VWRA/FWRA incomplete.", "falsifier": "UK list or EU 22nd-package annex names a listed China/HK parent in FTSE All-World; FTSE Russell/MSCI sanctions deletion notice; in-window VWRA.L RNS on closure/merger/fee; Irish Finance Bill change to fund-level taxation of Irish UCITS.", "fact_ids": ["S-F1", "S-F2", "S-F3", "S-F4", "S-F5", "S-F7", "U-F1", "V-F2"], "n_sources": 5}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No S&P 500 issuer in OFAC, BIS or UK actions in the window; UBL/FinCEN step is narrow. No in-window NYSE holiday. SPXS resolves on IBKR (conid 79000331) but UAE-account permission unverified; Section 899/NRA withholding check not completed.", "falsifier": "SDN, Section 311 or Entity List action naming a US-listed issuer; retaliatory-tax or NRA withholding/estate-situs change advancing with dated T1+T2; IBKR confirms UAE account cannot trade SPXS.L; in-window Invesco notice for SPXS/CSPX/VUAA.", "fact_ids": ["S-F1", "S-F2", "S-F3", "C-F1", "V-F1"], "n_sources": 4}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No new BIS Entity List or chip rule 28 Nov-4 Dec; NVIDIA newsroom has no China/H200/Megaspeed item. MOFCOM's 1 Dec statement criticised the remote-access rule but announced no countermeasure (verified), and its only new export control (No. 63) covers legged robots. 10 Jan 2027 affiliates-rule cliff and 19 Nov IFR are background only. No T2 press checked.", "falsifier": "T1+T2 in-window evidence of a MOFCOM unreliable-entity action or countermeasure, a 1260H/NS-CMIC listing of a semis-chain parent, an adverse Megaspeed finding against NVDA, or a revoked H200 licence (-1); a pre-G20 deal extending the KL arrangement (+1).", "fact_ids": ["C-F1", "C-F2", "C-F6", "M-F1", "M-F2", "M-F3"], "n_sources": 3}], "open_threads": ["IBKR trading permission for SPXS.L and XNAS.L on the UAE account (buyable gate)", "RNS and issuer notices for held lines and same-index substitutes, 28 Nov-4 Dec", "MOFCOM countermeasure or unreliable-entity action over the BIS remote-access IFR", "NVDA Megaspeed investigation and H200 licence/revenue-share status", "Pre-G20 Miami signals, KL-arrangement extension and rare-earth No. 46/58 suspension", "Alibaba/Apex Entity List challenge and 1260H/NS-CMIC listings", "EU 22nd package adoption timing and annex contents", "Full UK 2 Dec Russia space package entries vs index constituents", "FTSE Russell/MSCI sanctions-related treatment notices", "Irish Finance Bill 2026 Seanad stage (8-16 Dec) fund provisions", "US Section 899 revival or NRA withholding / estate-situs changes", "UAE FATF status, CBUAE measures and AED/USD peg context (MAC05)", "UAE EOCN local terrorist list cabinet-resolution dates", "LSE/NYSE/Nasdaq unplanned outages in the window", "In-window T2 press coverage (explorers had no search budget)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
