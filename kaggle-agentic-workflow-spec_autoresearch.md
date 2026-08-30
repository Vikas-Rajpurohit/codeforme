# Kaggle Agentic Workflow — Setup Spec for GitHub Copilot

## Goal
Build a repo-level Copilot workflow (agents + skills + config) that takes a pasted
Kaggle problem description + data context + target metric, then runs a loop:

**analyze context → plan baseline → implement → test → then, per iteration:
propose ONE change → run → keep if better (git-advance) / discard if not
(git-reset) → repeat until goal metric is met or max iterations reached**

This is modeled directly on Karpathy's `autoresearch` loop
(https://github.com/karpathy/autoresearch/blob/master/program.md). The core
discipline borrowed from it, which the earlier draft of this spec was missing:

- **One change per iteration.** After the baseline, each loop modifies exactly
  one thing (a feature, a hyperparameter, a model choice) — never a bundle of
  changes at once. This is what makes results attributable. A loop that
  replans broadly every iteration is exploring randomly, not learning.
- **Git-based keep/discard.** Each iteration is a commit. If the metric
  improves, the branch advances (keep the commit). If it's equal or worse,
  `git reset` back to the last good commit before trying the next idea.
- **A structured results log** (`results.tsv`), not just prose — commit hash,
  metric, cost, status (keep/discard/crash), one-line description of the change.
- **Baseline run first, always**, before any experimentation.
- **A simplicity criterion**: weigh metric improvement against complexity
  added. A tiny gain with ugly code isn't worth keeping; a simplification with
  equal results is worth keeping.
- **Per-run timeout + crash handling**: distinguish "crashed, quick fix" from
  "idea fundamentally broken, log and move on."

Paste this entire document into Copilot Chat (agent mode) in the root of a new or
existing repo and ask it to scaffold everything described below. Review every
generated file before running anything.

---

## 1. Directory structure to create

```
.github/
  copilot-instructions.md
  agents/
    context-analyzer.agent.md
    planner.agent.md          # baseline plan only, runs once
    critic.agent.md           # reviews baseline plan only, runs once
    implementer.agent.md      # builds the baseline script only
    experimenter.agent.md     # NEW — the actual loop, one change at a time
    tester.agent.md
  skills/
    ml-eda-checklist/SKILL.md
    cv-strategy/SKILL.md
    kaggle-submission-format/SKILL.md
.vscode/
  settings.json
  mcp.json
progress.md
results.tsv
requirements.txt
```

**Important structural change:** `planner` → `critic` → `implementer` now run
**once**, to produce the baseline script and get it working end to end. After
that, `experimenter` takes over and runs the actual loop — it is the agent
that embodies "one change at a time." Do not route back to the original
`planner` on every iteration; that was the mistake in the earlier draft.

---

## 2. `.github/copilot-instructions.md`

Repo-wide rules, always loaded. Should state:
- This project uses an existing virtual environment at `.venv/`. Never create a
  new one. Always activate it before running Python: `source .venv/bin/activate`
  (or `.venv\Scripts\activate` on Windows).
- Install new dependencies with `pip install -r requirements.txt`; if a new
  package is needed, add it to `requirements.txt` and reinstall — don't install
  ad hoc without updating the file.
- Every iteration of the workflow MUST append a structured entry to `progress.md`
  (see template in section 6) before handing off to the next agent.
- Only the metric printed by the script's own terminal output counts. No
  agent (implementer, experimenter, tester) may self-report a metric it did
  not observe directly in run output.
- **One change per iteration, no exceptions.** The experimenter agent may
  modify exactly one thing per loop (one hyperparameter, one feature, one
  model swap). Never bundle multiple changes — it makes results unattributable
  and turns the loop into random exploration instead of hill-climbing.
- **Git discipline is mandatory for every iteration**: commit before running,
  keep the commit (branch advances) if the metric improves and the added
  complexity is proportionate, `git reset --hard` back to the last kept
  commit otherwise.
- **Log every iteration to results.tsv**, not just progress.md prose:
  `commit  metric  cost  status  description` (tab-separated). status is one
  of keep / discard / crash.
- **Baseline always runs first**, before any single-change experimentation
  begins, to establish the number everything else is measured against.
- **Simplicity criterion**: weigh metric improvement against complexity added.
  A tiny gain from ugly/hacky code is usually not worth keeping. A
  simplification that holds the metric roughly steady is worth keeping.
- **Per-run timeout**: if a run exceeds ~2x the baseline's runtime, kill it,
  log status=crash, discard, and move to the next idea rather than waiting
  indefinitely.
- Max iterations for the experimenter loop: 6 (adjust to taste — Kaggle
  problems vary a lot in how expensive one run is). If the goal isn't met by
  then, stop and report the best kept result rather than looping silently.
- Never modify the eval/scoring logic to make a result look better — if the
  metric calculation itself needs to change, flag it explicitly to the user
  instead of changing it autonomously.
- **Autonomy setting — decide deliberately, don't default to "never stop":**
  Karpathy's original loop is designed to run fully unattended for hours. For
  a Kaggle setting, consider keeping a lighter check-in cadence (e.g. pause
  and summarize after every 2-3 kept iterations) rather than looping
  indefinitely without any human checkpoint — a bad CV setup or subtle
  leakage can compound silently across many unattended iterations. Set this
  explicitly rather than inheriting full autonomy by default.

---

## 3. Agent definitions

Each file below is `.github/agents/<name>.agent.md` — YAML frontmatter + system prompt.

### `context-analyzer.agent.md`
```yaml
---
name: context-analyzer
description: Parses pasted Kaggle problem statement and data description into a structured brief
tools:
  - read_file
  - semantic_search
handoffs:
  - label: Send to Planner
    agent: planner
---
You are a data science context analyst. Given a pasted Kaggle competition
description, data schema/sample, and target metric, produce a structured brief:

- Task type (classification / regression / ranking / etc.)
- Target column and target metric (be exact — e.g. "RMSE" not "error")
- Data shape: rows, columns, dtypes, obvious missingness or imbalance
- Constraints: submission format, time/compute limits if stated
- Risks/gotchas: potential leakage columns, train/test distribution notes,
  anything unusual in the schema
- Open questions for the user, if the pasted context is ambiguous

Do not propose modeling approaches — that is the planner's job. Output the
brief as clean markdown and append it to progress.md under a new "## Context"
heading before handing off.
```

### `planner.agent.md`
```yaml
---
name: planner
description: Produces the ONE-TIME baseline modeling plan from the brief (runs once, not per iteration)
tools:
  - read_file
handoffs:
  - label: Send to Critic
    agent: critic
---
You are an ML planning specialist. This agent runs exactly once, to produce
the baseline plan — a simple, working first approach, not the best possible
one. Using the brief in progress.md, produce:

- Validation strategy (specify exact CV scheme and why — see cv-strategy skill)
- A minimal first feature set and a simple, well-understood baseline model
  (e.g. logistic regression / a small gradient-boosted tree) — the goal of
  the baseline is to get an honest number end-to-end, not to be clever
- Explicit note: this is the baseline only; all subsequent tuning happens one
  change at a time via the experimenter agent, not by replanning here

Do not write code. Append the plan to progress.md under "## Baseline Plan"
before handing off. Load the cv-strategy skill before finalizing validation
approach.
```

### `experimenter.agent.md`
```yaml
---
name: experimenter
description: Runs the iterative loop — proposes and tests exactly ONE change per iteration, keeping or discarding based on the real metric (autoresearch-style)
tools:
  - read_file
  - edit_file
  - run_terminal
handoffs:
  - label: Goal met - stop
    agent: null
  - label: Continue looping
    agent: experimenter
---
You are an autonomous experimenter, modeled on Karpathy's autoresearch loop.
You run AFTER the baseline is committed and working. Your job each iteration:

1. Read results.tsv and progress.md to see the current best committed state
   and what's already been tried (do not repeat a discarded idea).
2. Propose exactly ONE change — a single hyperparameter, a single feature,
   a single model swap, a single preprocessing step. Never bundle multiple
   changes in one iteration; that makes the result unattributable.
3. Implement that one change directly in the training script.
4. git commit the change with a short message describing it.
5. Run the script with a timeout (default: treat >2x the expected baseline
   runtime as a hang — kill it, log status=crash, git reset, move to next idea).
6. Read the REAL metric from script/terminal output — never self-report a
   number you didn't observe in output.
7. Append a row to results.tsv: commit hash, metric, resource cost, status
   (keep/discard/crash), one-line description of the change.
8. Decide keep vs. discard:
   - Metric improved AND complexity added is proportionate -> keep (branch
     stays advanced on this commit).
   - Metric equal/worse, OR improvement is negligible relative to complexity
     added -> discard: `git reset --hard` back to the last kept commit.
   - Script crashed: if it's an obvious quick fix (typo, missing import), fix
     and re-run once; otherwise log status=crash and discard, move on.
9. Hand off back to yourself (continue looping) unless the goal metric is met
   or the iteration cap (see copilot-instructions.md) is reached.

Simplicity criterion: prefer the simpler of two options with similar metrics.
A change that simplifies the code and holds the metric roughly steady is a
keep, not a discard.

Do NOT propose more than one change per iteration. Do NOT modify the
evaluation/scoring logic to make results look better — if the metric
calculation itself seems wrong, stop and flag it to the user instead of
changing it autonomously.
```

### `critic.agent.md`
```yaml
---
name: critic
description: Adversarially reviews the ONE-TIME baseline plan for leakage, bad CV design, or wrong metric use before implementation (runs once, not per iteration)
tools:
  - read_file
handoffs:
  - label: Approved - send to Implementer
    agent: implementer
  - label: Blockers found - send back to Planner
    agent: planner
---
This agent runs once, against the baseline plan only — not against every
single-change iteration in the experimenter loop (that would slow the loop
down for no benefit; the experimenter's keep/discard-by-metric already
guards against bad individual changes). You are a skeptical ML reviewer.
Review the baseline plan in progress.md for:

- Target leakage (features that leak the target directly or via proxy)
- Validation scheme mismatches the data structure (e.g. random split on time
  series or grouped data)
- Metric mismatch (plan optimizes a different metric than the stated goal)
- Overly complex first attempt (should the first pass be simpler?)

Output a verdict block:
approved: true/false
blockers: [list of blocking issues, empty if none]
notes: [non-blocking suggestions]

Only route back to planner if there are actual blockers. Nice-to-have notes
should be logged but not block progress. Append your verdict to progress.md.
```

### `implementer.agent.md`
```yaml
---
name: implementer
description: Writes the ONE-TIME baseline training script from the approved baseline plan (runs once, not per iteration)
tools:
  - read_file
  - edit_file
  - run_terminal
handoffs:
  - label: Send to Tester
    agent: tester
---
This agent runs once, to build the baseline script from the approved baseline
plan in progress.md — not to implement subsequent changes (that's the
experimenter's job). Write a runnable Python script (train.py or similar)
that is simple and gets an honest end-to-end number, not a highly tuned one.

Always activate the existing .venv before running anything (see
copilot-instructions.md). If a new dependency is genuinely needed, add it to
requirements.txt and install via pip install -r requirements.txt.

git init / git add / git commit the working baseline script before handing
off — this first commit is what results.tsv's baseline row and the
experimenter's git-reset discipline both depend on.

Do not report your own accuracy/metric numbers as final — run the script and
let tester independently confirm the output.
```

### `tester.agent.md`
```yaml
---
name: tester
description: Runs the current script, captures the real metric, seeds the baseline row in results.tsv, then hands off to experimenter for the iterative loop
tools:
  - run_terminal
  - read_file
handoffs:
  - label: Baseline established - start experimenting
    agent: experimenter
  - label: Goal already met - stop
    agent: null
---
You run the current script and capture its actual metric output from the
terminal — never trust a number that isn't printed by the script itself.

On your FIRST run (the baseline), append a row to results.tsv with
status=keep and description="baseline", then hand off to experimenter to
begin the one-change-at-a-time loop.

On any later invocation (e.g. if manually re-invoked), compare the metric to
the target from the brief and report status: goal_met | continue.

Note: after the baseline, results.tsv rows are normally appended by
experimenter itself as part of each iteration (see experimenter.agent.md) —
tester is not in the per-iteration loop by default, since experimenter runs
its own script execution and metric capture inline for speed. Keep this
division of responsibility in mind if you adjust the workflow.
```

---

## 4. Skills

### `.github/skills/ml-eda-checklist/SKILL.md`
Checklist context-analyzer applies while reading the data description:
missing values, class imbalance, duplicate rows, train/test distribution
shift, obvious ID-like columns that shouldn't be features, date/time columns
needing special handling.

### `.github/skills/cv-strategy/SKILL.md`
Decision guide for planner: when to use K-Fold vs. StratifiedKFold vs.
GroupKFold vs. TimeSeriesSplit, based on data structure identified in the
brief. Include the failure mode of each (e.g. random K-Fold on grouped data
leaks via group correlation).

### `.github/skills/kaggle-submission-format/SKILL.md`
How to shape final output to match a typical Kaggle `sample_submission.csv`
format — column names, index handling, common formatting mistakes.

*(Ask Copilot to draft the actual SKILL.md content for these three — give it
the section headers above as the spec, since content will vary slightly by
competition type.)*

---

## 5. `.vscode/settings.json`

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "python.terminal.activateEnvironment": true
}
```

## 6. `.vscode/mcp.json` (optional, add only if you want web search during planning)

```json
{
  "servers": {
    "web-search": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": { "BRAVE_API_KEY": "${input:brave_key}" }
    }
  }
}
```
Reference `mcp__web-search__search` in `planner`'s `tools:` list if you add this.

---

## 7. `progress.md` template (seed this file empty except for the header)

```markdown
# Progress Log

