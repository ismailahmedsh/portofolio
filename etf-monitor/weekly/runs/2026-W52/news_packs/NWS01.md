# Week pack NWS01: Global macro and central banks (week 2026-W52)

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
| us_large_broad | SPY | -0.04 | -0.07 | 1.5 | 1.18 |  |
| developed_ex_us | EFA | 1.22 | 1.24 | 0.25 | 0.12 |  |
| em_broad | EEM | -1.7 | -0.87 | -0.82 | -0.21 |  |
| govt_bonds | IEF | -2.05 | -0.84 | -0.88 | -0.18 |  |
| gold_precious | GLD | -2.27 | -0.73 | -1.05 | -0.17 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC01": {
  "name": "Recession indicators",
  "reading": "10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03",
  "flag": true
 },
 "MAC04": {
  "name": "Real rates and inflation",
  "reading": "10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9%",
  "flag": false
 },
 "MAC08": {
  "name": "Financial conditions",
  "reading": "NFCI -0.44",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.82); Baa-10y 1.58 (off); MAC03 VIX 14.8, VIX/VIX3M 0.79 (off); MAC04 10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 93.0 USD, 3m -19.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -5.8% from high (-5.8% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +2.5% (off); MAC10 3 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "World benchmark, relative 0 by construction. The W51 gap against SPY reflects US-led tech leadership and a firm dollar (USD/JPY 161-165). No structural policy shift in the window. Fed, BoJ and BoE tightening is pre-window background.", "falsifier": "A disorderly yen-carry unwind after MOF intervention, JGB 10y above 3% or US 10y real yield above 3% causing a global de-rating; or the Dec 21 H.10 showing a sharp break in the broad dollar.", "fact_ids": ["T1-F1", "T1-F10", "T3-F3", "T3-F5", "T4-F2", "T4-F5", "T4-F7"], "n_sources": 4}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The +2.0% one-week outperformance (z 3.52) is explained by an AI and semis relief rebound (S&P +3.3%, Nasdaq +5.5%, SOX +8%, NVDA +12% Dec 17). That is price and positioning, not a change in policy or fundamentals. Headwinds: about 83% January hike odds (verified on CNBC), 10y real yield 2.84%, 2027 SEP median 4.6. All in-window explanatory sources are CNBC (one outlet), so not enough for |1|. Verifier capped confidence at low.", "falsifier": "-1 if a T2 source other than CNBC confirms January hike odds above 70% in the window with the 10y real yield moving toward 3%, or shows the outperformance came from one-off flows that reverse; -1 if the House passes the chip bills and AI names sell off. +1 if the Dec 23 PCE is soft and January hike odds collapse.", "fact_ids": ["T1-F1", "T1-F2", "T1-F3", "T1-F4", "T1-F6", "T1-F8", "T2-F2", "T3-F3"], "n_sources": 3}, {"group": "developed_ex_us", "score": 0, "confidence": "low", "rationale": "The BoJ 1.5% rate took effect Dec 21 (7-2, no set pace). The JGB 10y is 2.73%, below the 3% trigger. The BoE held 5-4 and kept a February hike open; the ECB hike is unconfirmed. EFA's -1.6% relative move fits USD translation. The only in-window item is Nikkei reporting that retail traders expect intervention (verified), which is not enough for a score.", "falsifier": "+1 if MOF intervenes and USDJPY falls below about 155 with a broad dollar reversal. -1 if USDJPY breaks 165 without intervention while ECB and BoE tightening hits weak PMIs, confirmed by T2 in the window.", "fact_ids": ["T4-F1", "T4-F2", "T4-F3", "T4-F5", "T4-F7", "T5-F1", "T5-F2", "T1-F10", "T8-F1"], "n_sources": 5}, {"group": "em_broad", "score": 0, "confidence": "low", "rationale": "The China LPR held at 3.00% and 3.50% (verified Dec 21), so no easing follow-through. The CNY fixing was stable at 6.7083. TWSE saw foreign net buying of NT$50.6bn on Dec 21. Counter-fact the lead omitted: Korea Herald (T3, Dec 21) reports four straight sessions of foreign net selling of KOSPI shares, but ties it to one-off EWY year-end distribution sales and says the pressure has eased; the won firmed to 1,332. The flows are mixed and technical, so the score stays 0.", "falsifier": "+1 if a quantified CEWC fiscal package or an RRR cut is confirmed by T1 plus T2 in the window, with sustained foreign buying in KOSPI and TAIEX. -1 on multi-day foreign selling in KRX and TWSE that is not explained by ETF flows, or the CNY fixing weakening past about 6.75.", "fact_ids": ["T6-F1", "T6-F2", "T6-F3", "T6-F4", "T9-F1", "T9-F2", "T9-F3"], "n_sources": 3}, {"group": "govt_bonds", "score": 0, "confidence": "low", "rationale": "The UST 10y is 4.98% (above the 4.85% falsifier), the 2y 4.81% and the 10y real yield 2.84%, all as of Dec 18, before the window. The SEP implies two more hikes in 2027. CNBC cites about 83% January hike odds (single outlet). JGB and gilt moves are orderly, and softer Philly Fed and UMich inflation expectations offset. Nothing in the window meets |1|.", "falsifier": "-1 if two independent in-window sources confirm January hike odds above 80% with fresh hawkish Fed speakers, or the JGB 10y tops 3%. +1 if the Dec 23 core PCE is soft and the 10y falls below 4.85%.", "fact_ids": ["T3-F1", "T3-F2", "T3-F3", "T3-F7", "T3-F8", "T2-F2", "T1-F2", "T4-F5", "T5-F1"], "n_sources": 6}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "Pressure on Fed independence looks contained: the stay was denied in June, Cook is still active, and no in-window removal move was found (Fed press releases and speeches checked to Dec 21). A hiking Fed, firm dollar and rising real yields are mild pre-window background negatives.", "falsifier": "+1 on a new attempt to remove Cook or another governor, or a SEP or dot-plot overhaul that raises policy uncertainty, confirmed in the window. -1 if the 10y real yield breaks 3% with the dollar continuing to rise.", "fact_ids": ["T2-F6", "T2-F7", "T2-F2", "T3-F3", "T3-F5", "T10-F1", "T10-F3", "T10-F4"], "n_sources": 3}], "open_threads": ["A non-CNBC (T2) confirmation of January hike odds and the in-window UST and dollar move; Dec 21 H.10 not yet posted", "A second source on whether SPY's W51 outperformance came from one-off flows (quad witching, NDX reconstitution): last week's us_large_broad falsifier", "USDJPY versus 162-165, MOF verbal warnings or intervention; MOF monthly data for Nov 27 to Dec 26, due around Dec 30", "China CEWC fiscal follow-through and an RRR cut (T1 plus T2); KOSPI flows after the EWY distribution selling ends", "House vote on the Senate-passed chip export bills; second outlet on Nvidia and Megaspeed revenue impact (NVDA severity could reach 2)", "Dec 23 Q3 GDP and November PCE (after the window): the govt_bonds falsifier (10y below 4.85%)", "ECB Dec 17 decision (2.75%) not confirmed from a primary source; flash PMIs not retrieved", "Ueda speech to Keidanren Dec 24; CBUAE, SAMA and QCB follow-through on the Fed hike unverified", "US bank ETF losing streak (financials pillar); MATCH Act effects on ASML and Tokyo Electron (Europe and Japan semis pillars)"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
