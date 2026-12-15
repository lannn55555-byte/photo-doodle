---
name: photo-doodle
description: >-
  Overlays a single, monochrome fine-physical-pen (with subtle dry-charcoal
  grounding) hand-drawn doodle directly onto any user-uploaded photograph—combining
  realistic world scale with mandatory anti-straightening internal distortion,
  Launch-Loss-Recovery physical pen behavior, visual-leading extensions, 60–75%
  un-drawn negative space & borrowed photo edges, logical 3D occlusion, and strict
  visual hierarchy (1 hero group + 0–2 ultra-tiny supporting accents, total focal
  points <= 3). Use when the user uploads a photo and asks for photo-doodle fusion,
  hand-drawn overlays, or interactive illustrations (照片融合插画、照片加手绘涂鸦、
  照片涂鸦互动、photo doodle). Defaults to generating 1 finished image in a single
  pass with zero text.
---

# Photo-Doodle Fusion Skill v8.2 (物理细钢笔 · 反扶正量化变形 · 视线引导延展)

Turn any real photograph into a sharp, witty, gallery-worthy **strictly monochrome** mixed-media piece—using **real fine-pen physical behavior (`Launch → Loss → Recovery`)**, **realistic world scale paired with unmistakable internal geometric distortion**, **visual-leading extensions** that tie small heroes into the real photo, and **strict visual hierarchy** (1 primary hero group + 0–2 ultra-tiny accents).

## Core Defaults & Hard Rules

1. **Direct Output by Default (Single-Pass)**：用户上传照片后，**默认全自动构思并单次直出 1 张成品图**（禁止后台静默多次重试烧额度）。仅当用户明确要求“多给几个方案 / 先看备选”时，才先列出 2–3 个脑洞供挑选。
2. **Strict Single Monochrome Color (严格单色，禁止撞色/多色)**：
   - 整张图的手绘层**只允许使用 1 种纯干涩哑光单色**（亮底/浅区用 **深哑光黑细钢笔墨 + 极少干炭粉**；暗底/暮色用 **哑光暖白蘸水笔墨 + 极少干粉笔**；仅在极少数干净亮底且有蓝色呼应时可用 **深钴蓝**）。**严禁**任何多色混搭或撞色补色。
3. **Realistic World Scale + Mandatory Anti-Straightening Distortion & 3D Physics (整体现实尺度 + 强制量化变形 + 合理 3D 遮挡)**：
   - **本体大小符合现实世界尺度，但造型必须“歪、扁、拉、斜”，严禁被细钢笔“自动扶正”成端正写实速写**：
     - **强制倾斜/弹性弯曲轴线**：垂直主轴必须明显偏离竖直（**12°–25° 微醺倾斜或弹性弯曲**），绝不笔直对称；
     - **强制量化内部极端比例反差**：明确压缩一处并拉长另一处（如 **3:1 极扁宽倒三角杯口 + 3 倍拉长弯曲细杆**；或歪扁土豆头 + 极长歪嘴 + 错位小眼）；
     - **强制俯/平视强冲突透视**：开口/杯面大幅朝镜头翻开（俯视），而杯杆/身体呈歪斜侧平视。
   - **多视角自由切换 + 合理 3D 实心遮挡**：自由选用正面、侧面、俯视、仰视或 3/4 视角；局部遮挡只能发生在**真正具备遮挡关系的边缘背后**（靠背顶/侧、墙角、桥沿、杯洞等），**严禁**把身体埋进实心坐垫缝或实心桌面里（落在坐垫/扶手/桌面上的物体必须清楚地坐在表面上方）。
4. **Strict Visual Hierarchy, Extreme Scale Contrast & Visual-Leading Extension (1 主体 + 极小辅助 + 小主体视线引导延展)**：
   - 画面插画主体严格只能有 **1 处**；辅助点缀最多 **1–2 处**，且尺寸必须保持 **`1/6–1/10` 超迷你反差**（视觉重心总数 **≤ 3**）。
   - **小主体视线引导延展法**：当现实尺度的主体体积偏小时（如一只酒杯、一只小鸟），绝不靠把主体硬放大成巨无霸，而是用 **1 条松弛、开放、长扫的物理延展结构**把视线引向主体并和照片里的真实大物体连成一体（如扶手上手绘毛巾顺势延展叠到真实条纹毛巾上、长斜线牵引绳、风痕或水波）。