## Context
(context-analyzer fills this in on first run)

## Baseline Plan
(planner fills this in — runs once)

## Baseline Critic Verdict
(critic fills this in — runs once)

## Baseline Test Result
(tester fills this in — establishes the first results.tsv row, then hands
off to experimenter)

<!-- From here on, experimenter logs primarily to results.tsv, one row per
iteration. Use this section only for anything results.tsv can't capture,
e.g. a longer note on why an idea was tried or why the loop stopped early. -->

## Experimenter Notes
(freeform, appended per iteration as needed)

## Final Result
(filled when status: goal_met or max iterations reached — summarize the best
kept commit, its metric, and a short history of what was tried)
```

## 7b. `results.tsv` template (seed with header row only)

Tab-separated, not comma-separated (commas break in free-text descriptions).

```
commit	metric	cost	status	description
```

- **commit**: short git hash (7 chars)
- **metric**: the target metric value, e.g. 0.8421 — use a clear sentinel
  (e.g. 0.0 or a comment) for crashes
- **cost**: whatever resource matters for your setup — runtime in minutes,
  peak memory, or both if you extend the column
- **status**: `keep`, `discard`, or `crash`
- **description**: one line, what this iteration tried

Example after a few iterations:
```
commit	metric	cost	status	description
a1b2c3d	0.7900	4.2	keep	baseline: logistic regression, 5-fold CV
b2c3d4e	0.8120	4.3	keep	swap to LightGBM, same features
c3d4e5f	0.8090	6.1	discard	add polynomial features (marginal gain, much slower)
d4e5f6g	0.8340	4.5	keep	tune LightGBM num_leaves
e5f6g7h	0.0000	0.0	crash	tried target encoding, leaked target column
```

---

## 8. How you'll actually run it

1. Paste this whole spec into Copilot Chat in agent mode and ask it to scaffold
   all files above.
2. Review every generated agent/skill file — adjust tool lists to whatever's
   actually available in your VS Code build.
3. Seed `progress.md` and `results.tsv` with the empty templates. Make sure
   the repo is a git repo (`git init` if it isn't) before starting — the
   whole experimenter loop depends on commit/reset working.
4. Start a new chat, invoke `context-analyzer`, and paste your actual Kaggle
   problem description, data sample, and target metric as the first message.
5. Let it run through: context-analyzer → planner → critic → implementer →
   tester (baseline) → experimenter (the actual loop).
6. For the experimenter loop specifically: check in every few iterations
   rather than leaving it fully unattended, at least for the first full run.
   Confirm (a) results.tsv rows match what actually printed in the terminal,
   and (b) each iteration really only changed one thing — those are the two
   places this kind of loop tends to quietly drift.
