# Week pack EVT01: Fund corporate actions (week 2026-W51)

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
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "VWRA, the held world line, has only NAV RNS in the window. The Investor Choice notice covers proxy voting only. VT, ACWI and ACWD have no corporate actions. The MSCI review (30 Nov) and FTSE GEIS changes (effective 21 Dec) are routine. VWRA severity 0 maps to 0. FWRA is a substitute on watch at severity 1. Confidence is lowered from high to low by the unsaturated-pillar cap.", "falsifier": "A Vanguard Funds plc RNS or addendum announcing a benchmark change, merger, fee rise or USD-line delisting for VWRA, or an enacted Irish or US change to non-resident withholding or estate exposure.", "fact_ids": ["EVT01-world:F1", "EVT01-world:F2", "EVT01-world:F7", "EVT01-world:F8", "EVT01-world:F10", "EVT01-world:F11", "EVT01-tax:F2", "EVT01-tax:F3"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "SPXS, the chosen line, has no shareholder notice, TER change or merger in the window. Its swap-counterparty list is unverified. The S&P quarterly rebalance (LNG and ROIV in, ARE and MOS out, effective 21 Dec) is routine; the verifier confirmed it on the S&P DJI release. SPY shows only the rebrand. The NVDA controls issue is company-specific and not a fund corporate action. Confidence is capped at low.", "falsifier": "An Invesco Markets plc notice that removes or concentrates SPXS swap counterparties or changes its TER or structure, or an NVDA missed deadline or restatement.", "fact_ids": ["EVT01-sp500:F1", "EVT01-sp500:F2", "EVT01-nvda:F1", "EVT01-nvda:F3", "EVT01-nvda:F6", "EVT01-tax:F5"], "n_sources": 5}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "[Synthesis: set to 0; NVDA NT 10-Q owned and scored by NWS04.] NVDA is held at severity 1, which maps to -1. NVIDIA's T1 Form 12b-25 of 4 Dec, which the verifier fetched with quotes confirmed, shows a late Q3 FY27 10-Q, ICFR material weaknesses, non-reliance on the FY26 ICFR conclusions and a re-evaluation of Taiwan shipments of controlled products. It also says there was no misstatement and that NVIDIA intends to file within the extension to about 9 Dec. CNBC (verified) reports a classified HPSCI hearing on 10 Dec. NBC and CNN add in-window context. XNAS is at severity 1 but has substitutes, so it maps to 0. Confidence was lowered from medium to low by the unsaturated-pillar cap.", "falsifier": "A clean 10-Q filed by 9 Dec with no restatement or SEC subpoena or Wells disclosure takes NVDA back to severity 0 and the group to 0. A missed deadline with a Nasdaq 5250(c)(1) notice, or a restatement, would push it further negative. An Xtrackers notice that is a merger, closure or class change for XNAS would also count against the group.", "fact_ids": ["EVT01-nvda:F1", "EVT01-nvda:F2", "EVT01-nvda:F3", "EVT01-nvda:F4", "EVT01-nvda:F8", "EVT01-nvda:F9", "EVT01-nvda:F10", "EVT01-ndx:F1", "EVT01-ndx:F5"], "n_sources": 6}], "open_threads": ["NVDA 10-Q by 9 Dec, with possible Nasdaq deficiency notice, restatement or SEC subpoena disclosure (severity 1, could go to 0 or 2)", "Body of the Xtrackers (IE) plc 1 Dec RNS: the LSE page is verified but Investegate does not list it; which sub-funds are affected and whether XNAS is (severity 1)", "FWRA Invesco Markets II notice text (severity 1, third round)", "SPXS swap counterparties (unverified)", "Vanguard Investor Choice prospectus addendum (low impact)", "NDX reconstitution results on 11 Dec and the Anthropic weight (index-internal)", "Irish Finance (No. 2) Bill Seanad stages 8-16 Dec (resident-only)", "Huang HPSCI hearing 10 Dec and possible DOJ Megaspeed charges (NWS tech pillar)", "LSE 1 Jan 2027 price list (low impact)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
