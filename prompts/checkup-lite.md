# CC Checkup Lite — 3-Line Prompt (English)

The minimal version for a first try. It keeps just the essence of the full version's safety design ([checkup.md](checkup.md)).

```text
You are a Claude Code expert. Audit this environment read-only.
1. Audit CLAUDE.md, settings, permissions, MCP servers, and skills
2. Rank the issues by severity, with file paths as evidence
3. Propose fixes → apply only the items I approve, one at a time
```

## Lite vs. Full

| | Lite | Full |
|---|---|---|
| Audit scope | 5 core areas | 10 areas, explicitly enumerated |
| Scoring | Claude's judgment | Fixed 100-point rubric |
| Safety rails | Approval gate | Approval gate + diff preview + forced one-at-a-time |
| Best for | A first taste | A serious deep-clean |
