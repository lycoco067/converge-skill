# Goldenset — `<slug>`

Copy this file per target, fill the fields, hand the path to `/converge`.
This file is the **exam**. The loop may NOT edit it.

## 0. Convergence objective (debug | upgrade)
- objective: <debug | upgrade>
  - **debug** (repair): a known defect must DISAPPEAR. Golden = the "correct"
    reference / a "must-not-happen" assertion. Pass = the named failures == 0
    (**binary**) AND no regression (Tier-1 still PASS, no new defects). Stop the
    moment it clears — tends to be Tier-1-heavy, but visual defects (ghost /
    overlap) still need the Tier-2 judge. Eval term: regression test.
  - **upgrade** (raise-bar): lift quality toward the golden example. Pass = judge
    score ≥ threshold (**continuous**). Keep iterating to maximize the score up to
    budget — Tier-2-heavy. Eval term: quality/fidelity benchmark.
- target_failures (debug only): <specific defects to kill, e.g. "text-on-photo overlap; ghost decoration">
- target_threshold (upgrade only): <judge overall ≥ X, e.g. 0.85; and no dim < 0.6>

## 1. Target
- `slug`: <e.g. editorial-light-green>            # db/example_carousels/<slug>/
- `mode` / styleset: <e.g. editorial-light-green> # template_pool/all_stylesets/<...>.md
- ratio: <1:1 | 4:5 | 9:16>

## 2. Golden example (the look to converge toward)
- golden_png: db/example_carousels/<slug>/thumbnail.png
- golden_slides_dir: db/example_carousels/<slug>/        # slide_01.html .. slide_07.html
- topic / prompt to generate from: <one line>
- points: <semicolon-separated beats, optional>
- photos: <abs paths or "none">

## 3. Tier-1 deterministic gate (script/e2e/score.rb)
Reused verbatim — D1 reproduction, D2 intent, D3 copy, D4 template, D5 assets.
- pass = score.rb `OVERALL ✅ PASS` (D1 ≥ 90, all scored dims pass)
- If `<slug>` is not yet in score.rb's `SIGNATURES`/`PHOTOS`, add it there FIRST
  (this is exam setup, allowed) — palette/fonts come from db/example_carousels/<slug>.

## 4. Tier-2 vision judge gate (vision-judge agent)
- rubric: the 6 dimensions in `.claude/agents/vision-judge.md` (overlap /
  text-on-photo / vertical balance / ghost decoration / centered labels /
  design fidelity vs golden_png).
- threshold: 0.85          # overall mean must meet this, no dim < 0.6, no gradient
- judge against: golden_png above

## 5. Budget & stop line
- budget N (max generate→score→judge cycles): <e.g. 5>
- stop (by objective):
  - **debug**   → target_failures all gone AND Tier-1 PASS → stop immediately.
  - **upgrade** → judge score ≥ target_threshold AND Tier-1 PASS → stop.
- always stop on: N reached, OR same failure set repeats twice (no-progress),
  OR 2 self-fixes on one root cause fail (2-cycle cap).

## 6. Generation path
- [ ] cheap   — sub-agent builds slides from styleset + skill rules + copy (free)
- [ ] faithful — `python3 script/e2e/faithful_flow.py <scen>` real user journey
Pick one. `cheap` for fast design iteration; `faithful` to prove the live API.

## 7. Frozen (loop must NOT touch)
- this goldenset file
- script/e2e/score.rb (Tier-1 scorer) + its SIGNATURES/PHOTOS once exam is set
- .claude/agents/vision-judge.md (judge) + the threshold
- db/example_carousels/<slug>/ (the golden answer)
- risk areas: app/services/polar/**, claude_client core, db/migrate/**
