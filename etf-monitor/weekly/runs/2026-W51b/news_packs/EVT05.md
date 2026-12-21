# Week pack EVT05: Issuer, custodian and counterparty health (week 2026-W51b)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "There is no adverse issuer, custodian or depositary event for VWRA.L in the window: Vanguard Funds plc RNS releases are NAV-only (including on the 10 Dec AGM date), and the CBI, SEC, FCA and CSSF show no sanction on BBH, State Street, Northern Trust or BNY between 5 and 18 Dec. IBKR's capital is above $24bn, it has filed no 8-K since 15 Oct, and its in-window releases are product launches. Verifier: score unchanged; confidence lowered from medium to low because the pillar is unsaturated.", "falsifier": "Any of these: an in-window CBI action on Vanguard's depositary or administrator; an AGM resolution changing service providers or terminating the sub-fund; an IBKR fine, downgrade, outage or client-asset incident; an Irish change to exit tax or deemed disposal that affects non-resident holders.", "fact_ids": ["VAN-F1", "VAN-F2", "TAX-F1", "TAX-F2", "TAX-F3", "TAX-F4", "IBKR-F2", "IBKR-F6", "IBKR-F7"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No structural RNS for SPXS.L, CSPX.L or SPY5.L was found; the iShares VII RNS releases are NAV-only. S&P's last action on SG (1 Dec, before the window) leaves it at A/A-1 Stable, and the claimed affirmation PDF could not be confirmed (403). The SPXS counterparty list is still unverified. No US change to NRA withholding or the estate exemption surfaced (the IRS $60k threshold is unchanged). The 9 Dec Fed hike was hawkish, so the outperformance has no issuer-health explanation.", "falsifier": "Any of these: an in-window downgrade below A- of an actual SPXS swap counterparty, or a change to SPXS collateral; a CSPX or SPY5 notice of a fee, index or domicile change; a US action on section 871 withholding or the $60k NRA estate threshold.", "fact_ids": ["SPX-F1", "SPX-F2", "NVDA-F10", "NVDA-F11", "TAX-F2", "IBKR-F7", "ISH-F2", "NRA-F1"], "n_sources": 6}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "NVDA (held) is the one adverse event. The 8-K and 10-Q of 9 Dec confirm Code-of-Conduct violations by the CEO, material weaknesses, withdrawn reliance on the FY26 ICFR report, SEC/DOJ/Commerce/state probes, and export-control fines that are 'reasonably possible and could be material'. There is no restatement and buybacks continue. This is handled at line level by NVDA severity 2 (blocks new buys). XNAS.L is cleared: the 1 Dec notices cover two thematic funds only, and the 11 Dec umbrella notice is organisational. Verifier note: the lead said there was no T2 source, but a Washington Post piece (5 Dec, via ADN) does confirm the story. That would let synthesis consider -1, but a verifier only lowers scores, so the score stays at 0, flagged.", "falsifier": "A DOJ, BIS or Commerce enforcement action, licence suspension or restatement at NVDA (would justify -1 and NVDA severity 3); or an Xtrackers notice that changes the XNAS.L index, fee or structure.", "fact_ids": ["NVDA-F3", "NVDA-F5", "NVDA2-F1", "NVDA2-F3", "NVDA2-F4", "NVDA2-F10", "XN2-F1", "XN2-F4", "XN-F4", "XN-F5"], "n_sources": 6}], "open_threads": ["Escalation thread: any DOJ, BIS or Commerce enforcement or licence action against NVDA (would raise severity to 3 and support a tech_ai_semis score of -1).", "SPXS.L swap counterparty list (Invesco Markets plc report), and confirmation of the S&P 1 Dec French bank actions from an accessible source.", "IBKR entity and protection scheme for a UAE resident (IB LLC/SIPC vs IB UK/FSCS vs the DIFC branch); any FINRA or DFSA action from 5 to 18 Dec.", "Irish Finance Act 2026 enactment and any change to deemed disposal; US section 871 withholding or NRA estate changes.", "Vanguard Funds plc AGM result and the depositary named in the prospectus.", "US large-cap and tech outperformance in W51 is not explained by issuer health; pass to the market leads.", "Jersey FSC and the CBI prohibition-notice pages were not checked."]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
