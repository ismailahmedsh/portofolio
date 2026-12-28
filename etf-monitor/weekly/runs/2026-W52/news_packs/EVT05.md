# Week pack EVT05: Issuer, custodian and counterparty health (week 2026-W52)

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
{"group_scores": [{"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Synthesis W51b: set from -1 to 0 (de-duplication). Kept at -1 with confidence low (the pillar is unsaturated). The verifier confirmed four in-window sources for the policy and enforcement turn around Nvidia, the group's largest weight and a held line. They are AP/PBS (20 Dec: the Senate passed the export trio without objection), the Senate LIS floor log (S. 6088 passed by UC), the Warren/Banking release (20 Dec) and AFP/France24 (21 Dec: Singapore appointed an inspector into Megaspeed). The adverse issuer background (ICFR material weaknesses, PwC ICFR opinion no longer to be relied upon, DOJ grand-jury subpoena, multi-agency probes) is confirmed verbatim in the 10-Q, but that filing is dated 9 Dec, outside the window. EDGAR shows no new NVDA 8-K in 19-21 Dec. No issuer-health event was found for the Nasdaq-100 trackers. The House vote outcome is unknown.", "falsifier": "Any of these: the House stalls or materially dilutes S. 6088; the probes stay narrow (no indictment, restatement or BIS denial order) and the board settles the Senate Banking request without new disclosure; AI-accelerator export guidance from Nvidia or hyperscalers is unchanged after enactment.", "fact_ids": ["EVT05-NVDA-F11", "EVT05-NVDA-F12", "EVT05-LEG-F1", "EVT05-LEG-F5", "EVT05-NVDA-F7", "EVT05-NVDA-F2", "EVT05-NVDA-F3", "EVT05-NVDA-F4", "EVT05-NDX-F1"], "n_sources": 8}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "0 held; confidence lowered from high to low because the pillar is unsaturated. No depositary, custodian, counterparty or tax change was found in the window. The BBH depositary is unchanged per the 15 Oct prospectus. OCC (17 Dec), Fed (to 17 Dec) and CBI (December) enforcement items name no custodian bank. IBKR filed no 8-K in the window (verifier-confirmed). The JFSC check and the Vanguard AGM result are still open.", "falsifier": "Any of these: an in-window RNS or regulator notice of a depositary change or a sanction on BBH or another custodian; an IBKR regulatory or client-asset incident; an Irish change affecting non-resident declarations.", "fact_ids": ["EVT05-VAN-F2", "EVT05-VAN-F6", "EVT05-CUST-F2", "EVT05-CUST-F3", "EVT05-IBKR-F1", "EVT05-IBKR-F6", "EVT05-TAX-F1"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "0 held; confidence lowered from medium to low because the pillar is unsaturated. No issuer, custodian or counterparty event was found for SPXS.L, CSPX.L, SPY5.L or VUAA.L. The 21 Dec S&P rebalance is routine. The SPXS swap counterparties are still unnamed, and no 1 Dec French-bank rating action was found. US NRA withholding and the $60k estate threshold are unchanged. IBKR shows no in-window 8-K.", "falsifier": "Any of these: a named SPXS.L counterparty with an adverse rating action; an RNS on an S&P 500 line; a change to NRA dividend withholding or the estate exemption.", "fact_ids": ["EVT05-SPX-F1", "EVT05-SPX-F3", "EVT05-SPX-F4", "EVT05-IBKR-F1", "EVT05-TAX-F5", "EVT05-TAX-F6"], "n_sources": 6}], "open_threads": ["House vote on S. 6088 on 21 Dec (suspension, voice or roll call) and presidential signature. This could move tech_ai_semis either way.", "Nvidia in-window T1 escalation: an 8-K, Senate Banking subpoena vote (deadline 29 Jan), DOJ action, or a BIS denial order on Megaspeed. Any of these could restore NVDA severity to 2 or more.", "SPXS.L named swap counterparties (Invesco Markets plc report).", "IBKR regulator and incident checks (FINRA BrokerCheck dates, DFSA, FCA) and the account entity.", "Body of the 1 Dec Xtrackers (IE) plc RNS (XNAS.L).", "JFSC December enforcement; Vanguard Funds plc AGM result RNS.", "Irish Finance (No. 2) Act enactment (low priority)."]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
