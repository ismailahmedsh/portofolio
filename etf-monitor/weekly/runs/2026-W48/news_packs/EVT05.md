# Week pack EVT05: Issuer, custodian and counterparty health (week 2026-W48)

## Scope (pillars v3)
The agent detects:
- issuers leaving the ETF business;
- changes of custodian, administrator or vault, and incidents at a bitcoin custodian or prime broker (each triggers a DUR02 re-check);
- swap, securities-lending and ELN counterparty downgrades, defaults or incidents;
- credit events at an ETP issuer;
- regulatory sanctions on an issuer, depositary or trustee.
It also keeps each issuer's closure and merger record. A finding applies to every line of that issuer or custodian.
Output 1, severity: penalty-only. Severity 2 or more blocks deposits at once, and an impairment of 5% or more of NAV triggers S1.
Output 2, group score from -2 to +2: severity 1/2/3 gives -1/-2/-2 for each group whose held or chosen line is affected. A group in which the incident hits most lines, such as a shared bitcoin custodian, gets -2 at severity 2 or more. A confirmed improvement, such as a second custodian added or segregation strengthened, gives +1.

Sources: Web search. Primary sources: notices from the Central Bank of Ireland, CSSF, FCA, SEC, FINRA and Jersey FSC; issuer and custodian releases; rating-agency actions.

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No issuer, depositary, administrator, sanction, merger, closure or securities-lending event for VWRA, FWRA, ACWD, VT or ACWI in 14-20 Nov 2026. Vanguard Funds plc notices (Investor Choice proxy programme, AGM circular with KPMG re-appointment and UCITS VI liquidity-tool Articles) are routine governance and predate the window. CBI and CSSF feeds for the window show no action against a depositary or ManCo. Confidence capped at low because the pillar stopped unsaturated.", "falsifier": "A Vanguard Funds plc or Invesco Markets II plc notice dated 14-20 Nov that changes the depositary or administrator; a CBI sanction on Vanguard Group (Ireland) or its depositary; or a securities-lending loss.", "fact_ids": ["A1", "A2", "A3", "A4", "A5", "E1", "E5"], "n_sources": 4}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No downgrade, default or incident at likely SPXS swap counterparties, and no structural notice for SPXS, CSPX, VUAA, SPY5, HSPD or XSPU in the window. In-window Xtrackers notices are Borsa Italiana delistings of non-S&P 500 classes (verified on the DWS notice page). IBKR fell about 13% on the week (-5.90% on 20 Nov, verified), but peers fell as much or more (HOOD -9.44%, COIN -6.34%) alongside QQQ -5.67%, and no 8-K, SEC or FINRA action names IBKR (FINRA page verified). Confidence low: unsaturated pillar, SPXS counterparties unnamed, issuer RNS feeds not checked line by line.", "falsifier": "An IBKR regulatory action or client-asset incident dated 14-20 Nov behind the share drop; an Invesco notice of a swap counterparty change or reset; or a downgrade or default at an SPXS counterparty bank.", "fact_ids": ["B1", "B3", "B7", "C3", "D1", "D2", "D5", "D8", "D9", "D10", "E1", "E6"], "n_sources": 8}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No issuer, depositary, index-licence or sanction event for XNAS (DWS/Xtrackers), CNDX or EQQU. CNDX page shows a normal 20 Nov NAV with no notice; the DWS notice page for the window names no Nasdaq-100 fund; the DWS rebrand keeps Xtrackers and names no ManCo or depositary change. Confidence low: unsaturated pillar and Invesco RNS feed for the window not checked directly.", "falsifier": "An Xtrackers IE plc or Invesco Markets plc shareholder notice dated 14-20 Nov affecting a Nasdaq-100 line, or a BaFin, CBI or CSSF action against DWS.", "fact_ids": ["B3", "C1", "C6", "E1"], "n_sources": 3}], "open_threads": ["IBKR share fall on 16-20 Nov 2026 (about -13%): cause unverified; peer moves suggest sector beta, but no IBKR-specific explanation confirmed", "Issuer RNS feeds for 14-20 Nov not checked line by line (Invesco Markets plc and II, iShares, SPDR, HSBC)", "SPXS swap counterparty list not named in the factsheet", "Which IBKR entity holds the owner's UAE account after the IBUK to IBIE migration (investor-protection scheme)", "Background, outside window: S&P France review 27 Nov and SocGen spillover; Vanguard Funds plc AGM 10 Dec results"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
