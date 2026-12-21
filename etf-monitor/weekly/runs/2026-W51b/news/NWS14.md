# NWS14 Fund flows and positioning, 2026-W51b (Dec 19-21), verified

**Status:** not saturated (2 rounds, 12 explorers). All scores are capped at |1| with low confidence.

**Scores:** all six groups are 0 with low confidence (global_equity, us_large_broad, tech_ai_semis, em_broad, govt_bonds, credit_bonds). The lead submitted no +/-2 scores and no severity of 2 or more, so no downgrade tests applied.

**What the verifier confirmed:**
- **TWSE (T1):** foreigners net bought NT$50.56bn of Taiwan stocks on Dec 21.
- **Focus Taiwan:** foreigners net bought NT$47.22bn the same day, with the Taiex up 2.82%.
- **EM outflows:** these two sources refute the thread that EM outflows are broadening. Korea foreign selling also slowed as the one-off EWY distribution selling ended. em_broad stays 0, now with 3 sources.
- **Funding:** NY Fed SOFR printed 4.17% on Dec 17, below the 4.25% SRF rate, so funding is orderly.

**Not confirmed (403 errors):**
- **CFTC TFF:** E-mini lev-fund net short ~176k; UST 10Y and 2Y lev-fund net shorts ~2.54m and ~1.26m.
- **CFTC schedule page:** says COT moved to Wednesday and Friday releases.
- **FRED:** CCC-BB gap ~1,132bp on Dec 17, with BB and BBB tight.

**Severities (all 1 or lower):**
- CFTC date anomaly, likely a schedule change: 1
- Treasury basis crowding: 1
- SOFR/SRF year-end turn: 1
- CCC decompression: 1 (now dated via FRED)
- NDX reconstitution, NVDA trim, margin-debt drop, Taiwan export scrutiny: 0

**Fixes:**
- Renamed the fact IDs that were reused across explorers, so all 46 are now unique.
- Recounted n_sources using only valid dated in-window sources.

**Main open threads:**
- BofA/EPFR record $72.5bn US inflow
- Leveraged and semis ETF creations, Dec 14-19
- EPFR EM flows
- SOFR at the year-end turn and any basis unwind
- Named CCC defaults
- More web-search budget
