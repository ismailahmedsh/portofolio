# Week pack NWS02: Rates, inflation and credit (week 2026-W51)

## Scope (pillars v3)
Explorer rounds on Treasury, Bund, gilt and JGB yields and auctions, the term premium, inflation prints and expectations, investment-grade and high-yield spreads, defaults, private-credit and bank-funding stress, and sovereign rating actions. Scores govt_bonds, credit_bonds, financials, utilities_realestate and tech_ai_semis (long-duration growth) from -2 to +2 against the world. Structural facts about bond funds go to EVT01 and EVT02. The planner must cover this pillar when MAC02 or MAC04 turns its flag.

Sources: Web search. Primary sources: US Treasury and debt-office auction results, rating-agency releases, central-bank financial stability reports. Tier 2 press. Context from MAC02 and MAC04.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
govt_bonds, credit_bonds, us_large_broad, tech_ai_semis, utilities_realestate, gold_precious

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| govt_bonds | IEF | -2.31 | -0.96 | -4.88 | -1.01 |  |
| credit_bonds | LQD | -1.96 | -0.86 | -4.44 | -0.98 |  |
| us_large_broad | SPY | 1.49 | 2.62 | 0.9 | 0.79 | YES |
| tech_ai_semis | QQQ | 4.07 | 2.74 | 6.47 | 2.17 | YES |
| utilities_realestate | XLU | 1.1 | 0.36 | -3.77 | -0.62 |  |
| gold_precious | GLD | -3.35 | -1.08 | -0.8 | -0.13 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC02": {
  "name": "Credit stress",
  "reading": "HY spread 3.71% (3m +1.01); Baa-10y 1.65",
  "flag": true
 },
 "MAC04": {
  "name": "Real rates and inflation",
  "reading": "10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9%",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.71% (3m +1.01); Baa-10y 1.65 (ON); MAC03 VIX 17.8, VIX/VIX3M 0.87 (off); MAC04 10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 83.3 USD, 3m -36.3% (ON); MAC08 NFCI -0.43 (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +4.2% (off); MAC10 5 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "govt_bonds", "score": 1, "confidence": "low", "rationale": "In-window data turned dovish: Nov payrolls -6k with -78k revisions and +0.2% AHE (BLS, verified); ISM services/manufacturing prices fell 4.5-5 pts (services verified). Verifier confirmed the post-payroll rally: 10y 5.08% to 5.01%, 2y 4.86% to 4.79% on 4 Dec (Treasury par curve). Coupon sizes unchanged. Still a hiking Fed (25bp expected 9 Dec), core inflation hot, so confidence low; capped at |1| (pillar unsaturated).", "falsifier": "Hawkish 9 Dec dots signalling several more hikes; Nov CPI re-acceleration; 10y back above 5.15% or poor 10y/30y reopening tails; major sovereign downgrade or JGB 30y auction failure.", "fact_ids": ["NWS02-R1T1-F1", "NWS02-R1T1-F2", "NWS02-R1T1-F3", "NWS02-R1T1-F4", "NWS02-R1T1-F6", "NWS02-R1T1-F7", "NWS02-R1T1-F12", "NWS02-R1T4-F1", "NWS02-R1T4-F2", "NWS02-R1T4-F3", "NWS02-R2T2-F5", "NWS02-V-F1"], "n_sources": 5}, {"group": "credit_bonds", "score": 0, "confidence": "low", "rationale": "HY OAS retraced from 3.68% to 3.55% and CCC from 14.09% to 13.58% in-window (FRED/ICE, verified), but CCC still ~300bp wider than September. Single source family (FRED/ICE); no default reports or BDC news. Fewer than 2 valid dated sources -> 0 low.", "falsifier": "HY OAS > 3.8% with confirmed default spike or BDC gating (-1); CCC < 13% with benign default reports (+1).", "fact_ids": ["NWS02-R1T3-F1", "NWS02-R1T3-F2", "NWS02-R2T3-F1", "NWS02-R2T3-F2"], "n_sources": 1}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Mixed rates lens: real yields rose to 2.95% through 3 Dec, then payroll miss pulled nominal yields lower on 4 Dec; ISM activity ~55. NVDA control weakness is single-name governance risk without earnings change.", "falsifier": "Clearly hawkish FOMC or NVDA restatement/enforcement (-1); real yields below 2.7% on dovish read (+1).", "fact_ids": ["NWS02-R1T1-F1", "NWS02-R1T1-F6", "NWS02-R1T1-F7", "NWS02-R1T1-F10", "NWS02-R1T5-F2", "NWS02-V-F1"], "n_sources": 4}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Negative bias held at 0. NVDA 4 Dec NT 10-Q (verified on EDGAR) discloses ICFR material weaknesses, withdraws reliance on prior control conclusions, and widens the probe to export controls and Taiwan shipments; it mentions Congressional committees only, no DOJ/SEC/BIS action and no restatement. No T2 confirmation obtained (verifier search budget exhausted), so only one source family. Confidence lowered from medium to low per unsaturated cap.", "falsifier": "T2 confirmation plus DOJ/SEC/BIS probe, missed extended deadline, or Taiwan revenue reversal (-1); clean on-time 10-Q with real yields below 2.7% (toward +).", "fact_ids": ["NWS02-R1T5-F1", "NWS02-R1T5-F2", "NWS02-R1T5-F3", "NWS02-R1T5-F4", "NWS02-R1T5-F5", "NWS02-R2T1-F2", "NWS02-R2T1-F7"], "n_sources": 2}, {"group": "utilities_realestate", "score": 0, "confidence": "low", "rationale": "Only in-window items: Nvidia grid-flexibility blog (T1 advocacy) and a Texas PUC approval of a Meta-funded gas plant (T3 Utility Dive, unverified). Not decisive; post-payroll yield dip helps marginally.", "falsifier": "FERC large-load order, state PUC data-center tariff or major nuclear/gas PPA confirmed by T1/T2 (+1); 10y back above 5.15% (-1).", "fact_ids": ["NWS02-R1T5-F9", "NWS02-R2T5-F1", "NWS02-V-F1"], "n_sources": 2}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "Central banks net +40t in October (WGC); gold rallied 4-6% in the week (WGC, Kitco T3) and held above $3,500, but Dec hike expectations held and BofA cut its 2027 forecast. November ETF flows unavailable. Price move alone does not set a score.", "falsifier": "WGC Nov ETF report shows a fifth month of inflows and real yields/DXY fall post-FOMC (+1); Nov outflows, hawkish path and break below $3,500 (-1).", "fact_ids": ["NWS02-R1T6-F1", "NWS02-R1T6-F3", "NWS02-R2T4-F1", "NWS02-R2T4-F4"], "n_sources": 2}], "open_threads": ["T2 (Reuters/Bloomberg) confirmation of NVDA NT 10-Q; any DOJ/SEC/BIS probe; 10-Q filing within 12b-25 extension (verifier could not search: web-search budget exhausted)", "CNBC payroll/FedWatch pages returned 403 to verifier; FedWatch post-payroll odds unconfirmed", "DFII10 real-yield value 2.95% not confirmed by verifier fetch (H.15/FRED unretrieved); post-payroll TIPS close", "9 Dec FOMC decision, dots and press conference (after window)", "Cause of 20 Nov HY/CCC gap; Nov default reports; BDC gates", "Fitch France / S&P UK / Moody's Italy outcomes", "US 10y (8 Dec) and 30y (10 Dec) reopening tails; JGB 30y 8 Dec; BoJ Dec pricing", "WGC November ETF flows; PBoC Nov reserves", "Texas PUC/Meta gas plant T1 confirmation; FERC large-load order", "Payroll consensus discrepancy: CNBC +86k vs Kitco ~92k"]}

## Activity index A = 4 (explorer floor = 1 + A = 5, cap 6 per round)
