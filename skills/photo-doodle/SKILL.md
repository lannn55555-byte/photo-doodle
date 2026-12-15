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
3. **Realistic World Scale + Mandatory Anti-Straightening Distortion & Mixed Perspective (整体现实尺度 + 强制量化变形，严禁自动扶正！)**：
   - **整体符合现实世界尺度，但造型必须“歪、扁、拉、斜”，绝不画成端正写实速写！**（细钢笔模式下模型极易偷偷把物体“扶正画标准”，必须显式写死量化变形）：
     - **强制倾斜/弯曲轴线**：垂直主轴必须明显偏离竖直（如 **12°–25° 微醺倾斜或弹性 S 形弯曲**），严禁笔直端正；
     - **强制量化内部极端比例反差**：明确写出比例夸张度（如杯口压扁成 **3:1 极扁宽倒三角** 配 **3 倍拉长弯曲细杆**；或怪诞扁土豆头配极长歪嘴/极小错位双耳）；
     - **强制俯/平视强冲突透视**：如开口/杯面大幅朝镜头翻开（俯视），而杯杆/身体呈歪斜侧平视。
   - **多视角自由切换 + 合理 3D 实心遮挡**：仅在真正具备遮挡关系的边缘背后做局部遮挡（靠背顶/侧、墙角、杯洞等），绝不把物体埋进实心坐垫缝或桌面里。
4. **Strict Visual Hierarchy, Extreme Scale Contrast & Visual Leading Extension (1 主体 + 极小辅助 + 小主体视线引导延展)**：
   - 画面插画主体严格只能有 1 处；辅助点缀最多 1–2 处且尺寸极小（约为本体的 `1/6–1/10`），总视觉重心 ≤ 3。
   - **小主体视线引导法（防止现实尺度下太不明显）**：当现实尺度的主体体积偏小时（如一只酒杯、一只小鸟），绝不靠硬把物体放大成巨无霸来抢眼，而是用 **1 条松弛、开放、长扫的物理延展结构**把视线直接引向主体并和照片里的真实大物体连成一体——例如：在扶手上搭半条手绘断墨毛巾顺势延展叠加到座椅的真实毛巾上、拉一根长斜线牵引绳/风痕/水波、或顺着真实物件边缘延伸出一道长轮廓线，让整个画面自然聚光到小主体上。
5. **Physical Pen Behavior (`Launch → Loss → Recovery`, 75–80% Fine Pen × 20% Dry Chalk)**:
   - **打破“均匀草稿滤镜感”**：不要在全图到处平均地画毛躁双线！采用真实钢笔速写的三态节奏（参考 `ref-12-pen-calibration.png`）：
     1. **`Launch`（快拉主线）**：几笔干脆、纤细、低密度的快速结构长线，60–75% 轮廓留白不封闭 + 借景成线；
     2. **`Loss`（真实失控与偏离）**：允许 1 处明显的弧线偏移/顿挫、1 处**故意没接上的错位断点（missed junction / displaced restart）**、顿头起笔与突然停笔的微墨滴聚墨（ink pooling）；
     3. **`Recovery`（局部识别结反复轻描）**：把**反复描摹的细钢笔草稿线与稍深墨色集中堆在 1 处关键识别结（recognition knot，如杯口/握持/接触点）**，其余部分只留一笔不完美的干脆尝试，绝不画成均匀粗糙滤镜；
   - **干炭粉仅作 ≤20% 极轻落点阴影点缀**。
6. **Subject Diversity, Zero Text & 100% Photo Preservation**：
   - 优先从 8 大非人物方向（动物、歪器物、植物、小船、浮空手、气候天象、叛逆影子、拟人点睛）构思互动，小人仅偶尔出场；**严禁任何文字/字母/签名**；原照片 **100% 保持不变**。

---

## Fixed Style Authority (2 Slots + Base Photo = 3-Image Limit)

Always attach **strictly these 3 images** to `image-generator`:
- **Image 1 (Base Photo)**: User's uploaded photograph — controls 100% of photographic content, lighting, blur, colors, and composition (MUST PRESERVE INTACT).
- **Image 2 (Non-Semantic Physical Pen Calibration Sheet)**: `resources/style-refs/ref-12-pen-calibration.png` — controls ONLY physical fine-pen behavior: fast structural sweeps that drift/lurch, missed junctions, displaced restarts, minor ink pooling at stops, dry breaks, blunt terminals, and localized dense retracing at ONE recognition knot. Ignore every shape/layout on the sheet.
- **Image 3 (Eccentric Authorial Shape & Internal Distortion Authority)**:
  - Use `resources/style-refs/ref-09-zero-crooked-objects.png` (for crooked skewed vessels/objects), OR
  - Use `resources/style-refs/ref-10-authorial-weird-shape.jpg` / `ref-08-lepont-distort.png` (for eccentric deadpan animals/figures).
- *Never copy subjects, layouts, or any text from Images 2–3.*

---

## Verbatim v8.2 Style Kernel (Include Verbatim in Every Brief)

