---
name: photo-doodle
description: >-
  Overlays a single, boldly distorted, ultra-sparse monochrome dry-charcoal/chalk
  hand-drawn illustration directly onto any user-uploaded photograph—combining
  extreme Zen line economy (60–75% un-drawn negative space & borrowed photo edges),
  exaggerated stretched/skewed non-standard proportions, and strict visual hierarchy
  (1 primary hero doodle + at most 2 ultra-tiny supporting accents with dramatic
  scale contrast, total focal points <= 3). Use when the user uploads a photo and
  asks for photo-doodle fusion, hand-drawn overlays, or interactive illustrations
  (照片融合插画、照片加手绘涂鸦、照片涂鸦互动、photo doodle). Defaults to
  generating 1 finished image directly with zero text.
---

# Photo-Doodle Fusion Skill v7.0 (严格单色 · 夸张变形透视 · 极端大小对比)

Turn any real photograph into a sharp, witty, gallery-worthy **strictly monochrome** mixed-media piece—featuring **1 boldly distorted primary hero doodle** (stretched/skewed non-standard proportions, 60–75% un-drawn negative space & borrowed photo edges) paired with **at most 1–2 ultra-tiny supporting accents** for dramatic scale contrast.

## Core Defaults & Hard Rules

1. **Direct Output by Default**：用户上传照片后，**默认全自动构思并直接生成 1 张成品图**。仅当用户明确要求“多给几个方案 / 先看备选”时，才先列出 2–3 个脑洞供挑选。
2. **Strict Single Monochrome Color (严格单色，禁止撞色/多色混搭)**：
   - 整张图的手绘层**只允许使用 1 种纯干涩哑光单色**（亮底/浅区用 **深炭黑**；暗底/暮色用 **暖粉笔白**；仅在极少数干净亮底且有蓝色呼应时可用 **深钴蓝**）。**严禁**任何红配黄、多色撞色或杂乱配色！
3. **Eccentric Authorial Shape Language, Bold Distortion, Dynamic Viewpoints & Partial Occlusion (强个性化怪诞变形 · 反标准外形 · 多视角局部遮挡)**：
   - **彻底告别“教科书/小红书标准可爱外形”与黄金分割比例！**（参考 `ref-10-authorial-weird-shape.jpg`、`ref-11-rubbery-eccentric.jpg`、`ref-08-lepont-distort.png`）：
     - **反模板造型**：绝不画对称尖三角猫耳、标准甜美萌猫、或写实生物轮廓小鸟！必须给外形注入**怪诞、笨拙、冷幽默的插画家个人特色**——如**扁方头/土豆豆子头/拇指形大脑袋、一大一小歪斜的怪耳朵、挤在一起或偏心的冷漠豆豆眼、面条般歪扭的橡胶肢体、笨拙僵直的叉子小爪**，主动打破对称与黄金分割。
   - **多视角自由切换（不限于平视/侧面）**：根据照片空间自由选用**正面、侧面、俯视、仰视或四分之三斜视角**。
   - **不必展示完整主体（允许局部裁切与真实遮挡，且必须遵守 3D 实心物理逻辑）**：可以让涂鸦主体只从**画幅边缘探出半个身子**，或藏在**真正具备遮挡关系的边缘背后**（如靠背顶边/侧边、墙角、书本、杯洞、屋檐、车厢）；**严禁**把角色身体“埋进”实心坐垫缝、实心桌面或地面里，避免出现“把皮座椅当被子盖”的诡异穿模感——落在坐垫/窗台/桌面上的物体必须清楚地坐在表面**上方**。
4. **Strict Visual Hierarchy & Extreme Scale Contrast (1 主体 + 极小辅助，视觉重心 ≤ 3，拒绝中庸尺寸)**：
   - **插画主体严格只能有 1 处（1 Hero Only）**；
   - 若有辅助元素，**最多 1–2 处**（整张图手绘视觉重心总数 **≤ 3 处**），且只能起衬托/呼应作用；
   - **极端尺寸对比（要么大，要么超小，绝不中庸）**：主体插画和辅助元素之间必须有悬殊的大小反差（例如：1 个大方舒展的变形主元素 + 1–2 处只有它 `1/6–1/10` 大小的超迷你辅助点缀；或者 1 个极精巧的超小主体 + 极微弱的 1–2 笔呼应），**严禁出现多个中等大小互相抢戏的涂鸦**。
