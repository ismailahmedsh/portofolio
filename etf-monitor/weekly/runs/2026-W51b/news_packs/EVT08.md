# Week pack EVT08: Broker, venue, product access and funding channel (week 2026-W51b)

## Scope (pillars v3)
The agent watches IBKR changes for UAE clients:
- which IBKR entity holds the account, which also decides where USD cash sits for FIT12;
- LSE commission (US$1.70 minimum) and the US tiered or fixed plan;
- FX terms and the US$2 minimum;
- fractional shares for LSE and US lines;
- access to US ETFs under PRIIPs/KID rules, crypto-ETP permissions for LSE bitcoin ETNs, and W-8BEN renewal.
It also watches LSE and US exchange outages, the CBUAE peg stance, and UAE remittance and USD-wire fees. Confirmed changes update the allocator constants, ELG08 and the funding block.
Per-sleeve score from -2 to +2, mapped to the sleeves and venues each change affects: LSE UCITS lines, US-listed lines, the bitcoin sleeve (ETP or US ETF route) and the options-income sleeve.
- Adverse severity 1/2/3 gives -1/-2/-2. Examples: loss of US-ETF access is -2 for US-listed lines; withdrawal of crypto-ETP permission is -2 for the bitcoin ETP route; a higher US commission is -1 for US-listed lines.
- A confirmed improvement gives +1, for example cheaper commission, fractional LSE shares or new ETP access.

Sources: Web search. Primary sources: IBKR pricing pages and notices; LSE, NYSE and Nasdaq notices; CBUAE releases. IBKR account facts themselves come only from the owner (ELG08).

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
global_equity, us_large_broad, tech_ai_semis

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| global_equity | VT | 0.0 | 0.0 | 0.0 | 0.0 |  |
| us_large_broad | SPY | 2.01 | 3.52 | 1.43 | 1.25 | YES |
| tech_ai_semis | QQQ | 4.37 | 2.91 | 6.77 | 2.25 | YES |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC05": {
  "name": "Dollar and AED peg",
  "reading": "broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725)",
  "flag": true
 }
}

All MAC readings: MAC03 VIX 17.7, VIX/VIX3M 0.87 (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.09 (ON); MAC07 oil 81.0 USD, 3m -15.4% (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +3.6% (off); MAC10 2 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window impairment of access, cost or funding for VWRA.L/LSE UCITS lines. CBUAE mirrored the 9 Dec Fed hike (4.15%, IORB anchor, T1 verified); peg intact. VWRA RNS feed shows only NAVs. No LSEG outage confirmed. No US tax change reached Irish UCITS holders (CR dropped tax items; no Section 891 in Federal Register). Confidence capped low: pillar unsaturated.", "falsifier": "LSEG notice or T2 report of an ETF-segment halt 5-18 Dec; IBKR raising LSE/FX minimums or removing VWRA.L fractional eligibility; CBUAE departing from Fed mirroring; Section 891 proclamation or US-Ireland treaty protocol.", "fact_ids": ["EVT08-MAC05:F1", "EVT08-MAC05:F2", "EVT08-MAC05:F3", "EVT08-MAC05:F5", "EVT08-VENUE:F5", "EVT08-IBKR:F1", "EVT08-TAX:F1", "EVT08-TAX:F2", "EVT08-ISSUER:F7", "EVT08-DST:F3"], "n_sources": 9}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "SPY outperformance came from the 17 Dec megacap/chip rally (other pillars). S&P rebalance routine; Anthropic ineligible to ~Nov 2027. Overnight session launched 6 Dec without major glitch (wide spreads: execution note only). IBKR weekend trading launch on 17 Dec is confirmed (T1 release + independent T3) and is an access improvement for US-listed lines, but it does not alter access to the held UCITS lines; the lead held 0 and this verifier does not raise scores, so it is flagged for the judge. Confidence capped low.", "falsifier": "Invesco Markets plc notice changing SPXS swap fee/counterparty; confirmed overnight or closing-auction failure on 18 Dec; judge applying the +1 access-improvement rule to the confirmed IBKR weekend launch; withholding surcharge or Section 891 proclamation.", "fact_ids": ["EVT08-SP:F1", "EVT08-SP:F2", "EVT08-SP:F6", "EVT08-VENUE:F1", "EVT08-VENUE:F3", "EVT08-VENUE:F4", "EVT08-IBKR:F1", "EVT08-WKND:F1", "EVT08-WKND:F5", "EVT08-TAX:F6", "EVT08-ISSUER:F6"], "n_sources": 10}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "QQQ move explained by the 17 Dec chip rally (market/policy drivers owned elsewhere). NDX reconstitution (T1 verified) reallocates weight inside trackers only, identical across NDX substitutes. Xtrackers thread resolved: 1 Dec notices concern other sub-funds; 11 Dec investment-manager change covers XNAS but states no change to objective, policy, risk or fees (T1 verified). NVDA 10-Q filed in time; material weaknesses remain a watch item. Confidence capped low.", "falsifier": "A further Xtrackers notice changing XNAS TER, replication or share class; SEC/DOJ charges or restatement at NVDA; IBKR withdrawing XNAS.L fractional eligibility.", "fact_ids": ["EVT08-NDX:F1", "EVT08-NDX:F4", "EVT08-NDX:F6", "EVT08-NDX:F7", "EVT08-NDX:F8", "EVT08-NDX:F10", "EVT08-NDX:F11", "EVT08-ISSUER:F1", "EVT08-ISSUER:F3"], "n_sources": 10}], "open_threads": ["IBKR LSE minimum (US$1.70), FX minimum (US$2), fractional eligibility of VWRA.L/SPXS.L/XNAS.L and PRIIPs/KID status for DIFC-branch clients: unverified", "Whether IBKR weekend trading should score +1 for US-listed lines (judge call; held UCITS lines unaffected)", "18 Dec quad-witching close and second-week overnight-session incidents: no post-close confirmation", "LSEG 9 Dec reference-data incident: unverified", "Invesco Markets plc notices filed under other tickers: not checked", "NVDA enforcement path (owned by NWS/NVDA pillar)"]}

## Activity index A = 4 (explorer floor = 1 + A = 5, cap 6 per round)
