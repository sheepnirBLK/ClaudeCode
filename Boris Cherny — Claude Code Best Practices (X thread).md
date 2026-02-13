
# Boris Cherny — Claude Code Best Practices (X thread)

## TL;DR

Boris’s “Boris system” boils down to:
- **Run multiple Claude sessions in parallel** (worktrees) and treat them like a small team.
- **Plan hard, then execute** (plan mode isn’t optional on complex tasks).
- **Compound learning via `CLAUDE.md`** (write rules + context so the next run is better).
- **Make repetition cheap** (skills/commands + MCP).
- **Ask Claude to prove things** (tests, diffs, logs), not just “change code.”

This doc summarizes Boris’s numbered tips and adds copy/paste examples you can use in this repo.

---

## The 10 practices (from Boris) + concrete examples

### 1) Do more in parallel (worktrees)
**What it is:** Run 3–5 `git worktree`s, each with its own Claude session.

**Why it works:** Claude is great at focused work, but *you* become the bottleneck if you serialize everything. Worktrees turn one “Claude” into multiple specialists.

**Concrete example (commands):**
```bash
# From repo root
git fetch origin

# Worktree per task
git worktree add -b wt/refactor /tmp/blink_refactor origin/main
git worktree add -b wt/tests /tmp/blink_tests origin/main
git worktree add -b wt/docs /tmp/blink_docs origin/main

# In each worktree, run Claude in its own terminal tab
cd /tmp/blink_refactor && claude
cd /tmp/blink_tests && claude
cd /tmp/blink_docs && claude
```
**Workflow tip:** dedicate a worktree called `wt/analysis` for reading logs, grepping, running queries—no code edits.

Source: https://code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees

---

### 2) Start every complex task in plan mode
**What it is:** Force a plan before implementation; when things go sideways, re-plan.

**Why it works:** Claude is much more reliable when it can follow a structured plan and you’ve reduced ambiguity.

**Concrete example (prompt):**
> Enter plan mode. Propose a 5–10 step plan to add \[X\]. Include:
> - files you expect to touch
> - risks + rollback
> - how we’ll verify
> Then stop and wait for my approval before implementation.

**“Two Claude” variant:** one session writes the plan; a second session reviews it “as a staff engineer” and tries to break it.

---

### 3) Invest in your `CLAUDE.md`
**What it is:** Treat `CLAUDE.md` as a compounding asset: after every correction, update it so the same mistake doesn’t recur.

**Why it works:** Claude’s biggest failure mode is missing project conventions and repeating old mistakes. `CLAUDE.md` is your “local fine-tune.”

**Concrete example (rule you add after a mistake):**
- “Never commit directly to `main`. Always open a PR.”
- “Prefer qmd retrieval before reading lots of notes.”
- “When editing notes, preserve existing structure and headings.”

**Prompt to enforce compounding:**
> After you finish, add a short bullet to `CLAUDE.md` capturing the key rule you learned so you don’t repeat the mistake.

---

### 4) Create skills + commit them to git
**What it is:** Turn anything you do repeatedly into a slash command / skill and commit it.

**Why it works:** You eliminate prompt drift and reduce re-explaining.

**Concrete examples (skills):**
- `/techdebt`: “Scan for duplication and propose deletions/refactors. Output a PR.”
- `/weekly-review`: “Summarize notes from the last 7 days into Weekly Reports.”
- `/context-dump`: “Pull last 7 days of Slack + calendar + docs into one context bundle.”

Source: https://code.claude.com/docs/en/skills#extend-claude-with-skills

---

### 5) Let Claude fix bugs end-to-end
**What it is:** Give Claude the bug thread / failing CI and say “fix.” Don’t micromanage.

**Why it works:** Claude is good at multi-step debugging when it can run tests, read logs, and iterate.

**Concrete example (prompt):**
> The CI is failing. Run the test suite, identify the root cause, fix it, and only then open a PR. Don’t change unrelated code.

**Distributed systems angle:** paste docker logs + symptoms and ask for hypotheses + validation steps.

---

### 6) Level up your prompting (challenge + elegance + specificity)
**What it is:**
- Ask Claude to *challenge you* and act like a reviewer.
- After a mediocre fix, ask for the elegant solution.
- Reduce ambiguity with real specs.

