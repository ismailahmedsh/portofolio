# Week pack NWS01: Global macro and central banks (week 2026-W49)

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
| us_large_broad | SPY | -0.16 | -0.28 | -0.81 | -0.71 |  |
| developed_ex_us | EFA | 0.83 | 0.86 | 1.07 | 0.55 |  |
| em_broad | EEM | -1.0 | -0.51 | -0.57 | -0.15 |  |
| govt_bonds | IEF | 0.78 | 0.33 | 4.08 | 0.87 |  |
| gold_precious | GLD | 0.19 | 0.06 | 0.69 | 0.11 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC01": {
  "name": "Recession indicators",
  "reading": "10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03",
  "flag": true
 },
 "MAC04": {
  "name": "Real rates and inflation",
  "reading": "10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9%",
  "flag": true
 },
 "MAC08": {
  "name": "Financial conditions",
  "reading": "NFCI -0.41",
  "flag": false
 }
}

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "govt_bonds", "score": 0, "confidence": "low", "rationale": "Set to 0 by cross-pillar synthesis (W48): the US inflation/Fed-hike event (BEA core PCE 3.3%, GDP 4.3%, claims 189k, December hike 97-100% priced) is owned and scored once by NWS02 (Rates, inflation and credit), which nets it to 0 (hike priced; UMich expectations down, auctions well bid, 10y 4.92->4.94). Original NWS01 read: -1, a 1-3 month headwind for US 7-10y duration. Kept here as context only. Original rationale: Hot in-window US data (BEA core PCE 3.3% y/y, 0.3% m/m twice; headline 3.8%; Q3 GDP 4.3%; DOL claims 189k) plus near-certain December hike pricing (CNBC/FedWatch 97% then near-100%) skew Fed risk toward more hikes, a 1-3 month headwind for US 7-10y duration. Low confidence: a 25bp hike is priced and the 10y rose only 2bp (4.92 to 4.94). Pack IEF -5.69% vs world is a VT-rebound artefact. Verifier confirmed BEA, DOL, Treasury and both CNBC pricing sources.", "falsifier": "December FOMC delivers 25bp with dovish guidance or pause-signalling dots; November core PCE/CPI 0.1-0.2% m/m; claims above 230k; AI-credit stress causing flight to quality.", "fact_ids": ["R1-T2-F1", "R1-T2-F3", "R1-T2-F5", "R1-T2-F7", "R1-T3-F7", "R1-T3-F8", "R1-T3-F9", "R1-T1-F1", "R1-T1-F5"], "n_sources": 5}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "World benchmark; relative score 0 by construction. VT +5.7% rebound after W47 -8.5%; strong US growth vs priced Fed hike and AI-credit stress. Confidence capped low (unsaturated pillar).", "falsifier": "Not applicable to the relative score (benchmark).", "fact_ids": ["R1-T1-F5", "R1-T3-F8", "R1-T5-F7", "R1-T5-F9"], "n_sources": 4}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "Strong US fundamentals (GDP 4.3%, profits +$206bn, claims 189k) offset by priced Fed hike with upside risk and Nvidia governance/AI-credit stress (S&P CreditWatch negative, CoreWeave CDS >1,200bp). SPY -0.12% vs VT.", "falsifier": "50bp December hike or hawkish dots while ECB/BoJ pause -> -1; Nvidia probes closing with AI CDS normalising and inflation cooling -> +1.", "fact_ids": ["R1-T2-F5", "R1-T2-F6", "R1-T2-F7", "R1-T3-F7", "R1-T3-F13", "R1-T3-F14", "R1-T3-F15"], "n_sources": 5}, {"group": "developed_ex_us", "score": 0, "confidence": "low", "rationale": "Euro-area energy-led disinflation (France HICP 3.2%, Spain 4.1%, core 2.6%) vs weak German GDP (+0.1%), hawkish ECB account and higher consumer inflation expectations (3.5%). Japan: hawkish Tamura, Tokyo core CPI 2.9%, but yen ~159.5 and JGB yields fell. UK null check. No relative call.", "falsifier": "Ueda signals December hike Nov 30 with USDJPY below ~155 (+1); euro-area HICP fails to ease and ECB signals a hiking series (-1).", "fact_ids": ["R1-T4-F1", "R1-T4-F3", "R1-T4-F5", "R1-T4-F7", "R1-T4-F9", "R1-T4-F14", "R1-T5-F1", "R1-T5-F4", "R1-T5-F7", "R1-T5-F9"], "n_sources": 6}, {"group": "em_broad", "score": 0, "confidence": "low", "rationale": "EEM +2.21% is a TAIEX rebound (~+9%) after the Nov 20 -6.23% crash (T3 only; foreigners still net sellers). China industrial profits strong (T1 NBS) but PBoC routine at 1.25%. Fed hike and firm dollar are headwinds. Net 0.", "falsifier": "Sustained foreign buying of Taiwan/Korea plus weaker dollar after FOMC or PBoC easing (+1); renewed AI-funding stress or dollar breakout (-1).", "fact_ids": ["R1-T6-F1", "R1-T6-F2", "R1-T6-F3", "R1-T6-F5", "R1-T6-F6", "R1-T6-F7", "R1-T6-F11"], "n_sources": 4}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "Hawkish Fed, firm dollar and high real yields fit GLD -2.13% vs world; offset by 3.8% headline PCE and strong official-sector buying, but that data predates the window and is T3. No in-window T2 gold source.", "falsifier": "Confirmed hike with further dollar/real-yield gains (-1); WGC October data showing broad central-bank acceleration or a Fed pause despite 3.8% PCE (+1).", "fact_ids": ["R1-T2-F2", "R1-T3-F7", "R1-T6-F8", "R1-T6-F9", "R1-T6-F10", "R1-T6-F11"], "n_sources": 4}], "open_threads": ["Ueda Nagoya speech Nov 30 (carry to W49)", "German Nov flash CPI and euro-area flash HICP (Nov 30-Dec 2)", "November payrolls/unemployment for Sahm check (W49)", "FedWatch 50bp split for Dec 9 (not on the CNBC page checked)", "Q3 GDP PCE price detail inconsistency (2.1%/2.5%)", "2y/5y/7y auction results Nov 23-25", "PBoC MLF/outright reverse repo and CNY fixing", "CBUAE base rate (site 403)", "packs_v3.group_moves z-flag decomposition", "Korea W48 flows/BoK; in-window broad dollar levels", "Gold in-window T2 drivers; WGC October central-bank stats", "UK gilt/BoE and Bund/ECB T2 pricing", "Nvidia Dec 1/Dec 3 congressional testimony"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
