# Week pack NWS16: Options-income fund news (week 2026-W51)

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
| sp500_premium_income | JEPI | 0.3 | 0.22 | -0.05 | -0.02 |  |
| ndx100_premium_income | JEPQ | 2.66 | 2.53 | 4.93 | 2.34 | YES |
| global_premium_income | JEPG.L | -1.19 | -0.59 | -2.56 | -0.64 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC03": {
  "name": "Volatility (execution only)",
  "reading": "VIX 17.8, VIX/VIX3M 0.87",
  "flag": false,
  "execution_only": true
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.71% (3m +1.01); Baa-10y 1.65 (ON); MAC03 VIX 17.8, VIX/VIX3M 0.87 (off); MAC04 10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 83.3 USD, 3m -36.3% (ON); MAC08 NFCI -0.43 (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +4.2% (off); MAC10 5 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "sp500_premium_income", "score": 0, "confidence": "low", "rationale": "JEPI Dec payout $0.40906 (+18%) exceeds the $0.40 falsifier but rests on T3 aggregators only; no issuer release. Post-roll VIX collapse from 35.89 to 18.2-21.9 (Cboe T1, verified) implies capped upside, offset by still-above-average premium for the 18 Dec roll. AU complex filings routine (ASX T1, verified).", "falsifier": "+1 if issuer confirms Dec payout plus T2 report while S&P stalls with VIX >~25 into 18 Dec roll; -1 if JEPI clearly lags SPX on TR over 20 Nov-4 Dec and VIX <18 into year-end rally, or 6 Dec ASX notice shows a sharp cut/overlay-linked revision.", "fact_ids": ["NWS16-W49-R1-T1-F1", "NWS16-W49-R1-T1-F4", "NWS16-W49-R1-T1-F5", "NWS16-W49-R1-T1-F7", "NWS16-W49-R1-T1-F9", "NWS16-W49-R1-T3-F5", "NWS16-W49-R1-T3-F6"], "n_sources": 4}, {"group": "ndx100_premium_income", "score": 0, "confidence": "low", "rationale": "JEPQ Dec payout $0.64041 (+18.8%) exceeds the $0.60 falsifier on two T3 aggregators only (StockAnalysis returned 403 to verifier). VXN fell from 45.25 to 26-30 in window (Cboe T1, verified): premium elevated but ~1/3 lower for the 18 Dec roll. QYLD Nov payout $0.1587 and 19a-1 ROC share unverified. NVDA NT 10-Q (SEC T1, verified) adds two-sided NDX volatility. Net 0.", "falsifier": "+1 if issuer confirms JEPQ Dec payout with T2 report while VXN >~30 and NDX flat; -1 if QYLD Nov 19a-1 shows sharply higher ROC, JEPQ/QYLD materially lag NDX on TR over 20 Nov-4 Dec, or NDX breaks out above strikes.", "fact_ids": ["NWS16-W49-R1-T1-F2", "NWS16-W49-R1-T1-F3", "NWS16-W49-R1-T1-F6", "NWS16-W49-R1-T1-F8", "NWS16-W49-R1-T2-F1", "NWS16-W49-R1-T3-F7", "NWS16-W49-R1-T5-F1"], "n_sources": 5}, {"group": "global_premium_income", "score": 0, "confidence": "low", "rationale": "Explicit null check: JPM product-data feed (T1, verified 4 Dec) shows NAV 27.1322, OCF 0.35%, no liquidation/merger flag, last distribution USD 0.1721; LSE close 27.165 ~0.12% above NAV (T3). No in-window material development.", "falsifier": "December JEPG declaration well below ~USD 0.15 or clearly above 0.1721 with T2 report; ICAV notice on fee/merger/overlay; NAV-price gap >1%.", "fact_ids": ["NWS16-W49-R1-T3-F1", "NWS16-W49-R1-T3-F2", "NWS16-W49-R1-T3-F3", "NWS16-W49-R1-T3-F4"], "n_sources": 2}], "open_threads": ["Issuer and T2 confirmation of JEPI/JEPQ December 2026 distributions (T3 only so far)", "JEPI/JEPQ/QYLD total return vs SPX/NDX, 20 Nov-4 Dec, ex-date adjusted", "Contents of 6 Dec ASX Distribution Notice and reason for 16 Nov AU revision", "QYLD/XYLD November 19a-1 return-of-capital share (Global X 429)", "QYLD LN November UCITS distribution amount (calendar 404)", "Options-income flows, closures, launches, fee cuts Nov-Dec 2026 (not searched)", "JPMorgan ICAV December UCITS declarations and RNS notices; JEPG NAV vs price 30 Nov-3 Dec", "8-9 Dec FOMC (with SEP) as VIX/VXN driver ahead of 18 Dec roll (post-window context)", "2026 Form 1042-S / 871(m) / qualified-interest character of JEPI/JEPQ/QYLD (info only)", "NVDA NT 10-Q: T2 confirmation and any SEC/DOJ action (other pillars)"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