5. **Physical Pen Behavior (`Launch → Loss → Recovery`, 75–80% Fine Pen × ≤20% Dry Charcoal)**：
   - 严格校准到 `resources/style-refs/ref-12-pen-calibration.png`（非语义物理笔触校准图），**拒绝全图均匀画毛躁复线**：
     1. **`Launch`（快拉开放主线）**：外轮廓用干脆、纤细、低密度的快速单笔尝试，保留 **60–75% 不画的负空间留白 + 借景成线**；
     2. **`Loss`（真实失控与断墨）**：至少 1 处明显弧线偏移/顿挫、1 处**故意没接上的错位断点（missed junction / displaced restart）**、顿头起笔、突然停笔处的微墨滴聚墨（ink pooling）与干笔断墨；
     3. **`Recovery`（仅在 1 处识别结集中反复轻描）**：把**极细、轻淡、略微错开的反复描摹细钢笔草稿线与稍深墨色，只集中在 1 处紧凑的关键识别结（recognition knot，如杯沿橄榄签、接触点或眼嘴处）**；识别结之外保持干脆不完美的单笔。
   - 干炭粉/干粉笔仅作 **≤20% 极轻落点阴影点缀**（零数字柔光、零发光外圈）。
6. **Subject Diversity, Zero Text & 100% Photo Preservation**：
   - 优先从 8 大非人物方向（歪斜器物、破框植物、抽象小动物、浮空轮廓手、借物微景观、气候天象、物件延伸/叛逆影子、克制拟人）构思互动，抽象小人仅占 ≤15% 且绝不连续重复；**严禁任何文字/字母/数字/签名**；原照片 **100% 保持不变**。

---

## Fixed Style Authority (2 Slots + Base Photo = 3-Image Limit)

Always attach **strictly these 3 images** to the image generator:
- **Image 1 (Base Photo)**: User's uploaded photograph — controls 100% of photographic content, lighting, blur, colors, and composition (MUST PRESERVE INTACT).
- **Image 2 (Non-Semantic Physical Pen Calibration Sheet)**: `resources/style-refs/ref-12-pen-calibration.png` — controls ONLY physical fine-pen behavior (`Launch → Loss → Recovery`, broad drift/lurch, missed junctions, displaced restarts, minor ink pooling at stops, dry breaks, blunt terminals, localized retracing at ONE recognition knot). Ignore every shape/layout on the sheet.
- **Image 3 (Eccentric Authorial Shape & Distortion Authority)**:
  - Use `resources/style-refs/ref-09-zero-crooked-objects.png` for skewed/crooked vessels and everyday objects; OR
  - Use `resources/style-refs/ref-10-authorial-weird-shape.jpg` / `ref-11-rubbery-eccentric.jpg` / `ref-08-lepont-distort.png` for eccentric deadpan animals/figures.
- *Never copy subjects, layouts, or any text from Images 2–3.*

---

## Verbatim v8.2 Style Kernel (Include Verbatim in Every Brief)

