# Workflow run record, 2026-W49

Agents started: 310; finished: 310; tokens: 31335414

| phase | agents |
|---|---|
| Committee | 13 |
| Engine | 1 |
| Families | 10 |
| News | 260 |
| Synthesis | 1 |
| Verify | 24 |
| Write | 1 |

Committee: unanimous after 2 round(s)
Stats: {"news_pillars": 24, "news_rounds": 48, "news_explorers": 258, "news_agents": 260, "verify_agents": 24, "other_agents": 25, "committee_rounds": 2, "unanimous": true, "skipped": 70}

Not finished: none
Errors: none

Read: `zcat agents.jsonl.gz | jq 'select(.phase=="News") | {label, result}'`
