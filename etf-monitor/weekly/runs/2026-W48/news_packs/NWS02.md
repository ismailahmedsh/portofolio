# Week pack NWS02: Rates, inflation and credit (week 2026-W48)

## Scope (pillars v3)
Explorer rounds on Treasury, Bund, gilt and JGB yields and auctions, the term premium, inflation prints and expectations, investment-grade and high-yield spreads, defaults, private-credit and bank-funding stress, and sovereign rating actions. Scores govt_bonds, credit_bonds, financials, utilities_realestate and tech_ai_semis (long-duration growth) from -2 to +2 against the world. Structural facts about bond funds go to EVT01 and EVT02. The planner must cover this pillar when MAC02 or MAC04 turns its flag.

Sources: Web search. Primary sources: US Treasury and debt-office auction results, rating-agency releases, central-bank financial stability reports. Tier 2 press. Context from MAC02 and MAC04.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
govt_bonds, credit_bonds, us_large_broad, tech_ai_semis, utilities_realestate, gold_precious

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| govt_bonds | IEF | -5.69 | -2.55 | 3.04 | 0.68 | YES |
| credit_bonds | LQD | -5.4 | -2.57 | 2.92 | 0.7 | YES |
| us_large_broad | SPY | -0.12 | -0.21 | -0.31 | -0.27 |  |
| tech_ai_semis | QQQ | 1.29 | 0.86 | -2.09 | -0.7 |  |
| utilities_realestate | XLU | -3.26 | -1.06 | 3.57 | 0.58 |  |
| gold_precious | GLD | -2.13 | -0.69 | -2.7 | -0.44 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC02": {
  "name": "Credit stress",
  "reading": "HY spread 3.77% (3m +1.14); Baa-10y 1.61",
  "flag": true
 },
 "MAC04": {
  "name": "Real rates and inflation",
  "reading": "10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9%",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "govt_bonds", "score": 0, "confidence": "low", "rationale": "Hawkish in-window policy: Oct minutes (released 11/18) show almost all participants see further hikes and two dissented for a hike, and Cook (11/20) warned of getting behind the curve. The verifier confirmed both quotes. Against that, auctions cleared well, the 10y fell 23bp in the window (confirmed on the Treasury curve) and real yields offer carry. The pack's IEF -4.5% is contradicted: iShares shows IEF at 91.65 on 11/20, and Yahoo shows +1.8% from 90.04 on 11/13. Net 0. Confidence was capped at low because the pillar is unsaturated.", "falsifier": "A 50bp December hike priced or signalled, or 2/5/7y tails taking the 10y back above 5.15% (-1). A growth scare with hike odds collapsing (+1).", "fact_ids": ["R1T1-F1", "R1T1-F4", "R1T1-F5", "R1T2-F2", "R1T2-F3", "R1T2-F5", "R2T2-F5", "R2T4-F2", "R2T4-F5"], "n_sources": 5}, {"group": "credit_bonds", "score": 0, "confidence": "low", "rationale": "HY OAS +53bp (every session wider, +24bp on 11/20) and CCC +86bp to about 14%, alongside an 8.6% S&P 500 drop: risk-off stress down the quality curve. IG OAS rose only 9bp and IG all-in yields fell. LQD rose about 0.9% in the window, so the pack's -4.08% is contradicted. All credit evidence is ICE/FRED price data from one source family. With no non-price source (defaults, BDC gates, issuance), the score stays at 0 with a negative lean.", "falsifier": "A dated default-rate rise, BDC gates or non-accrual jumps, or HY OAS holding above 3.75% with a confirmed catalyst (-1). HY back below 3.4% (noise).", "fact_ids": ["R1T3-F1", "R1T3-F2", "R1T3-F3", "R1T3-F4", "R2T1-F1", "R2T1-F6", "R2T4-F6"], "n_sources": 1}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The S&P 500 fell in every session and lost 8.6% on the week (FRED, verified), with HY widening and claims benign. That is a price-led AI/tech de-leveraging, not a confirmed policy or fundamental shift. The Nvidia beat and lower yields offset the hawkish Fed. Price action alone does not carry a score, so 0.", "falsifier": "A confirmed 50bp December signal or earnings-guidance cuts (-1). A sustained yield decline with a stabilizing tape (+1).", "fact_ids": ["R2T1-F6", "R2T1-F8", "R1T5-F1", "R1T2-F3"], "n_sources": 3}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Nvidia Q3 FY27 revenue was $115.8bn (+103%), with a Q4 guide of $130bn \u00b13% against a $125.1bn LSEG consensus. The verifier confirmed this on both the NVIDIA release (T1) and CNBC (T2), both dated 11/17. That is a concrete fundamental beat. It is capped at +1 (also the unsaturated cap) by the CEO resignation and investigation, the hawkish Fed, the gross-margin dip to 71-72%, the China exclusion, and a weak tape: NDX fell 2.2% on 11/19 and the S&P 500 lost 8.6% on the week. [Cross-pillar synthesis W47: set to 0 as a duplicate event; see verifier_changes.]", "falsifier": "Hyperscaler capex cuts, NDX continuing to fall after the beat, escalation of the board investigation or BIS rules, or the 10y back above 5.15% with 50bp priced.", "fact_ids": ["R1T5-F1", "R1T5-F2", "R1T5-F3", "R1T5-F6", "R1T5-F9", "R2T1-F7", "R2T1-F10"], "n_sources": 3}, {"group": "utilities_realestate", "score": 0, "confidence": "low", "rationale": "XLU fell about 3.1% (44.04 to 42.69, from a T3 source; SSGA confirms the 11/20 NAV of 42.70) while long yields fell, so this is not a rates move. It is consistent with the broad AI de-leveraging (the power-demand trade). No sector-specific dated catalyst was found, so 0.", "falsifier": "A confirmed data-center power-demand de-rating, contract cancellations, or adverse rate cases (-1).", "fact_ids": ["R2T4-F4", "R2T4-F7", "R1T1-F1"], "n_sources": 2}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "In-window WGC (16-17 Nov, T1, verified) cites rising real yields and a stronger USD as a headwind, against PBoC buying of 26t in October and record China ETF holdings. Post-window WGC material reports gold -8.9% in the week and North America ETF outflows of -12t, but the PDF could not be read to confirm this, so it is unverified. Mixed: 0.", "falsifier": "Confirmed large ETF outflows or central-bank selling with real yields above 2.9% (-1). Renewed central-bank and ETF buying as real yields fall (+1).", "fact_ids": ["G1", "G2", "G3", "G4", "R1T1-F3"], "n_sources": 2}], "open_threads": ["Pack data fix: IEF/LQD/XLU weekly returns contradicted by issuer and price data", "Catalyst for the 11/20 HY/CCC gap and the S&P -3.7% (AI de-leveraging?)", "Fitch/Moody's default rates; BDC/private-credit gates", "December FOMC 25 vs 50bp pricing (Waller 50bp prospect per WGC)", "Friday sovereign rating actions 11/14 and 11/20", "Utilities sector catalyst (AI power-demand de-rating)", "WGC 23 Nov PDF: confirm gold -8.9% and ETF outflows", "Nvidia board investigation / export-control follow-up", "2/5/7y auctions 11/23-25 and JGB 40y 11/25"]}

## Activity index A = 4 (explorer floor = 1 + A = 5, cap 6 per round)
