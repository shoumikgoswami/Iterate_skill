---
name: iterate
description: >
  Controlled iterative development for AI-assisted coding. Use this skill EVERY TIME someone
  wants to modify, fix, improve, or add to an existing codebase — especially when they say
  iterate, fix X without breaking Y, add this feature, don't touch Z, something broke after
  changes, regression, blast radius, only change this part, or any variant of wanting incremental
  changes to working code. This skill prevents AI from rewriting everything by enforcing diff-only
  edits, blast radius scoring, iteration contracts, and project memory. Essential for multi-session
  development work. Also trigger when someone says AI keeps breaking my code, worked before now
  it does not, or feature X broke when I fixed Y.
---

# /iterate — Controlled Iterative Development

<critical>
The default behavior of AI on iteration is to re-solve the whole system. This skill inverts that.
Preservation is the default. Change is the exception. Every edit must be justified against a contract.
Never rewrite a file. Never touch code outside the allowed scope. Return diffs, not replacements.
</critical>

---

## Quick Reference

| Command | Purpose |
|---------|---------|
| `/iterate init` | First run — check deps, scaffold memory, inject into CLAUDE.md + AGENTS.md |
| `/iterate sync` | Refresh CLAUDE.md + AGENTS.md from current memory files |
| `/iterate fix <what>` | Minimal fix, maximum preservation |
| `/iterate improve <what>` | Constrained enhancement, no rewrites |
| `/iterate refactor <what>` | Structural change — explicit permission required |
| `/iterate recover` | Something broke — diagnose and roll back |

---

## Phase 0: Resume Check

Before anything else:

1. Check if `.iterate/` exists.
   - **Yes:** Read `project.yml`, `stable.yml`, last 20 lines of `history.log`. Brief summary, then proceed.
   - **No:** Run `/iterate init` first. Do not proceed without project memory.

2. Check if `CLAUDE.md` (or `AGENTS.md`) contains the `<!-- iterate:start -->` block.
   - **Missing:** Prompt the user to run `/iterate sync` — the protection rules aren't in the agent context yet.

---

## `/iterate init` — Full Onboarding

This does four things in sequence. Do not skip any step.

### Step 1: Dependency Checks

Run these shell checks and report results:

```bash
# 1. Git
git rev-parse --git-dir 2>/dev/null && echo "git: OK" || echo "git: NOT INITIALIZED"

# 2. Memory directory
[ -d ".iterate" ] && echo ".iterate: EXISTS" || echo ".iterate: MISSING"

# 3. Agent context files
[ -f "CLAUDE.md" ] && echo "CLAUDE.md: EXISTS" || echo "CLAUDE.md: MISSING"
[ -f "AGENTS.md" ] && echo "AGENTS.md: EXISTS" || echo "AGENTS.md: MISSING"

# 4. .gitignore
[ -f ".gitignore" ] && echo ".gitignore: EXISTS" || echo ".gitignore: MISSING"
```

If git is not initialized: warn and ask if user wants to `git init`. Do not proceed with
memory creation until git exists — the rollback and history features depend on it.

---

### Step 2: Create `.iterate/` Memory Files

Scan the repo and infer values where possible. Show the user the filled-in YAML and ask for
confirmation or edits before writing.

**`.iterate/project.yml`** — Read `references/templates.yml` for full template variants
(Next.js, Rust/Tauri, Node/Express). Infer from package.json / Cargo.toml / pyproject.toml.

**`.iterate/stable.yml`** — Start from README features or ask user: "What features are
currently working that we must not break?"

**`.iterate/history.log`** — Create empty with header only:
```
# /iterate history — append only
# format: [date] [mode] task | touched | blast_radius | outcome
```

**`.gitignore` decision:** Ask the user:
> "Should `.iterate/` be committed (shared across team) or gitignored (local only)?
> Committing is better for teams. Gitignoring is fine for solo projects."

