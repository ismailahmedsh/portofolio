# Week pack NWS02: Rates, inflation and credit (week 2026-W52)

## Scope (pillars v3)
Explorer rounds on Treasury, Bund, gilt and JGB yields and auctions, the term premium, inflation prints and expectations, investment-grade and high-yield spreads, defaults, private-credit and bank-funding stress, and sovereign rating actions. Scores govt_bonds, credit_bonds, financials, utilities_realestate and tech_ai_semis (long-duration growth) from -2 to +2 against the world. Structural facts about bond funds go to EVT01 and EVT02. The planner must cover this pillar when MAC02 or MAC04 turns its flag.

Sources: Web search. Primary sources: US Treasury and debt-office auction results, rating-agency releases, central-bank financial stability reports. Tier 2 press. Context from MAC02 and MAC04.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
govt_bonds, credit_bonds, us_large_broad, tech_ai_semis, utilities_realestate, gold_precious

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| govt_bonds | IEF | -2.05 | -0.84 | -0.88 | -0.18 |  |
| credit_bonds | LQD | -1.96 | -0.85 | -0.63 | -0.14 |  |
| us_large_broad | SPY | -0.04 | -0.07 | 1.5 | 1.18 |  |
| tech_ai_semis | QQQ | -1.2 | -0.74 | 4.28 | 1.32 |  |
| utilities_realestate | XLU | 0.7 | 0.23 | 0.42 | 0.07 |  |
| gold_precious | GLD | -2.27 | -0.73 | -1.05 | -0.17 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC02": {
  "name": "Credit stress",
  "reading": "HY spread 3.55% (3m +0.82); Baa-10y 1.58",
  "flag": false
 },
 "MAC04": {
  "name": "Real rates and inflation",
  "reading": "10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9%",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.82); Baa-10y 1.58 (off); MAC03 VIX 14.8, VIX/VIX3M 0.79 (off); MAC04 10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 93.0 USD, 3m -19.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -5.8% from high (-5.8% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +2.5% (off); MAC10 3 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "govt_bonds", "score": 0, "confidence": "low", "rationale": "The in-window items are only scheduled events: PCE on 23 Dec, the 20y reopening on 22 Dec and the January FOMC. CNBC (single outlet, verified) prices about 83% odds of a January hike. The background is bearish for duration: the Fed hike (verified T1, 9 Dec), 10y at 4.98%, the 20y above the 30y, the ECB hike and JGB super-long yields near 4%. Solid long-bond auction demand offsets some of that. There are not 2 independent in-window sources, so the score stays 0.", "falsifier": "A hot core PCE and a tailing 20y reopening that push the 10y above 5.1%, confirmed by two in-window sources (toward -1). Or a Fitch France downgrade with a T2-reported jump in the OAT-Bund spread (toward -1). Soft PCE with the 20y stopping through 5.41% (toward +1).", "fact_ids": ["NWS02-EQ-F3", "NWS02-RT-F1", "NWS02-RT-F3", "NWS02-RT-F4", "NWS02-RT-F5", "NWS02-RT-F6", "NWS02-RT-F7", "NWS02-RT-F8", "NWS02-RT-F9", "NWS02-RT-F10", "NWS02-EU-F1"], "n_sources": 6}, {"group": "credit_bonds", "score": 0, "confidence": "low", "rationale": "FRED/ICE data runs only to 17 Dec, which is background. HY OAS is 3.71%, off its 3.91% high; IG OAS is 0.99%; CCC OAS is about 13.5%. That is strain in the bottom tier, not broad deterioration. There is no in-window source.", "falsifier": "Rising November default rates, new BDC gates beyond HLEND, or HY OAS above 3.9% with CCC above 14%, confirmed in-window (toward -1).", "fact_ids": ["NWS02-CR-F1", "NWS02-CR-F2", "NWS02-CR-F3"], "n_sources": 1}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The weekly gains (S&P +3.3%, Nasdaq +5.5%, verified on CNBC) were a 3-day chip-led relief bounce. BofA calls it short-term. Hike odds near 83% and a 10y near 5% are headwinds. Only one in-window outlet. Verifier lowered confidence from medium to low (pillar unsaturated).", "falsifier": "A PCE downside surprise that cuts January hike odds sharply, reported by two in-window sources (toward +1). Or a January hike priced as certain with the 10y above 5.1% (toward -1).", "fact_ids": ["NWS02-EQ-F1", "NWS02-EQ-F3", "NWS02-EQ-F13", "NWS02-EQ-F14", "NWS02-RT-F1", "NWS02-RT-F4"], "n_sources": 3}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "Chips led the rebound and Micron says HBM is sold out through 2027. Against that: the Senate passed export-control bills on 20 Dec (verified), Singapore is moving against Megaspeed (verified), the Nvidia probes remain open, and Micron sold off on a beat. These roughly cancel, and the in-window items all come from one outlet (CNBC).", "falsifier": "The House passes the chip package, or an enforcement action names Nvidia (toward -1). Or hyperscalers raise capex guidance with no new enforcement (toward +1).", "fact_ids": ["NWS02-EQ-F2", "NWS02-EQ-F4", "NWS02-EQ-F5", "NWS02-EQ-F6", "NWS02-EQ-F7", "NWS02-EQ-F8", "NWS02-EQ-F9", "NWS02-EQ-F10", "NWS02-EQ-F11"], "n_sources": 4}, {"group": "utilities_realestate", "score": 0, "confidence": "low", "rationale": "No in-window T1 or T2 source on the FERC large-load rule or the PUCT 17 Dec outcome. The background is mixed: data-centre rate-base growth (Entergy, Georgia, Colorado tariffs) against the ERCOT 75 MW+ pause and long yields near 5%.", "falsifier": "A FERC final rule that clearly lifts regulated rate-base growth, plus a T2 report (toward +1). Or long yields breaking higher after the 20y auction and PCE (toward -1).", "fact_ids": ["NWS02-UT-F1", "NWS02-UT-F2", "NWS02-UT-F3", "NWS02-UT-F4", "NWS02-UT-F5", "NWS02-RT-F1"], "n_sources": 5}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "The background is negative: DXY at a 21-month high (T3 only), gold down about 2% on the week, and WGC November ETF outflows of $1.6bn. Offsetting that, PBoC reserves rose about 20t in November and Q3 central-bank buying was strong. There is no in-window source.", "falsifier": "WGC December outflows plus T2 confirmation of dollar strength, in-window (toward -1). Or a dollar reversal or confirmed new central-bank buying from two in-window sources (toward +1).", "fact_ids": ["NWS02-GD-F1", "NWS02-GD-F2", "NWS02-GD-F3", "NWS02-GD-F4", "NWS02-GD-F5", "NWS02-GD-F6", "NWS02-GD-F7", "NWS02-GD-F8", "NWS02-GD-F9"], "n_sources": 3}], "open_threads": ["Fitch France / Moody's Italy / S&P UK outcomes and euro sovereign spreads", "November default reports and BDC gates beyond HLEND", "Cause of the 20 Nov CCC OAS jump", "HY/IG OAS for 18-19 Dec and HY fund flows", "20y reopening on 22 Dec: tail and dealer share", "November PCE (23 Dec) and January hike pricing (FedWatch returned 503)", "Reconcile the 'bond rally' headline with Treasury CMTs rising to 18 Dec", "ACM term premium", "JGB 30y auction and BOJ response", "Bund/gilt yields after the ECB hike and the BoE December decision", "WGC December ETF flows and PBoC reserves", "T2 confirmation of the dollar index's eighth weekly gain", "FERC large-load final rule", "Texas PUC 17 Dec outcome and Meta item", "House vote on the chip export package", "Nvidia 9 Dec 8-K scope of investigations", "Nasdaq-100 reconstitution and quad witching flows", "Hyperscaler capex updates and Oracle results", "VWRA no-material-news check", "Second independent in-window outlet (non-CNBC) for any rates or equity claim"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
