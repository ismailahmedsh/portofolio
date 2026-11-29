# Week pack EVT02: Fees, structure, strategy and cheaper substitutes (week 2026-W48)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No TER, replication, distribution or KID notice in the 14-20 Nov window for VWRA, FWRA, ACWD, VT or ACWI. The VWRA OCF cut to 0.14% (Jul) and the ACWD cut to 0.12% (Jun) are background. ACWD tracks a different index and is only 2bp cheaper. US withholding and estate-tax rules are unchanged: in-window Treasury and IRS null checks found nothing on Section 899, 871 or NRA estate tax. Confidence is capped at low because the pillar did not saturate.", "falsifier": "A Vanguard or Invesco notice dated 14-20 Nov changing VWRA or FWRA structure; a confirmed same-index FTSE All-World UCITS at least 10bp cheaper; or a Section 899 revival or challenge to Irish treaty access in the window.", "fact_ids": ["W1:F1", "W1:F2", "W1:F3", "W1:F4", "T:F1", "T:F4", "T:F5", "R2:F1", "R3:F2"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Verified: Trackinsight, with AUM as of 20 Nov, shows the SPXS TER still at 0.05% and 'No content available for this fund'. No TER or structure notice for the S&P 500 UCITS substitutes in the window. 871(m) is unchanged after Notice 2026-61 (background), and the IRS 16-18 Nov releases contain nothing on withholding (verified). Confidence is capped at low because the pillar did not saturate and the issuer-level Invesco check is still outstanding.", "falsifier": "An Invesco Markets plc notice in the window changing the SPXS swap fee, counterparties or replication; a TER cut of 10bp or more on an S&P 500 UCITS line; or 871(m) or Section 899 legislation in the window.", "fact_ids": ["S:F1", "S:F2", "S:F3", "S:F4", "S:F5", "T:F5", "T:F6", "T:F7", "R2:F2"], "n_sources": 6}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "XNAS is unchanged at a 0.20% TER with physical full replication, and no DWS, iShares or Invesco notice was found in the window. The cheaper-twin evidence conflicts: an undated T3 table gives 0.13% (7bp below), while justETF gives Amundi Core Nasdaq-100 Swap at 0.22%. Either way it is below the 10bp trigger. The US fee war is background (2 Nov). Confidence is capped at low because the pillar did not saturate and the DWS issuer page was not checked.", "falsifier": "A DWS notice in the window cutting the XNAS TER or changing its replication; a confirmed same-index UCITS line at least 10bp cheaper than XNAS; or an Invesco EQQQ/EQQU fee response dated 14-20 Nov.", "fact_ids": ["N:F1", "N:F2", "N:F3", "N:F4", "R3:F1", "R3:F3", "R3:F4"], "n_sources": 3}], "open_threads": ["Issuer-level notices 14-20 Nov for XNAS (DWS) and SPXS (Invesco Markets plc): the DWS page was empty and the Invesco PDF returned 404, so these are unchecked.", "Section 899 / Pillar Two side-by-side and NRA estate-tax legislation as of mid-Nov 2026: the Treasury, IRS and Ways and Means null checks are clean, but there is no news-search confirmation.", "Issuer-confirmed TERs for the Amundi and UBS Nasdaq-100 UCITS and the FTSE All-World twins: the conflicting 0.13% and 0.22% figures need resolving from the KIDs.", "SPXS swap fee conflict (0.04% vs 0.07%) across Invesco documents.", "Confirm the BTCW TER from the KID (0.15% vs 0.35%); IB1T and QYLD KID ongoing costs for TER seeding.", "Invesco EQQU UCITS fee response to the US Nasdaq-100 fee war."]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
