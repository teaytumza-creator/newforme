# invariance

A portable **Agent Skill** for reasoning that survives scrutiny — and a
repository that applies the same standard to itself.

[![validate](https://github.com/teaytumza-creator/invariance/actions/workflows/ci.yml/badge.svg)](https://github.com/teaytumza-creator/invariance/actions/workflows/ci.yml)
**License MIT** · **Status experimental · v0.1.0**

---

## Why this exists

Most agent instructions tell a model to "think carefully" or "be rigorous".
Neither is checkable, so neither changes behaviour. This skill replaces the
adjectives with a procedure that leaves evidence behind:

1. **State the outcome and how it will be recognised.** A goal you cannot check
   is a mood.
2. **Separate constraints from evidence from assumptions**, in writing.
3. **Write competing hypotheses, including a null.** One hypothesis is a
   preference wearing a lab coat.
4. **Filter on hard constraints before ranking anything.** Infeasible is not
   "low scoring".
5. **Restate the conclusion in a form that changes only its packaging.** If the
   core claim moves, it was never anchored.
6. **Report what was actually checked** — with a status drawn from a fixed
   vocabulary, and never a test that did not run.

Step 5 is what the skill is named for. An answer that shifts when only its
wording shifts was never about the world.

## What makes this repository unusual

The skill forbids claiming verification that did not happen. So the repository
is not allowed to do it either:

- **Every rule has an ID and at least one test case.** `tools/traceability.py`
  fails the build if a rule in `SKILL.md` is never exercised by `evals/cases.yaml`,
  or if a case claims a rule that does not exist. A rule with no case is a claim
  without evidence — exactly what the skill refuses to accept from a model.
- **The benchmark refuses to report numbers it cannot support.** Routing is
  measured under one skill, where trigger *precision* is mathematically
  unmeasurable. The tool reports ranking only and says why, instead of fitting a
  threshold until the number looks good.
- **Known limits are in the report, not in a footnote.** Bag-of-words cannot see
  negation, so the tool strips the exclusion clause and states that exclusions
  are therefore unverified. The routing benchmark is lexical only — it catches a
  description missing the right words, not a description that means the wrong
  thing.

That last point is the whole design. A benchmark with a hidden limitation is
worse than no benchmark, because it manufactures confidence.

## Install

Copy the folder into the skills directory your runtime reads:

```bash
# into a personal skills directory
git clone https://github.com/teaytumza-creator/invariance /tmp/invariance
cp -R /tmp/invariance/skills/invariance ~/.claude/skills/

# or into a project
mkdir -p .claude/skills
git clone --depth 1 https://github.com/teaytumza-creator/invariance .claude/skills/invariance \
  && rm -rf .claude/skills/invariance/.git
```

`SKILL.md` is the portable entry point and conforms to the
[Agent Skills specification](https://agentskills.io/specification). The optional
`references/` files are loaded on demand — the skill works without them, it just
loses the detail.

| Runtime | Where |
| --- | --- |
| Claude Code | `~/.claude/skills/` or a project `.claude/skills/` |
| Codex / other CLIs | see that runtime's skill documentation |
| Any host | anything that loads a `SKILL.md` folder |

Pin to a tag or commit when the result matters. `main` is a moving target.

## What it can and cannot do

| Claim | True? |
| --- | --- |
| Shapes what an agent checks and reports | **Yes** |
| Makes an agent's reasoning more honest about evidence | **Yes, and measurable** |
| Changes model weights, attention, or token probabilities | No |
| Runs Monte Carlo tree search, GPP, or graph inference | No |
| Enforces permissions or creates persistent memory | No |

A skill is an instruction package. Everything in that second group needs a real
implementation with state, actions, transitions, an evaluator, and a budget —
and evidence that it ran. Manual bounded comparison is the honest name for what
an agent does without them.

## Verify it yourself

```bash
python -m pip install -r requirements-dev.txt

python -m tools.check_spec skills          # conforms to the Agent Skills spec
python -m tools.check_repo .               # every link resolves, every YAML parses
python -m tools.traceability skills/invariance evals/cases.yaml reports/coverage.md
python -m tools.routing evals/routing.yaml skills reports/routing.md
pytest -q                                  # 135 tests
ruff check tools tests
```

## The three tiers, and what each one proves

| Tier | Measures | Runs | Cost | Proves |
| --- | --- | --- | --- | --- |
| 1 — Structural | spec conformance, links, YAML, rule coverage | every PR | free | The package is well-formed and every rule is exercised |
| 2 — Routing | does the description carry the right vocabulary | every PR | free | The front door is not obviously stuck |
| 3 — Behavioural | does an agent actually follow the rules | on demand | tokens | The skill works — **only if you record the run** |

**Tier 3 is not automated, and this repository does not pretend otherwise.** Tier
1 and 2 are proven here in CI on every pull request; tier 3 is not. That
asymmetry is the honest state of the project, not an oversight.
`evals/cases.yaml` holds 17 cases with expected and prohibited behaviour. Running
them needs a real runtime and a judgement. A tier-3 result is only reportable
with the runtime, model version, skill commit, input, output, and evaluator
recorded. No receipt, no number.

## Layout

```text
.
├── skills/invariance/
│   ├── SKILL.md              # entry point, 255 lines, 22 numbered rules
│   └── references/           # loaded on demand, never required
│       ├── evidence.md       # claim classes, confidence, pushback protocol
│       ├── invariance.md     # the paraphrase test and its limits
│       ├── search.md         # pruning, novelty slot, stop conditions
│       ├── mapping.md        # relation transfer, not resemblance
│       └── promotion.md      # one run is not a rule
├── evals/
│   ├── cases.yaml            # 17 behavioural cases, each claiming rules
│   └── routing.yaml          # 30 routing prompts
├── tools/                    # the four checks above
├── tests/                    # 135 tests, including this repo's own failures
└── reports/                  # generated coverage and routing reports
```

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md). The short version: a change to a rule
needs a case that would fail without it. Changes that weaken a hard constraint
are not accepted regardless of how convenient they are.

Security reports go to [`SECURITY.md`](SECURITY.md), not a public issue.

## License

MIT — see [`LICENSE`](LICENSE).
