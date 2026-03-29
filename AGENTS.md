# AI Agents for This Repo

This repo is set up for a one-window workflow.

You normally talk only to Codex. Codex acts as the manager:
- plans the work
- chooses which agent should handle each part
- sends implementation work to `dev-agent`
- sends completed implementation to `qa-agent`
- sends QA findings back to `dev-agent` if fixes are needed
- gives you the final summary

You do not need to open multiple CLI windows for normal use.

## Default Workflow

The normal path for code changes is:

`Codex -> dev-agent -> qa-agent -> dev-agent (if needed) -> Codex`

Rules:
- Any substantive implementation is incomplete until QA reviews it.
- If QA finds bugs, quality issues, regression risk, or missing verification, the work goes back to development.
- Research-only tasks do not need QA unless they turn into code changes.
- Documentation-only edits can skip QA unless they change workflow-critical instructions.

## Agent Roles

### Codex
- The manager and your main interface.
- Best for planning, delegation, integrating results, and explaining what happened.

### dev-agent
- Implements code and model changes.
- Main target should usually be `parameter-golf/train_gpt_sota.py`.
- Should return:
  - what changed
  - what was tested
  - any known risks or shortcuts

### qa-agent
- Reviews completed implementation.
- Checks code quality, correctness, regression risk, and challenge constraints.
- If quality is not good enough, it should send concrete findings back for another pass.

### research-agent
- Compares prior runs in `parameter-golf/records/`.
- Extracts patterns, tradeoffs, and experiment ideas.
- Useful before changing the model.

### runtime-agent
- Adapts the workflow to your local machine.
- This repo is currently documented as CUDA-focused for your Windows desktop with an NVIDIA `2060 Super`.
- Useful for smoke-test settings, smaller local runs, and runtime troubleshooting.

### submission-agent
- Prepares and reviews submission-ready artifacts.
- Checks record-folder structure, `README.md`, `submission.json`, logs, and artifact-size reasoning.

## How to Use This Well

Give Codex:
- the goal
- the constraints
- the file or subsystem to focus on
- what "done" means

Good examples:

`Compare the top 5 record runs and suggest one idea worth testing on train_gpt_sota.py.`

`Implement a smaller local config for my 2060 Super and run a smoke test.`

`Make a change to train_gpt_sota.py, then have QA review it before you report back.`

`Prepare this run for submission and tell me what is missing.`

## When to Use Which Agent

Use Codex directly when:
- you want one person coordinating the whole task
- you are not sure which agent to use
- you want planning plus implementation plus QA in one flow

Use research-agent when:
- you want ideas before code changes
- you want records compared or summarized

Use runtime-agent when:
- a command crashes locally
- VRAM is too small
- you need smaller batch sizes, shorter sequence length, or smoke-test settings

Use submission-agent when:
- you are preparing a `records/` folder
- you want a pre-PR checklist

## Skills vs Repo Agents

There are two separate concepts:

- Session skills: extra capabilities Codex can use when relevant.
- Repo agents: workflow roles documented in this repo.

Current repo agents are the local collaboration pattern for this project. You can still ask Codex to use available session skills when needed.

## Notes for This Repo

- Main implementation work should target `parameter-golf/train_gpt_sota.py` unless there is a clear reason to use another file.
- Apple/MLX training flow has been removed from the current workspace and is out of scope unless you explicitly ask to restore it.
- Always preserve the challenge constraints:
  - 16 MB total artifact limit
  - reproducible training and evaluation behavior
  - no rule-breaking data or network shortcuts
