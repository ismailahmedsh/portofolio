# Week pack EVT02: Fees, structure, strategy and cheaper substitutes (week 2026-W51b)

## Scope (pillars v3)
The agent detects and cites changes to:
- TER or sponsor fee, including the end of a bitcoin fee waiver;
- replication, securities lending, distribution policy, domicile and KID availability;
- options-income strategy (overwrite ratio, strike rule, ELN or listed options, payout frequency).
It also finds new same-index lines, such as a UCITS twin of a US-only product.
It seeds missing TERs from issuer KIDs: IB1T.L, BTCW.L, QYLD.L, QYLU.L and any other line with a blank ter column. This is required before the first order in their groups, and each probe is logged in CHANGELOG. Confirmed TER changes are appended to ter_history (CST01).
Output 1, line severity: an adverse confirmed change is 2. The cheaper-substitute trigger is computed by code: severity 1 when an eligible same-index substitute's CST10 is 10 bps or more lower, after US withholding and FIT12 headroom.
Output 2, group score from -2 to +2: adverse severity 1/2/3 gives -1/-2/-2 for the group. A confirmed fee cut, a cheaper same-index substitute or a new UCITS twin gives +1. Penalty-only in the line view.

Sources: Web search. Primary sources: issuer KIDs, prospectus supplements and notices, SEC 485 and 497 filings, justETF profiles (agent part verified by data test 1: iShares KID parsed, EDGAR J.P. Morgan ETF Trust filings listed, justETF profiles parsed). The code substitute trigger reads CST10 from v2_line_values.csv: verified for UCITS lines, unverified for US lines until those rows are added.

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window fee cut, exact-index twin or structural change on VWRA. UCITS VI liquidity-tool amendment to the Articles is umbrella-wide housekeeping; Investor Choice is proxy voting only. Cheapest all-world UCITS (BNP 0.06%, Xtrackers ALLW 0.07%) sit 7-8 bp below VWRA 0.14%, under the 10 bp trigger; Amundi ACWI II (0.10%) and Franklin ACWI IMI (0.07%) launched before the window. French LF 2027 new-reading text (Senate report 284, verified) and Irish bill carry no fund-level tax change. Confidence capped at low because the pillar did not saturate.", "falsifier": "An all-world UCITS cuts to 0.04% or below; Vanguard's post-AGM prospectus adds a levy or gate on ETF creations; VWRA OCF rises; or the final LF 2027 text or Conseil constitutionnel decision taxes foreign capitalising UCITS.", "fact_ids": ["VWRA-F1", "VWRA-F2", "VWRA-F5", "VWRA-F6", "VWRA-F7", "SWEEP-F2", "SWEEP-F3", "TAX-F3", "TAX-F8", "FR-F4"], "n_sources": 9}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "S&P 500 quarterly swap (LNG, ROIV in; ARE, MOS out, announced 4 Dec) and the Nasdaq-100 five-for-five reconstitution (verified T1) are routine with no methodology change. CSPX 0.07% and QQQM 0.15% (verified) unchanged; no cheaper S&P 500 or NDX UCITS twin, closure or fee cut found in window. SPXS ~0.12% all-in is pre-window background. Section 899 dormant, Pillar Two unchanged. Confidence capped at low (unsaturated).", "falsifier": "A confirmed SPXS swap-fee rise or counterparty change in the current supplement; a cheaper S&P 500 or NDX UCITS line announced 5-18 Dec; a Section 899 or retaliatory-tax revival.", "fact_ids": ["SP-F1", "SP-F2", "SP-F5", "NDX-F1", "NDX-F4", "TAX-F6", "TAX-F7"], "n_sources": 5}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Nasdaq-100 reconstitution (verified T1) removes Microchip and CoreWeave and adds Anthropic under Fast Entry; the >$12bn passive-demand estimate is pre-window and is funded by selling other constituents, so a within-group reshuffle. DWS 11 Dec notices (verified) leave XNAS fees, policy and replication unchanged: the replication change covers only an EM ESG fund and the manager swap is organisational. 10 Dec drawdown evidence is T3 only. Confidence capped at low (unsaturated).", "falsifier": "A T2 report tying the in-window rebound to a durable AI capex or financing driver; a capping or special-weight rule for Anthropic forcing material selling of mega-cap semis; US legislation changing non-resident estate or withholding rules.", "fact_ids": ["NDX-F1", "NDX-F2", "NDX-F3", "NDX-F9", "DWS-F2", "DWS-F5", "TAX-F7"], "n_sources": 6}], "open_threads": ["SPXS swap fee 0.07% vs 0.04% and counterparties in the current supplement", "Current TERs for SPY5, VUAA, HSPD, XSPU and UBS Core S&P 500 at a dated primary source", "Issuer-primary TER for CNDX, EQQU, Amundi Core NDX and the UBS NDX KID", "XNAS KIID dated 7 Dec 2026: ongoing charges and transaction costs", "Vanguard Funds plc AGM results and post-AGM prospectus (UCITS VI liquidity tools)", "Identity, AUM and LSE spread of the BNP Paribas 0.06% ACWI UCITS", "ALLW/ALLG LSE spread and ADV; current ACWD TER", "Final French LF 2027 text and Conseil constitutionnel decision", "OECD year-end guidance on discriminatory taxes", "Signing of the Irish Finance (No. 2) Act 2026", "Section 899 revival odds under new Ways and Means leadership", "Issuer press-release sweep and UCITS closures or mergers, 5-18 Dec (cut short)", "IBKR commission and FX notices (pricing page 403)", "Anthropic's starting Nasdaq-100 weight and reconstitution flows", "T1 confirmation of IB1T/BTCW TERs; QYLD KID cost breakdown (information only)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
