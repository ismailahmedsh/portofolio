# Workflow run record, 2026-W51b

Agents started: 313; finished: 303; tokens: 3305061

| phase | agents |
|---|---|
| Committee | 7 |
| Engine | 2 |
| Families | 16 |
| News | 260 |
| Synthesis | 2 |
| Verify | 24 |
| Write | 2 |

Committee: unanimous after 1 round(s)
Stats: {"news_pillars": 24, "news_rounds": 48, "news_explorers": 255, "news_agents": 260, "verify_agents": 24, "other_agents": 18, "committee_rounds": 1, "unanimous": true, "skipped": 67}

Not finished: synthesiser, engine, family:line_choice, family:exposure, family:fit, family:macro, family:record, family:news, chair:r1, writer
Errors: none

Read: `zcat agents.jsonl.gz | jq 'select(.phase=="News") | {label, result}'`
