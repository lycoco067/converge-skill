# converge

**Eval-driven convergence loop for AI-generated designs — judge-gated.**
A drop-in [Claude Code](https://claude.com/claude-code) skill.

You define an *exam* (a **goldenset**: a golden example + pass criteria). The
orchestrator then auto-loops `generate → score → judge → debug&upgrade` until the
exam passes or a stop line trips. **Filling the goldenset is the only manual
step** — you don't babysit the loop, pick fixes, or decide when to stop.

It's the superset of a plain "reproduce the reference" check: on top of the
deterministic gate it adds a **Tier-2 vision judge** that catches layout/fidelity
bugs grep is blind to — text over photos, an empty lower canvas, ghost
decoration, off-center labels, design drift from the golden example.

---

## Install

This is a drop-in skill — copy it into a project's `.claude/` (or `~/.claude/`):

```bash
cp -r .claude/skills/converge        <your-project>/.claude/skills/
cp    .claude/agents/vision-judge.md <your-project>/.claude/agents/
cp -r team_setup/converge            <your-project>/team_setup/
```

Then, in Claude Code:

```
/converge team_setup/converge/goldenset_<slug>.md
```

---

## How to run (3 steps)

```
1. Copy the template and fill it for your target:
     cp team_setup/converge/goldenset_template.md \
        team_setup/converge/goldenset_<slug>.md

2. Hand the path to the skill:
     /converge team_setup/converge/goldenset_<slug>.md

3. Walk away. The loop generates one candidate, runs Tier-1 (free grep) then
   Tier-2 (vision judge), and on failure root-causes and edits ONLY the
   generation side (prompts / styleset / copy), then retries — until your
   success line is met or a stop condition halts it. It reports the final
   verdict + score table + PNG paths.
```

If you pass only a slug instead of a filled path, the skill scaffolds the
template and asks once for `objective + budget + gen path`, then proceeds.

---

## Configurable bounds (all live in the goldenset)

### Success scenario — when the loop stops as ✅ (you pick the objective)
- **debug** (repair, *binary*): named `target_failures` must reach 0.
  Pass = those failures all absent from the judge **AND** the Tier-1 gate PASS.
  → Stops the instant it clears; does not keep polishing.
- **upgrade** (raise-bar, *continuous*): lift toward the golden example.
  Pass = `judge.score ≥ target_threshold` **AND** Tier-1 PASS.
  → Keeps iterating to maximize the score up to budget.

### Stop conditions — when the loop halts (never burns tokens forever)
- ✅ success line met (above)
- ⏹ `budget N` cycles reached → reports best attempt + remaining failures
- ⏹ **no-progress** — the same failure set repeats twice
- ⏹ **2-cycle cap** — 2 self-fixes on one root cause fail → escalate
- ⏹ the only possible fix is a **frozen file** → escalate (the design genuinely
  can't hit the bar; weakening the exam is forbidden)

---

## Host-app dependencies (NOT included — bring your own)

The **skill** is the portable part (the loop, the vision judge, the integrity
lock, the goldenset spec). The **generation** and **Tier-1 scoring** are
project-side. This skill was built for a Rails carousel pipeline
([CarouselMaker / MakeCarousel](https://github.com/lycoco067/MakeCarousel)) and
expects the host app to provide:

| Piece | Role | To adapt |
|-------|------|----------|
| `script/e2e/score.rb` | Tier-1 deterministic scorer (D1..D5) | swap for your own grep/diff gate |
| `script/e2e/faithful_flow.py` | faithful "real user journey" generator | only needed for the `faithful` gen path |
| `db/example_carousels/<slug>/` (+ `thumbnail.png`) | golden examples | your reference answers |
| `template_pool/all_stylesets/*.md` | stylesets | the `cheap` gen-path source |
| `MakerV4` renderer | styleset → slide HTML | your renderer |

To port to another app: replace the **Tier-1 scorer** + the **generation step**.
The loop, the vision judge, and the integrity lock stay the same.

---

## Integrity lock (the whole point of "eval-driven")

The goldenset, the Tier-1 scorer, the judge + its threshold, and the golden
example are **FROZEN** — the loop edits only prompts / styleset / assets / copy,
never the exam. Weakening the exam to pass is forbidden. If the only way to pass
is to touch a frozen file, the loop **stops and reports** — the design genuinely
can't hit the bar. Risk areas (payments, LLM-client core, DB migrations) are
no-auto-fix → escalate.

---

## What's in this repo

| Path | Role |
|------|------|
| `.claude/skills/converge/SKILL.md` | orchestrator loop + integrity lock |
| `.claude/agents/vision-judge.md` | Tier-2 vision judge → strict JSON `{pass,score,failures}` |
| `team_setup/converge/goldenset_template.md` | the exam spec — copy + fill per target |
| `team_setup/converge/goldenset_krafton-mono.md` | a filled example (upgrade objective) |
| `team_setup/converge/rules/rule_v*.md` | rule iterations |

---

*Extracted from the CarouselMaker project as a standalone, portable skill.*
