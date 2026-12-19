# Week pack NWS13: Commodities and energy (week 2026-W51)

## Scope (pillars v3)
Explorer rounds on OPEC+ decisions, oil and gas inventories and supply outages, central-bank gold buying, silver, copper, battery metals, uranium, agriculture and broad commodity indices. Each oil move must be classified as supply-driven or demand-driven. Scores energy_oil, materials_mining_metals, gold_precious and commodities_broad from -2 to +2 against the world. The planner must cover this pillar when MAC07 turns its flag.

Sources: Web search. Primary sources: OPEC, IEA, EIA weekly reports, World Gold Council, LBMA. Tier 2 press. FRED DCOILBRENTEU; yfinance CL=F, GC=F, HG=F.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
energy_oil, commodities_broad, materials_mining_metals, gold_precious, clean_energy_thematic

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| energy_oil | XLE | 0.15 | 0.03 | -5.43 | -0.59 |  |
| commodities_broad | CL=F | 3.23 | 0.34 | -7.92 | -0.42 |  |
| materials_mining_metals | XLB | -3.12 | -1.45 | -2.59 | -0.6 |  |
| gold_precious | GLD | -3.35 | -1.08 | -0.8 | -0.13 |  |
| clean_energy_thematic | ICLN | 2.2 | 0.71 | 3.54 | 0.57 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC07": {
  "name": "Oil and growth shock",
  "reading": "oil 83.3 USD, 3m -36.3%",
  "flag": true
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.71% (3m +1.01); Baa-10y 1.65 (ON); MAC03 VIX 17.8, VIX/VIX3M 0.87 (off); MAC04 10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 83.3 USD, 3m -36.3% (ON); MAC08 NFCI -0.43 (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +4.2% (off); MAC10 5 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "energy_oil", "score": 0, "confidence": "low", "rationale": "T1 EIA data are bearish: a 4th straight crude build to 422.2 mb (verified), product builds, record output of 14.09 mb/d, SPR draws of about 3 mb/wk. CNBC: an 18-21% November slide and an IEA Q4 surplus. Offsetting physical risk: Hormuz transits at about 36/day against about 138 (verified), Houthi threats to Saudi Red Sea ports, the Iranian blockade, Dated Brent at about $98 in backwardation over futures at about $95. CNBC (verified) says OPEC+ ended without agreement after Iraq disputed the capacity review; baselines deferred to 6 June. That is a freeze, not a breakdown, and it is single-T2.", "falsifier": "+1 if T1/T2 confirms damage to Yanbu/Jeddah loadings or a further material drop in Hormuz transits. -1 if T1 confirms an OPEC+ quota breakdown or Iraq exit, or Hormuz normalises alongside further EIA builds and an IEA December surplus.", "fact_ids": ["G-F1", "G-F2", "G-F3", "G-F4", "G-F5", "G-F7", "G-F8", "G-F9", "G-F10", "G-F11", "G-F12", "G-F13", "G-F14", "S-F5"], "n_sources": 3}, {"group": "commodities_broad", "score": 0, "confidence": "low", "rationale": "Energy-heavy baskets inherit oil's offsetting picture of a surplus trend against Gulf and Red Sea risk. Copper's -15% November was idiosyncratic (NBS: aluminium only -0.5%). Precious metals were firm in the week to 4 Dec; a hawkish December Fed and a firm USD weigh. No index-level catalyst was confirmed.", "falsifier": "-1 on a hawkish FOMC hike with further USD strength plus a confirmed oil surplus. +1 on a confirmed Gulf/Red Sea supply shock or a sizeable China CEWC stimulus.", "fact_ids": ["G-F4", "G-F9", "G-F11", "G-F12", "C-F4", "C-F9", "P-F5", "P-F6"], "n_sources": 4}, {"group": "materials_mining_metals", "score": 0, "confidence": "low", "rationale": "Reuters/Kitco (verified) ties the copper rout to the AI-equity selloff, rate fears and tariff-redirected US stocks returning to LME New Orleans as Section 232 expectations fade. China's physical market is tight: Yangshan $400-405 against $138, SHFE stocks -15.4% (verified), smelting profits +71.7%. But the NBS PMI is 49.4 (verified) with destocking and no stimulus. Spec positioning is at a 7-year low, so the risks are balanced.", "falsifier": "-1 if LME stocks rise above 400kt while the Yangshan premium collapses, or Commerce formally drops the refined-copper tariff. +1 if T1/T2 confirms a CEWC/Politburo infrastructure or property package.", "fact_ids": ["C-F1", "C-F2", "C-F3", "C-F4", "C-F5", "C-F6", "C-F7", "C-F8", "C-F9", "C-F10", "C-F11", "U-F1"], "n_sources": 3}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "The WGC T1 (verified, 3 Dec) shows official demand intact: 40t net in October, PBoC +26t (129t YTD); Russia and Turkey selling is small. WGC 30 Nov: US data cemented a December hike, a firm-USD headwind. SAFE November (about +20t) and the WGC +4% weekly gain were published 7 Dec, out of window (background only). November ETF flows are not yet published; the 2 Dec rally and the UBS cut are unconfirmed.", "falsifier": "+1 if the 8-9 Dec FOMC holds or is dovish and November ETF inflows are confirmed. -1 on a hawkish hike with more signalled, plus ETF outflows or a PBoC halt.", "fact_ids": ["P-F1", "P-F2", "P-F3", "P-F4", "P-F5", "P-F6", "P-F7"], "n_sources": 2}, {"group": "clean_energy_thematic", "score": 0, "confidence": "low", "rationale": "Cameco month-end (T1): term price 98.50 (from 98.00), spot 89.78 (from 91.55), steady with no catalyst. Kazatomprom's governance shock was handled 27 Nov with 2026 guidance reaffirmed (background); the only in-window release was an ESG rating, and there is no 2027 guidance. No lithium curtailment was confirmed (T3 only). ICLN's 4-week drift has no news driver.", "falsifier": "+1 if Kazatomprom cuts 2027 guidance (Reuters/Bloomberg) or T2 confirms GFEX/Yichun curtailments lifting lithium above CNY 100k/t. -1 on T2-confirmed adverse subsidy policy or a rate-driven renewables selloff.", "fact_ids": ["U-F1", "U-F3", "U-F5", "U-F6"], "n_sources": 2}], "open_threads": ["Official OPEC+ outcome: T2 says baselines were deferred to 6 June after Iraq disputed capacity; needs T1 or a second T2", "Saudi Aramco January 2027 OSPs", "Yanbu/Jeddah loadings and Houthi strike confirmation (T1 Aramco/SPA or Reuters)", "T1 confirmation (JMIC/UKMTO/CENTCOM primary) of Hormuz transit counts and the Iranian blockade, required to restore severity 2/3", "DOE SPR release schedule and end date", "Baker Hughes rig counts for 26 Nov and 4 Dec (primary page 403)", "IEA December OMR surplus (about 11 Dec)", "Libya Sharara output status", "WTI-Brent basis: Dated $11-16 against futures about $8; CL=F roll 18-21 Dec", "WGC November ETF flows; 2 Dec gold/silver move; UBS target cut", "8-9 Dec FOMC outcome", "Crypto-to-gold rotation (WGC/Vanda)", "Formal Section 232 refined-copper status", "China December Politburo/CEWC; RatingDog November PMI", "Yangshan premium path after the $500 record", "XLB +3.11% vs world over 4 weeks against the copper drawdown", "Kazatomprom 2027 guidance and KNB/auditor follow-up", "GFEX/Yichun lithium curtailments; Albemarle/SQM", "S&P 500 Materials EPS revisions", "EIA December STEO (8 Dec) and November CPI energy"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
