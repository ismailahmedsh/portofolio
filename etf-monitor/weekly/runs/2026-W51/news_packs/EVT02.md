# Week pack EVT02: Fees, structure, strategy and cheaper substitutes (week 2026-W51)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window fee, structure or exposure change for VWRA. Investor Choice is proxy-voting only; the 10 Dec AGM UCITS VI resolution is enabling only and the 10% primary-market gate already exists. OCF 0.14% vs Xtrackers FTSE All-World 1C 0.07% (7 bp, below the 10 bp trigger), ACWD 0.12%, SPYI 0.17%. Senate PLF debate 8-9 Dec (verified) and no Ways and Means / Treasury Section 899 signal (verified). Confidence capped at low because the pillar stopped unsaturated.", "falsifier": "Post-AGM prospectus activates swing pricing/ADL affecting secondary pricing; VWRA OCF change; a liquid all-world UCITS line at 0.04% or below; French Senate/CMP text or OECD breakdown revives Section 899.", "fact_ids": ["EVT02-R1-VWRA-F1", "EVT02-R1-VWRA-F2", "EVT02-R1-VWRA-F4", "EVT02-R1-VWRA-F5", "EVT02-R1-VWRA-F6", "EVT02-R1-VWRA-F7", "EVT02-R1-VWRA-F9", "EVT02-R1-VWRA-F10", "EVT02-R1-TAX-F1", "EVT02-R1-TAX-F2", "EVT02-R2-OECD-F1"], "n_sources": 8}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No in-window fee change or notice for SPXS, SPY5, CSPX or VUAA (0.05/0.03/0.07/0.07%); HSPD 0.09%, XSPU 0.15%. SPY 0.0945% cap runs to 1 Feb 2027 (US-listed only). No IRS/Treasury/Ways and Means action on withholding or Section 899 in window. Few-bp fee items do not move 1-3 month relative returns. Confidence capped at low (unsaturated; SPXS supplement and realised TD unverified).", "falsifier": "Invesco RNS/supplement in window changes SPXS TER, swap fee or counterparties; SSGA/iShares/Vanguard cut S&P 500 UCITS TERs; Section 899 revival or withholding change on Irish funds.", "fact_ids": ["EVT02-R1-SPXS-F1", "EVT02-R1-SPXS-F3", "EVT02-R1-SPXS-F5", "EVT02-R1-SPXS-F6", "EVT02-R1-SPXS-F7", "EVT02-R1-SPXS-F10", "EVT02-R1-TAX-F3", "EVT02-R1-TAX-F4", "EVT02-R2-SWEEP-F1", "EVT02-R2-SWEEP-F2"], "n_sources": 7}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No Nasdaq-100 UCITS fee cut or new same-index line in window. UBS at 0.13% (verifier confirmed on finanzen.net, price stamp 04.12.26); rumoured 0.10% not supported. Amundi Core 0.13% (tiny), XNAS 0.20%, CNDX/EQQQ/EQAC 0.30%, QQQ 0.18%. XNAS gap to cheapest 7 bp, below trigger. Confidence capped at low (UBS KID and DWS notice not retrieved).", "falsifier": "UBS KID shows ongoing charges of 0.10% or lower, or a dated issuer notice of a Nasdaq-100 UCITS cut or new twin in the window.", "fact_ids": ["EVT02-R1-NDX-F1", "EVT02-R1-NDX-F2", "EVT02-R1-NDX-F3", "EVT02-R1-NDX-F4", "EVT02-R1-NDX-F5", "EVT02-R1-NDX-F7", "EVT02-R1-NDX-F8", "EVT02-R1-NDX-F10"], "n_sources": 5}], "open_threads": ["Post-AGM Vanguard Funds plc prospectus and Investor Choice addendum (which UCITS VI tools; after window)", "UBS Nasdaq-100 KID ongoing charges", "DWS notice on Xtrackers Nasdaq 100 (IE00BMFKG444)", "SPXS 2026 supplement swap fee/counterparties; realised 2026 TD vs SPY5/CSPX; Invesco RNS 21 Nov-4 Dec", "VOO, IVV, SPYM, QQQM US fees unverified", "SPY 0.0945% waiver renewal past 1 Feb 2027", "Issuer-wide UCITS TER-cut and new-twin T2 press sweep incomplete", "French Senate PLF 2027 debate 8-9 Dec and CMP: re-introduction of an I-2770-like provision", "OECD Pillar Two side-by-side status (OECD site 403)", "IBKR pricing/FX/KID pages 403", "Global X QYLD UCITS PRIIPs KID costs", "Xtrackers FTSE All-World 1C spread/liquidity vs VWRA"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
