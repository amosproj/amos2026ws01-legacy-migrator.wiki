# How to Work on a Refactoring Ticket

## Prerequisites

- Git configured with your name and email (needed for `git commit -s`)
- Python 3 installed (`python3` on macOS/Linux, `python` or `py` on Windows)
- A clean working tree (commit or stash any local edits before starting)

---

## Step 1: Make sure the GitHub issue is ready

Open the ticket on GitHub and check that it has **both**:
1. The **issue description** (user story, acceptance criteria, DoD).
2. A comment starting with `## Refactoring work package` (Problem, Behaviour to preserve, Scope, Depends on, Validation, Risk).

If either is missing—or if a dependency under **Depends on** isn't merged yet—ask the team before starting.

---

## Step 2: Create the branch and tracking file

From anywhere inside the repository, run the start script with the issue number and title (example: issue `#152`):

**macOS / Linux:**
```bash
python3 scripts/work_package.py start 152 "refactor(backend): extract source lookup"
```

**Windows (PowerShell):**
```powershell
python scripts\work_package.py start 152 "refactor(backend): extract source lookup"
```
*(If `python` isn't found on Windows, use `py` instead.)*

> **Optional (`gh` users):** If you have the GitHub CLI installed and logged in (`gh auth status`), you can leave out the title—the script will fetch the title, description, and work package comment automatically:
> - macOS / Linux: `python3 scripts/work_package.py start 152`
> - Windows: `python scripts\work_package.py start 152`

This creates a new branch from `origin/develop` (e.g. `152-extract-source-lookup`) and an **uncommitted** tracking file at `.work/152-extract-source-lookup.md`.

---

## Step 3: Fill in the Ticket section and make your first commit

1. Open `.work/152-extract-source-lookup.md`.
2. If you didn't use `gh`, paste the **issue description** and the **`## Refactoring work package` comment** from GitHub into the `## Ticket` section (and delete the HTML placeholder comment).
3. Commit the tracking file (works identically on macOS, Linux, and Windows):

```bash
git add .work/152-extract-source-lookup.md
git commit -s -m "chore: start work package #152"
```

*(Note the `-s` flag—it adds the required `Signed-off-by` line.)*

---

## Step 4: Work through the ticket (with or without a coding agent)

If you use a coding agent (Copilot, Claude Code, Codex, Antigravity, etc.), start your session by telling it:
> Read `Documentation/development/agent-instructions.md` and `.work/152-extract-source-lookup.md`, confirm whether the issue has changed, and continue from "Next step".

As you work:
1. **Protect existing behaviour first:** write a focused test that covers the behaviour you must preserve before refactoring.
2. **Keep `.work/<branch>.md` updated** as you finish each step:
   - Rewrite **Current state** (`Status`, `Next step`, `Blockers`).
   - Append every non-obvious choice to **Decisions** (`date – decision – why`).
   - Append every test/check run to **Validation log** (`date – directory & exact command – result`).
   - Only check off a `- [ ]` step under **Plan** after its validation run is logged.
   - Put unrelated bugs under **Noticed, out of scope** instead of fixing them in this branch.
3. **Commit small, reviewable steps** together with the updated `.work/` file:
   ```bash
   git add <changed files> .work/152-extract-source-lookup.md
   git commit -s -m "refactor(backend): unify source span lookup (#152)"
   ```
4. **Optional WIP push / Draft PR:** You can push your branch and open a **Draft PR** into `develop` anytime to get CI feedback while `.work/` is still present—the `Work files guard` check will only show a warning on Draft PRs.
   ```bash
   git push -u origin 152-extract-source-lookup
   ```

---

## Step 5: Run the project checks locally

Run the checks for whichever part of the codebase you touched (matching CI).

### Backend

**macOS / Linux:**
```bash
cd backend
uv run ruff check .
uv run ruff format --check .
uv run ty check
uv run pytest tests -v
cd code-ingestion-pipeline && uv run --project .. pytest tests -v
cd ../..
```

**Windows (PowerShell):**
```powershell
cd backend
uv run ruff check .
uv run ruff format --check .
uv run ty check
uv run pytest tests -v
cd code-ingestion-pipeline
uv run --project .. pytest tests -v
cd ..\..
```

### Frontend

**macOS / Linux / Windows (PowerShell):**
```bash
cd frontend
npm run lint
npm run typecheck
npm test
npm run build
cd ..
```

Record the final passing commands and results in the **Validation log** of `.work/<branch>.md`, check off the remaining `- [ ]` items in **Plan**, and commit your `.work/` update!

---

## Step 6: Finish the work package (extract PR summary & remove `.work/`)

Make sure all edits to `.work/<branch>.md` are committed first. Then run `finish`:

**macOS / Linux:**
```bash
# Optional: preview the PR summary without touching Git
python3 scripts/work_package.py finish --dry-run

# Print the PR summary and remove .work/ in a signed-off commit
python3 scripts/work_package.py finish
```

**Windows (PowerShell):**
```powershell
# Optional: preview the PR summary without touching Git
python scripts\work_package.py finish --dry-run

# Print the PR summary and remove .work/ in a signed-off commit
python scripts\work_package.py finish
```

What `finish` does:
- Refuses to run if `.work/` has uncommitted edits or if `- [ ]` plan items are still unchecked (pass `--force` if a step was intentionally skipped).
- Prints your **Decisions**, **Validation log**, and **Noticed, out of scope** sections cleanly to the terminal so you can copy them into the PR description.
- Removes `.work/<branch>.md` in a single signed-off commit (`chore: remove work package tracking file (#152)`). The old file stays preserved in your branch's Git history if you ever need to look back at it.

---

## Step 7: Push and open the Pull Request into `develop`

1. Push your branch:
   ```bash
   git push -u origin 152-extract-source-lookup
   ```
2. Open a Pull Request on GitHub targeting **`develop`** (or click **Ready for review** if you already opened a Draft PR).
3. Paste the **Decisions**, **Validation log**, and **Noticed, out of scope** block printed in Step 6 into the PR description, and link the issue (e.g. `Closes #152`).
4. Review your own diff, wait for all CI checks (including `No .work/ files`) and a teammate's approval, then merge.
5. **Keep the feature branch after merging** (do not delete it on GitHub). If you logged anything under **Noticed, out of scope**, open follow-up issues for it.