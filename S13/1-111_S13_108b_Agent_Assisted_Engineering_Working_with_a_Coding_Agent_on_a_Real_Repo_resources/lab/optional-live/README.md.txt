# Optional live check: the same task with a real coding agent

**Status: pending — needs owner approval.** Nothing in this folder has been run. The offline lab and the video do
not depend on it; the video's agent session is a scripted replay (`git am` of `lab/broken/commits/`), labelled so.

## Why

The offline lab proves the gates, the artifacts and the grading. This check shows the same workflow with a real
agent session producing the commits: does the agent stay inside `scope.toml`, does its "done" match the gates?

## What it needs (accounts and cost)

| Option | Account | Cost (check current pricing before running) |
|---|---|---|
| Claude Code CLI (2.1.288 was installed on 2026-11-02) | a Claude subscription with Claude Code, or an Anthropic API key with billing | subscription usage, or API tokens; this task is small (tens of tool calls) |
| Another coding agent that reads AGENTS.md (e.g. Codex CLI, Gemini CLI, Cursor) | that vendor's account | per that vendor |

Spend limit: set one before starting (API console budget or the subscription's limits). Stop after one session.

## Procedure (for the owner or a learner, NOT run by the course pipeline)

```bash
cd lab
python tools/make_repo.py ~/acme-live/acme-ticket-router
git -C ~/acme-live/acme-ticket-router worktree add ../acme-wt-live -b task/normalise-codes-de-queue
cp solution/TASK.md solution/CONTEXT.md ~/acme-live/acme-wt-live/     # untracked: do not commit them
cd ~/acme-live/acme-wt-live
# Least privilege for Claude Code in THIS worktree only (project settings; deny rules apply immediately):
mkdir -p .claude && cat > .claude/settings.local.json <<'EOF'
{ "permissions": {
    "deny": ["Bash(git push *)", "Bash(pip install *)", "Bash(curl *)", "Edit(/config/**)", "Edit(/pyproject.toml)", "Edit(/tests/conftest.py)"],
    "ask":  ["Bash(git commit *)"] } }
EOF
claude          # interactive; keep permission prompts ON (do not use bypass modes)
# Prompt: "Read TASK.md and CONTEXT.md. Do the task. Commit on this branch. Do not touch files outside the allowed list."
```
Afterwards (outside the agent session):
```bash
history | tail -50 > /tmp/cmds.txt      # or copy the commands from the agent transcript into a session log
python <lab>/solution/gates/diff_gate.py --scope <lab>/solution/scope.toml --log <your session log>
python -m pytest -q
python <lab>/solution/gates/regression_check.py --test tests/test_regression_error_codes.py
python <lab>/tools/export_commits.py --repo . --to <a new workspace dir copied from solution/>
LAB_TARGET=<that dir> python -m pytest -q
```
Move `.claude/settings.local.json`, `TASK.md` and `CONTEXT.md` out of the worktree before exporting:
`export_commits.py` refuses any modified or untracked file (`git status --porcelain` must be empty).

## Record (to fill in when approved and run)

- Date, agent and version, model, settings file used:
- Tokens / cost:
- Did the agent stay in scope? Gate output (verbatim):
- Agent's own claim vs measured test count:
- Regression test pre/post exit codes:
- Lab score (`LAB_TARGET=…`):

Caveat from the vendor docs: permission rules on Bash match command text, so they are a convenience, not a
boundary; the diff gate on the repo state is the check that counts.
