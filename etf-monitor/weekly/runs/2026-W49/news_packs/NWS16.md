# Week pack NWS16: Options-income fund news (week 2026-W49)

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
| sp500_premium_income | JEPI | 0.09 | 0.07 | 0.68 | 0.26 |  |
| ndx100_premium_income | JEPQ | -0.58 | -0.56 | -2.03 | -0.98 |  |
| global_premium_income | JEPG.L | 0.74 | 0.37 | 2.97 | 0.75 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC03": {
  "name": "Volatility (execution only)",
  "reading": "VIX 23.9, VIX/VIX3M 0.99",
  "flag": false,
  "execution_only": true
 }
}

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "sp500_premium_income", "score": 0, "confidence": "low", "rationale": "The 20 Nov roll was struck at VIX 35.89 with VIX/VIX3M 1.16 (rich premiums). By 27 Nov VIX was 23.81 and VIX/VIX3M 1.00 (Cboe T1, verified). The 18 Dec roll will earn less than November's but more than the pre-spike level near 20. JEPI captured about 0.82 of SPY's +5.6% week (price only, T3). JEPI's November $0.347 was steady (background). No in-window issuer, 19a-1, overlay or flow news. Stays at 0.", "falsifier": "A December JEPI declaration well above $0.40 confirmed by the issuer and a T2 report while the S&P stalls (+1); VIX below 18 while the S&P rallies and JEPI lags (-1); a JEPI/JEPI.L structural or closure notice.", "fact_ids": ["NWS16-W48-R1-F1", "NWS16-W48-R1-F2", "NWS16-W48-R1-F8", "NWS16-W48-R1-F10", "S2"], "n_sources": 3}, {"group": "ndx100_premium_income", "score": 0, "confidence": "low", "rationale": "VXN fell from 45.25 to 33.34 but stays about 9.5 pts above VIX, so Nasdaq-100 premiums remain rich (Cboe T1, verified). Upside capture was uneven: JEPQ about 0.88 of QQQ, QYLD about 0.49 (price only, ex-date unverified, T3). JEPQ's payout fell three months running to $0.539 in November (background T3); December declarations come after the window. NVDA governance headlines (T1 reinstatement verified; SEC probe T2 only) keep volatility two-sided. Nets to 0.", "falsifier": "December JEPQ above $0.60 or a QYLD per-share increase, issuer-confirmed, while the NDX stalls (+1); a fourth JEPQ decline despite VXN 45 at the roll, QYLD lagging a further NDX rally above 5%, or a Global X 19a-1 with a sharply higher return-of-capital share (-1).", "fact_ids": ["NWS16-W48-R1-F3", "NWS16-W48-R1-F5", "NWS16-W48-R1-F6", "NWS16-W48-R1-F9", "NWS16-W48-R1-F10", "S1"], "n_sources": 4}, {"group": "global_premium_income", "score": 0, "confidence": "low", "rationale": "Null check: JEGA's ASX feed shows only the 23/24 Nov Distribution Tax Estimates in the window (T1, verified), confirming the November 30.8092c payout after the 16 Nov upward revision; no fee, launch or structural notice. The revision is unexplained and the AU trust's read-through to UCITS December income is weak. JEPG.L recovered to 26.93 on 27 Nov; NAV comparison not done. Stays at 0. Confidence capped to low (pillar unsaturated).", "falsifier": "A JPMorgan ETFs (Ireland) ICAV notice on fee, distribution policy, overlay or merger for JEPG.L/JEGA.L; a JEPG.L NAV-versus-price gap above 1%; a December UCITS distribution clearly above the 12 Nov USD 0.1721 with a T2 report.", "fact_ids": ["A1", "A2", "A4", "A5", "A6"], "n_sources": 2}], "open_threads": ["JEPI/JEPQ December 2026 declarations (about 30 Nov, ex about 1 Dec), after the window", "Global X QYLD/XYLD November declarations, 19a-1 notices and commentary (globalxetfs.com returned 429)", "QYLD.L/QYLU.L November UCITS distribution", "JPMorgan ETFs (Ireland) ICAV notices, fees and launches", "JEPG.L official NAV versus LSE price, 13-27 Nov", "Reason for the 16 Nov AU complex ETF distribution revision; December UCITS distribution size (ex about 10-11 Dec)", "ELN coupon or option-premium level at the 20 Nov roll", "Options-income ETF flows, closures and launches, Nov 2026 (US and UCITS)", "Section 871(m)/Form 1042-S character for JEPI/JEPQ/QYLD, 2026 tax year (info only)", "Total-return upside capture with distributions, 20-27 Nov (QYLD ex-date distortion)", "T1 confirmation of the NVDA SEC accounting probe (8-K/10-Q)", "XNAS.L structural null check not completed", "T2 wrap of Thanksgiving-week index closes", "Fed hike odds / December FOMC as a volatility re-spike driver", "Cboe VIX 23 Nov intraday low of 15.39 looks like a bad print; 26 Nov VIX row exists despite cash-market holiday"]}

## Activity index A = 1 (explorer floor = 1 + A = 2, cap 6 per round)
