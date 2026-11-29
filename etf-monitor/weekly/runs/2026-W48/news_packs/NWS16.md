# Week pack NWS16: Options-income fund news (week 2026-W48)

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
| sp500_premium_income | JEPI | -1.13 | -0.85 | 2.29 | 0.86 |  |
| ndx100_premium_income | JEPQ | 0.42 | 0.4 | -1.96 | -0.94 |  |
| global_premium_income | JEPG.L | -3.48 | -1.79 | 3.82 | 0.98 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC03": {
  "name": "Volatility (execution only)",
  "reading": "VIX 23.8, VIX/VIX3M 1.00",
  "flag": false,
  "execution_only": true
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_premium_income", "score": 0, "confidence": "low", "rationale": "The JEPG.L -4.59% / z -2.34 flag is a W-FRI resample artifact that takes in Monday 23 Nov. Over the true 13-20 Nov window JEPG.L beat VT by about +5.3 pts. The last UCITS ex-date (12 Nov) is before the window, and the JEGA ASX distribution revision (verified, 30.8092 cpu, about 0.6% of the unit price) applies to a different fund. Richer US implied volatility at the 20 Nov roll (VIX 35.89, verified) is a possible tailwind for December income, but no UCITS issuer notice confirms it. Held at 0; confidence capped at low (pillar unsaturated).", "falsifier": "A JPM AM UCITS notice dated 14-20 Nov changing the overlay, ELN coupon or fee, or an NAV-vs-price gap above 1% on 20 or 23 Nov.", "fact_ids": ["NWS16-R1-T1-F2", "NWS16-R1-T1-F3", "NWS16-R1-T1-F4", "NWS16-R1-T1-F5", "NWS16-R1-T2-F1", "NWS16-R1-T2-F4"], "n_sources": 3}, {"group": "sp500_premium_income", "score": 0, "confidence": "low", "rationale": "The 20 Nov roll was struck with VIX 35.89 and VIX/VIX3M about 1.16 (both verified against Cboe). That means richer call premiums, which support JEPI December income, but the overlay caps the upside in a snapback. The 23 Nov rebound (post-window, S&P about +4.4%) shows that risk. The two effects offset. There is only one independent in-window source (Cboe); the CNBC/FRED corroboration could not be confirmed (403/bot wall), and no 19a-1 or structural check was run. Score 0, low.", "falsifier": "High volatility persisting with a falling S&P through December (+1), or a sharp late-Nov/Dec rally that JEPI lags (-1). A 19a-1 or closure notice in the window would also change it.", "fact_ids": ["NWS16-R1-T2-F1", "NWS16-R1-T2-F2", "NWS16-R1-T2-F3", "NWS16-R1-T2-F6"], "n_sources": 1}, {"group": "ndx100_premium_income", "score": 0, "confidence": "low", "rationale": "VXN was 45.25 at the 20 Nov roll, against 27.13 in October (verified), so QYLD/JEPQ premiums and coupons should be well above October's. Nvidia, the top NDX weight, reported a strong quarter (verified) but went through a CEO resign-and-reinstate episode, which adds two-way volatility. QYLD's at-the-money calls give up most of a rebound, and the 23 Nov Nasdaq +6.1% move (post-window, unconfirmed CNBC) is exactly that risk. JEPQ's November payout fell for a third month (T3, pre-window). The direction is unclear and there is no issuer distribution data in the window. Score 0, low.", "falsifier": "December distributions sharply higher while the NDX is flat or lower (+1), or the NDX rebounds more than 5% within weeks of the 23 Nov reinstatement and QYLD/JEPQ lag (-1).", "fact_ids": ["NWS16-R1-T2-F4", "NWS16-R1-T2-F5", "NWS16-R1-T3-F1", "NWS16-R1-T3-F2", "NWS16-R1-T3-F4"], "n_sources": 2}], "open_threads": ["Pipeline bug: packs_v3.group_moves resamples to W-FRI and takes in the partial week of Monday 23 Nov. Truncate the data at 2026-11-20 before resampling (etf-monitor/weekly/v3/packs_v3.py lines 44-58). This also affects the sp500/ndx100 premium-income 1w figures.", "JEPG.L LSE stale quotes (identical closes on 13/16 Nov and 6/9 Nov) and the LSE vs US close timing mismatch inflate the z-scores of low-liquidity UCITS lines.", "Reason for the 16 Nov upward revision of JPM ASX premium-income distributions; possible read-through to December UCITS income.", "871(m)/1042-S distribution-character changes for US options-income funds (information only; held at 0%).", "Covered-call ETF flows for November 2026 not retrieved.", "T2 cause of the 16-20 Nov volatility spike: the CNBC pages returned 403 to the verifier and need re-confirmation.", "JEPI/JEPQ/QYLD/XYLD November declarations and Global X 19a-1 notices; UCITS structural sweep and the owner-mix null check (VWRA.L, SPXS.L, XNAS.L) were not completed."]}

## Activity index A = 1 (explorer floor = 1 + A = 2, cap 6 per round)
