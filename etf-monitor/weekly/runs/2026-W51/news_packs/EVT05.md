# Week pack EVT05: Issuer, custodian and counterparty health (week 2026-W51)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Nothing adverse for VWRA.L custody or issuer health in the window. Vanguard Funds plc filed only NAV RNS (VAN-F1), EDGAR shows no IBKR 8-K (IBKR-F1, verified), and there was no CBI, FCA, CSSF or SEC depositary sanction (VEN-F1 to F5; F1 verified). Custody health does not drive 1-3 month return. Confidence is capped at low because the pillar did not saturate.", "falsifier": "Any of these in the window: an IBKR client-asset incident, enforcement action or downgrade; a CBI action or depositary change at Vanguard; an LSE or IBKR outage; or an Irish or UK tax change on Irish UCITS ETFs.", "fact_ids": ["IBKR-F1", "IBKR-F2", "IBKR-F3", "VAN-F1", "VAN-F2", "VAN-F3", "VEN-F1", "VEN-F2", "VEN-F3", "VEN-F5", "VEN-F6"], "n_sources": 8}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No IBKR 8-K (IBKR-F1). No SEC custodian enforcement (VEN-F4). No NRA estate-tax or withholding change surfaced (VEN-F6). On counterparties, S&P kept SocGen (A, Stable, 01/12/2026) and BNP (A+, Stable, 30/11/2026) stable after the France outlook change (E5R2-F1, F3; verified). The SPXS counterparty list is still unconfirmed.", "falsifier": "An SPXS RNS changing swap counterparties or collateral; a SocGen or BNP downgrade; or a change to the US$60k NRA estate exemption or the 30% withholding.", "fact_ids": ["IBKR-F1", "IBKR-F2", "VEN-F4", "VEN-F6", "E5R2-F1", "E5R2-F2", "E5R2-F3"], "n_sources": 6}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No IBKR custody incident (IBKR-F1, F2) and no depositary or venue sanction (VEN-F2 to F5). The Xtrackers (IE) plc notice of 1 Dec on XNAS.L is still unread. The DWS to Deutsche AM rebrand is live (XTR-F1), so the notice may be a rename. That would only matter for the choice of vehicle.", "falsifier": "The 1 Dec notice announces a merger, termination, delisting or index change for XNAS. Or an NVDA corporate action or depositary problem hits the Nasdaq-100 lines.", "fact_ids": ["IBKR-F1", "IBKR-F2", "VEN-F2", "VEN-F3", "VEN-F4", "VEN-F5", "XTR-F1"], "n_sources": 6}], "open_threads": ["XNAS.L: content of the Xtrackers (IE) plc notice of 1 Dec 2026, and whether the ManCo was renamed", "SPXS.L: swap counterparty list and collateral", "IBKR: November metrics, enforcement or ratings, the 16-20 Nov share fall, and the entity and protection scheme for a UAE client", "Irish, UK and US tax changes (bear on domicile choice and the US$60k cap)", "LSE and IBKR outage check (carried over)", "RNS for EQQU, FWRA, CSPX and SPY5, and the Vanguard AGM agenda for 10 Dec", "NVDA corporate events", "Vanguard Funds plc depositary and administrator (from the prospectus)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
