# Week pack NWS01: Global macro and central banks (week 2026-W48)

## Scope (pillars v3)
Lead agent plus explorer rounds (news_agent_design). Scope: Fed, ECB, BoE, BoJ, PBoC, SNB and CBUAE decisions, guidance and minutes, plus growth, labour and inflation surprises published in the ISO-week window. Scores global_equity, us_large_broad, developed_ex_us, em_broad, govt_bonds and gold_precious from -2 to +2 for the next 1-3 months, each against the world, with confidence and at least 2 dated sources. Also gives an absolute risk-on, neutral or risk-off label, logged only and never used to time deposits (S0). A score of +/-2 needs the policy decision or official release itself as a source. The planner must cover this pillar when MAC01, MAC04 or MAC08 turns its flag.

Sources: Web search. Primary sources: federalreserve.gov, ecb.europa.eu, bankofengland.co.uk, boj.or.jp, pbc.gov.cn, snb.ch, centralbank.ae, BLS, BEA, Eurostat. Tier 2: Reuters, Bloomberg, FT, WSJ. The week pack carries the MAC01-MAC10 readings.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
global_equity, us_large_broad, developed_ex_us, em_broad, govt_bonds, gold_precious

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| global_equity | VT | 0.0 | 0.0 | 0.0 | 0.0 |  |
| us_large_broad | SPY | -0.12 | -0.21 | -0.31 | -0.27 |  |
| developed_ex_us | EFA | -1.15 | -1.2 | 0.43 | 0.22 |  |
| em_broad | EEM | 2.21 | 1.14 | -1.05 | -0.27 |  |
| govt_bonds | IEF | -5.69 | -2.55 | 3.04 | 0.68 | YES |
| gold_precious | GLD | -2.13 | -0.69 | -2.7 | -0.44 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC01": {
  "name": "Recession indicators",
  "reading": "10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00",
  "flag": true
 },
 "MAC04": {
  "name": "Real rates and inflation",
  "reading": "10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9%",
  "flag": false
 },
 "MAC08": {
  "name": "Financial conditions",
  "reading": "NFCI -0.44",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "This is the world benchmark (VWRA.L), so its score against the world is 0 by construction. The absolute backdrop was risk-off: the S&P 500 fell into correction, the VIX went above 30 (CNBC), the minutes are hawkish (T1) and a December hike is fully priced. In the local cache VT fell 8.5% from Nov 13 to Nov 20. This sets the logged risk label only.", "falsifier": "Not applicable to the relative score, because this is the benchmark.", "fact_ids": ["R1-T5-F1", "R1-T5-F2", "R1-T1-F2", "R1-T1-F7"], "n_sources": 3}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The Fed headwinds are US-specific: the hawkish minutes, Cook and Jefferson (all T1), Waller's 50bp talk, and the AI valuation and financing risk flagged in the minutes. They are offset by global tightening: UK CPI 3.6%, euro-area HICP 4.0%, and Ueda and Takata pointing to more BoJ hikes. Cached SPY was -0.05pp against VT in the window. US data were mixed (claims 203k, retail +0.2%), so there is no 1-3 month edge.", "falsifier": "A 50bp December hike or hawkish 2027 dots while non-US central banks pause would mean -1. A Fed signal of a pause after December, with an AI-led rebound, would mean +1.", "fact_ids": ["R1-T1-F2", "R1-T1-F3", "R1-T1-F10", "R1-T1-F11", "R1-T2-F5", "R1-T2-F6", "R1-T5-F4", "R1-T5-F6", "R2-T3-F8"], "n_sources": 6}, {"group": "developed_ex_us", "score": 0, "confidence": "low", "rationale": "Headline inflation re-accelerated: UK CPI 3.6% (verified), euro-area HICP 4.0%, and Japan CPI 2.3%. Core inflation is contained (UK 2.8%, euro area 2.6%, Japan core-core 2.2%). Bailey and Ueda leaned hawkish, while Lagarde gave no guidance. The pack shows EFA -1.49pp in 1w, but the cached closes give +0.80pp against VT, so the lag is not confirmed.", "falsifier": "BoE or ECB December hike repricing, or a JGB selloff, would mean -1. A BoJ hike with a sharp USDJPY fall and stable equities would mean +1.", "fact_ids": ["R1-T3-F1", "R1-T3-F2", "R1-T3-F3", "R1-T3-F5", "R1-T4-F1", "R1-T4-F3", "R2-T3-F2", "R2-T3-F8"], "n_sources": 5}, {"group": "em_broad", "score": 0, "confidence": "low", "rationale": "There was no China easing: the Nov 20 LPR was unchanged at 3.0%/3.5% and PBoC releases from Nov 14-20 show no RRR cut. The broad dollar is up 3.2% over 3m (MAC05), a headwind. Verifier counter-fact: the pack's EEM +3.75pp 1w is not reproduced by the cache, where EEM fell 11.6% (-3.1pp against VT, Nov 13-20). The 'unexplained outperformance' premise is likely a data artefact.", "falsifier": "T2-confirmed China stimulus or PBoC easing, or a sustained dollar reversal, would mean +1. A larger US hike that pushes the dollar higher would mean -1.", "fact_ids": ["R1-T4-F7", "R1-T4-F10", "R2-T4-F4"], "n_sources": 2}, {"group": "govt_bonds", "score": -1, "confidence": "low", "rationale": "The policy path is hawkish across central banks. The FOMC minutes (T1, verified) show almost all participants favour further hikes, a couple are open to more than 25bp (the lead said 'some'), and staff flag a risk of unanchored expectations. Cook (T1, verified) and Jefferson back a stronger response, and CNBC (T2, verified) reports a December hike fully priced. UK and euro-area inflation rose, and the ECB FSR (verified) warns of a global repricing of sovereign risk. Strong counter-fact: in the window the 10y fell 23bp (verified) and cached IEF rose 1.79% while VT fell 8.5%. That is about +10pp against the world, a strong hedge in a risk-off week. It argues against confidence above low.", "falsifier": "Softer November CPI or payrolls, a Fed signal of a pause after December, or a growth or AI-credit shock that keeps the 10y below about 4.8% and IEF ahead of the world would mean 0 or +1.", "fact_ids": ["R1-T1-F2", "R1-T1-F3", "R1-T1-F5", "R1-T1-F7", "R1-T1-F10", "R1-T1-F11", "R1-T2-F1", "R1-T2-F3", "R1-T3-F3", "R1-T3-F4"], "n_sources": 6}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "The forces offset. The hawkish Fed path (T1) raises the real-rate cost, but 10y TIPS yields fell from 2.91% to 2.77% in the window (T1). No in-window source on central-bank buying was found. Cached GLD fell 9.2% in absolute terms but was only -0.65pp against VT.", "falsifier": "10y real yields above about 3% on a 50bp hike would mean -1. Real yields below about 2.5%, or a central-bank buying or geopolitical shock, would mean +1.", "fact_ids": ["R1-T1-F2", "R1-T1-F7", "R1-T2-F3"], "n_sources": 2}], "open_threads": ["Pack 1w-vs-world figures (IEF -4.5, EEM +3.75, EFA -1.49) do not reconcile with cache/v3_rawclose_usd.pkl for Nov 13-20 (IEF +10.3, EEM -3.11, EFA +0.80 vs VT). Check the packs_v3 return window before the engine re-run.", "T2 (Reuters, Bloomberg, FT, WSJ) confirmation of the Treasury and gold reaction to the minutes, and the Nov 20 rally catalyst.", "Barr Nov 16 AI financial-stability speech; Waller Nov 18 'shock' remark from a primary source.", "Exact CME FedWatch odds of a 50bp December hike.", "EEM: the cached closes show a large fall (-11.6% abs) not discussed by the explorers. Find the driver (Taiwan and Korea selloff per NWS11).", "Gilt, Bund, JGB and USDJPY moves, and BoE, ECB and BoJ December hike pricing; Lane and Vujcic speeches.", "SNB news in the window not checked.", "CBUAE base-rate follow-through unverified (403). Info only.", "VIX backwardation verified only via MAC03.", "Upcoming: US November CPI and PCE, Dec 8-9 FOMC size, BoJ Dec 17-18, BoE Dec 17, possible government shutdown, Iran and oil risk."]}

## Activity index A = 4 (explorer floor = 1 + A = 5, cap 6 per round)
