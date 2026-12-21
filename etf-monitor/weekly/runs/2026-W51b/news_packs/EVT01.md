# Week pack EVT01: Fund corporate actions (week 2026-W51b)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "VWRA (held) severity 0: only the routine 10 Dec dividend RNS in window; Investor Choice is voting-only from Mar 2027; FTSE GEIS December review is routine (final 7 Dec, effective 21 Dec). FWRA fallback stays at severity 1 (no notice text, nothing adverse). Irish Finance (No. 2) Bill changes only Irish-resident taxation. Verifier: no score to adjust; confidence capped at low because the pillar did not saturate; Oireachtas page could not be re-fetched (403).", "falsifier": "A Vanguard Funds plc notice changing VWRA benchmark, fee or USD line, or a merger/delisting; an Invesco Markets II notice for FWRA; enacted Irish text charging non-resident holders.", "fact_ids": ["EVT01-world:F1", "EVT01-world:F2", "EVT01-world:F5", "EVT01-world:F6", "EVT01-world:F7", "EVT01-world:F10", "EVT01-tax:F1", "EVT01-tax:F2", "EVT01-tax:F4"], "n_sources": 5}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "SPXS (chosen S&P 500 line) has no notice in window; severity 1 only because swap counterparties lack a T1 list (justETF T3 vs Invesco 2024). Same-index substitutes (CSPX, VUAA, XSPU) ready under DUR06, so the -1 is moved to 0. S&P quarterly rebalance routine; IVVW and small-cap-value 497s do not touch core lines; SPY outperformance explained by 16-17 Dec semis rebound. Verifier: score unchanged; confidence capped at low (unsaturated).", "falsifier": "Invesco Markets plc notice changing SPXS counterparties, structure or TER; a 497/N-14 merger or fee change for SPY, VOO, IVV or SPYM; a US change to non-resident withholding or estate tax.", "fact_ids": ["EVT01-sp500:F1", "EVT01-sp500:F4", "EVT01-sp500:F5", "EVT01-sp500:F6", "EVT01-sp500:F7", "EVT01-sp500:F8", "EVT01-qqqspy:F6", "EVT01-qqqspy:F7", "EVT01-nvda:F1", "EVT01-nvda:F2"], "n_sources": 6}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "XNAS lowered to severity 0: the 1 Dec Xtrackers (IE) plc RNS items match EGM notices for the MSCI Genomic and MSCI Innovation funds; the only notice touching XNAS (11 Dec, verifier confirmed text) is an organisational investment-manager change with no fee or objective change. QQQ (0.18%, verifier confirmed) and QQQM (0.15%) 497Ks routine; CNDX TER 0.30%. NDX reconstitution effective 21 Dec (verifier confirmed) is index-internal. NVDA held single stock at severity 1 (ineffective controls, multi-agency probes, possible material Taiwan fines; no restatement, 8-K 3.01/4.02 or Wells); group impact owned by NWS04. 17 Dec Lutnick hearing named no penalty or charge against Nvidia. Verifier: confidence capped at low (unsaturated; XNAS clearance circumstantial).", "falsifier": "An NVDA 8-K reporting a Wells notice, Nasdaq notice or restatement, a quantified BIS/Taiwan penalty, or a DOJ/Commerce action against NVIDIA; a direct read of the 1 Dec RNS bodies showing an XNAS merger, class change or TER change.", "fact_ids": ["EVT01-nvda:F1", "EVT01-nvda:F2", "EVT01-nvda:F3", "EVT01-nvda:F4", "EVT01-nvda:F6", "EVT01-nvda:F9", "EVT01-nvda:F10", "EVT01-nvda:F11", "EVT01-nvda2:F4", "EVT01-nvda2:F9", "EVT01-ndxlines:F2", "EVT01-ndxlines:F5", "EVT01-ndxlines:F6", "EVT01-ndxlines:F7", "EVT01-ndxlines:F8", "EVT01-qqqspy:F1", "EVT01-qqqspy:F6"], "n_sources": 8}], "open_threads": ["NVDA: Senate Banking testimony requests to board/GC; any 8-K after 9 Dec; Taiwan/BIS penalty; Alice Huang/Kang Wei indictments (severity 1, could reach 2)", "FWRA notice text (severity 1)", "SPXS swap counterparties from a T1 source (severity 1)", "Bodies of the 1 Dec Xtrackers (IE) plc RNS items (XNAS cleared on circumstantial match)", "Irish Finance Act signature and final text; US Section 899 status", "ACWD IE0003XN6812 inception anomaly; UCITS RNS checks for CSPX, SPY5, HSPD, XSPU", "Vanguard Investor Choice addendum (low impact)", "Results of 16 Dec Xtrackers MSCI Innovation/Genomic EGMs (unmapped)", "SPYM registrant filings not checked", "S&P style-index methodology change 21 Dec (factor groups, outside EVT01)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
