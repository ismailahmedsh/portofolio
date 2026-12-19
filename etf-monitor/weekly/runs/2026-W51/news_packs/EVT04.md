# Week pack EVT04: Index methodology, reclassification and mega-cap events (week 2026-W51)

## Scope (pillars v3)
The agent tracks benchmark switches, provider consultations, capping-rule changes, special rebalances, country reclassifications, changes to the reference index of an options-income fund or to the bitcoin reference rate, and single-company events that move top-10 weights. It also keeps each line's benchmark-change history in the snapshot store.
Any confirmed change triggers an immediate recompute of ELG07 groups, FIT07, FIT08 and CON02 from fresh holdings. A change that takes a line out of its same-index group is severity 2 and opens S1.
Group score from -2 to +2:
- adverse severity 1/2/3 (for example a methodology change that raises concentration, or an index downgrade) gives -1/-2/-2 for the affected groups;
- a confirmed favourable change (for example a capping rule that lowers single-name concentration, or an upgrade into a broad index) gives +1.

Sources: Web search. Primary sources: MSCI, FTSE Russell, S&P DJI, Nasdaq, Cboe and CF Benchmarks announcements, SEC EDGAR. Weekly snapshot of the benchmark field.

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
{"group_scores": [{"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "[Synthesis: set to 0; NVDA NT 10-Q owned and scored by NWS04.] Nvidia (top group weight) filed a T1 NT 10-Q on 4 Dec (verified on EDGAR) disclosing ICFR material weaknesses, non-reliance on FY2026 ICFR opinions and Q1/Q2 disclosure-controls conclusions, and a re-evaluation of controlled-product shipments in Taiwan with possible export fines. Bloomberg Tax (verified, 4 Dec) reports the AI Overwatch/Chip Security/MATCH package will ride on the must-pass NDAA. Not -2: no restatement or Item 4.02, muted market reaction, NDAA text unpublished; ANT NDX entry and GICS 2028 changes flow-neutral. Confidence capped to low because the pillar stopped unsaturated.", "falsifier": "A clean 10-Q within the extension with no restatement or material export contingency, plus NDAA text that drops the Blackwell ban/tracking mandate, returns this to 0. An Item 4.02 restatement, missed extension/Nasdaq deficiency notice, or formal SEC/DOJ action naming Nvidia argues for a more negative view.", "fact_ids": ["NVDA-F1", "NVDA-F2", "NVDA-F3", "NVDA-F4", "NVDA-F5", "NVDA-F6", "NVDA-F9", "NVDA-F10", "NVDA-F12", "ANT-F1", "ANT-F3", "GICS-F4", "GICS-F6", "ISS-F4", "ISS-F7"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "S&P 500 December rebalance is routine (LNG, ROIV in; ARE, MOS out; effective 21 Dec; verified T1). GICS final results defer implementation to 2028 with no mega-cap moves named (verified T1). NVDA control-opinion overhang weighs on the top weight but there is no restatement and the 3 Dec reaction was muted. SPXS/CSPX/VUAA keep HMRC reporting status; US$60k NRA threshold unchanged. NDX capping outcome unknown until 11 Dec.", "falsifier": "NVDA restatement, missed 10-Q extension or formal SEC/DOJ action argues for -1; a December NDX capping cut that lowers concentration argues for +1 on the Nasdaq-100 sleeve.", "fact_ids": ["SPX-F1", "SPX-F2", "GICS-F4", "GICS-F6", "GICS-F7", "NVDA-F2", "NVDA-F3", "NVDA-F10", "ANT-F1", "ANT-F2", "ISS-F6", "ISS-F7", "ISS-F8", "ISS-F10"], "n_sources": 8}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Structural events are pre-scheduled: MSCI November review implemented at the 30 Nov close, FTSE GEIS December changes final 7 Dec and effective 21 Dec, ANT fast entry to FTSE All-World 21 Dec. FTSE keeps Indonesia's status and deletes negligible HSC names. No new capping, methodology or country reclassification found for FTSE All-World/MSCI ACWI. VWRA AGM routine; VWRA/FWRA/ACWD remain HMRC reporting funds. Confidence lowered from medium to low (unsaturated cap).", "falsifier": "A FTSE revision or exceptional-circumstances notice issued 4-7 Dec, a FTSE or MSCI broad capping consultation, an early MSCI Indonesia decision, or a VWRA fee/benchmark notice alongside the AGM.", "fact_ids": ["IDX-F1", "IDX-F3", "IDX-F4", "IDX-F5", "IDX-F7", "IDX-F9", "IDX-F10", "ISS-F1", "ISS-F2", "ISS-F7", "NVDA-F1"], "n_sources": 6}], "open_threads": ["NVDA Q3 FY2027 10-Q due ~9 Dec: restatement/Item 4.02 risk, export-fine accrual, possible Nasdaq 5250(c)(1) notice", "NVDA SEC civil probe and DOJ scope toward Nvidia: no in-window primary confirmation", "NDAA chip-export package: text unpublished, votes and signature pending", "Nasdaq-100 reconstitution and 4.5%/48% capping outcome 11 Dec; ANT weight", "ANT 15 Dec lockup (303m shares) vs 424B4", "GICS 2028 impacted-company lists, January 2027", "FTSE GEIS revisions to 4 Dec and ANT investability weight", "MSCI Indonesia Standalone decision (June 2027) and FTSE March 2027 Indonesia treatment", "Vanguard Funds plc AGM results 10 Dec", "Full text of 1 Dec Xtrackers (IE) plc RNS (XNAS exclusion)", "S&P US Style methodology changes implemented 21 Dec", "LSE 24 / IBKR routing not yet checked"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
