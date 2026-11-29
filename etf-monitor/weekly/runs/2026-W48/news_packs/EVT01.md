# Week pack EVT01: Fund corporate actions (week 2026-W48)

## Scope (pillars v3)
The agent scans held lines, shortlisted lines and same-index substitutes, in every wrapper, for:
- closure, merger, liquidation or trust termination;
- share-class conversion, delisting, ISIN or ticker change, share split;
- loss of the USD or primary-exchange line;
- a fund converting into a leveraged or single-stock product.
For US funds this includes SEC 497 supplements and N-14, N-8F and 8-K filings; for ETPs, issuer redemption notices.
Output 1, line severity: 0 none, 1 watch, 2 review (confirmed notice), 3 act. Two dated, cited sources are required, and a primary source for severity 2 or more. Penalty-only in the line view (50/40/25/0). Severity 2 or more blocks deposits at once and feeds S1.
Output 2, group score from -2 to +2, in news_log.csv. It comes from the severity of the group's held line, or its CST10-chosen line if none is held, through the map 0/1/2/3 to 0/-1/-2/-2. A group with an eligible substitute ready under DUR06 is scored one step less negative. A confirmed favourable action, such as a merger into a cheaper same-index line, scores +1.

Sources: Web search. Primary sources: issuer notices, investegate.co.uk RNS (daily NAV notices filtered out), SEC EDGAR 497, N-14, N-8F and 8-K filings, and ETP issuer notices.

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Chosen world line VWRA.L: issuer RNS feed 14-20 Nov shows only NAV notices (A3/D2, verifier-confirmed). The 10 Nov Investor Choice notice is proxy-voting only and pre-window (A1, A2). Substitutes clean: VT has no EDGAR filing since 9 Oct (A6, confirmed), ACWI's in-window 497s concern other funds (A4, confirmed; A5), ACWD shows no RNS (A7). FTSE and MSCI reviews are routine (A8-A10). Severity 0 maps to 0. Confidence capped at low because the pillar did not saturate.", "falsifier": "An in-window Vanguard Funds plc or substitute-issuer notice on VWRA.L (share-class conversion, merger, switch to a capped index, loss of the USD/LSE line) not yet surfaced.", "fact_ids": ["A1", "A2", "A3", "D2", "A4", "A5", "A6", "A7", "A8", "A9", "A10", "A11", "R2-1"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Chosen line SPXS.L: Invesco Markets plc RNS feed 14-20 Nov shows only NAV items (D1, verifier-confirmed). SPYM name unchanged in the 497 filed 18 Nov (B1, confirmed). IVV-family 497s concern other funds (B4, confirmed). VUAA and HSPD RNS are NAV-only (E2, E3). VOO and SPY filed nothing on EDGAR in the window (G2, G3). The iShares plc Dist rename (B3, 13 Nov) affects only CSPX's sibling class. Treasury shows no US-Ireland treaty change (H1, H2). Severity 0 maps to 0. Confidence is low because the pillar did not saturate.", "falsifier": "A non-NAV Invesco Markets plc notice on SPXS (swap counterparty, fee, merger, line removal) dated in the window, or a signed US-Ireland treaty protocol changing the 15% dividend rate.", "fact_ids": ["D1", "B1", "B3", "B4", "B7", "E2", "E3", "G2", "G3", "H1", "H2"], "n_sources": 6}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "EVT01 scores corporate actions only. Chosen line XNAS.L: no DWS notice found, but the Xtrackers (IE) plc RNS feed showed an empty table (D3), so the line is unverified. Substitutes clean: CNDX's RNS is NAV-only (E1, verifier-confirmed) and its NAV is shown for 20 Nov (C9). EQQQ's RNS is NAV-only (E4). QQQM's trust filed only an N-CEN (G1, G4). QQQ has no November filings (C8). The explorer's -1 rested on the Nvidia probe, CEO turnover and the selloff (C1-C7), which are NWS-pillar items, so it is not carried. Severity 0 maps to 0. Confidence is low because the pillar did not saturate and the XNAS feed is open.", "falsifier": "A DWS/Xtrackers notice for XNAS.L dated 14-20 Nov (merger, ISIN or share-class change, LSE USD line removal), or a Nasdaq-100 rule change that would make the UCITS lines unworkable.", "fact_ids": ["C8", "C9", "D3", "E1", "E4", "G1", "G4"], "n_sources": 5}], "open_threads": ["XNAS.L (Xtrackers (IE) plc) RNS for 14-20 Nov is not verified because the Investegate table was empty. XNAS is a shortlisted line.", "FWRA.L (Invesco Markets II) RNS is not verified because the page redirected.", "SPY5.L / XSPU.L have no usable RNS view.", "Confirm the iShares Dist rename took effect on about 27 Nov and that ISIN-based mapping keeps CSPX separate.", "Watch the Vanguard Funds plc prospectus addendum for the risk that VWRA moves to a capped index.", "The Nasdaq-100 December reconstitution is expected around 11 Dec. It is routine, so it gets no severity unless the rules change.", "The date and status of the reported US-Ireland treaty renegotiation are unknown. Treasury shows no signed document.", "Handed to the NWS pillars: the Nvidia SEC probe, Huang's resignation and reinstatement, and the 19-20 Nov selloff. QQQ's 1w +2.37% also needs to be reconciled with that selloff."]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
