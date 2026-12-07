# Week pack EVT08: Broker, venue, product access and funding channel (week 2026-W49)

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
| us_large_broad | SPY | -0.16 | -0.28 | -0.81 | -0.71 |  |
| tech_ai_semis | QQQ | -0.78 | -0.52 | -1.41 | -0.47 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC05": {
  "name": "Dollar and AED peg",
  "reading": "broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725)",
  "flag": true
 }
}

All MAC readings: MAC01 10y-3m +0.67 pts; inverted 0 of last 6 months; Sahm -0.03 (ON); MAC02 HY spread 3.55% (3m +0.87); Baa-10y 1.52 (off); MAC03 VIX 23.9, VIX/VIX3M 0.99 (off); MAC04 10y TIPS 2.95% (3m +0.53); core CPI 3m ann. 3.7% vs 12m 2.9% (ON); MAC05 broad dollar 3m +4.4%; AED/USD 3.6729 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.15 (ON); MAC07 oil 98.3 USD, 3m +2.4% (off); MAC08 NFCI -0.41 (off); MAC09 world -7.6% from high (-7.6% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +7.0% (off); MAC10 4 of 9 flags on (policy-uncertainty flag off) (ON)

## Last week
{"group_scores": [{"group": "global_equity", "score": 0, "confidence": "low", "rationale": "No in-window TER, index, share-class, listing, closure or merger change was found for VWRA.L, FWRA.L, ACWD.L, VT or ACWI. VWRA is confirmed buyable (1 share held). The US holiday closure was scheduled (NYSE T1, verified). Nasdaq T1 halt feeds show no market-wide halt (23 Nov verified: 0 MWC codes). In-window items are T3 flow and issuance reports. Confidence was capped at low because the pillar did not saturate.", "falsifier": "An issuer circular dated 21-27 Nov on a VWRA or FWRA closure, merger or TER rise; a FTSE All-World ground-rule change; a confirmed LSE outage; a CBUAE peg change.", "fact_ids": ["GE-F1", "GE-F3", "GE-F5", "NYSE-F1", "EVT08-R2-F3", "NDQ-F2", "NDQ-F4", "FUND-F3", "FUND-F7"], "n_sources": 9}, {"group": "us_large_broad", "score": 0, "confidence": "low", "rationale": "No in-window issuer notice was found for SPXS, CSPX, VUAA, SPY5 or HSPD. The CSPX page with a 27 Nov NAV shows none. No S&P 500 methodology notice was found. T1 halt records show no MWCB. US-ETF tradability (KID) is an unresolved access gate, not a return driver. The US$60k cap does not bind at an NLV of about US$656. Confidence was capped at low (unsaturated pillar; issuer coverage incomplete).", "falsifier": "An in-window Invesco swap or fee change; an HSBC or SPDR share-class merger; a confirmed multi-hour CME Globex outage; a US bill or IRS notice on the NRA estate exemption or 30% WHT.", "fact_ids": ["SP-F3", "SP-F4", "NYSE-F1", "NYSE-F3", "NDQ-F2", "EVT08-R2-F1", "EVT08-R2-F5", "ISS-R2-F1", "FUND-F7"], "n_sources": 8}, {"group": "tech_ai_semis", "score": 0, "confidence": "low", "rationale": "The 23 Nov Nasdaq MWCB claim is refuted by the T1 halt feed: verifier re-count found 221 single-name halts, 0 MWC codes. No NDX methodology notice and no XNAS, EQQU or CNDX change was found in the window. NVDA governance and probe news predates the window. Confidence was capped at low (unsaturated; CNDX and EQQU issuer notices unchecked).", "falsifier": "An NDX special rebalance notice backed by T1 and T2 sources; a Nasdaq or SEC-confirmed outage on a window day; an in-window iShares or Invesco notice on CNDX or EQQU.", "fact_ids": ["SP-F1", "SP-F2", "SP-F5", "NDQ-F1", "NDQ-F2", "NDQ-F5", "EVT08-R2-F2", "EVT08-R2-F6"], "n_sources": 7}], "open_threads": ["US-ETF tradability (KID/PRIIPs) for VOO/IVV/QQQM/VT: owner needs a manual order preview (gate)", "Fractional eligibility of LSEETF UCITS lines (VWRA/CSPX/CNDX/XNAS) unconfirmed", "W-8BEN recertification (2023 forms expire 31 Dec 2026)", "IBKR entity (DIFC branch of IBKR UK vs IB LLC) for this account", "CME E-mini options pause on 25 Nov unverified (watch 1)", "Issuer notices for CNDX, SPY5, HSPD, EQQU, FWRA and VWRA unchecked; VUAA share-class page uncertain", "LSE venue-outage null check incomplete", "IBKR pricing constants unverified (403)", "FTSE GEIS December changes and NDX December reconstitution pending (after window)", "NVDA SEC probe and permanent CEO", "CBUAE primary source (403); Fed 9 Dec hike and CBUAE mirror", "IBKR AED deposit fee and FAB local AED account", "US-Ireland treaty and Section 899-style revival: no T1 check"]}

## Activity index A = 3 (explorer floor = 1 + A = 4, cap 6 per round)
