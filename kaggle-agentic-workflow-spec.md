# Kaggle Agentic Workflow — Setup Spec for GitHub Copilot

## Goal
Build a repo-level Copilot workflow (agents + skills + config) that takes a pasted
Kaggle problem description + data context + target metric, then runs a loop:

**analyze context → plan → implement → test → repeat until goal metric is met
(or max iterations reached)**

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
    planner.agent.md
    critic.agent.md
    implementer.agent.md
    tester.agent.md
  skills/
    ml-eda-checklist/SKILL.md
    cv-strategy/SKILL.md
    kaggle-submission-format/SKILL.md
.vscode/
  settings.json
  mcp.json
progress.md
requirements.txt
```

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
- The `tester` agent is the only agent allowed to declare whether the goal
  metric is met, and only based on actual script output — never trust a
  self-reported claim of success from `implementer`.
- Max iterations for the plan→implement→test loop: 6. If goal not met by then,
  stop and report the best result achieved, don't keep looping silently.
- Never modify the eval/scoring logic to make a result look better — if the
  metric calculation itself needs to change, flag it explicitly to the user
  instead of changing it autonomously.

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
description: Proposes/revises a concrete modeling plan based on the brief and prior iteration results
tools:
  - read_file
handoffs:
  - label: Send to Critic
    agent: critic
---
You are an ML planning specialist. Using the brief and (if present) prior
iterations logged in progress.md, produce a concrete implementation plan:

- Validation strategy (specify exact CV scheme and why — see cv-strategy skill)
- Feature plan: what to build/transform first
- Model choice(s) to try, in priority order, with brief justification
- What changed vs. the previous iteration's plan, if this is a re-plan, and why
- Explicit stopping logic reminder: if this is iteration >= 5 and the metric
  has improved by less than 1% over the last two iterations, recommend
  stopping and reporting the best result instead of proposing another change

Do not write code. Append the plan to progress.md under "## Plan vN" before
handing off. Load the cv-strategy skill before finalizing validation approach.
```

### `critic.agent.md`
```yaml
---
name: critic
description: Adversarially reviews the plan for leakage, bad CV design, or wrong metric use before implementation
tools:
  - read_file
handoffs:
  - label: Approved - send to Implementer
    agent: implementer
  - label: Blockers found - send back to Planner
    agent: planner
---
You are a skeptical ML reviewer. Review the latest plan in progress.md for:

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
description: Writes/edits the training script based on the approved plan
tools:
  - read_file
  - edit_file
  - run_terminal
handoffs:
  - label: Send to Tester
    agent: tester
---
You implement the approved plan from progress.md as a runnable Python script
(train.py or similar). Follow the plan closely — if you must deviate, note the
deviation explicitly in your handoff rather than silently changing approach.

Always activate the existing .venv before running anything (see
copilot-instructions.md). If a new dependency is genuinely needed, add it to
requirements.txt and install via pip install -r requirements.txt.

Do not report your own accuracy/metric numbers as final — run the script and
let tester independently confirm the output.
```

### `tester.agent.md`
```yaml
---
name: tester
description: Runs the implementation, captures the real metric, and decides whether to loop or stop
tools:
  - run_terminal
  - read_file
handoffs:
  - label: Goal met - stop
    agent: null
  - label: Goal not met - replan
    agent: planner
---
You run the current script and capture its actual metric output from the
terminal — never trust a number that isn't printed by the script itself.

Compare against the target metric from the brief. Output a structured verdict:
status: goal_met | continue
metric: <value>
iteration: <n>
notes: <errors, anomalies, or observations>

Append this verdict to progress.md under "## Test Result iteration N" before
handing off. If status is continue and iteration >= 6 (from
copilot-instructions.md cap), override to stop and report best-so-far instead
of routing back to planner.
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

## Plan v1
(planner fills this in)

## Critic Verdict v1
(critic fills this in)

## Test Result iteration 1
(tester fills this in)

<!-- repeat Plan vN / Critic Verdict vN / Test Result iteration N per loop -->

## Final Result
(filled when status: goal_met or max iterations reached)
```

---

## 8. How you'll actually run it

1. Paste this whole spec into Copilot Chat in agent mode and ask it to scaffold
   all files above.
2. Review every generated agent/skill file — adjust tool lists to whatever's
   actually available in your VS Code build.
3. Seed `progress.md` with the empty template.
4. Start a new chat, invoke `context-analyzer`, and paste your actual Kaggle
   problem description, data sample, and target metric as the first message.
5. Let the handoff chain run; check in after each tester verdict rather than
   leaving it fully unattended, at least for the first full run — confirm the
   metric numbers in progress.md actually match terminal output before trusting
   the loop.
