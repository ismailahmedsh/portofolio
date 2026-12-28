# Week pack NWS16: Options-income fund news (week 2026-W52)

## Scope (pillars v3)
Explorer rounds on:
- distribution changes and their sources (option premium, ELN coupons, return of capital);
- strategy or overlay changes (ELNs against listed options, strike or coverage rules);
- the implied-volatility level, which sets premium income;
- flows and closures;
- new UCITS launches and fee cuts;
- the tax character of distributions (Form 1042-S, 871(k) designations).
Scores each ELG07 options-income group, by underlying and strategy, from -2 to +2 against its own underlying index. The groups are S&P 500 premium income {JEPI, JEPI.L}, Nasdaq-100 premium income {JEPQ, JEPQ.L, JEQA.L}, global premium income {JEPG.L, JEGA.L}, Nasdaq-100 BuyWrite {QYLD, QYLD.L, QYLU.L} and peers. Structural items go to EVT01, EVT02 and EVT05.

Sources: Web search. Primary sources: issuer notices, 19a-1 and N-CSR/N-PORT filings on EDGAR, UCITS KIDs and issuer pages (JPMorgan AM, Global X), Cboe. Tier 2 press. Context from MAC03 and OPT04.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
sp500_premium_income, ndx100_premium_income, global_premium_income

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| sp500_premium_income | JEPI | -0.35 | -0.26 | 0.8 | 0.3 |  |
| ndx100_premium_income | JEPQ | -0.94 | -0.83 | 3.68 | 1.63 |  |
| global_premium_income | JEPG.L | -0.04 | -0.02 | -0.69 | -0.17 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC03": {
  "name": "Volatility (execution only)",
  "reading": "VIX 14.8, VIX/VIX3M 0.79",
  "flag": false,
  "execution_only": true
 }
}

All MAC readings: MAC01 10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.82); Baa-10y 1.58 (off); MAC03 VIX 14.8, VIX/VIX3M 0.79 (off); MAC04 10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 93.0 USD, 3m -19.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -5.8% from high (-5.8% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +2.5% (off); MAC10 3 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "sp500_premium_income", "score": 0, "confidence": "low", "rationale": "No dated facts were found for JEPI or JEPI.L. Issuer pages returned navigation only and the search budget ran out. JEPI's 1w (+0.37%, z 0.28) and 4w moves against the world are within noise. Nothing in the window supports a move off 0 against the S&P 500.", "falsifier": "JPMorgan's December estimate for JEPI (ex about 12/31) shows a sharp cut, a large return-of-capital share or a year-end capital-gain distribution, or a change to the ELN overlay is announced.", "fact_ids": [], "n_sources": 0}, {"group": "ndx100_premium_income", "score": 0, "confidence": "low", "rationale": "JEPQ's outperformance of the world (1w +2.76%, z 2.61) moves with a Nasdaq-100 rally: JEPQ +1.01% and QYLD +1.48% on Dec 18 (verified). That is index beta against this group's benchmark. The Dec 1 distribution of $0.64041 is routine (verified). The JEPQ-led inflows headline is confirmed only on an aggregator, with YTD net inflows of $11.61bn as of Dec 14. All sources are T3 and only F4 falls in the window, so there are fewer than 2 valid in-window sources and the score stays 0 with low confidence.", "falsifier": "JPMorgan documents show lower ELN notional or higher strikes (positive). QYLD's December 19a-1 notice shows mostly return of capital along with a cut, or JEPQ's December estimate falls sharply (negative).", "fact_ids": ["F1", "F2", "F3", "F4", "F5"], "n_sources": 1}, {"group": "global_premium_income", "score": 0, "confidence": "low", "rationale": "JEPG.L's lag against the world (1w -2.75%, 4w -4.13%) is most likely a going-ex December distribution, but this is unconfirmed. The JPMorgan UCITS page was re-fetched by the verifier and still holds only navigation, with no distribution data. There are no sources.", "falsifier": "UCITS December distribution notices show a material cut, the lag turns out not to come from a distribution, or JPMorgan announces a strategy change, fee change or closure.", "fact_ids": [], "n_sources": 0}], "open_threads": ["QYLD December 2026 distribution and 19a-1 return-of-capital share (Global X pages returned HTTP 429)", "JEPI/JEPQ December 2026 estimated distributions and year-end capital gains", "JEPQ ELN notional, strikes and upside capture; underlying ETF Trends inflows article (about Dec 17)", "JEPG.L/JEGA.L December distribution notices and the cause of the -2.75% 1w lag", "Nasdaq-100 vs world return and VXN level, to close the z 2.61 unexplained flag", "JPMorgan JUSE ETF Nasdaq debut with $250m (about Dec 19, ETF Trends headline): new JPM ETF, premium-income relevance unchecked", "871(k) designations; Nasdaq-100 reconstitution and S&P 500 rebalance overlay rolls (routine)", "Premium-income UCITS launches, fee cuts or closures in Dec 2026: not checked", "Constraint: the run-wide search budget is exhausted"]}

## Activity index A = 1 (explorer floor = 1 + A = 2, cap 6 per round)
