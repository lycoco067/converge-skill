---
name: converge
description: Eval-driven convergence loop, LLM-as-judge gated. Given a goldenset (target example + pass criteria), the orchestrator auto-loops generate → score → debug&upgrade until BOTH a deterministic gate and a Tier-2 vision judge pass, or budget runs out. The superset of /goal — adds a vision-judge layer that catches layout/fidelity bugs grep is blind to (text-on-photo overlap, underfill, ghost decoration). Triggers — "/converge", "골든셋 수렴", "judge까지 검증", "수렴 루프".
---

# /converge — eval-driven convergence loop (judge-gated)

You are the **orchestrator** (team lead). A goldenset defines the exam; you loop
generate → score → debug until it passes or the budget is spent. You manage the
budget and the **integrity lock** — only the generation side may change.

Why this exists: `/goal` (script/goal_render.rb) measures deterministic
reproduction once and never auto-fixes. grep sees color/font/count — it can pass
at 100% while the render has **text on top of photos, an empty bottom half, or
ghost decoration images**. Only a vision judge catches that. That judge + the
auto-loop are the whole point.

## Input — the goldenset
User gives a filled `team_setup/converge/goldenset_template.md`. Read it. It has:
**objective (debug | upgrade)**, target slug/mode/ratio, golden example
(`db/example_carousels/<slug>/`, `thumbnail.png`), Tier-1 criteria, Tier-2 rubric +
threshold, budget N, gen path. If the user gives only a slug, scaffold from the
template and ask once for objective + budget + gen path, then proceed.

## Modes (debug | upgrade) — sets the stop condition
Same loop; only ④'s done-test differs by objective.
- **debug** (repair, **binary**): a named defect must go to 0. Done = Tier-1 PASS
  AND the goldenset's `target_failures` are all absent from the judge's failures.
  Stop the instant they clear — don't keep polishing. (Visual defects like
  ghost/overlap still need the Tier-2 judge to confirm gone.) Eval term:
  regression test (capture failure → fix → lock).
- **upgrade** (raise-bar, **continuous**): lift toward the golden look. Done =
  Tier-1 PASS AND judge.score ≥ `target_threshold`. Iterate to maximize the score
  up to budget. Eval term: quality/fidelity benchmark.

## Integrity lock (CRITICAL — never violate)
- **FROZEN — never edit to pass:** the goldenset file, `script/e2e/score.rb`
  (Tier-1 scorer), `.claude/agents/vision-judge.md` + its threshold,
  `db/example_carousels/<slug>/` (golden answer).
- **Risk areas — no auto-fix, escalate:** `app/services/polar/**`,
  `app/services/carousel/claude_client.rb` core, `db/migrate/**`.
- **Editable (generation side only):** prompts / skill rules
  (`db/skill_rules/*.txt`), styleset (`template_pool/all_stylesets/*.md`), asset
  selection, copy. Weakening the exam to pass = forbidden. If the only way to
  pass is to change a frozen file, STOP and report — the design genuinely can't
  hit the bar.
- **2-cycle cap:** ≤2 self-fixes per root cause. Third failure on the same cause
  → stop + escalate.

## The loop
```
read goldenset → set budget N, threshold T, gen path
for attempt in 1..N:
  # ── ① GENERATE one candidate ──────────────────────────────
  if path == cheap:
     dispatch sub-agent: build 7 slides from
        template_pool/all_stylesets/<mode>.md + db/skill_rules + copy
        → write slide_01..07.html to public/carousels/_test/<slug>_e2e/ + w.json
  else  # faithful — real user journey via the live API
     bash: python3 script/e2e/faithful_flow.py <scen>
        → slides + w.json land in public/carousels/_test/<slug>_e2e/

  # ── ② TIER-1 deterministic (fast, free) ───────────────────
  bash: ruby script/e2e/score.rb <slug>
  parse SCORE_RESULT={...} (last line).
  if not overall PASS → record D-failures → go to ⑤ (skip vision; cheaper)

  # ── ③ TIER-2 vision judge (the new layer) ─────────────────
  capture each slide to PNG (headless, see below)
  dispatch vision-judge agent with:
     candidate_pngs=[...], golden_png=db/example_carousels/<slug>/thumbnail.png,
     rubric=6 dims, threshold=T
  parse the agent's last-line JSON {pass, score, failures:[...]}

  # ── ④ DONE (by objective — debug=binary, upgrade=threshold) ─
  if objective == "debug":
     done = tier1 PASS and goldenset.target_failures ALL absent from judge.failures
  else:  # upgrade
     done = tier1 PASS and judge.pass and judge.score ≥ threshold T
  if done:
     report ✅ + final PNG paths + score table → STOP

  # ── ⑤ DEBUG & UPGRADE (generation side only) ──────────────
  collect failures (D-dims and/or judge.failures: dimension+slide+detail)
  if failures == last_failures (no progress) → stop (no-progress)
  if same root cause hit 2× already → stop (2-cycle cap)
  root-cause each failure → minimal edit to EDITABLE files only:
     overlap/on-photo  → fix layout rule in styleset / skill_rule (add text plate, move block)
     underfill         → fill rule: grow type scale / add lower block / stretch grid
     ghost decoration  → remove stray <img>/low-opacity deco from styleset
     off-center label  → center rule for donut/stat label
     low fidelity      → align type scale/color blocks to golden example
     gradient_used     → replace with solid hex (hard project ban)
     D1 palette/font   → correct tokens to match db/example_carousels/<slug>
  record this attempt's failure set → next attempt
budget spent → report best attempt + remaining failures + what to try next
```

## PNG capture (headless, 1080×1350)
Reuse the project's playwright headless pattern (`script/e2e/faithful_flow.py`
already screenshots; same approach standalone):
```python
from playwright.sync_api import sync_playwright
import pathlib
DIR = "public/carousels/_test/<slug>_e2e"
with sync_playwright() as p:
    b = p.chromium.launch(headless=True)
    pg = b.new_page(viewport={"width":1080,"height":1350})
    for f in sorted(pathlib.Path(DIR).glob("slide_*.html")):
        pg.goto("file://" + str(f.resolve())); pg.wait_for_load_state("networkidle")
        pg.screenshot(path=str(f.with_suffix(".png")))
    b.close()
```
Pass the produced `slide_*.png` (absolute) to the judge. Save a copy of passing
runs + the recording under `team_setup/output/` if asked.

## Rules
- Tier-1 before Tier-2 — never spend a vision call when grep already failed.
- One candidate per attempt; never batch generations.
- Sub-agents/judge run via the Task tool; keep prompts pointed at real paths.
- Reuse, don't rebuild: score.rb (Tier-1), faithful_flow.py (faithful gen),
  maker_v4.rb (v4 render), vision-judge agent (Tier-2), the goldenset template.
- Report short (CLAUDE.md rule): final verdict + score table + PNG paths only.
