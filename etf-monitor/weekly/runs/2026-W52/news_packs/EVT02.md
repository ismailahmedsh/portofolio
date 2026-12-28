# Week pack EVT02: Fees, structure, strategy and cheaper substitutes (week 2026-W52)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window all-world fee cut, launch, closure, Vanguard AGM result or post-AGM prospectus change found. Fees unchanged: VWRA 0.14% (T3), SPDR ACWI 0.12% (T1, verifier-confirmed, fund info dated 21 Dec), FWRA 0.15% (T3). BNP 0.06% and ALLW 0.07% sit under the 10 bp trigger. LSE year-end calendar (verifier-confirmed) is timing only. Search budget exhausted; Vanguard, Irish Finance Act and OECD unchecked.", "falsifier": "In-window issuer notice cutting an all-world UCITS to 0.04% or below; Vanguard post-AGM prospectus adding an ETF dealing levy/gate; a VWRA OCF rise; a closure hitting VWRA/FWRA/ACWD; enacted Irish Finance Act or French LF 2027 changing Irish UCITS taxation.", "fact_ids": ["ALLW-F1", "ALLW-F2", "ALLW-F3", "SWEEP-F1", "SWEEP-F2", "SWEEP-F3", "VENUE-F1", "VENUE-F2", "VENUE-F3", "TAX-F1", "TAX2-F2", "CLOSE-F3"], "n_sources": 6}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "SPY z 3.52 move unexplained; price alone cannot score. Fees: SPXS 0.05% TER (swap fee unresolved), SPY5/SPYL 0.03%, CSPX 0.07% (T1), VUAA 0.07%, HSPD 0.09%, XSPU 0.15%; none 10 bp+ cheaper than SPXS after ~15% withholding, so CST10 does not fire. No Dec 497 for VOO trust. Ways and Means chair unchanged, no Section 899; IRS US$60k threshold unchanged (verifier-confirmed).", "falsifier": "In-window S&P DJI T1 plus T2 wrap tying the 18 Dec rally to a durable driver; SPXS supplement showing a swap-fee rise or counterparty loss; an S&P 500 UCITS fee cut leaving a line 10 bp+ below SPXS after withholding; Section 899 attached to a year-end tax package.", "fact_ids": ["SP-F1", "SP-F2", "SP-F3", "SP-F4", "SP-F5", "SP-F6", "SPX2-F2", "SPX2-F3", "SPX2-F4", "SWEEP-F4", "TAX-F2", "TAX-F3", "VENUE-F4"], "n_sources": 7}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Nasdaq reconstitution pages returned 503, so the QQQ z 2.91 driver and Anthropic starting weight are unconfirmed; price alone cannot score. Fees: CNDX 0.30% (T1), EQAC 0.30%, EQEU 0.35%, QQQ 0.18% (T1), XNAS 0.20% (T3). XNAS remains the cheapest UCITS line checked; no cheaper substitute or adverse change.", "falsifier": "Nasdaq T1 notice plus Reuters/Bloomberg report of a material forced-flow imbalance, capping-rule selling of mega-cap semis, or a durable AI capex catalyst in window; an XNAS KIID showing a higher OCF; an EQQU/Amundi/UBS Nasdaq-100 UCITS at 0.10% or below.", "fact_ids": ["NDX-F1", "NDX-F2", "NDX-F3", "NDX2-F1", "NDX2-F2", "NDX2-F3", "VENUE-F4", "TAX-F2"], "n_sources": 4}], "open_threads": ["SPXS supplement swap fee 0.07% vs 0.04%; justETF TER 0.05% vs last week's ~0.12% all-in", "UBS Core S&P 500 TER; dated issuer TER for VUAA", "Driver of SPY z 3.52 and QQQ z 2.91; S&P 500 rebalance and Nasdaq-100 reconstitution effective 21 Dec (Anthropic weight, passive flows); NVDA weight", "XNAS KIID dated 7 Dec 2026 at primary source; EQQU, Amundi Core NDX, UBS NDX TERs", "Vanguard Funds plc AGM results and post-AGM prospectus (UCITS VI liquidity tools)", "BNP Paribas Easy MSCI ACWI 0.06%: ISIN, AUM, LSE spread; ALLW/ALLG spread and ADV; FWRA issuer KID", "Remaining 23 Dec closures (Innovator ETFs Trust filing, Tidal wyfl/amkl/asty) confirm not held; MutualFunds.com list itself", "EDGAR checks for VT (CIK 857489) and QQQM; issuer sweep 5-13 Dec", "Irish Finance Act 2026 signing; French LF 2027 final text and CC decision; OECD side-by-side guidance", "IBKR 2027 commission, FX and market-data notices for UAE accounts", "TER seeds from KIDs for IB1T.L (iShares), BTCW.L, QYLD.L, QYLU.L"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
