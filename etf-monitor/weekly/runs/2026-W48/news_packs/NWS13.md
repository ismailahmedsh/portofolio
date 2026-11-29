# Week pack NWS13: Commodities and energy (week 2026-W48)

## Scope (pillars v3)
Explorer rounds on OPEC+ decisions, oil and gas inventories and supply outages, central-bank gold buying, silver, copper, battery metals, uranium, agriculture and broad commodity indices. Each oil move must be classified as supply-driven or demand-driven. Scores energy_oil, materials_mining_metals, gold_precious and commodities_broad from -2 to +2 against the world. The planner must cover this pillar when MAC07 turns its flag.

Sources: Web search. Primary sources: OPEC, IEA, EIA weekly reports, World Gold Council, LBMA. Tier 2 press. FRED DCOILBRENTEU; yfinance CL=F, GC=F, HG=F.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
energy_oil, commodities_broad, materials_mining_metals, gold_precious, clean_energy_thematic

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| energy_oil | XLE | -3.78 | -0.83 | -8.73 | -0.95 |  |
| commodities_broad | CL=F | -6.77 | -0.71 | -18.73 | -0.98 |  |
| materials_mining_metals | XLB | 2.18 | 1.0 | 2.25 | 0.52 |  |
| gold_precious | GLD | -2.13 | -0.69 | -2.7 | -0.44 |  |
| clean_energy_thematic | ICLN | 0.87 | 0.28 | 0.45 | 0.07 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC07": {
  "name": "Oil and growth shock",
  "reading": "oil 91.8 USD, 3m +4.0%",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "energy_oil", "score": 0, "confidence": "low", "rationale": "EIA data show a second weekly commercial crude build (+3.4 mb to 417.8 mb), an ongoing SPR draw and US output near 14.0 mb/d; T3 relays of ING and Bloomberg point to rising OPEC+ and Russian supply. Verifier note: FRED shows Brent already at $90.16 on 10 Nov, so in-window prices were roughly flat ($95.17 to $92.94), not a fresh collapse. Two-sided Hormuz/Iran risk is T3-only. Held at 0.", "falsifier": "-1 if IEA/OPEC November reports or T2 confirm a growing 4Q26-2027 surplus with OPEC+ unwinding; +1 if Hormuz flows fall materially, blockade clashes escalate or OPEC+ pauses.", "fact_ids": ["O-F1", "O-F2", "O-F3", "O-F4", "O-F5", "O-F7", "P-F2", "P-F3", "P-F4", "P-F6", "P-F7", "P-F8"], "n_sources": 4}, {"group": "commodities_broad", "score": 0, "confidence": "low", "rationale": "Metals and precious fell sharply (LME copper -8.6%, gold -9.5%, silver >15%), while energy, the dominant basket weight, was roughly flat in-window with two-sided risk. No basket-level (BCOM/GSCI) source. Default 0, negative tilt.", "falsifier": "-1 if an index-provider or T2 source shows broad indices down materially on dollar strength and confirmed oil surplus; +1 on a Gulf supply shock.", "fact_ids": ["O-F4", "C-F6", "G-F1", "G-F2", "G-F7"], "n_sources": 4}, {"group": "materials_mining_metals", "score": 0, "confidence": "low", "rationale": "NBS 17 Nov release (verified): non-ferrous output -1.2% y/y; 16 Nov release (FAI -8.1%, property -21.6%, retail +0.4%) could not be re-fetched (HTTP 503). Westmetall LME data (verified) show copper cash 13,375 to 12,230.50 (about -8.6%) with stocks up to 332 kt. Two independent verified sources; capped at low confidence because the pillar is unsaturated. [Cross-pillar synthesis W47: set to 0 as a duplicate event; see verifier_changes.]", "falsifier": "Wrong if China announces sizeable infrastructure/property stimulus, a refined-copper Section 232 tariff revives COMEX-LME arbitrage, or SHFE tightness forces a rebound.", "fact_ids": ["C-F1", "C-F2", "C-F3", "C-F4", "C-F6", "C-F7", "C-F11"], "n_sources": 3}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "WGC 16 Nov (T1, verified) cites a sharp dollar rally, 10y TIPS +~30bp in November and Waller floating a 50bp December hike. Kitco 20 Nov (verified) reports gold -9.5% testing $3,500 and silver >15% lower with the dollar near a 19-month high. PBoC and China/India ETF buying are lagged offsets. Capped at low confidence (unsaturated, no T2). [Cross-pillar synthesis W47: set to 0 as a duplicate event; see verifier_changes.]", "falsifier": "Wrong if the Fed signals no December hike, the dollar reverses, November central-bank data accelerate, or Western gold ETFs turn to inflows.", "fact_ids": ["G-F1", "G-F2", "G-F3", "G-F4", "G-F5", "G-F7", "G-F8"], "n_sources": 2}, {"group": "clean_energy_thematic", "score": 0, "confidence": "low", "rationale": "Lithium carbonate at a one-year low (ambiguous: hurts miners, helps battery/EV makers); uranium flat near $90/lb; null check on Cameco/Kazatomprom. T3 price data only. Default 0.", "falsifier": "-1 on confirmed lithium miner curtailments/downgrades hitting miner-heavy ETFs; +1 on large utility uranium contracting or a policy support package.", "fact_ids": ["C-F8", "C-F9", "C-F12"], "n_sources": 2}], "open_threads": ["IEA OMR / OPEC MOMR November 2026 not read (iea.org 403, opec.org 402)", "OPEC+ ministerial date and Jan-Mar 2027 target signals not found", "Saudi Aramco January 2027 OSPs (due early December)", "Hormuz tanker strikes, Iran blockade and Houthi Riyadh strikes still T3-only; T1/T2 confirmation needed to restore severity 2-3", "Libya Sharara restart (post-window outage ~365k bpd)", "US SPR release schedule and end date", "Baker Hughes rig count 20 Nov not retrieved", "T2 confirmation of the gold/silver selloff and Western gold ETF flows", "Poland/Saudi official gold selling unconfirmed", "WGC October central-bank statistics and PBoC November reserves (early December)", "Fed December hike pricing and 10y TIPS", "Refined-copper Section 232 timing", "China stimulus response to weak October FAI and property data; NBS 16 Nov release to be re-fetched (503)", "Uranium term contracting and lithium supply curtailments", "Brent end-October level ($120.15) not verified; in-window Brent roughly flat vs 10 Nov", "S&P 500 energy-sector EPS revisions not checked", "Verifier counter-fact search for Hormuz items not run: shared web-search budget exhausted"]}

## Activity index A = 1 (explorer floor = 1 + A = 2, cap 6 per round)
