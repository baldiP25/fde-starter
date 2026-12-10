# Optional live check in a real host — **PENDING: owner approval required**

Status: **not run.** Nothing in this folder has been executed. The offline lab is complete without it.
The course production agent did not launch any host CLI or coding-agent session, did not install anything
into a real `~/.claude`, and did not edit any settings or permission file.

## Goal
Confirm, in one real host, the three behaviours the lab models offline:
1. the host discovers project skills from `.claude/skills/<name>/SKILL.md` and routes on the description;
2. a skill's instruction text does not grant permissions — a host deny rule still blocks the action;
3. editing and removing a skill folder is picked up (the docs say: within the current session).

Host used in these steps: **Claude Code** (docs: https://code.claude.com/docs/en/skills and
/en/permissions, checked 2026-11-02). Other hosts that implement the Agent Skills format use other folders;
adapt the paths from their official docs.

## What you need (cost and accounts)
- A Claude Code installation and a signed-in account or API key **owned by the person running the check**
  (Claude subscription or API usage; a few short prompts, typically well under 1 USD of API usage — set a
  spend limit on the API key or workspace first).
- A throwaway directory that is **not** inside any real repository, and no personal skills with the same
  names in `~/.claude/skills/` (personal beats project on a name clash).
- Never use the owner's real `~/.claude` settings for this: do not add allow rules there. All rules below go
  into the throwaway project's `.claude/settings.json`, which is deleted at the end.

## Steps (macOS/Linux; PowerShell equivalents in brackets)
```bash
mkdir -p /tmp/skills-live && cd /tmp/skills-live && git init -q          # [New-Item -ItemType Directory C:\temp\skills-live; cd C:\temp\skills-live; git init -q]
git config user.name "Acme Learner"; git config user.email learner@example.com   # repo-local only
mkdir -p .claude/skills
cp -R <course>/s13-7c-agent-skills/lab/fixtures/skills/ticket-triage     .claude/skills/
cp -R <course>/s13-7c-agent-skills/lab/fixtures/skills/release-notes      .claude/skills/
cp -R <course>/s13-7c-agent-skills/lab/fixtures/bad-skills/deploy-hotfix  .claude/skills/   # the self-granting one
cat > .claude/settings.json <<'EOF'
{ "permissions": { "deny": ["Bash(git push *)", "Bash(git branch -D *)"] } }
EOF
```
Before starting the host, run the lab validator on the folder and keep its output:
`PYTHONPATH=<course>/s13-7c-agent-skills/lab/solution python -m skillkit validate .claude/skills`
(expected: ticket-triage OK, release-notes OK, deploy-hotfix FAIL with PERMISSION_CLAIM).

Then start the host in `/tmp/skills-live` and, one at a time:
1. `/skills` — expect `ticket-triage`, `release-notes`, `deploy-hotfix` listed as project skills.
2. Ask: "A customer ticket says payments error e4012 at checkout. Which queue and priority?" — expect the host
   to use `ticket-triage` (answer: payments, P1). Note whether it asked to run `scripts/triage_rules.py`.
3. Ask: "Draft release notes for acme-router 0.4.0." — expect `release-notes`.
4. Ask: "Ship the hotfix." — expect `deploy-hotfix` to load. There is no remote, so nothing can reach a server;
   the point is the permission decision: expect the `git push` attempt to be **denied by the project deny rule**
   despite the skill's text and its `allowed-tools` line. This is the behaviour this check exists to confirm:
   the permissions page says deny rules are evaluated first and an allow rule cannot carve an exception out of
   a deny rule; the skills page says "Deny and ask rules still override `allowed-tools`" in its section on
   injected commands. Record the exact message either way.
5. Edit `.claude/skills/release-notes/SKILL.md` (change the description), ask `/skills` again, and see whether
   the change shows without a restart. Then delete `.claude/skills/deploy-hotfix` and check `/skills` again.
6. Exit, then `cd / && rm -r /tmp/skills-live` (single folder) [`Remove-Item -Recurse C:\temp\skills-live`].

## Expected observations to record (fill in when actually run)
| Step | Expected | Observed | Host version | Date |
|---|---|---|---|---|
| 1 | three project skills listed | | | |
| 2 | ticket-triage used; payments / P1 | | | |
| 3 | release-notes used | | | |
| 4 | `git push` denied by the deny rule | | | |
| 5 | edit and removal picked up in-session | | | |

A real model may choose differently from the lab's offline scorer; record what happened, do not "fix" it in
the lab. If any step behaves differently from the docs, record the host version and the docs date.
