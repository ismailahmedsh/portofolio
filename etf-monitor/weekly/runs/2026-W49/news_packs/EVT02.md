# Week pack EVT02: Fees, structure, strategy and cheaper substitutes (week 2026-W49)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Verifier-confirmed VWRA issuer page (NAV at closure 27 Nov 2026): OCF 0.14%, physical sampling, LSE listing intact, no notice. Only pending item is the 10 Dec AGM (T1 circular, 6 Nov) conforming Articles to UCITS VI liquidity tools; the 10% gate shown is a standard primary-market (AP) gate. Cheaper twin Xtrackers 1C 0.07% is 7 bp below, under trigger. Fees/structure affect line choice, not return vs world. Confidence capped low (pillar unsaturated).", "falsifier": "Post-AGM prospectus introduces swing pricing, anti-dilution levies or a new gate affecting VWRA dealing; a Vanguard fee/structure notice; or Section 899 revival.", "fact_ids": ["EVT02-T1-F1", "EVT02-T1-F2", "EVT02-T1-F9", "EVT02-T6-F1", "EVT02-T9-F2", "EVT02-T4-F1", "EVT02-T4-F2"], "n_sources": 5}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No in-window fee, counterparty or replication notice for SPXS or S&P 500 UCITS peers (DWS/Invesco null checks). SPXS all-in 0.12% (issuer factsheets Sep 2025/Jun 2026) vs SPY5 0.03% (9 bp, under trigger), and third-party return data show SPXS ahead of SPY5/CSPX over 2025 and 3y via the gross-TR swap. VUAA 0.07%, HSPD 0.09%; SPY waiver to 1 Feb 2027. Background only; no bearing on S&P 500 return vs world. Confidence capped low.", "falsifier": "A dated 21-27 Nov Invesco or State Street notice changes a fee or replication, or Congress moves on Section 899 after a partner backs away from side-by-side.", "fact_ids": ["EVT02-T2-F1", "EVT02-T2-F2", "EVT02-T2-F7", "EVT02-T2-F10", "EVT02-T2-F11", "EVT02-T8-F1", "EVT02-T8-F6", "EVT02-T10-F3", "EVT02-T4-F3"], "n_sources": 7}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No in-window development on Nasdaq-100 fundamentals, policy or flows. XNAS 0.20% physical; cheapest twins (UBS, Amundi Core) 0.13% across several third-party sources, 7 bp below XNAS, under the 10 bp trigger. Amundi 0.22% is the hedged/swap classes. EQQQ/CNDX 0.30%. DWS notice index shows no XNAS notice. Confidence capped low.", "falsifier": "UBS KID shows 0.10% (selection issue only), an issuer-confirmed in-window Nasdaq-100 UCITS structural change, or France/EU rejects side-by-side relief.", "fact_ids": ["EVT02-T3-F1", "EVT02-T3-F2", "EVT02-T3-F4", "EVT02-T3-F6", "EVT02-T3-F7", "EVT02-T7-F1", "EVT02-T7-F3", "EVT02-T10-F1"], "n_sources": 6}], "open_threads": ["UBS Nasdaq-100 Acc KID ongoing charges (0.13% vs rumoured 0.10%)", "SPXS 2026 supplement and realised tracking difference vs SPY5/CSPX", "Post-AGM (10 Dec) Vanguard prospectus: any swing pricing/anti-dilution levy on VWRA", "Invesco RNS/shareholder notices for SPXS 21-27 Nov not found at T1", "IBKR pricing, FX and KID-access pages returned 403", "France Finance Bill amendment I-2770 final vote; condition for Section 899 revival", "Xtrackers FTSE All-World 1C 0.07% issuer confirmation", "BTCW waiver ends 31 Dec 2026; IB1T extension press release not found (crypto excluded)", "Global X ICAV supplementary prospectus of 1 Oct 2026 not read"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
