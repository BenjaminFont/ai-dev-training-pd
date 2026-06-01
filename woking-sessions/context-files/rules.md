# Exercise: Rule Files & CLAUDE.md for Your Project

**Topic:** Context Engineering · **Tool:** Claude Code · **Time:** ~20–30 min · **Format:** hands-on, your own project

> **Goal:** You write your project's conventions down *once* as Markdown.
> Claude Code then applies them automatically in every session — so you
> stop re-typing the same corrections.

---

## Why this matters

Claude Code starts every session with a fresh context window. It only
"knows" your conventions if you put them somewhere it loads. There are
two ways to do that, and choosing the right one is the actual skill:

| Mechanism        | File(s)                                  | When it loads                                             | Use for                                                      |
|------------------|------------------------------------------|-----------------------------------------------------------|--------------------------------------------------------------|
| **Main memory**  | `CLAUDE.md` (project root or `.claude/`) | Every session, in full                                    | Always-true facts: build/test commands, architecture, naming |
| **Scoped rules** | `.claude/rules/*.md`                     | Every session **or** only when matching files are touched | Topic- or path-specific conventions                          |

Two things to keep in mind throughout:

- **It's context, not enforcement.** Rules *guide* Claude; they don't
  hard-block it. (For a hard block you'd need a hook — out of scope here.)
- **Context costs tokens.** Everything in `CLAUDE.md` is loaded every
  session. Keep it lean; push narrow rules into scoped files.

---

## Step 1 — Collect your conventions

Think about *your* project. Write down **at least 5 conventions** your
coding agent keeps getting wrong or would need to know on day one.

Prompts to find them:
- What correction do you type into chat more than once?
- What did a code review last catch that the agent "should have known"?
- What are your naming / structure / library conventions?
- What must *never* happen in this codebase?
- What language should the agent answer in?

Examples (replace with your own):
- "Services end in `Service`, repositories in `Repository`"
- "Never `System.out.println` — always the SLF4J logger"
- "Unit tests use JUnit 5; mock only with Mockito"
- "API handlers live in `src/api/handlers/`"
- "Answer in German"

---

## Step 2 — Decide *where* each rule goes ← the core of the exercise

For each convention from Step 1, sort it into one of three buckets:

1. **`CLAUDE.md`** — true for the *whole* project, every session.
   Build commands, architecture, project-wide naming, "always do X".
   *Loaded every session → keep this short.*

2. **`.claude/rules/<topic>.md`** *(no `paths:`)** — a focused topic you
   want active everywhere, but kept out of `CLAUDE.md` for cleanliness
   (e.g. `testing.md`, `security.md`). Loads every session, same
   priority as `CLAUDE.md`.

3. **`.claude/rules/<topic>.md` with `paths:` frontmatter** — only
   relevant for *some* files. Loads **only when Claude touches a
   matching file**, so it costs nothing the rest of the time.
   (e.g. frontend-only, `*.sql`-only, or `src/api/**` rules.)

> **Litmus test:** "Would this rule be noise while editing an unrelated
> file?" If yes → path-scope it. "Is this needed in *every* session no
> matter what?" If yes → `CLAUDE.md`.

---

## Step 3 — Create the files

**Main memory** — `CLAUDE.md` at the project root:
```markdown
# Project: <name>

## Commands
- Build: <...>
- Test: <...>

## Conventions
- Services end in `Service`, repositories in `Repository`
- Never System.out.println — always the SLF4J logger
```

**A path-scoped rule** — `.claude/rules/java.md`:
```markdown
---
paths:
  - "**/*.java"
---
- Unit tests use JUnit 5; mock only with Mockito
- Test names describe behavior: `shouldReturnUser_whenIdExists`
```

Glob patterns you can use in `paths:`: `**/*.ts`, `src/**/*`,
`src/api/**/*.{ts,tsx}`, `*.md`.

> Tip: don't have a project handy? Run `/init` and let Claude draft a
> starting `CLAUDE.md` from the codebase, then refine it.

---

## Step 4 — Test that it actually works 

1. **Silent adherence:** Start a *new* session, give an implementation
   task — *without* mentioning your conventions. Does Claude follow them?
2. **Active warning:** Tell it to violate a rule
   (e.g. "use System.out.println"). Does it push back?
3. **Verify loading:** Run `/memory`. Are your `CLAUDE.md` and rule
   files listed? *If a file isn't listed, Claude can't see it.*
4. **Check scoping:** Open a file that should trigger a path-scoped rule,
   and one that shouldn't. Does the rule only apply where expected?

---

## Closing reflection

- What did you put in `CLAUDE.md` (always on) vs. `.claude/rules/`
  (scoped)? What made you draw the line there?
- Which rules turned out to be *vague* ("write clean code") vs.
  *verifiable* ("use 2-space indentation")? Rewrite one vague rule to be
  concrete.
- Will you **commit** these files? `CLAUDE.md` and `.claude/rules/` are
  shared with the team via git; `CLAUDE.local.md` is personal (gitignore it).

### Stretch (if you finish early)
- Split an oversized `CLAUDE.md` (>200 lines) into scoped rule files.
- Use an `@path` import in `CLAUDE.md` to pull in an existing doc
  (e.g. `See @README.md for overview` — relative/absolute/`~` paths,
  max 4 import hops).
- Add a `~/.claude/CLAUDE.md` user-level rule (e.g. "answer in German")
  that applies across *all* your projects, and confirm it via `/memory`.
