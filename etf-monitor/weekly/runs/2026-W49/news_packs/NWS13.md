# Week pack NWS13: Commodities and energy (week 2026-W49)

## Scope (pillars v3)
Explorer rounds on OPEC+ decisions, oil and gas inventories and supply outages, central-bank gold buying, silver, copper, battery metals, uranium, agriculture and broad commodity indices. Each oil move must be classified as supply-driven or demand-driven. Scores energy_oil, materials_mining_metals, gold_precious and commodities_broad from -2 to +2 against the world. The planner must cover this pillar when MAC07 turns its flag.

Sources: Web search. Primary sources: OPEC, IEA, EIA weekly reports, World Gold Council, LBMA. Tier 2 press. FRED DCOILBRENTEU; yfinance CL=F, GC=F, HG=F.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
energy_oil, commodities_broad, materials_mining_metals, gold_precious, clean_energy_thematic

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| energy_oil | XLE | 0.79 | 0.17 | 0.22 | 0.02 |  |
| commodities_broad | CL=F | -0.25 | -0.03 | -4.05 | -0.21 |  |
| materials_mining_metals | XLB | -0.53 | -0.25 | 3.11 | 0.72 |  |
| gold_precious | GLD | 0.19 | 0.06 | 0.69 | 0.11 |  |
| clean_energy_thematic | ICLN | -1.39 | -0.45 | -2.07 | -0.33 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC07": {
  "name": "Oil and growth shock",
  "reading": "oil 98.3 USD, 3m +2.4%",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "energy_oil", "score": 0, "confidence": "low", "rationale": "Unchanged at 0. The November slide was supply-driven (a Gulf war-premium unwind with recovering exports). US demand held (product supplied 21.24 mb/d, T1), and record US output, a commercial build and a faster SPR draw add bearish supply evidence. Against that, in-window Hormuz mine strikes (CNBC 24 Nov, verified) and a late-week rebound left Brent slightly up for the week. The OPEC+ Q1 2027 rollover is a T3-relayed leak only. Confidence was capped from medium to low because the pillar is unsaturated.", "falsifier": "-1 if the official OPEC+ outcome is a surprise hike, quota breakdown or Iraq exit, or if T2 confirms Hormuz flows normalising while the SPR draw continues. +1 if Houthi strikes disrupt Yanbu or Jeddah loadings, or Hormuz transits fall materially on T2 confirmation.", "fact_ids": ["O-F1", "O-F2", "O-F5", "O-F6", "O-F7", "O-F9", "O-F10", "O-F11", "O-F12", "O-F13", "G-F1", "G-F3", "G-F4", "M-F1", "M-F2"], "n_sources": 5}, {"group": "commodities_broad", "score": 0, "confidence": "low", "rationale": "Energy dominates the broad baskets and its picture is balanced: a supply-driven slide with an in-window rebound. Base metals were mixed (copper ~flat, aluminium -6.3%, T3), and precious metals bounced from 15-month lows against a hawkish Fed and a strong dollar (T3). No index-level source was found.", "falsifier": "-1 on T2-confirmed oil surplus plus a sustained dollar rally after a hawkish 9 Dec FOMC. +1 on a confirmed Gulf or Red Sea supply shock or a sizeable China stimulus.", "fact_ids": ["O-F1", "O-F9", "O-F13", "G-F1", "C-F2", "C-F8", "P-F1", "P-F3"], "n_sources": 5}, {"group": "materials_mining_metals", "score": 0, "confidence": "low", "rationale": "T1 China construction data are weak (FAI -8.1%, property investment -21.6%, new starts -24.4%), and NBS spot copper fell 1.8% for 11-20 Nov. No stimulus was found. LME copper was flat with rising stocks and aluminium fell 6% (T3). Unchanged.", "falsifier": "+1 if T1 or T2 confirms a late-November State Council or Politburo property or infrastructure package, or an earlier Section 232 refined-copper tariff. -1 if T2 ties the 25 Nov metals drop to China-negative policy.", "fact_ids": ["C-F1", "C-F2", "C-F4", "C-F5", "C-F6", "C-F8", "C-F9"], "n_sources": 3}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "All in-window evidence is T3 (Kitco). The headwinds are hawkish: a December hike ~97% priced, GDP 4.3%, PCE 3.8% and the dollar near a 22-month high. Against that, gold bounced from its 15-month low, the hike is already priced, and RBI holdings are unchanged. Sovereign selling is unconfirmed, and WGC November data are not yet out.", "falsifier": "-1 if T1 or T2 confirms sovereign selling or WGC November shows large western ETF outflows. +1 if the 9 Dec FOMC delivers a dovish hike or pause with falling TIPS yields.", "fact_ids": ["P-F1", "P-F2", "P-F3", "P-F4", "P-F5", "P-F7", "P-F8", "P-F9", "P-F10", "P-F11"], "n_sources": 2}, {"group": "clean_energy_thematic", "score": 0, "confidence": "low", "rationale": "Kazatomprom governance shock in T1 releases: three executive exits, a KNB probe and 3Q26 accounts without an auditor's report (verified). Guidance is reaffirmed and operations are said to be unaffected. Uranium spot eased and lithium fell ~16% m/m (T3). These are small, mixed signals for a basket made up mostly of solar, wind and utilities.", "falsifier": "+1 (mild) if Kazatomprom cuts 2026/27 guidance or delays deliveries and term prices jump. -1 if the lithium slide triggers impairments alongside a rate-driven renewables selloff.", "fact_ids": ["U-F1", "U-F2", "U-F3", "U-F4", "U-F5", "U-F6", "U-F7", "U-F8"], "n_sources": 3}], "open_threads": ["Official OPEC+ 29 Nov ministerial outcome (2027 quotas, Iraq/Kazakhstan baselines) with T2 confirmation", "T2 confirmation plus counter-fact on Gulf/Red Sea supply: Hormuz transits, the claimed Houthi strike on a Saudi refinery (not on the cited CNBC 29 Nov page), Yanbu/Jeddah loadings, Sharara, IEA OMR surplus. The verifier's counter-fact search was blocked by the search cap.", "CL=F 1w -6.77% vs Brent slight weekly gain: WTI 87.59 (20 Nov) to ~83 (27 Nov) vs Brent 92.76 to 95.44. Likely a roll or basis effect; sets no score.", "FRED DCOILBRENTEU Nov 2026 values not re-confirmed by the verifier (file truncated in fetch); EIA table1 and CNBC prices corroborate the level.", "Saudi Aramco January 2027 OSPs (early December)", "Baker Hughes 21 Nov count (primary page 403)", "WGC November ETF flows and October central-bank statistics; PBoC November reserves", "8-9 Dec FOMC outcome", "Kazatomprom: T2 reaction, term contracting and 2027 guidance; Cameco November month-end term price", "Lithium: Albemarle/SQM responses and GFEX curtailment news", "SHFE and bonded copper stocks, Yangshan premium; cause of the 25 Nov base-metals drop; China stimulus and Section 232 copper timing", "S&P 500 energy EPS revisions in November", "DOE SPR release schedule and end date"]}

## Activity index A = 1 (explorer floor = 1 + A = 2, cap 6 per round)
