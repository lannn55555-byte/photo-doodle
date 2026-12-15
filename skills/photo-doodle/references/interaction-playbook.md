# Photo-to-Doodle Interaction Playbook v7.5 (反标准外形 · 怪诞个性化 · 细钢笔反复草稿线 · 多视角局部遮挡)

Use this compact brief structure with `invoke_subagent` (`TypeName: "image-generator"`). Always paste the **Verbatim v7.5 Style Kernel** from `../SKILL.md` word-for-word.

---

## Compact v7.5 Image-Generation Brief Template (Portable & Single-Pass)

```text
Task: Edit the base photograph by overlaying a strictly single-color monochrome fountain-pen dominant (75–80% fine scratchy fountain pen + 20–25% dry chalk accent) hand-drawn sketch—featuring 1 eccentric, boldly distorted, partially occluded primary hero doodle (open unclosed primary lines + needle-fine multi-pass fountain-pen drafting hairlines + 60–75% un-drawn negative space & borrowed photo edges) and at most 1–2 ultra-tiny supporting accents (total focal points <= 3) with extreme scale contrast.

Strict Execution Rule:
- Generate ONCE and return the saved file path immediately. Do NOT silently create variants, self-retry, or run a second generation pass.

Strict Image Input Roles (3 images total):
- Image 1 (Base Photo — MUST PRESERVE 100%): <ABSOLUTE_PATH_TO_USER_PHOTO>
  Keep the original photograph completely untouched: identical subjects, lighting, reflections, blur, grain, colors, and background. Only draw a dry, matte 2D monochrome fountain-pen + dry-chalk layer directly on top.
- Image 2 (Extreme Line Economy & Grainy Dry Charcoal Shadow Authority ONLY): <SKILL_DIR>/resources/style-refs/ref-07-zen-dog-leash.jpg
  Controls ONLY extreme 60–75% negative-space omission, bare-minimum open primary recognition marks, raw dry charcoal/chalk tooth, and subtle powdery grainy rubbed shadow. IGNORE the dog and leash—NEVER copy them.
- Image 3 (Eccentric Authorial Shape & Distortion Authority ONLY): <SKILL_DIR>/resources/style-refs/<ref-10-authorial-weird-shape.jpg | ref-11-rubbery-eccentric.jpg | ref-08-lepont-distort.png | ref-09-zero-crooked-objects.png>
  Controls ONLY eccentric anti-clip-art authorial distortion, bold stretching/skewing, and unconventional perspective. IGNORE all text and NEVER copy its subjects.

Composition, Distortion, Viewpoint & Scale Contrast Plan:
- Strictly ONE Monochrome Ink Color: <Deep Matte Black Ink + Charcoal / Warm Matte Off-White Dip-Pen Ink + Dry Chalk>. (ZERO secondary colors!)
- 1 Primary Hero Subject (Eccentric Authorial Distortion — NOT normal/textbook proportions; Dynamic Viewpoint / Partial Occlusion; 60–75% un-drawn): <Describe the single hero motif, its eccentric non-standard shape distortion, camera angle & partial occlusion behind a real object, open unclosed primary lines, needle-fine 1/3–1/4 width multi-pass fountain-pen drafting hairlines, what photo edge it borrows, and what 60–75% stays un-drawn.>
- 0–2 Ultra-Tiny Supporting Accents (Total Focal Points <= 3, ~1/6 to 1/10 size of Hero): <Describe 1–2 ultra-tiny supporting marks in the EXACT same monochrome color that quietly echo the hero without competing.>

[PASTE VERBATIM v7.5 STYLE KERNEL FROM SKILL.md HERE WITHOUT PARAPHRASING]

Output:
- Generate ONCE and return the exact saved file path.
```