**Why it works:** You shift from “generate code” to “prove correctness and design quality.”

**Concrete prompts:**
- Reviewer mode:
  > Grill me on these changes and don’t make a PR until I pass your test.
- Proof mode:
  > Prove this works. Diff behavior between `main` and this branch. Include commands + outputs.
- Elegance reset:
  > Knowing everything you know now, scrap this and implement the elegant solution.

---

### 7) Terminal & environment setup
**What it is:** Optimize the human loop: better terminal, statusline, tab naming, dictation.

**Why it works:** Parallelism + context switching becomes manageable.

**Concrete setup ideas:**
- One terminal tab per worktree (`wt/refactor`, `wt/tests`, `wt/analysis`).
- Use Claude’s `/statusline` to show token/context usage and git branch.
- Use macOS dictation (fn fn) to write 10× more detailed prompts.

Source: https://code.claude.com/docs/en/terminal-config

---

### 8) Use subagents
**What it is:** Offload focused tasks to subagents to keep the main session’s context clean.

**Why it works:** Context windows are precious; subagents let you “throw compute” at subproblems without bloating the main thread.

**Concrete examples:**
- “Use subagents to (1) scan for existing code paths, (2) propose design, (3) write tests.”
- “Use subagents to summarize logs from three different services and identify common failure modes.”

**Permissions tip (from Boris replies):** use `/permissions` to pre-allow repetitive prompts.

---

### 9) Use Claude for data & analytics
**What it is:** Have Claude run a DB CLI (e.g., `bq`) to answer questions and generate analyses.

**Why it works:** You keep analysis in the same flow as engineering decisions.

**Concrete example (prompt):**
> Use the `bq` CLI to pull the last 14 days of \[metric\]. Segment by \[dimension\]. Summarize anomalies and propose hypotheses.

---

### 10) Use Claude for learning
**What it is:** Turn Claude into a teacher: explanatory style, diagrams, mini-slides, spaced repetition.

**Why it works:** It accelerates onboarding into unfamiliar systems.

**Concrete examples:**
- “Explain what this subsystem does, why it exists, and what can break. Use an ASCII diagram.”
- “Generate a single HTML page that teaches me this code path like a slide deck.”
- “Quiz me until I can explain it back.”

---

## Examples library (copy/paste prompts)

### Parallel worktree prompt
> We’re going to do this in parallel. Create a plan that uses 3 worktrees:
> 1) implementation
> 2) tests
> 3) docs
> For each: list tasks, commands, and a definition of done.

### Plan-first PR prompt
> Enter plan mode. Produce a plan, then wait. After I approve, implement on a new branch and open a PR. Include test evidence.

### “Prove it works” prompt
> Prove your change works. Run the relevant commands (tests/build/lint). Paste outputs. Then compare behavior vs `main`.

### “Elegant solution” prompt
> This fix is mediocre. Knowing everything you know now: scrap it and implement the elegant solution with fewer moving parts.

### `CLAUDE.md` compounding prompt
> At the end, add a bullet to `CLAUDE.md` capturing the rule you learned from this task so future sessions don’t repeat the mistake.

### Bug-thread fix prompt
> Here’s the Slack bug thread (pasted). Fix it end-to-end. If you need more context, ask 1–2 targeted questions maximum.

---

## Suggested setup for *this* repo (Blink_NirOS)

- Treat the repo root as the Obsidian vault.
- Keep `.obsidian/` out of git (already in `.gitignore`).
- **PR-only workflow:** no direct commits to `main`.
- Prefer worktrees when doing multiple edits or research in parallel.
- Keep `CLAUDE.md` in `.claude/` and maintain it aggressively:
  - rules about PR-only
  - where to store docs
  - any conventions for Daily Notes / Weekly Reports

---

## Sources

- Boris Cherny X thread: https://x.com/bcherny/status/2017742741636321619
- Claude Code docs (worktrees): https://code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees
- Claude Code docs (skills): https://code.claude.com/docs/en/skills#extend-claude-with-skills
- Claude Code docs (terminal config): https://code.claude.com/docs/en/terminal-config