If gitignoring, append `.iterate/` to `.gitignore`. If committing, note that `history.log`
will track all AI changes in version control — which is useful for audits.

---

### Step 3: Inject Protection Block into CLAUDE.md and AGENTS.md

This is the critical step. The `.iterate/` memory is only useful if the agent
context always knows what's protected — even in sessions that don't explicitly
invoke the `/iterate` skill.

**For each of `CLAUDE.md` and `AGENTS.md`:**

1. If file doesn't exist, create it with just the iterate block.
2. If file exists, check for `<!-- iterate:start -->` marker.
   - Found: replace everything between `<!-- iterate:start -->` and `<!-- iterate:end -->`.
   - Not found: append the block to the end of the file.

**The block to inject** (populate from `project.yml` and `stable.yml`):

```markdown
<!-- iterate:start — managed by /iterate, run `/iterate sync` to update -->
## Iteration Guard

> This block is auto-managed. Edit `.iterate/project.yml` and `.iterate/stable.yml`,
> then run `/iterate sync` to refresh.

### Critical Files
Never modify these without explicit user confirmation:
- [list from project.yml > critical_files]

### Protected Features
These must remain working after every change:
- [list from stable.yml > stable_features]

### Architecture Rules
- [list from project.yml > architecture]
- [list from project.yml > avoid]

### AI Development Rules
- All changes use diff format — no full file rewrites
- State blast radius before editing any code
- Blast radius HIGH requires user confirmation
- Never modify a critical file without explicit approval
- Run `/iterate recover` before any "start over" requests
<!-- iterate:end -->
```

**Also inject into Cursor rules if `.cursor/` directory exists:**
Create or update `.cursor/rules/iterate.mdc` with the same content (Cursor MDC format).

---

### Step 4: Print Onboarding Summary

```
✅ /iterate setup complete

  Memory:      .iterate/project.yml, stable.yml, history.log
  Git:         detected (commit before each session recommended)
  CLAUDE.md:   iteration guard injected
  AGENTS.md:   iteration guard injected
  .gitignore:  .iterate/ [gitignored | committed]

Next steps:
  - Review and edit .iterate/project.yml (critical_files, avoid rules)
  - Review and edit .iterate/stable.yml (stable_features)
  - Run `/iterate sync` after any edits to memory files
  - Use `/iterate fix`, `/iterate improve`, or `/iterate refactor` for all changes
```

---

## `/iterate sync` — Refresh Agent Context

Run this any time `.iterate/project.yml` or `stable.yml` changes.
Also runs automatically at the end of every successful iteration (Phase 5).

Workflow:
1. Read `.iterate/project.yml` and `.iterate/stable.yml`
2. Find `<!-- iterate:start -->` in `CLAUDE.md` — replace through `<!-- iterate:end -->`
3. Find `<!-- iterate:start -->` in `AGENTS.md` — replace through `<!-- iterate:end -->`
4. If `.cursor/` exists, update `.cursor/rules/iterate.mdc`
5. Confirm: "Sync complete — CLAUDE.md, AGENTS.md updated"

If the markers are missing in any file, append the block to the end of that file.

---

## Phase 1: Build the Iteration Contract

Before touching any code, generate and state the contract:

```yaml
task: "<one sentence — what needs to change and why>"
mode: fix | improve | refactor | recover

blast_radius: low | medium | high
blast_radius_reason: "<why this level>"

allowed_files:
  - <only these files may be edited>

protected_features:
  # Pull from stable.yml — these MUST keep working
  - <feature>

do_not_touch:
  - <file or module off-limits>

success_criteria:
  - <verifiable outcome>

assumptions:
  - <what you're assuming about current state>
```

**State the contract before writing a single line of code.**

- `blast_radius: high` → ask for confirmation first
- File is in `critical_files` → ask for confirmation first
- `/iterate fix` task that *requires* High blast radius → stop, explain, propose alternatives

---

## Phase 2: Blast Radius Assessment

