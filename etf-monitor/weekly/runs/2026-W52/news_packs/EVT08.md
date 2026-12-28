# Week pack EVT08: Broker, venue, product access and funding channel (week 2026-W52)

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
| us_large_broad | SPY | -0.04 | -0.07 | 1.5 | 1.18 |  |
| tech_ai_semis | QQQ | -1.2 | -0.74 | 4.28 | 1.32 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC05": {
  "name": "Dollar and AED peg",
  "reading": "broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725)",
  "flag": true
 }
}

All MAC readings: MAC01 10y-3m +0.58 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.82); Baa-10y 1.58 (off); MAC03 VIX 14.8, VIX/VIX3M 0.79 (off); MAC04 10y TIPS 2.86% (3m +0.23); core CPI 3m ann. 3.6% vs 12m 2.9% (off); MAC05 broad dollar 3m +5.3%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.08 (ON); MAC07 oil 93.0 USD, 3m -19.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -5.8% from high (-5.8% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +2.5% (off); MAC10 3 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window change to venue, broker, issuer or funding terms for VWRA.L. LSE half days (24/31 Dec, close from 12:30) and closed days (25/28 Dec) are standing calendar items; CBUAE 9 Dec hike routine with peg intact; no Vanguard notice found; IBKR still lists VWRA on LSEETF. Cost/access matters, not return drivers. Confidence capped low (pillar unsaturated; few in-window dated sources).", "falsifier": "LSEG notice or T1/T2 report of an ETF-segment halt hitting VWRA.L; Vanguard notice changing VWRA TER/share class; CBUAE peg statement or AED forward widening; IBKR raising LSE/FX minimums or removing VWRA.L fractional eligibility.", "fact_ids": ["LSE-F1", "LSE-F2", "LSE-F3", "MAC05-F1", "MAC05-F2", "EVT08-F1", "CON-F1"], "n_sources": 5}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "18 Dec quad-witching/S&P rebalance close completed with no reported auction or venue problem (T3 only, verified Startup Fortune 19 Dec). IBKR Bruce ATS weekend session widens access to US-listed lines only, thin liquidity, UAE eligibility unconfirmed; SPXS.L unaffected. No Invesco SPXS notice, no Section 891 or NRA withholding/estate change. Structural 30%/US$60k drag is not new. Score 0; confidence capped low.", "falsifier": "T1/T2 report of closing-auction failure, busted trades, or Bruce ATS/Blue Ocean outage affecting SPY/VOO; in-window Invesco notice materially changing SPXS tracking; Section 891 proclamation or Section 871 rate change; W-8BEN lapse causing 30% withholding on the account.", "fact_ids": ["IBK-F1", "IBK-F2", "IBK-F5", "IBK-F6", "IBK-F9", "IBK-F10", "EVT08-F1", "EVT08-F3", "TAX-F1", "TAX-F4"], "n_sources": 7}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "QQQ strength traces to chip policy, Micron and AI flows (owned by other pillars), not access/venue causes. Sunday futures flat (verified, two sources 20 Dec). 21 Dec NDX reconstitution is routine; Nasdaq system status normal on 21 Dec morning. No in-window XNAS/CNDX/EQQU notice found; 1 Dec Xtrackers notice body unread. Score 0; confidence capped low.", "falsifier": "1 Dec Xtrackers notice or later one changing XNAS TER/replication; venue failure at the 21 Dec reconstitution open; weekend-session dislocation in QQQ or megacaps; NVDA charges or export-licence suspension (NWS pillar).", "fact_ids": ["IBK-F5", "IBK-F7", "IBK-F8", "IBK-F9", "IBK-F11", "XTR-F1", "EVT08-F4", "TAX-F5", "EVT08-W51b-R2-F1"], "n_sources": 6}], "open_threads": ["W-8BEN three-year expiry at 31 Dec 2026 for the IBKR account (could raise US withholding severity)", "Body of the 1 Dec 2026 Xtrackers (IE) plc shareholder notice and any XNAS TER or replication change", "IBKR LSE US$1.70 and FX US$2 minimums and fractional eligibility of VWRA.L, SPXS.L, XNAS.L (primary pages 403)", "PRIIPs/KID access for IBKR DIFC-branch clients; whether 24/7 trading reaches UAE residents", "T2 confirmation of 18 Dec closing auction and 21 Dec NDX reconstitution open; Bruce ATS first-weekend statistics", "Year-end EIBOR/CBUAE liquidity and AED forward points (pages 403)", "Emirates NBD, FAB, ADCB 2027 USD SWIFT fee schedules", "Invesco Markets plc non-NAV RNS for Dec 2026; Vanguard and iShares CSPX/CNDX notices", "9 Dec LSEG/IG reference-data incident INC1323881 (probably broker-side; low priority)", "IBKR holiday order cut-offs and FX desk hours for 24 and 31 Dec half days", "Possible US-Ireland DTA renegotiation; Section 891/DST retaliation naming Canada or Ireland"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
