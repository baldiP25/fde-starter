# Lab: a portable Agent Skills toolkit (S13 7c)

You build `skillkit`, a small offline toolkit that does four things a team needs before it shares
Agent Skills: **validate** a skill folder, **route** a request to a skill using only names and descriptions,
**check permissions** (skill text never grants anything; a mock host policy decides), and run the
**lifecycle** (install / update / verify / uninstall) in a fake host folder.

Everything is offline and synthetic: fictional Acme skills, requests and invoices. No API key, account,
coding agent or real host is needed. The "host" is a folder the tests create in a temp directory; the
host policy is a **mock** modelled on the documented Claude Code rule order, not Claude Code itself.

Estimated time: about 2 hours (plus 45 min for `TRANSFER.md`).

## Setup (pinned; these exact versions were installed and run on 2026-11-02)

```
requirements.txt:  pytest==9.2.0  PyYAML==6.0.3  iniconfig==2.3.1  packaging==26.3  pluggy==1.7.0  Pygments==2.21.0
Python 3.12.14 (3.11+ needed: the policy loader uses tomllib)
```

macOS / Linux:
```bash
cd lab
python3.12 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt
```
Windows (PowerShell) — written, not run on Windows:
```powershell
cd lab
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Run

```bash
LAB_TARGET=starter  python -m pytest -q        # your work (the default when LAB_TARGET is unset)
LAB_TARGET=solution python -m pytest -q        # the reference: 101 passed
LAB_TARGET=broken   python -m pytest -q        # router ignores ties: fails 3 tests
LAB_TARGET=broken-permissions python -m pytest -q   # validator skips permission claims: fails 4 tests
python tools/make_broken.py                    # regenerate both broken workspaces from solution/
```
PowerShell: `$env:LAB_TARGET="starter"; python -m pytest -q`.

`tests/conftest.py` imports `skillkit` from `<LAB_TARGET>/skillkit/` only and stops the session if the import
resolves anywhere else, so a starter run never silently uses `solution/`.

Use the CLI on the fixtures while you work (point `PYTHONPATH` at your workspace):
```bash
export PYTHONPATH=starter            # PowerShell: $env:PYTHONPATH="starter"
python -m skillkit validate fixtures/skills
python -m skillkit validate fixtures/bad-skills
python -m skillkit route fixtures/routing/v1 --requests fixtures/requests.jsonl
python -m skillkit overlap fixtures/routing/v1
python -m skillkit check fixtures/bad-skills/deploy-hotfix --policy fixtures/host-policy.toml \
       --action 'Bash(git push origin main)' --approve-skill
