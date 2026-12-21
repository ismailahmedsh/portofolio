# Week pack EVT07: Sanctions, capital controls and market access (gate) (week 2026-W51b)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "EU 22nd package (17 Dec, verified on Commission page) hits Russian banks, shadow fleet and third-country intermediaries in Turkiye, Serbia, UAE, Thailand, India; no China/HK or index-constituent parent named. OFAC 5-18 Dec had no Russia/China designations; the 21 Dec OFAC notice (verified) is a Bahamas narcotics network. BIS 18 Dec rule (verified) hits diversion intermediaries. No change to world-equity market access or the AED-to-USD funding path. Confidence capped low: pillar unsaturated; FATF/Irish-tax threads unverified.", "falsifier": "OJ annex names a listed China/HK/India parent; FTSE Russell/MSCI deletion notice; MOFCOM unreliable-entity or rare-earth countermeasure; UAE grey-listed; Finance Act 2026 changes Irish UCITS tax.", "fact_ids": ["EU-F2", "EU-F3", "EU-F4", "EU-F5", "OFAC-F7", "FR-F1", "BIS-F1", "EUX-F2", "UAE-F5"], "n_sources": 6}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No in-window OFAC, BIS or EU action touches an S&P 500 constituent; OFAC Russia items were licence amendments (GL 55G, 115E, 131M - 131M verified). The 17 Dec rally is attributed by CNBC (verified) to Oracle earnings/AI relief, not market access. NRA withholding, estate situs and IBKR gate remain unverified. Confidence capped low (unsaturated).", "falsifier": "Chinese retaliation against US mega-caps; S&P DJI sanctions-treatment notice; Section 899-style surcharge advancing; confirmed IBKR restriction on SPXS.L for UAE residents.", "fact_ids": ["OFAC-F7", "OFAC-F8", "OFAC-F9", "ATTR-F1", "ATTR-F3", "ATTR-F4", "BIS-F1"], "n_sources": 4}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Verified: BIS 18 Dec rule adds 47 entities (Megaspeed Indonesia, Aolani, ZData etc.) for chip diversion and remote compute; BIS 15 Dec IFR adds worldwide controls on BSPD/Cryo-ECAD without naming China. Both tighten enforcement at the margin without reaching lawful revenue of Nasdaq-100 semis. Lutnick 17 Dec testimony and Nvidia 8-K contain no H200/China licence action; no MOFCOM December countermeasure found in verifier search. 17 Dec rebound earnings-driven. Confidence capped low (unsaturated).", "falsifier": "T2-confirmed H200 China licence revocation or halt; Entity listing of a major Chinese designer, Alibaba or a foundry; MOFCOM countermeasure against US chip firms; EU Annex IV listing of China/HK distributors tied to listed issuers.", "fact_ids": ["BIS-F1", "BIS-F2", "BIS-F4", "BIS-F5", "BIS-F8", "LUT-F2", "LUT-F6", "ATTR-F1", "ATTR-F2"], "n_sources": 5}], "open_threads": ["IBKR permission for SPXS.L/XNAS.L on a UAE-resident account (gate), unverified for 2 weeks", "RNS/issuer notices 5-18 Dec for SPXS/CSPX/SPY5/HSPD/XSPU/XNAS/EQQU/FWRA/ACWD (VWRA, VUAA, CNDX checked: NAV only)", "Irish Finance Bill 2026 Seanad/signing and UCITS provisions", "US Section 899 / NRA withholding / estate-tax situs of US ETFs", "MOFCOM response to the 18 Dec BIS Entity List additions (verifier search found none through 19 Dec)", "T2 confirmation of any NVDA H200 China halt", "EU 22nd package OJ annex names; index-provider sanctions notices", "UK OFSI designations 5-18 Dec", "Alibaba/Apex Entity List challenge status", "LSE/NYSE/Nasdaq outages 5-18 Dec; Nasdaq holiday calendar", "Buyer of Lukoil International under GL 131M", "FinCEN UBL-UAE final rule after ~4 Jan 2027 comment close"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
