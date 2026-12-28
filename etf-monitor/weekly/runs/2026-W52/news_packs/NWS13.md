# Week pack NWS13: Commodities and energy (week 2026-W52)

## Scope (pillars v3)
Explorer rounds on OPEC+ decisions, oil and gas inventories and supply outages, central-bank gold buying, silver, copper, battery metals, uranium, agriculture and broad commodity indices. Each oil move must be classified as supply-driven or demand-driven. Scores energy_oil, materials_mining_metals, gold_precious and commodities_broad from -2 to +2 against the world. The planner must cover this pillar when MAC07 turns its flag.

Sources: Web search. Primary sources: OPEC, IEA, EIA weekly reports, World Gold Council, LBMA. Tier 2 press. FRED DCOILBRENTEU; yfinance CL=F, GC=F, HG=F.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
energy_oil, commodities_broad, materials_mining_metals, gold_precious, clean_energy_thematic

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| energy_oil | XLE | 2.26 | 0.49 | 1.1 | 0.12 |  |
| commodities_broad | CL=F | -2.2 | -0.23 | -2.79 | -0.15 |  |
| materials_mining_metals | XLB | 0.6 | 0.27 | -4.31 | -0.97 |  |
| gold_precious | GLD | -2.27 | -0.73 | -1.05 | -0.17 |  |
| clean_energy_thematic | ICLN | -1.4 | -0.44 | 1.43 | 0.23 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC07": {
  "name": "Oil and growth shock",
  "reading": "oil 93.0 USD, 3m -19.0%",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.82); Baa-10y 1.58 (off); MAC03 VIX 14.8, VIX/VIX3M 0.79 (off); MAC04 10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 93.0 USD, 3m -19.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -5.8% from high (-5.8% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +2.5% (off); MAC10 3 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "energy_oil", "score": 0, "confidence": "low", "rationale": "Two-sided: in-window escalation (Rubio Dec 21 war unresolved, Houthi strikes on Saudi targets, drones hit tankers off Iraq, Brent ~$90.6) vs physical glut (EIA Q4 builds >1 mb/d, Goldman 2027 surplus 2 mb/d, flows ~75-80%+ of pre-war). Verified in-window T2: CNBC Dec 20 and Dec 21. Net 0. OPEC+/MOMR unverified.", "falsifier": "+1: Hormuz transits fall well below ~100/72h, Saudi refinery damage confirmed, or OPEC+ cut. -1: credible ceasefire/talks, or T2-confirmed OPEC+ quota rise or MOMR demand cut.", "fact_ids": ["iran.F1", "iran.F3", "iran.F4", "iran.F5", "iran.F6", "iran.F7", "iran.F8", "iran.F11", "opec.F2", "opec.F3", "opec.F4", "macro.F3"], "n_sources": 4}, {"group": "commodities_broad", "score": 0, "confidence": "low", "rationale": "Energy-dominated; oil premium vs surplus balanced. Metals soft on China property and DXY ~106, copper rebounding in-window on supply outages (T3 only). No T1/T2 in-window broad demand shock.", "falsifier": "Brent decisively >$95 or <$80 on confirmed flow changes, or T2 in-window evidence of metals weakness outweighing energy.", "fact_ids": ["iran.F1", "iran.F7", "iran.F8", "metals.F1", "metals.F6", "metals.F7"], "n_sources": 4}, {"group": "materials_mining_metals", "score": 0, "confidence": "low", "rationale": "Negative background (NBS: property investment -22.1% YTD, non-ferrous output -2.9% y/y; copper one-year low Dec 15; tariff dropped) but in-window evidence only T3 and two-sided (copper toward $5.42 on Los Bronces/DRC outages, lithium flat). 0 with negative lean.", "falsifier": "-1 on T2 in-window China demand downgrade, LME/SHFE stock builds or dollar-driven metals hit; toward +1 on persistent outages plus CEWC stimulus.", "fact_ids": ["metals.F1", "metals.F3", "metals.F4", "metals.F5", "metals.F6", "metals.F7", "metals.F8"], "n_sources": 3}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "No in-window source; fewer than 2 valid dated in-window sources, so 0/low by rule. WGC background: PBoC +20t Nov (25th month), CB +40t Oct; China ETF outflow -8.5t, LBMA -6.6% in Nov, consistent with dollar/Fed-driven selling.", "falsifier": "-1 on T2 in-window reports of large Western ETF outflows plus PBoC pause; +1 on dollar reversal or dovish Fed repricing.", "fact_ids": ["gold.F1", "gold.F2", "gold.F3", "gold.F4", "gold.F5"], "n_sources": 1}, {"group": "clean_energy_thematic", "score": 0, "confidence": "low", "rationale": "Single source (ICLN issuer page, YTD NAV -8.45%, no flows); fewer than 2 valid dated sources, so 0/low by rule.", "falsifier": "In-window evidence of sustained inflows or material renewable subsidy/tariff/policy change.", "fact_ids": ["opec.F6", "opec.F1"], "n_sources": 1}], "open_threads": ["Brent/WTI baseline mismatch: brief's '$81' matches WTI; Brent ~$90.6. Recheck MAC07 trigger inputs.", "November PCE release Dec 23 is the main commodity-to-core channel (rates/macro pillars).", "mena_gulf -1 suggested by explorers (outside NWS13 map); pass to owning pillar.", "Hormuz daily transit counts and war-risk insurance premia.", "Scale/duration of Los Bronces and DRC export suspensions.", "T1 text of US refined-copper tariff decision.", "WGC November CB data (early Jan) and PBoC December reserves (~Jan 7).", "OPEC+ Q1 2027 decision and December MOMR unverified (opec.org 402).", "Reuters/Bloomberg/IEA sources not reached (search budget exhausted)."]}

## Activity index A = 1 (explorer floor = 1 + A = 2, cap 6 per round)
