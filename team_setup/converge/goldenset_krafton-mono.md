# Goldenset — krafton-mono  (styleset reproduction eval)
## 1. Target
- slug: krafton-mono
- styleset: template_pool/all_stylesets/krafton-mono.md
- ratio: 4:5
## 2. Golden (look to converge toward)
- golden_png: template_pool/catalog/krafton-mono.png   # full-context cover
- topic: "8 things I wish I knew sooner"
## 3/4. Gate
- Tier-2 vision-judge ONLY (Tier-1 score.rb 미등록 → skip). threshold 0.80.
- 채점: 팔레트·타이포·구조·무드·가독성 fidelity. 컷아웃 에셋 '동일성'은 제외(sheet-only라 CSS/SVG 대체 허용). 그라데이션=fail.
## 5. Budget
- N=4. stop: pass / N소진 / 무진전 / 2-cycle.
## 6. Gen path
- cheap + CONTEXT-FREE: styleset.md 텍스트 + topic 만. source.jpg/에셋/fonts.json 차단.
## 7. Frozen
- goldenset, golden_png, vision-judge + threshold.  Editable: styleset.md 만.