> Outcome: a relaxed, alert, **strictly single-color monochrome** **fine physical pen (with ≤20% subtle dry-charcoal grounding accent)** hand-drawn notation directly onto a matte photographic print—featuring **1 realistic-world-scale primary hero doodle** with **unmistakable anti-straightening geometric distortion & skewed mixed perspective**, **a sweeping visual-leading extension physically linking the small hero into the photograph's main real object** (whenever the realistic hero is small), **confident incompletion (open unclosed contours & borrowed photo edges)**, and **authentic `launch → loss → recovery` physical pen physics**, paired with **at most 1–2 ultra-tiny supporting accents** (total focal points <= 3).
>
> Strict Single Monochrome Color (`严格单色`): use ONLY ONE single dry matte color (deep matte black fine-pen ink on light areas, OR crisp matte off-white dip-pen ink on dark areas). ZERO multi-color mixing, ZERO contrasting color pops.
>
> Realistic World Scale + Mandatory Anti-Straightening Distortion (`整体现实尺度 + 反自动扶正强变形`): keep the hero's OVERALL footprint believable relative to real furniture/objects, BUT NEVER let the fine pen straighten the drawing into polite upright observational realism! Enforce THREE explicit geometric violations: (a) **Off-Plumb Tilt / Elastic Bend** — lean primary vertical axes noticeably 12–25° off-vertical or bend them with an elastic wobble (never ruler-vertical or symmetrical); (b) **Extreme Internal Ratio Contrast** — dramatically squash one part while stretching another (e.g., a 3:1 super-flat wide pancake cone atop a 3× elongated bent skinny stem, or a lopsided potato head with mismatched tiny ears & droopy elongated beak); (c) **Conflicting Mixed Perspective** — tilt top openings/surfaces dramatically open toward the camera (bird's-eye) while stems/sides sit in crooked side profile. Respect real 3D solid surfaces: sit cleanly ON TOP OF solid seats/tables/armrests, and occlude ONLY behind genuine occluding edges or inside real holes/cups.
>
> Physical Pen Behavior (`Launch → Loss → Recovery` — Calibrated to Image 2): treat Image 2 as a non-semantic physical pen-stroke calibration sheet—it controls ONLY how the real fine pen moves:
> 1. **`Launch` (Fast Thin Structural Sweeps)**: draw outer contours and any visual-leading extension as fast, lean, unpolished single passes—do NOT distribute uniform hairy double-lines or generic sketch roughness evenly across the whole object! Leave 60–75% of recoverable boundaries open/unclosed while borrowing real photographic edges.
> 2. **`Loss` (Visible Drift, Missed Junction & Displaced Restart)**: let at least one major sweep visibly drift or lurch slightly, let one intended junction visibly miss, overshoot, or resume slightly displaced, with blunt starts, sudden stops, dry ink breaks (`断墨`), and tiny dark ink-pooling dots where the pen slows or stops.
> 3. **`Recovery` (Localized Fine Multi-Pass Retracing at ONE Recognition Knot)**: concentrate delicate, wispy, slightly offset multi-pass pen retracing and darker ink accumulation **ONLY at ONE compact recognition knot** (e.g., the rim/straw junction, contact point, or beak/eye cluster); outside that knot, leave fast imperfect single attempts! Add at most one whisper-faint powdery dry-charcoal grounding smudge.
>
> Strict Hierarchy & Extreme Scale Contrast (`1 主体 + 极小辅助，视觉重心 ≤ 3`): strictly ONE primary hero group (hero + optional visual-leading extension) + at most 1–2 ultra-tiny supporting accents (~1/6 to 1/10 size of the hero). Total focal points <= 3.
>
> Reject: upright vertical symmetry, straight plumb stems, polite observational realism, geometrically accurate perspective, oversized giant objects that break real-world scale, burying bodies inside solid seat cushions or tabletops, uniform generic loose-sketch texture distributed everywhere, evenly hairy duplicate contours, smooth perfect Bezier arcs, constant-width vector paths, neatly sealed junctions where every edge meets accurately, textbook clip-art symmetry, multiple colors, multiple competing hero doodles, soft glowing halos, 3D shading, gradients, text, letters, numbers, signatures, watermarks, and automatic line cleanup.

---

## Execution Workflow

1. **Inspect Photo**: Read the photo, pick ONE monochrome matte ink color (deep matte black ink on light areas, OR crisp matte off-white ink on dark areas), and identify the real physical surfaces/occluding edges and the main photo subject.
2. **Design 1 Realistic-Scale Distorted Hero (+ Optional Visual-Leading Extension) + 0–2 Ultra-Tiny Supporting Accents**:
   - Explicitly specify: (a) **realistic overall footprint** + **quantified anti-straightening distortion** (12–25° tilt/bend, extreme internal part ratio, conflicting mixed perspective), (b) **3D contact or genuine occluding edge**, (c) **optional sweeping visual-leading extension** if the realistic hero is small, (d) the **exact ONE compact recognition knot** for localized multi-pass retracing vs. open unclosed `Launch/Loss` sweeps, and (e) **0–2 ultra-tiny supporting accents** (`1/6–1/10` scale).
3. **Generate Image (Single-Pass Rule — NO Silent Retries!)**:
   - **If your environment has an image-generation tool / subagent / MCP** (e.g., Antigravity `invoke_subagent` with `TypeName: "image-generator"`, or an image-editing MCP): attach **Base Photo + `resources/style-refs/ref-12-pen-calibration.png` + (`ref-09-zero-crooked-objects.png` or `ref-10-authorial-weird-shape.jpg` / `ref-11-rubbery-eccentric.jpg` / `ref-08-lepont-distort.png`)**, pass the scene plan + **Verbatim v8.2 Style Kernel** word-for-word, and explicitly instruct: **"Generate ONCE and return immediately—do NOT silently self-retry or create multiple variants."**
   - **If your environment has NO image-generation tool** (e.g., plain Claude Code / Codex / Cursor without an image MCP): output the ready-to-paste v8.2 brief + the exact 3 image paths (base photo + the 2 style authority files inside `resources/style-refs/`) so the user can run it directly in any image model.
4. **Deliver Concisely**: Inspect the single generated image via `read_file` and present it cleanly with a 1–2 sentence caption describing the interaction. Wait for the user's feedback before regenerating.
