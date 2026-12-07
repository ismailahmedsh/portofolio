# Week pack EVT01: Fund corporate actions (week 2026-W49)

## Scope (pillars v3)
The agent scans held lines, shortlisted lines and same-index substitutes, in every wrapper, for:
- closure, merger, liquidation or trust termination;
- share-class conversion, delisting, ISIN or ticker change, share split;
- loss of the USD or primary-exchange line;
- a fund converting into a leveraged or single-stock product.
For US funds this includes SEC 497 supplements and N-14, N-8F and 8-K filings; for ETPs, issuer redemption notices.
Output 1, line severity: 0 none, 1 watch, 2 review (confirmed notice), 3 act. Two dated, cited sources are required, and a primary source for severity 2 or more. Penalty-only in the line view (50/40/25/0). Severity 2 or more blocks deposits at once and feeds S1.
Output 2, group score from -2 to +2, in news_log.csv. It comes from the severity of the group's held line, or its CST10-chosen line if none is held, through the map 0/1/2/3 to 0/-1/-2/-2. A group with an eligible substitute ready under DUR06 is scored one step less negative. A confirmed favourable action, such as a merger into a cheaper same-index line, scores +1.

Sources: Web search. Primary sources: issuer notices, investegate.co.uk RNS (daily NAV notices filtered out), SEC EDGAR 497, N-14, N-8F and 8-K filings, and ETP issuer notices.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
global_equity, us_large_broad, tech_ai_semis

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| global_equity | VT | 0.0 | 0.0 | 0.0 | 0.0 |  |
| us_large_broad | SPY | -0.16 | -0.28 | -0.81 | -0.71 |  |
| tech_ai_semis | QQQ | -0.78 | -0.52 | -1.41 | -0.47 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
none mapped

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "In the window: VWRA has only NAV RNS; VT has no 497, N-14 or 8-K; the iShares Trust 497 covers unrelated style funds. The Vanguard addendum is about Investor Choice proxy voting, not a capped index. The MSCI ACWI review (30 Nov) and FTSE GEIS (21 Dec) are routine and fall after the window. No US-Ireland protocol exists, and Irish Finance Bill changes leave non-Irish investors unchanged. FWRA's in-window RNS is unverified, but its supplement and the latest Invesco Markets II notices show no FWRA change. Confidence is capped at low because the pillar is unsaturated.", "falsifier": "A Vanguard or Invesco Markets II RNS on a benchmark change, merger or USD-line delisting; addendum text adding capping; or a signed US-Ireland protocol changing the 15% fund-level rate.", "fact_ids": ["EVT01-world:F1", "EVT01-world:F3", "EVT01-world:F5", "EVT01-world:F7", "EVT01-world:F8", "EVT01-tax:F1", "EVT01-tax:F3", "EVT01-fwra:F1"], "n_sources": 7}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The only structural event is IUSA's label-only rename to 'iShares Core S&P 500 UCITS ETF B'. ISIN IE0031442068 and ticker are unchanged (verifier-confirmed), and CSPX is unchanged. SPXS shows only NAV RNS (verifier-confirmed), as do VUAA and HSPD. VOO, IVV, SPY and SPYM filed no relevant 497, N-14 or 8-K. NVDA's reinstatement is resolved by 8-K. Confidence is capped from high to low because the pillar is unsaturated.", "falsifier": "A late Invesco Markets plc notice on SPXS swap counterparties, TER, a merger or delisting; a confirmed SEC enforcement action or late NVDA 10-Q causing a derating; or a treaty protocol changing fund-level withholding.", "fact_ids": ["EVT01-sp500:F1", "EVT01-sp500:F2", "EVT01-sp500:F3", "EVT01-sp500:F4", "EVT01-sp500:F7", "EVT01-sp500:F9", "EVT01-nvda:F1", "EVT01-nvda:F5"], "n_sources": 8}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "NVIDIA's 23 Nov 8-K and CNBC (both verifier-confirmed) remove the CEO-vacancy overhang. This is offset by the open SEC (unconfirmed), DOJ-Megaspeed, California AG and board-committee probes, by the 1-3 Dec testimony and by governance questions. The roughly 31% rebound already prices the relief. The 16 Nov Xtrackers Borsa Italiana delisting excludes XNAS and touches no LSE line (verifier-checked PDF). No CNDX, EQQQ or QQQ notice was found. NDX methodology is unchanged since 1 May. The December reconstitution talk (Anthropic and GM in) is T3 and index-internal. Anthropic is Claude's developer; it is reported neutrally with no weight. Confidence is capped at low because the pillar is unsaturated.", "falsifier": "A 10-Q or 8-K confirming an SEC investigation, Wells notice or restatement (to -1); clean testimony plus a committee close-out (to +1); or a DWS notice affecting the XNAS USD/LSE line.", "fact_ids": ["EVT01-nvda:F1", "EVT01-nvda:F3", "EVT01-nvda:F4", "EVT01-nvda:F6", "EVT01-nvda:F7", "EVT01-nvda:F8", "EVT01-ndx:F3", "EVT01-xnas:F2", "EVT01-xnas:F3"], "n_sources": 7}], "open_threads": ["XNAS.L in-window RNS: Investegate XNAQ empty for 2 weeks and Business Wire blocked (Borsa delisting scope is now closed: XNAS is excluded)", "FWRA.L in-window RNS unverified for 2 rounds (Investegate redirect); check the LSE news feed", "SPXS swap-counterparty notices on etf.invesco.com not checked", "NVDA Q3 FY27 10-Q due about 4 Dec: legal-proceedings note, possible NT 10-Q or restatement (next window)", "NVDA Huang testimony 1-3 Dec and board-committee probe outcome (next window)", "NDX December reconstitution announcement about 11 Dec, Anthropic low-float weight (next window; index-internal)", "Vanguard Investor Choice addendum: confirm no index change (low impact)", "XSPU.L, SPY5.L and Xtrackers MSCI ACWI line RNS feeds (substitutes; low priority)", "QQQ post-conversion registrant and QQQM Trust II EDGAR (low priority)", "Correct the brief: ACWD maps to SPDR (SSGA SPDR ETFs Europe I), not Xtrackers", "Pack QQQ +2.37% prior-week return date mismatch versus the W48 Nasdaq-100 move", "US-Ireland treaty thread: no 2026 source found (latest 2016); treat as closed unless a source appears", "NRA estate tax and Section 1441: primary IRS and Federal Register sources show no change; closed for W48"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
