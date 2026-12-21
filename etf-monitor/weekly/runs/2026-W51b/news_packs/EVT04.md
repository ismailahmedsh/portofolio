# Week pack EVT04: Index methodology, reclassification and mega-cap events (week 2026-W51b)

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
{"group_scores": [{"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Routine 11 Dec NDX reconstitution (5 in, 5 out, effective 21 Dec; T1 verified, T2 Bloomberg confirms). ANT enters at an estimated ~2.4% (JPMorgan, T2 CNBC), below the 4.5% cap, offset by pro-rata trims. NVDA 10-Q governance findings are verified at T1 (material weaknesses, non-reliance on FY2026 ICFR, open SEC/DOJ/Commerce probes, unestimated possibly material export fine), but there is no restatement, revenue doubled y/y and no independent T2 coverage was obtained; the 17 Dec chip rally (T3) is unexplained. Net relative-return direction not established: 0.", "falsifier": "SEC/DOJ charges, a quantified material export fine, an Item 4.02 restatement, or CFO/auditor exit at NVDA with T2 confirmation -> -1. An NDX capping notice materially changing top weights, or a confirmed durable catalyst for the 17 Dec rally, could move it either way.", "fact_ids": ["NDX-F1", "NDX-F2", "NDX-F3", "NDX-F4", "NDXW-F3", "NDX-F9", "NV-F2", "NV-F3", "NV-F4", "NV-F5", "NV-F9"], "n_sources": 5}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "S&P 500 December changes are small (LNG/ROIV in, ARE/MOS out, announced 4 Dec, background). The verified 16 Dec S&P DJI release touches only MidCap/SmallCap; no S&P 500 fast entry; ANT ineligible before Nov 2027 (T3). CSPX, VUAA and SPXS remain HMRC reporting funds on the 7 Dec list (list update verified; ODS rows not re-opened). Index events do not explain SPY's relative move. Confidence capped at low (pillar unsaturated).", "falsifier": "An S&P DJI methodology exception or mega-cap fast entry, NVDA investigations widening to its financial statements, or a US withholding/estate-tax change for non-resident aliens.", "fact_ids": ["SPX-F3", "SPX-F4", "ANT51-F8", "HMRC-F1", "HMRC-F5", "HMRC-F6"], "n_sources": 4}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "ANT's FTSE All-World fast entry (21 Dec) and MSCI end-November addition are scheduled internal reweights at a small global weight. VWRA and FWRA remain HMRC reporting funds (7 Dec list). No VWRA fee/benchmark/AGM notice found (negative T3 check). No in-window FTSE GEIS exceptional notice or new MSCI consultation. Confidence capped at low (pillar unsaturated).", "falsifier": "A Vanguard Funds plc AGM result or circular changing VWRA TER or benchmark, removal of VWRA from the HMRC list, an unexpected FTSE investability weight for ANT, or an in-window FTSE/MSCI consultation.", "fact_ids": ["ANT51-F11", "ANT51-F8", "HMRC-F1", "HMRC-F2", "HMRC-F3", "HMRC-F8"], "n_sources": 4}], "open_threads": ["Xtrackers 1 Dec RNS bodies on the XNAS exclusion: unread; could take XNAS.L to severity 2", "NVDA 10-Q: no T2 confirmation; catalysts for the 16 Dec low and 17 Dec chip rally unknown", "NDX December quarterly capping outcome and official ANT weight (2.4% is a JPMorgan estimate)", "S&P US Style methodology changes effective 21 Dec: not fetched (403)", "FTSE investability weight for ANT; MSCI treatment of ANT lockup expiries", "Further ANT lockup expiries 5 Jan, 19 Jan, 2 Feb and ~1.7bn post FY26 earnings", "NDAA FY2027 chip-export provisions (failed House rule 10 Dec) and BIS Southeast Asia licence rule", "Vanguard Funds plc AGM results (10 Dec); US non-resident alien withholding/estate-tax rules", "FTSE GEIS December revisions; MSCI December consultations; GICS 2028 impacted list (Jan 2027)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