5. **Fountain-Pen Dominant (75–80% 钢笔 + 20–25% 干粉笔): Open Primary Lines ≠ Fine Multi-Pass Draft Hairlines**：
   - **明确区分两套线**：
     1. **主识别线（Primary Lines — 不封闭、60–75% 留白 + 借景成线）**：只画最核心的几段开放轮廓，**绝不封闭**（例如猫的肚皮、脸廓、侧边完全留白不拉封闭曲线，借照片真实边缘成画）；
     2. **钢笔反复描摹细草稿线（Fine Fountain-Pen Drafting Hairlines — 钢笔占大头！）**：在仅有的那几段主识别线附近，用**极细（主线宽度的 `1/3–1/4`）、轻淡（35–55% 浓淡）、锋利带刮纸感的细钢笔笔尖**，画出真实手稿里**反复试探描摹留下的细碎草稿线与出头找形线**（绝不是两根一样粗的粉笔条叠在一起！）。
   - **干粉笔仅作 20–25% 肌理点缀**：只用于局部主笔重压处的粗糙颗粒感，以及脚下/底部极克制的同色干粉揉擦阴影。
6. **Subject Diversity, Zero Text & 100% Photo Preservation**：
   - 优先从 8 大非人物方向（动物、歪器物、植物、小船、浮空手、气候天象、叛逆影子、拟人点睛）构思互动，小人仅偶尔出场；**严禁任何文字/字母/签名**；原照片 **100% 保持不变**。

---

## Fixed Style Authority (2 Slots + Base Photo = 3-Image Limit)

Always attach **strictly these 3 images** to `image-generator`:
- **Image 1 (Base Photo)**: User's uploaded photograph — controls 100% of photographic content, lighting, blur, colors, and composition (MUST PRESERVE INTACT).
- **Image 2 (Extreme Line Economy & Grainy Dry Charcoal Authority)**: `resources/style-refs/ref-07-zen-dog-leash.jpg` — controls ONLY extreme 60–75% negative-space omission, bare-minimum primary recognition marks, raw dry charcoal/chalk tooth, and powdery grainy rubbed shadow smudges.
- **Image 3 (Eccentric Authorial Shape & Distortion Authority)**:
  - Use `resources/style-refs/ref-10-authorial-weird-shape.jpg` (default for eccentric, deadpan, non-standard potato/blocky/awkward authorial shapes & gritty dry-ink personality), OR
  - Use `resources/style-refs/ref-11-rubbery-eccentric.jpg` / `ref-08-lepont-distort.png` (for wildly rubbery stretched figures/animals), OR
  - Use `resources/style-refs/ref-09-zero-crooked-objects.png` (for crooked skewed vessels/objects).
- *Never copy subjects, layouts, or any text from Images 2–3.*

---

## Verbatim v7.6 Style Kernel (Include Verbatim in Every Brief)

