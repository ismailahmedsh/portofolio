# Workflow run record, 2026-W48

Agents started: 426; finished: 412; tokens: 13521382

| phase | agents |
|---|---|
| Committee | 14 |
| Engine | 2 |
| Families | 16 |
| News | 342 |
| Synthesis | 2 |
| Verify | 48 |
| Write | 2 |

Committee: unanimous after 2 round(s)
Stats: {"news_pillars": 24, "news_rounds": 49, "news_explorers": 259, "news_agents": 260, "verify_agents": 24, "other_agents": 25, "committee_rounds": 2, "unanimous": true, "skipped": 72}

Not finished: verify:NWS04, verify:NWS07, verify:NWS12, verify:NWS17, synthesiser, engine, family:line_choice, family:exposure, family:fit, family:macro, family:record, family:news, chair:r1, writer
Errors: none

Read: `zcat agents.jsonl.gz | jq 'select(.phase=="News") | {label, result}'`
