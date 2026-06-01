# Agent Teams

Agent Teams let several Claude Code instances work together in a
coordinated way. A **Lead** coordinates, hands out tasks, and
synthesizes results. The teammates run in parallel, each in its
own context window.

This session: you bring **your own project**, install the
blueprint setup, and let the team take one small feature from
idea to commit (~1 hour).

---

## Mental model — read this before you start

- **The Lead is your main session.** It does not write code on the
  side; it clarifies, plans, picks a workflow, and routes work to
  specialists.
- **Each teammate is a separate Claude Code instance** with its own
  context window. That is why a team is more powerful (parallel,
  isolated) but also slower and more token-hungry than a single
  session. Pick a **small** feature.
- **There is no shortcut to code.** Even if you say "just do X", the
  Lead always runs the same sequence:
  `clarify → write plan → plan-reviewer cycle → your approval →
  workflow choice → execution → review gate → commit`.
  If it feels like "why isn't it coding yet?" — that discipline *is*
  the feature, not a bug.

---

## Prerequisites

- **Claude Code v2.1.32+** — check with `claude --version`
- Agent Teams are experimental and disabled by default

---

## Setup

Run all commands from your project root.

**1. Create a branch:**
```bash
git checkout -b agent-teams
```

**2. Copy the blueprint setup into your project:**
```bash
cp -r .claudeAgentTeams/agents/    .claude/agents/
cp -r .claudeAgentTeams/skills/    .claude/skills/
cp -r .claudeAgentTeams/workflows/ .claude/workflows/
cp    .claudeAgentTeams/CLAUDE.md   .claude/CLAUDE.md

# Generalist rules (stack-independent) — always copy these:
mkdir -p .claude/rules
cp .claudeAgentTeams/rules/*.md .claude/rules/

# Stack rules — copy only the language(s) your project uses:
cp -r rules/python/     .claude/rules/   # Python
cp -r rules/typescript/ .claude/rules/   # TypeScript
cp -r rules/rust/       .claude/rules/   # Rust
cp -r rules/go/         .claude/rules/   # Go
cp -r rules/ci/         .claude/rules/   # GitHub Actions workflows
```

> Note: the blueprint folder is `.claudeAgentTeams`, but everything
> inside it references `.claude/` — that is why you copy it *into*
> `.claude/`.

**3. Enable the feature in `.claude/settings.json`:**
```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "plansDirectory": ".ai/plans/",
  "autoMemoryDirectory": ".ai/memory/"
}
```

`plansDirectory` and `autoMemoryDirectory` are where the Lead writes
plans and persistent memory — the `/ensure-ai-dirs` skill reads these
paths, so they must be set before planning.

**4. Restart Claude Code** so the experimental flag is picked up.

---

## What you get

- **Agents:** **Lead** (coordinates — this is the main session, not a
  file in `agents/`), **Developer** (implements), **Test Engineer**
  (test design), **Security Engineer** (security), **Plan-Reviewer**
  (independently reviews plans before your approval), and **Reviewer**
  (quality & commit). A **Test-List** agent backs the TDD entry path.
- **Skills:**
  - `/project-init` — generates `CLAUDE.md` with project context
  - `/ensure-ai-dirs` — prepares the plans and memory directories and
    syncs the plan format guide (run before writing any plan)
  - `/project-sanity` — audits the repo for common issues across
    detected technologies
  - `/example-mapping` — interactive Example Mapping facilitator that
    produces a structured mapping file
  - `/test-list` — converts an example mapping into a
    minimum-required test list (TDD entry path)
- **Four workflows** in `workflows/`: **Direct-Review**,
  **Develop-Review (Supervised)**, **Develop-Review (Autonomous)**,
  and **TDD User-in-the-Loop**. The Lead presents these as options
  after plan approval.

### Which workflow to pick today

| Workflow | When | Good for this 1h session? |
|---|---|---|
| **Direct-Review** | Trivial, no security, already tested (typo, config, rename) | ✅ Fast contrast example |
| **Develop-Review (Supervised)** | Real feature; you approve before each commit | ✅ **Recommended** — all roles, fits the hour |
| **Develop-Review (Autonomous)** | Same, commits without asking you | ⚠️ Only if you trust the gates |
| **TDD User-in-the-Loop** | Strict Red-Green-Refactor with approval every phase | ⚠️ Powerful but stops constantly — too slow for 1h, just try one cycle |

To activate all four roles (Developer + Test + Security + Reviewer),
pick a feature that has **business rules and a security angle** —
e.g. a password-strength check, an input validator, a discount
calculator with thresholds. Pure typos stay in Direct-Review.

---

## Task

1. Start Claude Code and run `/project-init` (generates `CLAUDE.md`
   so all agents share project context).
2. Describe a **small** feature of your project to the Lead. Let it
   walk you through clarification, planning, plan review, and
   workflow choice. Don't push it to skip ahead.
3. Pick a workflow when asked (**Develop-Review (Supervised)** is the
   safe default — see table above).
4. Watch how the teammates communicate and coordinate. Switch between
   Lead and teammates with **`Shift+Down`**. Use `/tasks` to see
   running tasks.
5. Approve at the checkpoints. When done, ask the Lead to
   **"clean up the team"** (deletes the team via `TeamDelete`).

> Doing a second feature in the same session? The Lead must delete
> the old team first — stale context from one plan otherwise leaks
> into the next.

---

## When it feels stuck (it's experimental)

- Agent-to-agent messages can be **silently dropped** at handoffs.
  The Lead watches for this and re-relays — give it ~2 minutes.
- If something stalls, tell the **Lead**: *"check on the team"* or
  *"relay that message"*. **Don't** jump into a teammate and do the
  work yourself — you'd bypass the quality gates.
- Ask the Lead for status (*"status update from the team"*) rather
  than messaging teammates directly.

---

## Reflection

- Where did the forced process (clarify → plan → review) catch
  something a single session would have rushed past?
- Was the parallel team worth the extra time and tokens for *your*
  feature — or would a single session have been faster?
- Which of your real tasks would actually justify a team?