> Outcome: a sharp, witty, **strictly single-color monochrome** **fountain-pen dominant (75–80% fine scratchy fountain pen + 20–25% dry chalk accent)** hand-drawn sketch directly onto a matte photographic print—featuring **1 eccentric, unapologetically idiosyncratic primary hero doodle** with **non-standard anti-clip-art authorial distortion**, **dynamic camera viewpoint & physically logical partial occlusion**, **open unclosed primary recognition lines (60–75% un-drawn negative space & borrowed photo edges)**, and **distinctly fine, wispy, multi-pass fountain-pen drafting hairlines**, paired with **at most 1–2 ultra-tiny supporting accents** (total focal points <= 3) for dramatic big-vs-tiny scale contrast.
>
> Strict Single Monochrome Color (`严格单色`): use ONLY ONE single dry matte color across both the fountain-pen lines and dry-chalk accents (either deep matte black ink + charcoal chalk on light areas, OR crisp matte off-white dip-pen ink + dry white chalk on dark areas). ZERO multi-color mixing, ZERO contrasting color pops.
>
> Eccentric Authorial Shape Language, Bold Distortion, Dynamic Viewpoints & 3D Physical Occlusion (`反标准外形 + 强个性化怪诞变形 + 合理 3D 遮挡`): NEVER draw generic clip-art shapes, textbook biological birds, symmetrical cute Pinterest cats, or golden-ratio balanced proportions! Inject unmistakable **deadpan, quirky, eccentric illustrator personality** into every silhouette: warp heads/bodies into **lopsided potato, bean, thumb, or flat-top boxy shapes**; make ears/beaks/appendages **awkwardly tiny, mismatched, or absurdly elongated**; place eyes **weirdly off-center, too close together, or deadpan**; break symmetry and golden-ratio anatomy everywhere. Freely choose the most cinematic camera angle—**front-on, side profile, top-down bird's-eye, low-angle worm's-eye, or 3/4 tilted view**—and respect real 3D solid surfaces: partial occlusion must happen ONLY behind genuine occluding edges (behind the top/side of a backrest, wall, bridge, book, or inside an actual hole/cup), NEVER burying a body inside a solid seat cushion or tabletop as if it were a blanket!
>
> Strict Hierarchy & Extreme Scale Contrast (`1 主体 + 极小辅助，要么大要么超小`): there MUST be ONLY ONE primary hero illustration. Any additional marks (at most 1–2) MUST be purely supporting and dramatically smaller (roughly 1/6 to 1/10 the visual size of the hero). Total visual focal points <= 3.
>
> Fountain-Pen Dominant (75–80%) — Open Primary Lines vs. Fine Multi-Pass Drafting Hairlines (`不封闭主线 ≠ 极细钢笔反复草稿线`): strictly separate THREE tactile layers in the same single monochrome color:
> 1. **Open, Unclosed Primary Recognition Lines (`开放主线 · 60–75% 留白`)**: draw ONLY the bare-minimum open structural strokes needed to recognize the motif—NEVER seal or close the contour (omit the entire belly, chest, side wall, or face outline so open negative space and real photographic edges complete the silhouette).
> 2. **Fine Scratchy Fountain-Pen Multi-Pass Drafting Hairlines (`极细钢笔反复描摹草稿线` — DOMINANT HAND-DRAWN FEEL!)**: right around those few open primary strokes, weave **distinctly thin, crisp, needle-fine (1/3 to 1/4 the thickness of the main stroke), lighter (~35–55% opacity) scratchy fountain-pen searching/drafting hairlines**—2–4 delicate, slightly offset, hastily re-sketched construction passes, tiny corner overshoots, and light nib-scratch interruptions (`断墨飞白`), visibly looking like an artist's raw un-erased fine pen draft—NEVER two equally fat chalk stripes!
> 3. **Minimal Dry Chalk Grain (20–25% Accent Only)**: apply dry, crumbly matte chalk sparingly ONLY at 1–2 heavy primary press points and at most one subtle powdery grainy rubbed monochrome shadow smudge grounding the hero. Zero soft digital glow, zero Procreate smooth tapered curves.
>
> Reject: textbook animal silhouettes, standard cute Pinterest cats, realistic biological bird shapes, symmetrical triangle cat ears, golden-ratio balanced anatomy, generic clip-art shapes, multiple colors, contrasting color pops, multiple competing hero doodles, mediocre mid-sized scattered elements, more than 3 visual focal points, thick chalk dominating the whole drawing, two equally thick parallel stripes instead of fine drafting hairlines, closed belly/face/side outlines, single smooth tapered mouse/Procreate curves, smooth Bezier arcs, soft glowing halos, vector art, 3D shading, gradients, text, letters, numbers, signatures, watermarks, and automatic line cleanup.

---

## Execution Workflow

1. **Inspect Photo**: Read the photo, pick ONE monochrome matte ink color (deep black ink + charcoal chalk on light areas, OR crisp matte off-white ink + dry chalk on dark areas), and decide whether the 1 Hero Doodle should be **BOLD/LARGE** (with 1–2 ultra-tiny micro-accents) or **ULTRA-TINY** (with 1–2 whisper specks).
2. **Design 1 Eccentric Distorted Hero + 0–2 Ultra-Tiny Supporting Accents**: Explicitly specify the **non-standard authorial distortion & viewpoint/partial occlusion**, the **bare-minimum open primary strokes**, the **needle-fine multi-pass fountain-pen drafting hairlines**, what **60–75% stays un-drawn / borrowed from photo edges**, and the **extreme scale ratio** against any tiny supporting mark.
3. **Generate Image (Single-Pass Rule — NO Silent Retries!)**:
   - **If your environment has an image-generation tool / subagent / MCP** (e.g., Antigravity `invoke_subagent` with `TypeName: "image-generator"`, or an image-editing MCP): attach Base Photo + `resources/style-refs/ref-07-zen-dog-leash.jpg` + (`ref-10-authorial-weird-shape.jpg` / `ref-11-rubbery-eccentric.jpg` / `ref-09-zero-crooked-objects.png`), pass the scene plan + **Verbatim v7.5 Style Kernel** word-for-word, and explicitly instruct: **"Generate ONCE and return immediately—do NOT silently self-retry or create multiple variants."**
   - **If your environment has NO image-generation tool** (e.g., plain Claude Code / Codex / Cursor without an image MCP): output the ready-to-paste editing brief + the exact 3 image paths (base photo + the 2 style authority files inside `resources/style-refs/`) so the user can run it directly in any image model.
4. **Deliver Concisely**: Inspect the single generated image via `read_file` and present it cleanly with a 1–2 sentence caption describing the interaction. Wait for the user's feedback before regenerating.
