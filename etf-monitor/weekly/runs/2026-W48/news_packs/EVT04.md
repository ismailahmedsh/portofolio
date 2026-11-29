# Week pack EVT04: Index methodology, reclassification and mega-cap events (week 2026-W48)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Both world-index reviews are routine and low-turnover: MSCI ACWI November review (13 additions, 100 deletions, effective 30 Nov) and FTSE GEIS December quarterly review (effective 21 Dec, no reclassification; Indonesia stays Secondary Emerging with deletion-only treatment). Both announced just before the window. MSCI Indonesia Standalone consultation (decision by June 2027) is a tiny slice of world weight. No issuer, fee, benchmark or reporting-status event for VWRA.L (HMRC list shows reporting status intact). Voting programme and 10 Dec UCITS VI EGM leave index/fees unchanged. The 19 Nov US drop was a price move.", "falsifier": "Material late revision to FTSE December changes before 4 Dec; capping or methodology change to All-World or ACWI before 21 Dec; unscheduled reclassification; or a Vanguard benchmark, domicile or share-class change for IE00BK5BQT80.", "fact_ids": ["T1:F1", "T1:F3", "T1:F4", "T1:F5", "T1:F6", "T1:F7", "T4:F7", "T5:F1", "T5:F2", "T5:F3", "T8:F2"], "n_sources": 6}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No S&P 500 constituent change, consultation or methodology result in 2026-11-14..20; only a SmallCap 600 swap (SiteOne for Integer, verified) and a MidCap 400 swap (Chime for NorthWestern). The June MegaCap consultation kept 12-month IPO seasoning, so no near-term Anthropic S&P 500 entry. Irish 15% treaty withholding and US$60k estate rule unchanged; no in-window Treasury action on the US-Ireland treaty. SPXS.L stays preferred over VOO.", "falsifier": "In-window S&P DJI release showing an S&P 500 consultation or off-cycle change; GICS 2027 results shifting large weights; Nvidia sell-off spreading to other top-10 names on fundamentals; or a US move to renegotiate the Irish treaty.", "fact_ids": ["T3:F1", "T3:F2", "T3:F4", "T4:F4", "T4:F7", "T5:F4", "T6:F1", "T8:F3"], "n_sources": 5}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Nvidia's T1 Q3 FY27 release (verified) shows revenue $115.8B (+103% YoY), data centre $107.6B and a Q4 guide of $130B, so AI capex demand is intact. Against that, the CEO resigned on 12 Nov, the release flags an ongoing independent-committee investigation, the stock sits well below its high, and the record $81.3B Anthropic IPO (verified) adds AI-equity supply. ANT's expected NDX fast entry around 21 Dec is mechanical and float-capped. NDX methodology unchanged since May 2026. Cross-currents net to 0. Post-window (23 Nov) the board reinstated Huang, which removes part of the governance overhang but is outside this window and noted for next week.", "falsifier": "Nvidia re-rates on the beat with leadership settled (Huang reinstated 23 Nov) and probes clearing (+1), or the probes widen while ANT/OpenAI supply drains incumbent flows (-1). December 48% capping could sharply cut NVDA, MSFT, AAPL and AVGO weights.", "fact_ids": ["T4:F1", "T4:F2", "T4:F3", "T4:F4", "T4:F6", "T4:F8", "T2:F1", "T2:F3", "T2:F5", "T2:F7", "T7:F4", "T7:F6"], "n_sources": 6}], "open_threads": ["Nasdaq confirmation of ANT fast entry (ranking test ~30 Nov, announcement expected 11 Dec, effective 21 Dec) and December 4.5%/48% capping result", "Nvidia: Huang reinstated 23 Nov (post-window, T1); independent-committee probe and government investigations continue", "US-Ireland treaty renegotiation headline (undated, unconfirmed); Treasury index shows nothing in window", "S&P NA sector indices update and TXSE notice of 17 Nov (403) and GICS 2027 consultation results due November", "XNAS 1C TER conflict (0.20% vs 0.10%): check DWS KID; IBKR LSE venue check not done", "FTSE GEIS December changes revisable until 4 Dec; constituent spreadsheet not parsed", "MSCI Indonesia Standalone consultation interim update", "MSCI November methodology document updates (GIMI) not verified for ACWI capping or eligibility", "December S&P 500 quarterly rebalance (announcement ~4-5 Dec), outside window", "OpenAI and other mega-IPO pipeline as future fast-entry and supply event"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
