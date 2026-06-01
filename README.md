# Quartermaster

Provision your [Kiro](https://kiro.dev) or [Amazon Q Developer](https://aws.amazon.com/q/developer/) projects with battle-tested agent configs from [ECC (Everything Claude Code)](https://github.com/affaan-m/ECC). One command, any project.

```bash
cd your-project
./qm init
```

> A quartermaster is the officer who provisions a unit — issuing exactly the right supplies so everyone can do their job. That's what this tool does for your AI coding agents. The command is `qm`.

---

## What this is (and isn't)

ECC already ships a **native Kiro port** in its own `.kiro/` directory. Quartermaster does two things:

1. **Kiro** — packages ECC's authoritative `.kiro/` port so you can drop it into any project with one command. These files are ECC's own, used verbatim (correct `.kiro.hook` format, correct agent JSON, correct skill/steering layout).
2. **Amazon Q Developer** — a new port that ECC does **not** provide. Quartermaster translates ECC's 18 Kiro agents into Amazon Q's custom-agent format and converts ECC's steering + skills into Amazon Q rules.

This is a focused subset of ECC, not the whole thing. See [Coverage](#coverage) below for exactly what's included and what isn't.

---

## Installation

```bash
git clone https://github.com/your-org/quartermaster
cd your-project
/path/to/quartermaster/qm init
```

Symlink for global use:

```bash
ln -s /path/to/quartermaster/qm /usr/local/bin/qm
qm init
```

---

## Commands

```bash
qm init                     # Interactive — choose Kiro, Amazon Q, or both
qm init --target kiro       # Kiro only
qm init --target amazonq    # Amazon Q only
qm init --target both       # Both
qm list --target amazonq    # List Amazon Q agents and rules
qm status                   # What's installed in this project?
qm update                   # Refresh installed files from source
```

---

## What gets installed

### Kiro (`.kiro/`) — ECC's port, verbatim

| Component | Count | Location |
|-----------|-------|----------|
| Agents | 18 | `.kiro/agents/*.json` (+ matching `.md`) |
| Skills | 18 | `.kiro/skills/<name>/SKILL.md` |
| Steering | 16 | `.kiro/steering/*.md` |
| Hooks | 10 | `.kiro/hooks/*.kiro.hook` |
| Scripts | 2 | `.kiro/scripts/*.sh` |

**Agents:** architect, build-error-resolver, chief-of-staff, code-reviewer, database-reviewer, doc-updater, e2e-runner, go-build-resolver, go-reviewer, harness-optimizer, loop-operator, planner, python-reviewer, react-build-resolver, react-reviewer, refactor-cleaner, security-reviewer, tdd-guide

**Skills:** agentic-engineering, api-design, backend-patterns, coding-standards, database-migrations, deployment-patterns, docker-patterns, e2e-testing, frontend-patterns, golang-patterns, golang-testing, postgres-patterns, python-patterns, python-testing, search-first, security-review, tdd-workflow, verification-loop

**Steering:** coding-style, dev-mode, development-workflow, git-workflow, golang-patterns, lessons-learned, patterns, performance, python-patterns, research-mode, review-mode, security, swift-patterns, testing, typescript-patterns, typescript-security

**Hooks** (native `.kiro.hook` format):

| Hook | Trigger | Action |
|------|---------|--------|
| auto-format | fileEdited | askAgent |
| code-review-on-write | postToolUse | askAgent |
| console-log-check | fileEdited | askAgent |
| doc-file-warning | preToolUse | askAgent |
| extract-patterns | agentStop | askAgent |
| git-push-review | preToolUse | askAgent |
| quality-gate | userTriggered | runCommand |
| session-summary | agentStop | askAgent |
| tdd-reminder | fileCreated | askAgent |
| typecheck-on-edit | fileEdited | askAgent |

### Amazon Q Developer (`.amazonq/`) — new port

| Component | Count | Location |
|-----------|-------|----------|
| Agents | 18 | `.amazonq/cli-agents/*.json` |
| Rules | 16 | `.amazonq/rules/*.md` (auto-loaded) |
| Skill-rules | 18 | `.amazonq/rules/skills/*.md` |

The 18 agents are translated from ECC's Kiro agents — same prompts, same review logic — with tool names and resource references adapted to Amazon Q's format (`fs_read`/`fs_write`/`execute_bash`, rules auto-loaded from `.amazonq/rules/`).

**Using the agents:**
```bash
q chat --agent code-reviewer
q chat --agent planner
q chat --agent security-reviewer
q chat --agent tdd-guide
# ... 18 total — run: qm list --target amazonq
```

Rules in `.amazonq/rules/` are picked up automatically by Amazon Q in the IDE — no configuration needed.

---

## Coverage

Quartermaster is a **subset** of ECC focused on Kiro and Amazon Q. Honest accounting against the full ECC repo:

| ECC has | Full ECC | Quartermaster (Kiro) | Quartermaster (Amazon Q) |
|---------|----------|----------------------|--------------------------|
| Agents | 63 | 18 (ECC's own Kiro selection) | 18 (translated) |
| Skills | 249 | 18 (ECC's own Kiro selection) | 18 (as rules) |
| Commands | 79 | — (not ported to Kiro by ECC) | — |
| Rules (lang packs) | 22 | 16 steering files | 16 rules |
| Hooks | runtime + memory-persistence | 10 Kiro hooks | — (Q has no hook runtime) |
| MCP configs | settings.json (4 servers) | included in `.kiro/settings/` | configure separately |

**Deliberately not included:**
- ECC's 63-agent / 249-skill full catalog — Quartermaster ships the 18 agents and 18 skills ECC themselves selected for Kiro. The other 45 agents and 231 skills target Claude Code / Codex / Cursor specifically.
- The 79 slash commands — these are Claude Code's command surface; ECC did not port them to Kiro either.
- `ecc2/` Rust control plane, AgentShield scanner, the dashboard, and the npm installer — these are Claude Code-ecosystem tooling.
- Memory-persistence hooks runtime — depends on Claude Code's hook execution model.

**If you want the full ECC surface for Kiro**, ECC's own repo already includes it — Quartermaster just makes the Kiro port portable and adds Amazon Q. To go beyond the 18 selected agents, you can copy additional ones from ECC's `agents/` directory and adapt them.

---

## File structure after `qm init --target both`

```
your-project/
├── AGENTS.md
├── .kiro/
│   ├── agents/        (18 agents, .json + .md)
│   ├── skills/        (18 skills, each <name>/SKILL.md)
│   ├── steering/      (16 .md files with inclusion frontmatter)
│   ├── hooks/         (10 .kiro.hook files)
│   ├── scripts/       (format.sh, quality-gate.sh)
│   ├── settings/      (mcp.json)
│   └── docs/          (guides)
└── .amazonq/
    ├── cli-agents/    (18 agent .json)
    └── rules/         (16 .md, auto-loaded)
        └── skills/    (18 skill .md)
```

---
