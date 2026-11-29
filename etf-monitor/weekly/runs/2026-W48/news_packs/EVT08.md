# Week pack EVT08: Broker, venue, product access and funding channel (week 2026-W48)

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
| us_large_broad | SPY | -0.12 | -0.21 | -0.31 | -0.27 |  |
| tech_ai_semis | QQQ | 1.29 | 0.86 | -2.09 | -0.7 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC05": {
  "name": "Dollar and AED peg",
  "reading": "broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725)",
  "flag": true
 }
}

All MAC readings: MAC01 10y-3m +0.59 pts; inverted 0 of last 6 months; Sahm 0.00 (ON); MAC02 HY spread 3.77% (3m +1.14); Baa-10y 1.61 (ON); MAC03 VIX 23.8, VIX/VIX3M 1.00 (off); MAC04 10y TIPS 2.73% (3m +0.39); core CPI 3m ann. 3.7% vs 12m 2.9% (off); MAC05 broad dollar 3m +4.7%; AED/USD 3.6726 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.18 (ON); MAC07 oil 91.8 USD, 3m +4.0% (off); MAC08 NFCI -0.44 (off); MAC09 world -7.3% from high (-7.3% from 52-week high); below 10-month average; 12-1 return +12.0%; equal-weight vs S&P 500 6m +9.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No IBKR, issuer, tax or venue event for VWRA.L or its world substitutes (FWRA, ACWD, VT, ACWI) was verified inside the window. The IRS pages (verified) show the 30% NRA withholding and the US$60k estate threshold unchanged, which keeps the Irish UCITS advantage. That is out-of-window background. There are no in-window sources, so the score is a gap-driven default, not a confirmed null.", "falsifier": "An IBKR notice dated 14-20 Nov that changes the LSE minimum, FX fee or fractional access; a world-UCITS TER cut, closure or index change; or an in-window change to NRA estate tax, withholding or treaty rules.", "fact_ids": ["EVT08-W47-F3", "EVT08-W47-F4"], "n_sources": 0}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "The only data points are SPY5's TER of 0.03% as of 31 Oct and the NYSE Thanksgiving calendar (closed 26 Nov, early close 27 Nov). Both were verified, but both are outside the window and only affect timing. IBKR US-ETF PRIIPs/KID access for UAE clients and the US commission plan were not checked. There are no in-window sources.", "falsifier": "IBKR withdraws US-ETF access for UAE residents or raises US commissions; or an S&P 500 UCITS issuer announces a TER cut, merger or closure on 14-20 Nov.", "fact_ids": ["EVT08-W47-F1", "EVT08-W47-F2"], "n_sources": 0}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "No source was gathered for XNAS.L, EQQU, CNDX or QQQM. The Invesco page loaded with no fee content and the IBKR pages returned 403. This is an open gap, not a confirmed 'no news'.", "falsifier": "A Nasdaq-100 UCITS fee cut, share-class or listing change, or an IBKR change to LSE or US commissions, fractional shares or KID access announced in the window.", "fact_ids": [], "n_sources": 0}], "open_threads": ["IBKR LSE, US and FX pricing and fractional-share checklist: unverified (403, no search budget)", "PRIIPs/KID access to US ETFs for UAE residents by IBKR entity: not covered", "Issuer checklist (TER, closures, mergers, index, share classes) for shortlisted and substitute UCITS lines: not covered beyond SPY5 background", "Invesco EQQU/XNAS factsheet TER: page loaded without fee content", "CBUAE peg stance: site returned 403; MAC05 3.6728 against the 3.6725 peg, flag off", "NRA estate-tax proposals and US-UAE or US-Ireland treaty status: not checked in the window", "IBKR W-8BEN recertification and USD/AED funding fees: not covered", "UAE bank USD-wire fees and LSEG/Nasdaq notices or outages: not covered"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
