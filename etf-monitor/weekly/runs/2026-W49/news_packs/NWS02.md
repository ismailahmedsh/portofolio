# Week pack NWS02: Rates, inflation and credit (week 2026-W49)

## Scope (pillars v3)
Explorer rounds on Treasury, Bund, gilt and JGB yields and auctions, the term premium, inflation prints and expectations, investment-grade and high-yield spreads, defaults, private-credit and bank-funding stress, and sovereign rating actions. Scores govt_bonds, credit_bonds, financials, utilities_realestate and tech_ai_semis (long-duration growth) from -2 to +2 against the world. Structural facts about bond funds go to EVT01 and EVT02. The planner must cover this pillar when MAC02 or MAC04 turns its flag.

Sources: Web search. Primary sources: US Treasury and debt-office auction results, rating-agency releases, central-bank financial stability reports. Tier 2 press. Context from MAC02 and MAC04.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
govt_bonds, credit_bonds, us_large_broad, tech_ai_semis, utilities_realestate, gold_precious

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| govt_bonds | IEF | 0.78 | 0.33 | 4.08 | 0.87 |  |
| credit_bonds | LQD | 0.59 | 0.27 | 3.38 | 0.76 |  |
| us_large_broad | SPY | -0.16 | -0.28 | -0.81 | -0.71 |  |
| tech_ai_semis | QQQ | -0.78 | -0.52 | -1.41 | -0.47 |  |
| utilities_realestate | XLU | 0.07 | 0.02 | 3.36 | 0.56 |  |
| gold_precious | GLD | 0.19 | 0.06 | 0.69 | 0.11 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC02": {
  "name": "Credit stress",
  "reading": "HY spread 3.55% (3m +0.87); Baa-10y 1.52",
  "flag": false
 },
 "MAC04": {
  "name": "Real rates and inflation",
  "reading": "10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9%",
  "flag": true
 }
}

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "govt_bonds", "score": 0, "confidence": "low", "rationale": "October core PCE 3.3% y/y and Q3 GDP 4.3% keep a 25bp December hike priced (BEA T1 verified; CNBC T2 pricing quote could not be fetched, 403). Offsets: UMich 1y expectations fell 4.7% to 3.7% (verified), 2/5/7y auctions cleared at 4.700/4.719/4.708 with bid-to-cover 2.65/2.37/2.43 (TreasuryDirect verified), and the 10y par yield moved only 4.92 to 4.94 over the window (Treasury verified; H.15 shows 4.85 on 25 Nov). Hawkish policy is priced and offset: net 0. IEF's own week was +0.01%; its -5.69% pack print is relative to VT (+5.70%), not a data error.", "falsifier": "-1: a 50bp December hike gets priced or signalled, or the 10y returns above 5.1% on weak auctions or inflation data. +1: a one-and-done or pause signal on 9 Dec, or credit/equity stress deepens into a flight to quality.", "fact_ids": ["R1T1-F2", "R1T1-F4", "R1T1-F5", "R1T1-F6", "R1T1-F7", "R1T1-F8", "R1T3-F1", "R1T3-F4", "R1T3-F6", "R1T3-F8", "R1T3-F13", "R1T3-F14", "R2R-F3", "R2YB-F4"], "n_sources": 6}, {"group": "credit_bonds", "score": 0, "confidence": "low", "rationale": "HY OAS 3.77% and CCC OAS 14.17% kept widening after the 20 Nov gap (ICE/FRED; verifier could not re-fetch FRED, so unconfirmed this pass), MAC02 credit-stress flag ON. IG OAS only +5bp and IG yields fell ~10bp; LQD own week +0.30% (verified), and its -5.40% pack print is relative to VT, not a data error. No non-price catalyst, default or BDC-gate source found (EDGAR proration search returned zero). Score 0 with negative lean for HY/CCC lines.", "falsifier": "-1: a dated default-rate rise, BDC/private-credit gates, non-accrual jumps or bank-funding stress confirmed by two independent in-window sources, or HY OAS above 4% with IG following. Lean back to neutral: HY OAS below 3.4%.", "fact_ids": ["R1T2-F1", "R1T2-F2", "R1T2-F3", "R1T2-F4", "R1T2-F6", "R2C-F1", "R2C-F2", "R2C-F3", "R2YB-F1"], "n_sources": 3}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Strong growth data (GDP 4.3%, profits +$206bn, core durables +0.5%, claims 189k) against a Fed hiking into strength with the 10y near 4.85-4.94%. The S&P 500 rebound of ~+3.9% after -8.6% is a price move and CNBC notes such bounces often fail. Net 0.", "falsifier": "-1: a more hawkish FOMC than priced, credit widening spreading to an earnings or default catalyst, or a hyperscaler capex cut. +1: a profit beat with yields falling and HY tightening.", "fact_ids": ["R1T3-F4", "R1T3-F5", "R1T3-F6", "R1T3-F7", "R1T3-F13", "R1T5-F4", "R1T5-F5", "R1T1-F4"], "n_sources": 5}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Nvidia reinstated Huang on 23 Nov (Nvidia T1, verified) and added export-control oversight, removing a governance tail; but the independent and government investigations remain open and the BIS remote-access rule (effective 19 Nov, background) is unquantified. The rebound has largely priced the relief; on this pillar's rates lens real yields eased but a hike is priced. 0 with positive lean, avoiding double count with equity/event pillars.", "falsifier": "+1: investigation closes cleanly or guidance is reaffirmed at the 1 Dec UBS event with small BIS impact. -1: adverse findings or DOJ/BIS action, a revenue-guide cut from the BIS rule, or real yields back above 2.9% after the FOMC.", "fact_ids": ["R1T5-F1", "R1T5-F2", "R1T5-F3", "R1T5-F4", "R2N-F1", "R2N-F3", "R2N-F9", "R1T3-F10"], "n_sources": 3}, {"group": "utilities_realestate", "score": 0, "confidence": "low", "rationale": "No in-window source on a utilities or AI power-demand catalyst. XLU's own week was +2.44% (no price-base bug); its -3.26% pack print is relative to VT +5.70%. Lower nominal and real yields are mildly supportive, but price and rate moves alone do not set a score. Fewer than 2 valid dated catalyst sources: 0, low.", "falsifier": "-1: a dated data-center or PPA cancellation, a large-load tariff ruling, or capex cuts reported by two sources. +1: yields keep falling with confirmed new power-demand contracts.", "fact_ids": ["R1T3-F12", "R1T3-F10", "R2YB-F6"], "n_sources": 1}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "WGC 23 Nov weekly (verified) confirms gold -8.9% and North America ETF outflows of -12t, attributed to de-leveraging, not rates; yields fell 5-20bp and real yields eased to 2.73% by 25 Nov. GLD own week +3.57%. Central-bank bid intact (background). Against that: real yields still high, December hike priced, WGC flags a USD base. Net 0.", "falsifier": "-1: WGC 30 Nov weekly shows outflows broadening with a clean break of $3,500, or real yields above 2.975% after the FOMC. +1: sustained ETF inflows plus confirmed central-bank buying and a softer dollar.", "fact_ids": ["R1T6-F1", "R1T6-F2", "R1T6-F4", "R1T6-F6", "R1T6-F7", "R1T6-F8", "R1T6-F11", "R1T3-F10", "R2YB-F5"], "n_sources": 4}], "open_threads": ["Credit catalyst for the 20 Nov HY/CCC gap and non-price credit sources (defaults, BDC gates, bank funding)", "December FOMC 25 vs 50bp pricing from CME FedWatch or OIS; T2 wire confirmation of PCE reaction and auction tails (CNBC returned 403 to verifier)", "Utilities / AI power-demand catalyst (no source yet)", "Sovereign rating actions 21 and 27 Nov (US, France, UK, Italy)", "Nvidia investigation outcome, 1 Dec UBS conference, BIS rule revenue exposure", "WGC 30 Nov weekly: gold ETF flows 23-27 Nov and $3,500 support", "Cause of the 20 Nov bond rally (2y -13bp, 10y -12bp)", "BoJ December MPM hike odds after Tamura; JGB super-long supply response", "Re-fetch FRED ICE BofA OAS series (unreachable from verifier this pass)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
