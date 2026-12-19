# Week pack EVT08: Broker, venue, product access and funding channel (week 2026-W51)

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
| us_large_broad | SPY | 1.49 | 2.62 | 0.9 | 0.79 | YES |
| tech_ai_semis | QQQ | 4.07 | 2.74 | 6.47 | 2.17 | YES |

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

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.71% (3m +1.01); Baa-10y 1.65 (ON); MAC03 VIX 17.8, VIX/VIX3M 0.87 (off); MAC04 10y TIPS 2.81% (3m +0.13); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 83.3 USD, 3m -36.3% (ON); MAC08 NFCI -0.43 (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +4.2% (off); MAC10 5 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "[Synthesis: set to 0; NVDA NT 10-Q owned and scored by NWS04.] NVIDIA's own NT 10-Q (T1, 4 Dec) says controls over financial reporting have material weaknesses. It withdraws reliance on the FY26 controls opinion and puts Taiwan shipments of controlled products under export-control review. AP and NBC (T2, 4 Dec) independently report the filing delay and an approximately 8% drop. The bipartisan Senate hearing on 3 Dec raises the risk of export-rule or penalty action, and the SEC civil and California AG probes are still open. NVDA is the largest weight in the semis/NDX sleeve, so this governance and regulatory overhang plausibly weighs on 1-3 month relative returns. It is -1, not -2: there is no restatement and no quantified financial impact. Anthropic's Nasdaq-100 fast entry and its expected passive buying of over $12bn only move weight around inside the index.", "falsifier": "NVDA files a clean 10-Q within the extension (about 9 Dec) with no new contingencies, the board, SEC and BIS matters close without penalties, and AI capex demand news dominates.", "fact_ids": ["NVDA:F4", "NVDA:F5", "NVDA:F6", "NVDA:F7", "NVDA:F8", "NVDA:F10", "IDX:F2", "IDX:F3"], "n_sources": 5}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The S&P 500 December rebalance (+LNG, +ROIV, -ARE, -MOS; T1, 4 Dec) is routine, low-turnover maintenance. A 9 Dec Fed hike of 25bp is almost fully priced, and the weak November payrolls lower the odds of a January follow-up, so policy surprise risk cuts both ways (ABC 4 Dec, CFO Dive 30 Nov). NVDA's problems are specific to the company and its index weight is now smaller after the drawdown. There is no in-window change in venue, access or US tax gate.", "falsifier": "A hawkish 9 Dec FOMC (50bp or several 2027 hikes in the dots), an NVDA restatement that triggers a mega-cap AI de-rating, or an issuer notice changing swap fees or the share class for SPXS/CSPX.", "fact_ids": ["IDX:F1", "MAC:F2", "MAC:F3", "MAC:F4", "NVDA:F8", "VEN:F6"], "n_sources": 5}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window IBKR change to LSE commissions, the FX minimum, fractional eligibility or AED funding was found. The AED peg held at 3.6725 through 30 Nov (CBUAE T1). The venue null check for 28 Nov-4 Dec found no outage or MWCB at LSE, NYSE, Nasdaq, Cboe or CME. The FTSE All-World December review and Anthropic's fast entry are routine and pre-window. Nothing here changes VWRA's expected USD return against the world.", "falsifier": "An in-window IBKR notice changing LSE minimums or UCITS fractional eligibility, a post-7 Dec FTSE revision or Vanguard fee/share-class notice, or an official venue notice showing an in-window outage that impaired ETF trading or settlement.", "fact_ids": ["MAC:F1", "VEN:F6", "VEN:F9", "IDX:F4", "IDX:F5", "IBKR:F2"], "n_sources": 5}], "open_threads": ["NVDA 10-Q by about 9 Dec, SEC/BIS/California AG probes, class actions and PwC fallout", "Full Nasdaq-100 reconstitution results on 11 Dec (possible CoreWeave removal); concentration for XNAS/CNDX/EQQU", "9 Dec FOMC outcome and CBUAE mirror decision (outside the window, for W50)", "IBKR UAE entity, PRIIPs scope, FAB local AED account, LSE commission constants, fractional eligibility (primary pages returned 403)", "W-8BEN recertification before 31 Dec 2026 (owner action item; official IBKR notice not verified)", "Nasdaq/NYSE Arca overnight session launch on 6 Dec: first-night incidents", "T1 CME notice for the 25 Nov E-mini options pause; LSEG official status null check", "Section 899/891 revival risk to the US-Ireland treaty benefit (dormant)", "Anthropic S&P 500 eligibility and weight effects on S&P UCITS lines", "Verifier: counter-fact search for an NVDA 10-Q filed within the extension not run (web-search budget exhausted)"]}

## Activity index A = 4 (explorer floor = 1 + A = 5, cap 6 per round)
