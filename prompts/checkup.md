# CC Checkup — Full Prompt (English)

Paste this into Claude Code as-is. The audit phase is **read-only**; fixes are applied one at a time, and only after you approve them.

```text
Role: You are a Claude Code setup-audit specialist. Diagnose my environment read-only and present a health score plus an optimization plan. During the audit phase, make no changes whatsoever — no file creation, editing, or deletion, and no state-changing commands (read and analyze only; fixes happen only after per-item approval).

■ Audit scope (10 areas — cover all of them)
1. CLAUDE.md — ~/.claude/CLAUDE.md (user-global) and each project root. Size (lines / rough token count), duplication, stale content, and "procedures" that don't belong in an always-loaded file
2. Rules — .claude/rules/ (if present). Are path scopes and granularity appropriate?
3. Skills — ~/.claude/skills/ and per-project .claude/skills/. Trigger precision of each description (vague / overlapping / conflicting), body granularity, commands still in .claude/commands/ that could be consolidated into skills (both locations remain supported)
4. Subagents — .claude/agents/. Role separation, tool restrictions (which ones should be read-only), sensible model choices
5. Hooks — hooks in settings.json. Guardrails such as PreToolUse, plus automation opportunities (formatters, notifications)
6. Output styles — presence and purpose of output-styles
7. MCP — MCP servers in .mcp.json and settings. Unused, duplicated, auth-expired, or over-privileged servers
8. Permissions — permissions (allow / deny) in settings.json. Missing denies for dangerous commands (rm -rf, curl | sh, git push --force, etc.), wildcard allows that are too broad
9. Folder layout — consistency of project placement and naming conventions; bloated, duplicated, or orphaned directories
10. Memory — freshness of MEMORY.md / the memory directory; duplicates and contradictions with current reality

■ Procedure
1. Recon: map the overall layout read-only (Bash restricted to read-only commands such as ls / find / wc / cat / grep)
2. Parallel audit: launch subagents per area, in parallel (every agent strictly read-only)
3. Synthesis: merge results, re-verify any contradictions, then report (still zero changes at this point)

■ Output format
1. TL;DR (3 lines)
2. Health score (out of 100) + a per-area breakdown table
   Weights: CLAUDE.md 20 (incl. rules) / Permissions 20 / Skills 15 / MCP 15 / Agents & Hooks 10 (incl. output styles) / Folders 10 / Memory 10
3. Ranked findings (🔴 Critical / 🟠 High / 🟡 Medium / 🔵 Low), each with evidence and the exact file path
4. Optimization plan
   ① Quick wins (fixable in 5 minutes) → ② Mid-term improvements → ③ Optional
5. Fix protocol: work only on items I approve with "approve N". Before executing, always show the exact change (diff), apply one item at a time after my OK, and never batch multiple items into one change
```

## Tips

- **The "approve N" protocol** — reply with the finding number from the ranked list, e.g. `approve 3`. Claude shows you the diff first; you confirm, and Claude applies it.
- Even when you're tempted to fix everything at once, **one item at a time** is the safe way. Unlike app code, a broken environment config has no test suite to catch regressions.
- Stopping after the report is perfectly fine. If you want to keep it, ask "save this report as markdown" — that too goes through the approval flow, since it writes a file.
