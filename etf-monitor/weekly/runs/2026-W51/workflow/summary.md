# Workflow run record, 2026-W51

Agents started: 509; finished: 393; tokens: 17839128

| phase | agents |
|---|---|
| Committee | 15 |
| Engine | 2 |
| Families | 16 |
| News | 441 |
| Synthesis | 2 |
| Verify | 31 |
| Write | 2 |

Committee: unanimous after 2 round(s)
Stats: {"news_pillars": 17, "news_rounds": 34, "news_explorers": 196, "news_agents": 260, "verify_agents": 17, "other_agents": 26, "committee_rounds": 2, "unanimous": true, "skipped": 42}

Not finished: lead:NWS03:eval1, explore:NWS09:r1:1, explore:NWS09:r1:3, explore:NWS09:r1:4, explore:NWS09:r1:5, explore:NWS09:r1:6, explore:NWS10:r1:1, explore:NWS10:r1:2, explore:NWS10:r1:3, explore:NWS10:r1:4, explore:NWS10:r1:5, explore:NWS10:r1:6, explore:EVT08:r2:1, explore:EVT08:r2:2, explore:EVT08:r2:3, explore:EVT08:r2:4, explore:EVT08:r2:5, explore:EVT08:r2:6, explore:EVT01:r2:1, explore:EVT01:r2:2, explore:EVT01:r2:3, explore:EVT01:r2:4, explore:EVT01:r2:5, explore:EVT01:r2:6, explore:EVT02:r2:1, explore:EVT02:r2:2, explore:EVT02:r2:3, explore:EVT02:r2:4, explore:EVT02:r2:5, explore:EVT02:r2:6, explore:EVT04:r2:1, explore:EVT04:r2:2, explore:EVT04:r2:3, explore:EVT04:r2:4, explore:EVT04:r2:5, explore:EVT05:r2:1, explore:EVT05:r2:2, explore:EVT05:r2:3, explore:EVT05:r2:4, explore:EVT05:r2:5, explore:EVT05:r2:6, explore:EVT06:r2:1, explore:EVT06:r2:2, explore:EVT06:r2:3, explore:EVT06:r2:4, explore:EVT06:r2:5, explore:EVT07:r2:1, explore:EVT07:r2:2, explore:EVT07:r2:3, explore:EVT07:r2:4, explore:EVT07:r2:5, explore:EVT07:r2:6, explore:EVT09:r2:1, explore:EVT09:r2:2, explore:EVT09:r2:3, explore:NWS01:r2:1, explore:NWS01:r2:2, explore:NWS01:r2:3, explore:NWS01:r2:4, explore:NWS01:r2:5, explore:NWS01:r2:6, explore:NWS02:r2:1, explore:NWS02:r2:2, explore:NWS02:r2:3, explore:NWS02:r2:4, explore:NWS02:r2:5, explore:NWS02:r2:6, explore:NWS04:r2:1, explore:NWS04:r2:2, explore:NWS04:r2:3, explore:NWS04:r2:4, explore:NWS04:r2:5, explore:NWS04:r2:6, explore:NWS07:r2:1, explore:NWS07:r2:2, explore:NWS07:r2:3, explore:NWS07:r2:4, explore:NWS07:r2:5, explore:NWS07:r2:6, explore:NWS03:r2:1, explore:NWS03:r2:2, explore:NWS03:r2:3, explore:NWS03:r2:4, explore:NWS03:r2:5, explore:NWS12:r2:1, explore:NWS12:r2:2, explore:NWS12:r2:3, explore:NWS12:r2:4, explore:NWS12:r2:5, explore:NWS12:r2:6, lead:NWS14:eval1, lead:NWS17:eval1, verify:EVT08, verify:EVT01, verify:EVT02, verify:EVT04, verify:EVT05, verify:EVT06, verify:EVT07, verify:EVT09, verify:NWS01, verify:NWS02, verify:NWS04, verify:NWS07, verify:NWS03, verify:NWS12, synthesiser, engine, family:line_choice, family:exposure, family:fit, family:macro, family:record, family:news, chair:r1, writer
Errors: none

Read: `zcat agents.jsonl.gz | jq 'select(.phase=="News") | {label, result}'`