> Outcome: a relaxed, alert, **strictly single-color monochrome** **fine physical pen (with ≤20% subtle dry-charcoal grounding accent)** hand-drawn notation directly onto a matte photographic print—featuring **1 realistic-world-scale primary hero doodle** with **unmistakable anti-straightening geometric distortion & skewed mixed perspective**, **a sweeping visual-leading extension physically linking the small hero into the photograph's main real object**, **confident incompletion (open unclosed contours & borrowed photo edges)**, and **authentic `launch → loss → recovery` physical pen physics**, paired with **at most 1–2 ultra-tiny supporting accents** (total focal points <= 3).
>
> Strict Single Monochrome Color (`严格单色`): use ONLY ONE single dry matte color (deep matte black fine-pen ink on light areas, OR crisp matte off-white dip-pen ink on dark areas). ZERO multi-color mixing, ZERO contrasting color pops.
>
> Realistic World Scale + Mandatory Anti-Straightening Distortion (`整体现实尺度 + 反自动扶正强变形`): keep the hero's OVERALL footprint believable relative to real furniture/objects, BUT NEVER let the fine pen straighten the drawing into polite upright observational realism! Enforce THREE explicit geometric violations: (a) **Off-Plumb Tilt / Elastic Bend** — lean primary vertical axes noticeably 12–25° off-vertical or bend them with an elastic wobble (never ruler-vertical or symmetrical); (b) **Extreme Internal Ratio Contrast** — dramatically squash one part while stretching another (e.g., a 3:1 super-flat wide pancake cone atop a 3× elongated bent skinny stem, or a lopsided potato head with mismatched tiny ears & droopy elongated beak); (c) **Conflicting Mixed Perspective** — tilt top openings/surfaces dramatically open toward the camera (bird's-eye) while stems/sides sit in crooked side profile. Respect real 3D solid surfaces: sit cleanly ON TOP OF solid seats/tables/armrests, and occlude ONLY behind genuine occluding edges or inside real holes/cups.
>
> Physical Pen Behavior (`Launch → Loss → Recovery` — Calibrated to Image 2): treat Image 2 as a non-semantic physical pen-stroke calibration sheet—it controls ONLY how the real fine pen moves:
> 1. **`Launch` (Fast Thin Structural Sweeps)**: draw outer contours as fast, lean, unpolished single passes—do NOT distribute uniform hairy double-lines or generic sketch roughness evenly across the whole object! Leave recoverable boundaries open/unclosed.
> 2. **`Loss` (Visible Drift, Missed Junction & Displaced Restart)**: let at least one major sweep visibly drift or lurch slightly, let one intended junction visibly miss, overshoot, or resume slightly displaced, with blunt starts, sudden stops, dry ink breaks (`断墨`), and tiny dark ink-pooling dots where the pen slows or stops.
> 3. **`Recovery` (Localized Fine Multi-Pass Retracing at ONE Recognition Knot)**: concentrate delicate, wispy, slightly offset multi-pass pen retracing and darker ink accumulation **ONLY at ONE compact recognition knot** (e.g., the rim/straw junction, contact point, or beak/eye cluster); outside that knot, leave fast imperfect single attempts! Add at most one whisper-faint powdery dry-charcoal grounding smudge.
>
> Strict Hierarchy & Extreme Scale Contrast (`1 主体 + 极小辅助，视觉重心 ≤ 3`): strictly ONE primary hero illustration + at most 1–2 ultra-tiny supporting accents (~1/6 to 1/10 size of the hero). Total focal points <= 3.
>
> Reject: upright vertical symmetry, straight plumb stems, polite observational realism, geometrically accurate perspective, oversized giant objects that break real-world scale, uniform generic loose-sketch texture distributed everywhere, evenly hairy duplicate contours, smooth perfect Bezier arcs, constant-width vector paths, neatly sealed junctions where every edge meets accurately, textbook clip-art symmetry, multiple colors, multiple competing hero doodles, soft glowing halos, 3D shading, gradients, text, letters, numbers, signatures, watermarks, and automatic line cleanup.

---

## Execution Workflow

1. **Inspect Photo**: Read the photo, pick ONE monochrome matte ink color (deep black ink + charcoal chalk on light areas, OR crisp matte off-white ink + dry chalk on dark areas), and decide whether the 1 Hero Doodle should be **BOLD/LARGE** (with 1–2 ultra-tiny micro-accents) or **ULTRA-TINY** (with 1–2 whisper specks).
2. **Design 1 Eccentric Distorted Hero + 0–2 Ultra-Tiny Supporting Accents**: Explicitly specify the **non-standard authorial distortion & viewpoint/partial occlusion**, the **bare-minimum open primary strokes**, the **needle-fine multi-pass fountain-pen drafting hairlines**, what **60–75% stays un-drawn / borrowed from photo edges**, and the **extreme scale ratio** against any tiny supporting mark.
3. **Generate Image (Single-Pass Rule — NO Silent Retries!)**:
   - **If your environment has an image-generation tool / subagent / MCP** (e.g., Antigravity `invoke_subagent` with `TypeName: "image-generator"`, or an image-editing MCP): attach Base Photo + `resources/style-refs/ref-07-zen-dog-leash.jpg` + (`ref-10-authorial-weird-shape.jpg` / `ref-11-rubbery-eccentric.jpg` / `ref-09-zero-crooked-objects.png`), pass the scene plan + **Verbatim v7.5 Style Kernel** word-for-word, and explicitly instruct: **"Generate ONCE and return immediately—do NOT silently self-retry or create multiple variants."**
   - **If your environment has NO image-generation tool** (e.g., plain Claude Code / Codex / Cursor without an image MCP): output the ready-to-paste editing brief + the exact 3 image paths (base photo + the 2 style authority files inside `resources/style-refs/`) so the user can run it directly in any image model.
4. **Deliver Concisely**: Inspect the single generated image via `read_file` and present it cleanly with a 1–2 sentence caption describing the interaction. Wait for the user's feedback before regenerating.
