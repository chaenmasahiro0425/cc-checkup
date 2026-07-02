<div align="center">

<img src="assets/eyecatch.png" alt="CC Checkup — Full health checkup for your Claude Code setup" width="720" />

# 🩺 CC Checkup

**One paste. A full health checkup for your entire Claude Code setup.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/chaenmasahiro0425/cc-checkup/pulls)
[![Follow on X](https://img.shields.io/badge/Follow-%40masahirochaen-black?logo=x)](https://x.com/masahirochaen)

**[🇯🇵 日本語版 README はこちら →](README.ja.md)**

</div>

---

Your `CLAUDE.md` keeps growing. Skills pile up. MCP servers you added "just to try" are still connected. Permission rules you set six months ago are quietly too broad. And nothing warns you — because your Claude Code environment has no test suite.

**CC Checkup** is a copy-paste prompt that turns Claude Code into its own auditor: it scans your entire setup **read-only**, scores it out of 100, ranks every issue with evidence, and then fixes things **only after you approve each one**.

The [original Japanese post](https://x.com/masahirochaen/status/2072510928680292622) hit **128K+ impressions and 2,300+ bookmarks** in a day. This repo is the polished, bilingual, fully documented version.

## ⚡ Quick start (30 seconds)

Open Claude Code anywhere and paste this:

```text
You are a Claude Code expert. Audit this environment read-only.
1. Audit CLAUDE.md, settings, permissions, MCP servers, and skills
2. Rank the issues by severity, with file paths as evidence
3. Propose fixes → apply only the items I approve, one at a time
```

That's the **Lite** version. For a serious deep-clean, use the **Full** version below.

## 🩺 The full checkup

The full prompt enumerates **10 audit areas**, locks in a **fixed scoring rubric**, and enforces a **diff-preview + one-item-at-a-time** fix protocol.

<details>
<summary><b>📋 Show the full prompt (click to expand)</b></summary>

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

</details>

📄 Standalone files: [English](prompts/checkup.md) / [日本語](prompts/checkup.ja.md) ・ Lite: [English](prompts/checkup-lite.md) / [日本語](prompts/checkup-lite.ja.md)

## 🔬 How it works

The prompt runs your session through three read-only phases, then hands control back to you:

```mermaid
flowchart TB
    A["📋 You paste the prompt"] --> B["🔍 Phase 1 — Recon<br/>read-only scan of the whole layout<br/>(ls / find / wc / cat / grep)"]
    B --> C["🤖 Phase 2 — Parallel audit<br/>one read-only subagent per area"]
    C --> C1["CLAUDE.md<br/>& rules"]
    C --> C2["Skills &<br/>subagents"]
    C --> C3["MCP<br/>servers"]
    C --> C4["Permissions<br/>& hooks"]
    C --> C5["Folders &<br/>memory"]
    C1 --> D["🧮 Phase 3 — Synthesis<br/>health score + ranked findings"]
    C2 --> D
    C3 --> D
    C4 --> D
    C5 --> D
    D --> E["📝 Report<br/>TL;DR / score / ranking / plan"]
    E --> F{"You review.<br/>approve N?"}
    F -- "approve N" --> G["🔧 Diff preview →<br/>fix item N only"]
    G --> F
    F -- "done" --> H["✅ Optimized environment"]

    style B fill:#0d419d,color:#fff
    style C fill:#0d419d,color:#fff
    style D fill:#0d419d,color:#fff
    style F fill:#9e6a03,color:#fff
    style H fill:#1a7f37,color:#fff
```

Three design decisions make this reliable:

**1. Recon before audit.** A single read-only sweep first, so the subagents get dispatched to where your setup actually lives — not a generic checklist of paths that may not exist.

**2. Parallel read-only subagents.** Each area (skills, MCP, permissions…) is audited by its own subagent. This keeps each context focused, and since every agent is read-only, parallelism costs nothing in safety.

**3. Synthesis before reporting.** Findings get merged and cross-checked (e.g. a skill flagged as "unused" vs. a hook that calls it) before anything reaches you.

## 🔁 The approval loop

The part that makes this safe enough to run on your real environment:

```mermaid
sequenceDiagram
    actor U as You
    participant C as Claude Code

    U->>C: Paste the checkup prompt
    Note over C: 🔍 read-only recon<br/>🤖 parallel audits<br/>🧮 synthesis
    C-->>U: 📝 Report — score 68/100, 12 ranked findings
    U->>C: approve 1
    C-->>U: Here's the exact diff for finding #1
    U->>C: OK
    C->>C: Apply fix #1 (only #1)
    C-->>U: ✅ Done. Next candidate is #2 — approve?
    U->>C: skip 2, approve 3
    C-->>U: Diff for #3 …
```

Why so strict? **Your environment config has no test suite.** If Claude rewrites app code badly, tests fail and you notice. If it rewrites `settings.json` or `CLAUDE.md` badly, nothing fails — your agent just quietly gets worse. Hence three rails:

| Rail | What it prevents |
|---|---|
| 🔒 Read-only audit phase | "Helpful" edits sneaking in during diagnosis |
| 👀 Diff preview before every fix | Approving a description and getting a different change |
| 1️⃣ One item per approval | A 12-file batch edit you can't untangle when item 7 goes wrong |

## 📋 What gets audited — and what "healthy" looks like

| # | Area | Healthy looks like | Common finding |
|---|------|-------------------|----------------|
| 1 | **CLAUDE.md** | Short, current, only always-relevant rules | 800-line file mixing rules with one-off procedures |
| 2 | **Rules** (`.claude/rules/`) | Scoped to the paths they govern | Global rules that only apply to one subfolder |
| 3 | **Skills** | Each `description` triggers precisely | Two skills with near-identical descriptions fighting over the same request |
| 4 | **Subagents** | Minimal tools, right-sized model | Research agent with write access it never needed |
| 5 | **Hooks** | Guardrails on dangerous tool calls | No PreToolUse guard on destructive Bash |
| 6 | **Output styles** | Deliberate, documented | Experiments left switched on |
| 7 | **MCP** | Every server used and authenticated | 3 servers from old experiments, one with expired auth |
| 8 | **Permissions** | Narrow allows, explicit denies | `rm -rf` not denied; over-broad wildcard allows |
| 9 | **Folders** | Consistent naming, predictable layout | Three naming conventions across project dirs |
| 10 | **Memory** | Fresh, deduplicated, true | Notes contradicting decisions made months ago |

## 🧮 Scoring

Fixed weights, so scores are comparable run-over-run — re-run the checkup after fixes (or quarterly) and watch the number move:

| Area | Weight | Why this weight |
|---|---|---|
| CLAUDE.md (incl. rules) | **20** | Loaded into every session — highest leverage |
| Permissions | **20** | The safety floor for everything else |
| Skills | 15 | Misfiring skills silently derail tasks |
| MCP | 15 | Each server adds attack surface and context cost |
| Agents & Hooks (incl. output styles) | 10 | Power features, but opt-in |
| Folders | 10 | Friction, not danger |
| Memory | 10 | Wrong memories are subtle poison |

## 📄 Sample report

See a full fictional-but-realistic output in [docs/sample-report.md](docs/sample-report.md) (日本語: [docs/sample-report.ja.md](docs/sample-report.ja.md)). Excerpt:

```markdown
## Health score: 68 / 100

| Area | Score | Notes |
|---|---|---|
| CLAUDE.md | 11 / 20 | 812 lines (~9k tokens); 3 stale sections |
| Permissions | 12 / 20 | 2 missing denies for dangerous commands; 1 over-broad wildcard allow |
| ...

## Ranked findings
🔴 1. `permissions.allow` contains `Bash(rm *)` — settings.json:42
🟠 3. CLAUDE.md has ballooned to ~9k tokens; ~60% is one-off procedures → move to skills
🟡 5. Three unused MCP servers registered in `.mcp.json`
...
```

## 🧩 Install as a skill (optional)

Prefer typing `/cc-checkup` over pasting? Install it as a [skill](https://code.claude.com/docs/en/skills):

```bash
mkdir -p ~/.claude/skills/cc-checkup
curl -fsSL https://raw.githubusercontent.com/chaenmasahiro0425/cc-checkup/main/skill/cc-checkup/SKILL.md \
  -o ~/.claude/skills/cc-checkup/SKILL.md
```

Then in any Claude Code session: `/cc-checkup` — or just say "give my environment a checkup."

## ❓ FAQ

**Does the audit itself change anything?**

No. The prompt pins the audit phase to read-only, and the fix protocol requires your explicit per-item approval, with a diff shown first. (Also: run it in a mode where you review tool calls, not with permissions bypassed — the prompt is a contract, and permission prompts are your enforcement.)

**How long does it take?**

Typically a few minutes: recon is fast, and area audits run as parallel subagents.

**Which model should I run it on?**

The strongest one you have access to. Audit quality tracks reasoning quality — this was originally published as a way to put Fable 5 through its paces.

**How often should I run it?**

After any burst of setup changes, or quarterly. Fixed scoring weights make runs comparable.

**Is my data safe?**

The audit reads your local config files within your Claude Code session — same trust model as any other Claude Code use. Nothing is uploaded anywhere by the prompt itself.

## 🌱 Origin

Born as a Japanese X post on July 2, 2026 — [128K+ impressions, 2,300+ bookmarks](https://x.com/masahirochaen/status/2072510928680292622). This repo adds: a 10-area audit scope, a fixed scoring rubric, the diff-preview fix protocol, bilingual docs, and an installable skill.

## 🤝 Contributing

Issues and PRs welcome — especially new audit areas, better "healthy looks like" criteria, and translations.

## 📜 License

[MIT](LICENSE) © [Masahiro Chaen](https://x.com/masahirochaen)

---

<div align="center">

**If this saved your setup, a ⭐ helps others find it.**

Daily AI news & builds → [@masahirochaen](https://x.com/masahirochaen)

</div>
