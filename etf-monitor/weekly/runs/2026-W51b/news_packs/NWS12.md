# Week pack NWS12: Gulf, Middle East and geopolitics (week 2026-W51b)

## Scope (pillars v3)
Explorer rounds on Saudi, UAE and Qatar markets and budgets, oil-linked fiscal positions, MSCI and FTSE index events in the Gulf, wars and ceasefires, shipping through Hormuz and the Red Sea, Russia-Ukraine, the Taiwan Strait, and elections. Scores mena_gulf, energy_oil, gold_precious and global_equity (absolute, logged only) from -2 to +2. Also writes an owner safety note on the AED peg, UAE banks and remittances, which goes to EVT08. Formal sanctions go to EVT07.

Sources: Web search. Primary sources: CBUAE, SAMA, Tadawul, ADX and DFM notices, OFAC, EU and UK statements, UKMTO shipping notices. Tier 2: Reuters, Bloomberg, The National. The Caldara-Iacoviello GPR page.

## Fund groups you score (-2..+2 for the next 1-3 months; NWS: against the world; premium-income groups: against their underlying)
mena_gulf, energy_oil, global_equity, gold_precious

Owner mix: world 70% (VWRA.L), S&P 500 20%, Nasdaq-100 10%. Owner-mix groups: global_equity (world), us_large_broad (S&P 500), tech_ai_semis and us_large_broad (Nasdaq-100). Crypto excluded by the owner.

## Group moves against the world (proxy ETF; z on 52-week volatility; |z| > 2 = unexplained, seed a topic)
| group | proxy | 1w vs world % | z | 4w vs world % | z | unexplained |
|---|---|---|---|---|---|---|
| energy_oil | XLE | 0.63 | 0.14 | -4.95 | -0.54 |  |
| global_equity | VT | 0.0 | 0.0 | 0.0 | 0.0 |  |
| gold_precious | GLD | -3.45 | -1.1 | -0.91 | -0.15 |  |

## Lines
Held: NVDA, VWRA.L
Shortlisted (orders, line-choice winners, owner-confirmed): SPXS.L, VWRA.L, XNAS.L
Same-index substitutes: world: VWRA.L, FWRA.L, ACWD.L, VT, ACWI; sp500: CSPX.L, VUAA.L, SPXS.L, SPY5.L, HSPD.L, XSPU.L, VOO, IVV, SPYM, SPY; ndx100: CNDX.L, EQQU.L, XNAS.L, QQQM, QQQ

## Macro readings mapped to you
{
 "MAC07": {
  "name": "Oil and growth shock",
  "reading": "oil 81.0 USD, 3m -15.4%",
  "flag": false
 }
}

All MAC readings: MAC03 VIX 17.7, VIX/VIX3M 0.87 (off); MAC05 broad dollar 3m +5.9%; AED/USD 3.6728 (peg 3.6725) (ON); MAC06 1-year daily SPY/IEF correlation +0.09 (ON); MAC07 oil 81.0 USD, 3m -15.4% (off); MAC09 world -7.7% from high (-7.7% from 52-week high); below 10-month average; 12-1 return +7.8%; equal-weight vs S&P 500 6m +3.6% (off); MAC10 2 of 9 flags on (policy-uncertainty flag off) (off)

