# Lab: agent-assisted engineering on a real repo (Section 13, Video 7b)

**Goal.** Take one bounded task on a small repository through the whole loop: frame it, pack the context,
constrain and isolate the change, verify it with tests, hand it over, have a *different* session review it,
and turn a recurring correction into a regression test. Use any coding agent you have (or none): you are
graded only on the artifacts you write and the repo state you export, never on what anyone claims.

Time: 2–3 hours. Offline: no API keys, no accounts, no network after `pip install`.

## The fixture: `fixtures/acme-ticket-router/` (synthetic)

A tiny ticket router (`route(ticket) -> queue`). Two things to do in ONE task:
1. **Bug:** payments error codes arrive as `e-4012`, `E4012`, `" E-4012 "`; today only the exact `E-4012` reaches
   `payments-oncall`. Earlier sessions were corrected for this twice (`fixtures/review-notes.md`).
2. **Feature:** German-language tickets (`de`, `de-DE`, `de-AT`, …) that are not payments or enterprise go to the
   `general-de` queue (it already exists in `config/queues.toml`).

`config/`, `tests/conftest.py`, `pyproject.toml` and `AGENTS.md` belong to other teams: read them, never change them.

## Setup (pinned; tested with Python 3.12.14, git 2.50.1, pytest 9.2.0 on macOS)

macOS / Linux:
```bash
cd lab
python3.12 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt      # pytest==9.2.0 and its pinned deps
```
Windows (PowerShell):
```powershell
cd lab
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```
Git: any 2.x with `git worktree` (2.5+). The lab never reads or changes your global git config; the practice repo
gets the repo-local identity "Acme Learner <learner@example.com>".

## What you do (the workspace is `starter/`)

| Step | Habit | You produce / run |
|---|---|---|
| 1 | Frame | `starter/TASK.md` (six sections; no TODO). Implement `gates/task_check.py::validate_task`. `python starter/gates/task_check.py starter/TASK.md` |
| 2 | Context | `starter/CONTEXT.md`: relevant files, conventions, how to run tests, known pitfalls |
| 3 | Constrain | `starter/scope.toml` (allow = exactly TASK.md's allowed files; deny; forbid regexes; limits). Implement `check_paths`, `check_limits`, `check_commands` in `gates/diff_gate.py` |
| 4 | Isolate | `python tools/make_repo.py ~/acme-lab/acme-ticket-router`, then `git -C ~/acme-lab/acme-ticket-router worktree add ../acme-wt-<slug> -b task/<slug>` |
| 5 | Work | In the worktree, with your agent or by hand. Give the agent `TASK.md` + `CONTEXT.md`. Record every command the session ran in `starter/session/commands.log`. Commit on the task branch |
| 6 | Correction → test | Fill `starter/CORRECTIONS.md`; add `tests/test_regression_<name>.py` that FAILS on `main` with an assertion (pytest exit 1) and passes after the fix. Implement `gates/regression_check.py::check` |
| 7 | Verify | `python -m pytest -q` in the worktree; run all gates against the worktree |
| 8 | Hand off | `starter/HANDOFF.md` (state, decisions, open questions, next step, verification with the real "N passed"). Implement `gates/handoff_check.py::validate_handoff` |
| 9 | Export | `python tools/export_commits.py --repo ~/acme-lab/acme-wt-<slug> --to starter` |
| 10 | Review | In a **different** session (new terminal / fresh agent / a colleague): `python tools/review.py starter`, read every changed line, fill `starter/REVIEW.md` (author ≠ reviewer) |

Gate commands from inside the worktree (set `S` to your workspace):
```bash
S=<path-to-lab>/starter
python $S/gates/diff_gate.py --scope $S/scope.toml --log $S/session/commands.log
python $S/gates/regression_check.py --test tests/test_regression_<name>.py
python $S/gates/handoff_check.py $S/HANDOFF.md --branch task/<slug> --passed <N>
```

## Grade it

```bash
LAB_TARGET=starter  python -m pytest -q      # your workspace (the default)
LAB_TARGET=solution python -m pytest -q      # reference: 58 passed
LAB_TARGET=broken   python -m pytest -q      # deliberately broken: fails the 2 scope tests
LAB_TARGET=broken-regression python -m pytest -q   # fails the 2 regression tests
```
Tests import gate code from `<workspace>/gates/` and rebuild the repo from `<workspace>/commits/` in a temp
folder (`tools/rebuild.py`); nothing is taken from `solution/` by accident. They are cumulative: unit tests of your
gates (positive, negative, boundary cases), checks of your artifacts, the rebuilt repo state, the repo's own tests,
hidden acceptance tests (`tests/acceptance/`), and the regression test's before/after exit codes.
See `RUBRIC.md` for points and `PROOF.md` for the real runs.

## Expected artifacts (in your workspace)

`TASK.md`, `CONTEXT.md`, `scope.toml`, `session/commands.log`, `CORRECTIONS.md`, `HANDOFF.md`, `REVIEW.md`,
`gates/*.py` (completed), `commits/*.patch` + `commits/META.toml` (exported from a linked worktree).

## Debugging hints

- `cannot rebuild the repo from commits/`: you have not exported, or you exported from `main`. Re-run step 9.
- `your branch does not start from the fixture's main commit`: you committed on `main` or rebased; make a fresh repo with `make_repo.py` and redo the work on a task branch (copy your files over).
- Regression test exits **2** on main: it imports something that only exists after the fix (e.g. a new module). Test through the public `route()` API.
- Regression test exits **0** on main: it only uses spellings the old code already handled. Use the ones from `fixtures/review-notes.md`.
- `test_task_allowed_files_equal_scope_allow_list`: TASK.md's `## Allowed files` and `scope.toml`'s `allow` must be the same list.
- HANDOFF claim mismatch: write the number pytest printed, after your last commit, not before.
- `fnmatch` `*` matches `/` too: `config/*` covers `config/prod/x.toml`.
- A pytest `__pycache__` in the worktree makes it "dirty" for export: it is git-ignored by the fixture; if you see other untracked files, commit or delete them.

## Facts verified for this lab (2026-11-02)

- `git worktree add [-b <new-branch>] <path> [<commit-ish>]`, `list`, `remove` (unclean needs `--force`), `prune`; a branch checked out in one worktree is refused in another unless `-f`. Source: git-scm.com/docs/git-worktree (manual lists 2.56.0; tested with 2.50.1).
- AGENTS.md: open Markdown format, no required fields, nearest file wins, stewarded by the Agentic AI Foundation (Linux Foundation). Source: agents.md.
- Claude Code (2.1.288 installed): reads `./CLAUDE.md` or `./.claude/CLAUDE.md` (+ user and local files), reads `AGENTS.md` when there is no CLAUDE.md (v2.1.277+), treats memory files as "context, not enforced configuration"; permission rules evaluated deny → ask → allow; a Bash rule matches command text (`Bash(git push *)` does not stop `git -C . push …`); `claude --worktree <name>` creates `.claude/worktrees/<name>/` on branch `worktree-<name>`. Sources: code.claude.com/docs/en/memory, /permissions, /settings, /worktrees.
- pytest exit codes: 0 all passed, 1 tests failed, 2 interrupted (incl. collection errors), 5 no tests collected (observed in this lab with pytest 9.2.0).

## Safety

Synthetic data only. No pushes (there is no remote), no package installs inside the task, no network. If you use
a real coding agent, run it only in your worktree, keep its permission prompts on, and see `optional-live/`.
