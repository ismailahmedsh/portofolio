# Week pack EVT04: Index methodology, reclassification and mega-cap events (week 2026-W49)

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
{"group_scores": [{"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "A T1 8-K (verified) confirms Huang's reinstatement on 22 Nov, which removes the key-person risk. Reuters reports NVDA +31.5% and NDX +~7% on 23 Nov. That relief is offset by overhangs, all in the window: the committee probe is ongoing (T1 Ex. 99.1), there are reported SEC accounting and DOJ Megaspeed probes, the Q3 10-Q is unfiled as of 29 Nov (T1 EDGAR), the Entity List has been widened (Megaspeed), chip bills are pending, and the rally partly reversed on 24-25 Nov. ANT fast entry to NDX (~1%) is pending, and so is the outcome of the December 4.5%/48% capping test. The issuer KIID and factsheet settle the XNAS 1C ongoing charge at 0.20%, so there is no TER conflict. The GICS consultation keeps NVDA/AVGO in IT.", "falsifier": "An NT 10-Q, an Item 4.02 restatement, an adverse committee finding or new China export curbs would argue for -1. A clean on-time 10-Q and an uneventful 3 Dec hearing would argue for +1.", "fact_ids": ["NVDA-F1", "NVDA-F3", "NVDA-F4", "NVDA-F5", "NVDA-F7", "NVDA-F8", "NVDA-F10", "NVDA-F12", "NVDA-F19", "NVDA-F23", "ANT-F1", "ANT-F9", "XNAS-F1", "GICS-F2"], "n_sources": 8}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Reuters says the NVDA reinstatement halted the S&P 500 correction slide, but the gain partly reversed and the filing and probe outcomes are pending. The only S&P 500 change is the routine M&A swap of AES for SharkNinja, effective 2 Dec (T1, verified). ANT is not S&P 500-eligible for 12 months. ANT joins the Russell 1000 after the close on 11 Dec, effective 14 Dec (T1 LSEG, verified), which is a small flow. The NRA estate-tax threshold is unchanged (IRS, verified).", "falsifier": "An NVDA restatement or late filing, or GICS 2027 results moving mega-caps across sectors, would argue for -1. A clean NVDA resolution would argue for +1.", "fact_ids": ["NVDA-F4", "NVDA-F7", "NVDA-F8", "NVDA-F12", "SPDJI-F1", "SPDJI-F2", "FTSE-F3", "ANT-F10", "TAX-F1", "TAX-F2"], "n_sources": 6}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "Global equity is the yardstick, and the NVDA single-name relief and overhangs net to neutral. ANT enters FTSE GEIS on 21 Dec (T1 13 Nov notice, before the window) and MSCI at the 30 Nov close. Both are small and routine. No GEIS or MSCI methodology, capping or country-classification change was found in the window. The 10 Dec Vanguard Funds plc meeting is the AGM: routine resolutions plus a UCITS VI LMT amendment, with no change to VWRA's benchmark or fee. VWRA OCF is 0.14%. There is no US-Ireland treaty action, and the US$60k NRA threshold is unchanged.", "falsifier": "A GEIS or MSCI capping or reclassification change, an MSCI Indonesia downgrade, or a broad AI de-rating from an NVDA accounting finding.", "fact_ids": ["NVDA-F7", "NVDA-F8", "GEIS-F1", "FTSE-F1", "VG-F1", "VG-F3", "TAX-F1", "TAX-F2", "TAX-F4"], "n_sources": 5}], "open_threads": ["NVDA Q3 10-Q or NT 10-Q around 4 Dec; Item 4.02 risk", "NVDA SEC/DOJ probe scope; 1-3 Dec congressional appearances; Senate NDAA chip amendment", "ANT Nasdaq-100 day-7 result (30 Nov), 11 Dec announcement and 4.5%/48% capping outcome", "ANT 15 Dec lockup (up to 303m shares)", "GICS 2027 final results (overdue versus the 'by November' promise)", "S&P 500 December quarterly rebalance", "MSCI November review at the 30 Nov close; FTSE GEIS revisions to 4 Dec", "Federal Register 2026-23999 primary text (fetch blocked)", "Invesco SPXS notices; HMRC reporting-fund status"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