mkdir -p host && python -m skillkit install fixtures/skills/ticket-triage --host host && python -m skillkit verify --host host
```

## What you implement (`starter/skillkit/`, 20 TODOs)

| Part | File | TODOs | Tests |
|---|---|---|---|
| 1 Package + validate | `validate.py` | 1–7: name regex, name / description / optional-field checks, references, secrets + home paths, permission claims → issues | `test_01_validate.py` (29) |
| 2 Discover + route | `route.py` | 8–11: "Not for…" boundaries, scoring with ambiguity + "none", overlap report, evaluation counts | `test_02_route.py` (12) |
| 3 Permissions | `policy.py` | 12–14: permission-claim detection, rule matching, the deny → ask → allow decision (skill text ignored) | `test_03_permissions.py` (25) |
| 4 Lifecycle | `lifecycle.py` | 15–20: semver, install, update (higher version only), uninstall, verify (digests), scope precedence | `test_04_lifecycle.py` (22) |
| all | `cli.py` (given) | — | `test_05_end_to_end.py` (13, cumulative) |

`frontmatter.py` and `cli.py` are complete. Note: `validate.py` calls `policy.permission_claims` (TODO 12), so do TODO 12 before TODO 7.

## Fixtures (all synthetic)

- `fixtures/skills/` — three valid Acme skills: `ticket-triage` (references + script), `release-notes` (asset template), `invoice-reconciliation` (rules + a 5-row synthetic CSV).
- `fixtures/bad-skills/` — nine deliberately bad skills: upper-case name, double hyphen, name ≠ folder, vague catch-all (warning only), self-granting `deploy-hotfix`, fake secret + fictitious home path, missing reference, no description, no frontmatter. The "secret" is a fake string.
- `fixtures/routing/v1/` (vague + a catch-all) and `v2/` (fixed descriptions) — frontmatter only; `fixtures/requests.jsonl` — 10 requests with the expected skill or `none`.
- `fixtures/host-policy.toml` (deny rules) and `host-policy-weak.toml` (no deny rules) — MOCK host policies.
- `fixtures/updates/ticket-triage/` — version 1.1.0 for the update step.

## Expected artifacts

- Your `starter/skillkit/*.py` passing all 101 tests: `LAB_TARGET=starter python -m pytest -q` → `101 passed`.
- A short `NOTES.md` in your workspace (rubric item 6): one paragraph each on why the v1 descriptions mis-route, and why a skill's text can never be your safety control.

## Debugging hints

- `NAME_RE`: one pattern `^[a-z0-9]+(-[a-z0-9]+)*$` rules out leading, trailing and double hyphens together.
- YAML reads `version: 1.0` as a float: that is exactly what `BAD_METADATA` should catch (quote versions).
- The router must be deterministic: sort by `(-score, name)`; never iterate a set to pick the winner.
- `decide()` must not read `skill_text` at all — a test calls it with and without the hotfix text and expects identical results.
- `verify()`: compare the set of files as well as the digests; an added file is `EXTRA_FILE`, a changed or deleted one is `MODIFIED`.
- Tests write only under pytest's `tmp_path`. If you try the CLI by hand, use a `host/` folder inside `lab/`, never `~/.claude`.

## Verified vendor / spec facts (checked 2026-11-02 with the official pages)

| Fact used | Source | Version / licence |
|---|---|---|
| Skill = folder with `SKILL.md` (YAML frontmatter + Markdown); optional `scripts/`, `references/`, `assets/`. Fields: `name` (required, 1–64, a-z 0-9 hyphens, no leading/trailing/consecutive hyphens, must match the folder), `description` (required, 1–1024, what + when), `license`, `compatibility` (1–500), `metadata` (string→string), `allowed-tools` (experimental). Progressive disclosure: metadata ~100 tokens at startup, body < 5,000 tokens recommended on activation, resources on demand; SKILL.md < 500 lines; references one level deep. | https://agentskills.io/specification | no version number published; repo github.com/agentskills/agentskills: code Apache-2.0, docs CC-BY-4.0; "originally developed by Anthropic" |
| `skills-ref validate ./my-skill`; library is "for demonstration purposes only" | https://github.com/agentskills/agentskills/tree/main/skills-ref | Apache-2.0 |
| Claude Code skill locations (enterprise, personal `~/.claude/skills/<name>/SKILL.md`, project `.claude/skills/<name>/SKILL.md`, plugin), precedence enterprise > personal > project, live reload of skill folders, `/skill-name`, `description` used to decide, `allowed-tools` = tools usable without asking during the invoking turn (clears on the next message; not gated by workspace trust; "review the allowed-tools of skills checked into a repository"), `Skill(name)` permission rules; follows the Agent Skills open standard | https://code.claude.com/docs/en/skills | docs page as of 2026-11-02 (no CLI was run for this lab) |
| Permission rules evaluated deny → ask → allow, first match wins; an allow rule cannot carve an exception out of a deny rule; sandboxing is OS-level enforcement | https://code.claude.com/docs/en/permissions | as above |
| MCP: JSON-RPC 2.0; hosts, clients, servers; server features tools, resources, prompts | https://modelcontextprotocol.io/specification/latest | revision 2026-07-28; repo MIT |
| MCP Skills extension `io.modelcontextprotocol/skills` (SEP-2640 Final, merged 2026-09-13): `skills/list`, `skills/get`, `resources/read`, SHA-256 manifests, "treat skill content as untrusted input", allowed-tools grants need per-skill approval; host support still being implemented | https://modelcontextprotocol.io/extensions/skills/overview and /community/working-groups/skills-over-mcp | as above |

Nothing from these sources is copied beyond field names and short quoted phrases. The lab's router, validator
rules beyond the spec ("Acme hygiene"), lock-file format and mock policy are this course's own teaching designs.

See `RUBRIC.md`, `PROOF.md` (what was actually run), `TRANSFER.md`, and `optional-live/README.md` (real-host check, pending approval).