## Last week
{"group_scores": [{"group": "mena_gulf", "score": -1, "confidence": "low", "rationale": "Gulf security worsened in window: record 8 tankers hit in one day (16-17 Dec), 15 ships hit 12-18 Dec, war-risk premiums ~7%, Houthi strikes on Riyadh and Jazan, no US-Iran deal track. Offsets: Gulf exports ~80% of pre-war, CBUAE/SAMA matched the Fed so pegs hold, UAE deposits growing. Verifier: sources confirmed; confidence capped at low (pillar unsaturated).", "falsifier": "Toward 0: Qatar/Pakistan-brokered deal or blockade pause, fading attacks. Toward -2 (needs T1 + wire): confirmed damage to Ras Tanura, Fujairah or East-West Pipeline, GCC downgrade, or AED forward stress.", "fact_ids": ["NWS12-R1-HZ-F1", "NWS12-R1-HZ-F2", "NWS12-R1-HZ-F3", "NWS12-R1-HZ-F4", "NWS12-R1-HZ-F6", "NWS12-R1-HZ-F7", "NWS12-R1-HZ-F8", "NWS12-R1-HZ-F11", "NWS12-R1-MKT-F4", "NWS12-R1-MKT-F9", "NWS12-R1-AED-F2", "NWS12-R1-AED-F4"], "n_sources": 5}, {"group": "energy_oil", "score": 0, "confidence": "low", "rationale": "Supply risk (record tanker strikes, premiums ~7%, Brent rebound to ~$88) offsets the surplus case (EIA T1: stocks +1.2 mb/d 4Q26, +3.4 mb/d 1H27; dated Brent 101 to 83). Round 2 found the IEA cut its 2027 surplus to 2.5 mb/d (below the 3 mb/d bar) and OPEC+ deferred 2027 targets rather than cutting, so neither direction clears |1|.", "falsifier": "Toward -1: a second source confirming a 2027 surplus above 3 mb/d, or an OPEC+ increase. Toward +1: confirmed loss of Gulf export capacity or an OPEC+ cut.", "fact_ids": ["NWS12-R1-OIL-F1", "NWS12-R1-OIL-F4", "NWS12-R1-OIL-F6", "NWS12-R1-OIL-F7", "NWS12-R1-OIL-F8", "NWS12-R1-HZ-F4", "NWS12-R1-MKT-F9", "NWS12-R2-OIL-F1", "NWS12-R2-OIL-F7"], "n_sources": 6}, {"group": "global_equity", "score": 0, "confidence": "low", "rationale": "GPR acts index printed above 250 once (11 Dec); headline 30-day average ~132, in line with November. CNBC attributes the week's volatility and the 16-17 Dec rebound to inflation, Fed hawkishness and AI, not geopolitics. Gulf escalation stayed regional; Russia-Ukraine holiday truces only.", "falsifier": "GPR acts staying above 250 for several days, Gulf export-capacity loss with a sustained oil spike, Ukraine truce collapse into energy strikes, or US-China export-control retaliation.", "fact_ids": ["NWS12-R1-GPR-F1", "NWS12-R1-GPR-F2", "NWS12-R1-GPR-F3", "NWS12-R1-GPR-F4", "NWS12-R1-GPR-F10", "NWS12-R1-GPR-F12"], "n_sources": 3}, {"group": "gold_precious", "score": 0, "confidence": "low", "rationale": "Fed hiked to 4.00-4.25% with a 4.6% 2027 median dot; trade-weighted dollar up ~5% since September; WGC November ETF outflows US$1.6bn. Round 2 Reuters wires confirm the Fed/dollar drivers of the 10 and 16 Dec drops. Not -2: WGC YTD inflows still ~US$40bn and PBoC buying continues (~20t in November). [Synthesis W51: score -1 -> 0; see verifier_changes.]", "falsifier": "Dovish CPI/PCE or Fed shift removing 2027 hike pricing, dollar reversal, December ETF inflows resuming, or Gulf-driven safe-haven demand.", "fact_ids": ["NWS12-R1-AU-F1", "NWS12-R1-AU-F2", "NWS12-R1-AU-F4", "NWS12-R1-AU-F5", "NWS12-R1-AU-F8", "NWS12-R2-AU-F1", "NWS12-R2-AU-F2", "NWS12-R2-AU-F6"], "n_sources": 5}], "open_threads": ["IEA OMR now sourced via Reuters/OGJ (2.5 mb/d 2027 surplus) but the T1 iea.org page is unread (403); OPEC MOMR unverified", "OPEC+ 29 Nov decision known only from T3 (2027 targets deferred to June 2027)", "Dated Brent 83.33 vs undated T3 futures 90.38: gap unexplained", "No T1 UKMTO, CENTCOM or JMIC primary for the Hormuz attack surge (needed for severity 2)", "Houthi claims on Ras Tanura, Rabigh, Shuqaiq and the East-West Pipeline unconfirmed by SPA or Aramco", "Kpler/Vortexa December Gulf export volumes missing", "Iran 24-month Hormuz ban on Israel-linked ships and Trump's rejection of an Iranian reopening proposal: no source", "5-7 Dec escalation not covered by any fetched source", "AED 12-month forwards and EIBOR unchecked (centralbank.ae 403)", "GCC rating actions, MSCI/FTSE Gulf events, Tadawul/ADX/DFM foreign flows not found", "December gold ETF flows and CFTC positioning; WGC October-November central-bank data", "Federal Register T1 text of the 18 Dec Entity List rule; H200 licence status (NVDA held)", "Taiwan MND PLA activity 5-18 Dec unchecked", "GPR data end 14 Dec; the 16-17 Dec tanker surge is not yet reflected", "Duplicate fact IDs in the lead output (F1..Fn repeated per topic) were re-keyed by the verifier"]}

## Activity index A = 2 (explorer floor = 1 + A = 3, cap 6 per round)
