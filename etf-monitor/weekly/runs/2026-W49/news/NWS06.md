# NWS06 Defensive sectors and real assets, 2026-W49 (28 Nov to 4 Dec)

**Status:** unsaturated after 2 rounds and 11 explorers. Scores are capped at |1| and confidence at low.

| Group | Score | Conf | Lean |
|---|---|---|---|
| healthcare_biotech | 0 | low | slightly negative |
| utilities_realestate | 0 | low | negative |
| consumer | 0 | low (was medium) | slightly negative |
| us_factor_dividend | 0 | low | none (1 source) |

**Key facts (in window, re-verified):**
- Salesforce (3 Dec): US Cyber Week online sales were $83.5B, +4.8% y/y. US discounts averaged 35%, 4 points deeper than last year.
- NRF (1 Dec): a record 219.7M shoppers, but spend per shopper rose only about 2.6%. Retailers bought volume with markdowns; Q4 margin risk.
- Treasury: the 10y rose from 4.93% to 5.08% between 30 Nov and 3 Dec, a rate headwind for utilities and REITs.
- BLS (4 Dec): November payrolls -6k, with -78k of revisions. Unemployment fell to 4.0%, so the Sahm rule is not near triggering. The MAC01 flag conflicts with this.
- FDA: Brenner is the new acting commissioner, and two PDUFA dates slipped 3 months.

**Severities:** six watch items, all at severity 1: managed-care MA rule, FDA churn, rates above 5%, PJM mega-queue, retailer margins, and the MAC01 Sahm flag. None is at 2 or above.

**Verifier changes:** there were no ±2 scores or severity 2+ items to test. I spot-checked 5 URLs and all passed. Consumer confidence was capped to low. us_factor_dividend stays at 0/low because it has only one source. I namespaced the duplicate fact IDs and flagged out-of-window facts (RTTNews and EMA, both dated 7 Dec). I also fixed a BLS quote and dropped the off-pillar NVIDIA fact from scoring.

**Next:** T2 managed-care cuts, PJM auction timing, Adobe/Mastercard actuals, SCHD/VYM flows.
