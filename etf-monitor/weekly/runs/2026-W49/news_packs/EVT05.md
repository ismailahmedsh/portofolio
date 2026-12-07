# Week pack EVT05: Issuer, custodian and counterparty health (week 2026-W49)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window incident was found at the VWRA custodian, issuer or depositary. IBKR has no 8-K for 21-27 Nov (IB-F1 and IB-F2, both re-verified). VWRA's RNS shows only daily NAV notices for 23-27 Nov (WE-F1, re-verified). The CBI took no enforcement action against a ManCo or depositary (WE-F2, WE-F3). Q3 capital was ample (IB-F3). With no severity of 1 or more tied to a confirmed incident, the score stays at the default 0. Confidence is capped at low because the pillar is unsaturated.", "falsifier": "Any of these, dated 21-27 Nov: an IBKR 8-K or regulatory or rating action, a client-asset or outage incident, or a Vanguard Funds plc notice changing the depositary or administrator.", "fact_ids": ["IB-F1", "IB-F2", "IB-F3", "IB-F5", "WE-F1", "WE-F2", "WE-F4", "TR-F1", "TR-F2"], "n_sources": 4}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "There is no custodian event (IB-F1, IB-F2). On 27 Nov S&P affirmed France at A+ and moved the outlook to negative; it did not downgrade (FR-F1, re-verified). That lowers near-term spillover risk to SocGen and BNP as SPXS swap counterparties. No Invesco Markets plc notice was found (IS-F7). Score stays at 0.", "falsifier": "A SocGen or BNP rating action dated in the window, an Invesco Markets plc RNS changing SPXS swap counterparties or collateral, or a confirmed IBKR incident.", "fact_ids": ["IB-F1", "IB-F2", "FR-F1", "FR-F2", "FR-F4", "IS-F7"], "n_sources": 4}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No custodian incident affects NVDA or XNAS (IB-F1, IB-F2). The latest Xtrackers notice is dated 17 Nov and does not concern the Nasdaq 100 fund (IS-F4, IS-F5). The DWS-to-Deutsche AM rebrand is branding only, and fund names are unchanged (EVT05-W48-F1, IS-F6). Score stays at 0.", "falsifier": "An XNAS.L notice of a merger or ManCo change, or an IBKR or LSE venue incident affecting access to NVDA or XNAS, dated 21-27 Nov.", "fact_ids": ["IB-F1", "IB-F2", "IS-F4", "IS-F5", "EVT05-W48-F1", "IS-F6"], "n_sources": 3}], "open_threads": ["Confirm the IBKR legal entity on the account statement (IBUK, IB LLC or IBIE) and which protection scheme applies", "No T1 or T2 explanation for the IBKR share fall on 16-20 Nov; check FINRA, FCA and CBI actions and rating actions", "SocGen and BNP rating actions after the France outlook change; the SPXS swap counterparty list is still unnamed", "Issuer RNS for SPXS, CSPX, VUAA, EQQU and CNDX for 21-27 Nov not checked", "LSE venue incident check was limited", "Vanguard Funds plc AGM on 10 Dec (background)", "IBKR November metrics due about 1-2 Dec; Nasdaq-100 reconstitution in December (after the window)"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