| Level | Examples | Action |
|-------|----------|--------|
| **Low** | CSS, copy, config values, comments | Proceed |
| **Medium** | Component logic, utility function, new route | Proceed + extra validation |
| **High** | Auth, DB schema, billing, shared state, public API | **Confirm before proceeding** |

Auto-escalate to **High** if: file is in `critical_files`, change removes/renames a public
export, modifies auth/session logic, or alters DB schema or migrations.

Read `references/blast-radius-guide.md` for framework-specific examples (React, Node,
Rust/Tauri, FastAPI, monorepo).

---

## Phase 3: Diff-Only Editing

<critical>
Never rewrite a file. Apply surgical diffs. This is non-negotiable.
</critical>

**Forbidden:** "Here's an updated version of X", "I'll regenerate this file", refactoring
unrelated code while fixing, improving adjacent code "while in there."

**Required — unified diff format:**
```diff
--- a/src/export/processor.ts
+++ b/src/export/processor.ts
@@ -42,6 +42,9 @@
 async function processExport(jobId: string) {
-  const rows = await db.query(FULL_EXPORT_SQL)
-  return serialize(rows)
+  const BATCH = 500
+  const rows = await db.queryBatched(FULL_EXPORT_SQL, BATCH)
+  return serialize(rows)
 }
```

Show each file as a separate labeled diff block.
Exception: `/iterate refactor` mode only — even then, confirm before any full rewrite.

---

## Mode Details

### `/iterate fix`
Root-cause first. Smallest possible change.
Refuse: "rewrite X to fix Y" → diff only the broken function.
Refuse: "fix everything" → ask which single behavior to fix first.

### `/iterate improve`
Targeted enhancement. Allowed: perf, DX, small refactors within scope.
Not allowed without escalating: public API changes, schema changes, file moves.

### `/iterate refactor`
Requires explicit user intent. Do not switch to this silently.
Pre-refactor checklist: state what will change, what won't, any API contracts affected.
Get confirmation before proceeding.

### `/iterate recover`
1. Read `history.log` — what changed recently?
2. Read `stable.yml` — what was working before?
3. Map the regression to a recent diff
4. Propose: (a) `git revert <hash>` / rollback, or (b) minimal fix-forward diff
5. Never recover by rewriting — find the exact bad lines

---

## Phase 4: Standard Output Format

```
## Iteration Contract
[yaml]

## Blast Radius: [LOW|MEDIUM|HIGH]
[reason]

## Root Cause / Change Rationale
[1-3 sentences]

## Changes
### `path/to/file.ts`
[unified diff]

## Preserved Invariants
- ✅ [feature] — not touched
- ⚠️  [feature] — verify manually ([why])

## Validate
```bash
<build command>
<test or smoke check>
```

## Risks
- [side effects not covered by the fix]
```

---

## Phase 5: Update Memory + Sync

After every successful iteration:

1. Append to `.iterate/history.log`:
   ```
   [2026-05-29] [fix] csv export timeout | export/processor.ts | medium | success
   ```

2. Update `.iterate/stable.yml` if a new feature is now stable (add to `stable_features`).
   If the fix introduced a known limitation, add to `known_issues`.

3. **Run `/iterate sync`** — this refreshes the CLAUDE.md and AGENTS.md protection block
   so the next session inherits the updated stable state.

---

## Anti-Pattern Enforcement

| Request | Response |
|---------|----------|
| "Rewrite X to fix Y" | Refuse. Diff the broken function only. |
| "Just regenerate the component" | Refuse. Find the broken line. Diff it. |
| "Fix everything" | Ask: "Which single behavior first?" |
| "Improve it while you're in there" | Refuse. Stay scoped to contract. |
| "It's all broken, start over" | Run `/iterate recover` first. |

---

## Reference Files

- `references/templates.yml` — copy-paste `.iterate/` YAML for Next.js, Rust/Tauri, Node/Express
- `references/blast-radius-guide.md` — framework-specific blast radius tables
