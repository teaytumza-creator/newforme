# Handoff brief

Paste this into the other session. It is written to be read by an agent that has
no context beyond this file.

---

## Your task

A repository named `invariance` exists at
`https://github.com/teaytumza-creator/invariance`. It is empty or nearly so.
Your job is to populate it with the project described below, then make its CI
pass.

The complete, tested source is already on GitHub in a public repository. **Read
it from there; do not reconstruct it from prose.** Everything in this brief is
context that helps you avoid undoing hard-won decisions, not a specification you
should implement from scratch.

## Where the source is

```bash
git clone -b arena/aecef31c-newforme \
  https://github.com/teaytumza-creator/newforme.git /tmp/source
cd /tmp/source
```

Public repository. No token needed to read.

**If `raw.githubusercontent.com` is blocked** (some sandboxes deny it), use one
of these instead of asking the user to paste files:

| Blocked | Working alternative |
| --- | --- |
| `raw.githubusercontent.com/...` | `github.com/.../blob/...` — same content, rendered |
| `git clone` over https | `curl -L https://codeload.github.com/teaytumza-creator/newforme/tar.gz/refs/heads/arena/aecef31c-newforme \| tar -xz` |
| — | `gh api repos/teaytumza-creator/newforme/contents/export/HANDOFF.md --jq .content \| base64 -d` |

Check with `curl -o /dev/null -w "%{http_code}" <url>` before reporting a fetch
failure to the user. A 000 means the host is blocked, not that the file is
missing.

Then move it into your target repository:

```bash
git branch -M main
git remote set-url origin https://github.com/teaytumza-creator/invariance.git
git push -u origin main
```

That is the mechanical part. **If that is all you do, the task is complete.**

## Read these three files before touching anything

| File | Why |
| --- | --- |
| `AGENTS.md` | The rules of the house: what must not be re-introduced, and the traps in the tooling |
| `docs/decisions.md` | Six decisions with their uncomfortable consequences. Explains why the repository is *smaller* than the drafts it came from |
| `skills/invariance/SKILL.md` | The product. 255 lines, 22 numbered rules |

## What this project is

A portable **Agent Skill** for reasoning that survives scrutiny, plus tooling
that holds the repository to the skill's own standard.

The skill says: never claim a verification that did not happen. The repository
therefore may not claim verification it cannot run. That is why the tooling
exists, and why some obvious additions are deliberately absent.

## Verify before you claim success

```bash
python -m pip install -r requirements-dev.txt
python -m tools.check_spec skills          # expect: OK    1 skill(s)
python -m tools.check_repo .               # expect: OK    9 local link(s)
python -m tools.traceability skills/invariance evals/cases.yaml
                                           # expect: OK    22 rule(s) covered by 17 case(s)
python -m tools.routing evals/routing.yaml skills
pytest -q                                  # expect: 111 passed
ruff check tools tests                     # expect: All checks passed!
```

If any of these fail after you have pushed, the problem is in your copy, not in
the source. Diff against `/tmp/source` before editing anything.

## The four things that will look like improvements and are not

1. **Adding `skill.yaml` / `nodes.yaml` / `tests.yaml`.** The original design had
   them. They measured 110% of the size of the skill content and no runtime reads
   them. See ADR 0001.
2. **Adding a tier-3 automated scorer that reports a percentage.** It measures
   the grader. The cases are specifications until a run records runtime, model
   version, skill commit, input, output, and evaluator. See ADR 0004.
3. **Fitting a threshold in `tools/routing.py` until accuracy looks good.** The
   tool deliberately refuses to report trigger precision when only one skill
   exists, because the number is not measurable. See ADR 0003.
4. **Rewriting `SKILL.md` to be more thorough.** It is 255 lines on purpose.
   Every added sentence is a token paid on every activation. Detail belongs in
   `references/`.

If you believe one of these is wrong, write the argument into `docs/decisions.md`
as a new ADR and leave the code alone until someone agrees.

## After the push

These are GitHub settings, not files. Do them in the web UI:

1. Description: `A portable agent skill for evidence-grounded reasoning, with rule coverage enforced in CI.`
2. Topics: `agent-skills`, `llm`, `prompt-engineering`, `ai-agents`, `reasoning`, `epistemics`
3. Settings → Rules → require a pull request and the `validate` check on `main`
4. Settings → Security → enable private vulnerability reporting
5. Check the badge on `README.md` line 6 resolves after the first CI run

## If something breaks

Report the exact command, its full output, and the commit you are on. Do not
describe the failure — paste it. The repository's own standard applies to your
report: a claim without evidence is not a report.
