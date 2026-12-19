# Week pack NWS01: Global macro and central banks (week 2026-W51)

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
| us_large_broad | SPY | 1.49 | 2.62 | 0.9 | 0.79 | YES |
| developed_ex_us | EFA | -1.49 | -1.56 | -1.98 | -1.03 |  |
| em_broad | EEM | -0.29 | -0.15 | 3.3 | 0.85 |  |
| govt_bonds | IEF | -2.31 | -0.96 | -4.88 | -1.01 |  |
| gold_precious | GLD | -3.35 | -1.08 | -0.8 | -0.13 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC01": {
  "name": "Recession indicators",
  "reading": "10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm -0.03",
  "flag": true
 },
 "MAC04": {
  "name": "Real rates and inflation",
  "reading": "10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9%",
  "flag": false
 },
 "MAC08": {
  "name": "Financial conditions",
  "reading": "NFCI -0.43",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.71% (3m +1.01); Baa-10y 1.65 (ON); MAC03 VIX 17.8, VIX/VIX3M 0.87 (off); MAC04 10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 83.3 USD, 3m -36.3% (ON); MAC08 NFCI -0.43 (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +4.2% (off); MAC10 5 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "World benchmark; relative score 0 by construction. In-window macro was mixed: US payrolls -6k with -78k revisions (BLS, CNBC confirmed) against firm ISM 55.4/55.8, claims at 181k and unemployment at 4.0%. Fed, ECB, BoE and BoJ are all tightening into mid-December, which is a common rather than a relative shock. Confidence capped at low because the pillar is unsaturated.", "falsifier": "Absolute label only: a hawkish FOMC signalling more hikes with the 10y above 5.2%, or a disorderly yen-carry unwind after a BoJ hike.", "fact_ids": ["R1-T1-F1", "R1-T1-F2", "R1-T1-F5", "R1-T1-F11", "R1-T1-F12", "R1-T2-F2", "R1-T3-F6"], "n_sources": 4}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The payroll miss and NDX -2.6% on Dec 4 point to rate and growth sensitivity, but the SPX was up about 1.5% into Dec 3 and ISM, claims and unemployment are firm. The verifier found CNBC reporting that FedWatch tilted further toward a 25bp hike after the report (removing the 50bp tail), so the miss did not clearly turn dovish. Nothing shows a relative move against the world.", "falsifier": "A 25bp hike with guidance for more and the 10y TIPS above 3% (-1), or a dovish hold (+1). December payrolls negative again, or unemployment at 4.3% or higher.", "fact_ids": ["R1-T1-F1", "R1-T1-F2", "R1-T1-F6", "R1-T1-F9", "R1-T1-F11", "R1-T1-F12", "R1-T2-F4", "R1-T2-F6", "R1-T2-F7"], "n_sources": 5}, {"group": "developed_ex_us", "score": 0, "confidence": "low", "rationale": "Euro area HICP eased to 3.7% (core 2.4%). Lane (verified, interview held Nov 26 and published Dec 2) and Vujcic point to one priced 25bp ECB hike on Dec 17. BoE Breeden is hawkish. Ueda kept a Dec 18 hike live and the JGB 2y rose about 10bp, but USDJPY rose to about 161 and EURUSD fell to 1.080 on a firm dollar, so there is no currency tailwind for USD holders. No T2 confirmation.", "falsifier": "The ECB or BoE signals a series of hikes into weakening growth (-1). A BoJ hike to 1.5% with USDJPY below ~155 and a broad dollar reversal (+1).", "fact_ids": ["R1-T4-F1", "R1-T4-F3", "R1-T4-F5", "R1-T4-F6", "R1-T4-F7", "R1-T4-F9", "R1-T4-F10", "R1-T3-F2", "R1-T3-F4", "R1-T3-F6", "R1-T3-F7"], "n_sources": 6}, {"group": "em_broad", "score": 0, "confidence": "low", "rationale": "China NBS PMI was 49.4 with ex-factory prices at 46.3 (the cited quote is weak). PBoC policy is unchanged at 1.25% with only verbal accommodative guidance. Taiwan reserves fell US$6.8bn on intervention. The broad dollar was up about 2% in November, but there is no in-window dollar print or flow data and no T2 source. The lean is -1 and is unproven.", "falsifier": "Confirmed KOSPI/TAIEX foreign net selling, Caixin/RatingDog PMI below 48, or a post-FOMC dollar breakout (-1). A PBoC RRR or rate cut, or the broad dollar below 122 (+1).", "fact_ids": ["R1-T5-F1", "R1-T5-F2", "R1-T5-F3", "R1-T5-F4", "R1-T5-F6", "R1-T5-F10", "R1-T3-F7"], "n_sources": 4}, {"group": "govt_bonds", "score": 0, "confidence": "low", "rationale": "Before payrolls, the 10y rose to 5.08% and the 10y TIPS to 2.95%, with breakevens at 2.11%: a real-rate repricing. Yields moved lower after the payroll miss (CNBC, verified). Counter-fact found by the verifier: the same CNBC piece says FedWatch tilted even more toward a 25bp hike after the release, so the miss trimmed the 50bp tail rather than the hike itself. That weakens the +1 lean. Firm ISM prices, a hawkish ECB, BoE and BoJ, and a rising JGB curve are offsets. The FOMC on Dec 8-9 is binary.", "falsifier": "The Fed skips, or hikes with pause-signalling dots, and the 10y falls below 4.85% (+1). A hike with more signalled and the 10y TIPS above 3%, or the 10y JGB above 3% after a BoJ hike (-1).", "fact_ids": ["R1-T1-F1", "R1-T1-F2", "R1-T1-F6", "R1-T1-F7", "R1-T1-F14", "R1-T2-F3", "R1-T2-F4", "R1-T2-F5", "R1-T4-F8", "R1-T3-F4"], "n_sources": 6}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "WGC (Dec 3, verified) reports 40t of October central-bank buying, including 26t by the PBoC. But Poland has reportedly hit its 700t target, and Turkey and Russia are net sellers. In-window real yields rose to 2.95% and the dollar was firm, both headwinds. The SAFE data implying a ~6-7% November gold fall is after the window and background only. No in-window gold price or ETF flow data.", "falsifier": "Real yields fall more than 20bp after a dovish FOMC with a weaker dollar (+1). Heavy November ETF outflows, or the 10y TIPS above 3% with a dollar rally (-1).", "fact_ids": ["R1-T6-F1", "R1-T6-F2", "R1-T6-F3", "R1-T6-F4", "R1-T2-F4", "R1-T2-F5"], "n_sources": 3}], "open_threads": ["Post-payroll FedWatch odds (hike vs hold) and the Dec 4 Treasury curve and SPX close", "BoJ Dec 18 hike pricing and USDJPY intervention risk", "Bund and gilt yields and ECB/BoE OIS pricing ahead of Dec 17-18", "EM foreign flows (KOSPI/TAIEX), Caixin PMI, in-window broad dollar and CNY fixings", "Gold in-window price vs real yields; WGC November ETF flows", "Trump-Warsh call before the FOMC (unverified CNBC headline)", "Tokyo November CPI", "PBoC outright reverse repo and MLF (Chinese-language site)", "CBUAE base rate after the FOMC", "SNB December assessment", "Nov CPI timing vs FOMC; 10y and 30y auctions Dec 8-10"]}

## Activity index A = 4 (explorer floor = 1 + A = 5, cap 6 per round)
