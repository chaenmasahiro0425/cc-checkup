# 📄 Sample Checkup Report (fictional environment)

> What the output of the full CC Checkup looks like. The environment, numbers, and paths are all fictional, but the findings mirror the typical issues a real checkup surfaces.

---

## TL;DR

1. Two dangerous holes in permissions (no deny on `rm`-style commands; one over-broad allow). Fix these today.
2. CLAUDE.md has ballooned to ~9k tokens; ~60% of it is one-off procedures that don't belong in an always-loaded file. Moving them to skills is an instant win.
3. Three of seven MCP servers are unused, and two skills have overlapping descriptions fighting over the same requests.

## Health score: 68 / 100

| Area | Score | Notes |
|---|---|---|
| CLAUDE.md | 11 / 20 | 812 lines (~9k tokens); 3 stale sections, 2 pairs of duplicated rules |
| Permissions | 12 / 20 | 2 missing denies for dangerous commands, 1 wildcard allow too broad |
| Skills | 10 / 15 | Of 24 skills: 2 pairs of overlapping descriptions, 3 at risk of never triggering |
| MCP | 9 / 15 | 3 of 7 servers unused, 1 with expired auth |
| Agents & Hooks | 8 / 10 | Solid setup; only missing a PreToolUse guard |
| Folders | 8 / 10 | Naming mostly consistent; 2 duplicated projects under legacy `old/` |
| Memory | 10 / 10 | Fresh and consistent |

## Ranked findings

### 🔴 Critical

**1. `permissions.allow` contains `Bash(rm *)`**
- Evidence: `~/.claude/settings.json:42`
- Risk: the agent can delete arbitrary paths without confirmation
- Proposal: remove from allow; add an explicit deny for `Bash(rm -rf *)`

**2. No deny rule for `curl | sh` patterns**
- Evidence: absent from the deny list in `~/.claude/settings.json` (L48–55)
- Risk: unreviewed execution of remote scripts
- Proposal: add denies covering `Bash(curl * | sh)` variants

### 🟠 High

**3. CLAUDE.md has ballooned to ~9k tokens**
- Evidence: `~/.claude/CLAUDE.md` (812 lines); ~480 lines are one-off procedures ("how to write minutes", "video editing steps", …)
- Impact: ~9k tokens consumed in every session for content that should live in on-demand skills
- Proposal: fold procedure sections into existing skills (or new ones); target CLAUDE.md under 300 lines

**4. `x-post` and `x-thread` skills have overlapping descriptions**
- Evidence: `~/.claude/skills/x-post/SKILL.md:3` and `~/.claude/skills/x-thread/SKILL.md:3` — both can trigger on "post to X"
- Impact: the wrong skill may be selected
- Proposal: state the boundary in both descriptions ("single post → x-post / thread → x-thread")

### 🟡 Medium

**5. Three unused MCP servers**
- Evidence: `old-db-tool`, `test-scraper`, `figma-alt` registered in `.mcp.json`; no usage traces in the last 60 days of session logs
- Impact: wasted startup time and context, plus unnecessary permission surface
- Proposal: remove (re-adding later is one command)

**6. `notion-sync` MCP auth expired**
- Evidence: connection test returns 401
- Proposal: re-authenticate, or remove if no longer used

### 🔵 Low

**7. Two duplicated projects under `old/`** (`old/lp-v1`, `old/lp-v1-copy`)

**8. Notification hook uses the same sound everywhere** (can't tell success from error)

## Optimization plan

### ① Quick wins (5 minutes)
- [ ] #1 Remove `Bash(rm *)` from allow → add deny
- [ ] #2 Add `curl | sh` denies
- [ ] #5 Remove 3 unused MCP servers

### ② Mid-term
- [ ] #3 Move the 480 lines of procedures out of CLAUDE.md into skills (30–60 min)
- [ ] #4 Clarify the two skill descriptions (2 files)

### ③ Optional
- [ ] #7 Clean up duplicates under `old/`
- [ ] #8 Differentiate hook notification sounds

---

**To proceed with fixes, reply with a number — e.g. `approve 1`.**

(A diff is always shown before execution. No batched changes.)
