---
name: photo-doodle
description: >-
  Overlays a single, monochrome fine-physical-pen hand-drawn doodle directly onto
  any user-uploaded photograph—using a clean 2-image input (base photo + non-semantic
  pen calibration sheet) to guarantee authentic Launch-Loss-Recovery pen physics,
  60–75% open unclosed negative space & borrowed photo edges, pure abstract line
  shorthand (never realistic anatomy), realistic world scale with anti-straightening
  distortion, visual-leading extensions, logical 3D occlusion, and warm, witty
  one-beat interactions (1 hero group + 0–2 ultra-tiny accents, total focal points
  <= 3). Use when the user uploads a photo and asks for photo-doodle fusion,
  hand-drawn overlays, or interactive illustrations (照片融合插画、照片加手绘涂鸦、
  照片涂鸦互动、photo doodle). Defaults to 1 single-pass finished image with zero text.
---

# Photo-Doodle Fusion Skill v8.6 (纯线条抽象 · 无例句锚定 · 温暖反套路物理细钢笔版)

Overlay a warm, witty, **strictly monochrome fine-physical-pen** drawing onto any real photograph—preserving the photo 100% while keeping every drawn element in **pure minimalist abstract line shorthand** (never realistic anatomy or detailed outlines).

## Core Rules

1. **Single-Pass Direct Output**：用户上传照片后，**默认全自动构思并单次直出 1 张成品图**（严禁后台静默多次重试）。仅当用户要求“先看备选”时先列 2–3 个脑洞。
2. **Strict 2-Image Input (零具象参考图污染)**：每次生图**只传 2 张图**：
   - **Image 1**：用户原照片（100% 保持不变）；
   - **Image 2**：`resources/style-refs/pen-calibration-sheet.png`（非语义纯物理钢笔校准图）。
   - **严禁**附加带具体角色/闭合漫画轮廓的第 3 张参考图。
3. **Strict Single Monochrome Color**：整张图只用 **1 种纯干涩哑光单色**（亮区用深哑光黑细钢笔墨；暗区用哑光暖白蘸水笔墨），绝不混色。
4. **Pure Abstract Line Shorthand (纯线条极简抽象，严禁写实造型与精细描边)**：
   - **所有插画元素（无论人物、动物还是器物）都必须以极简纯线条轮廓/符号化速写呈现**，绝不追求写实解剖、真实五指、写实肌肉关节或精细物象描边；
   - 如画小人，采用**无五官、极小不闭合圆头 + 2–3 笔松弛垂落轮廓线**的极简建筑配景式线条剪影（绝不画写实人手或写实五官）。
5. **Realistic World Scale + Anti-Straightening Distortion + Logical 3D Occlusion**：
   - 本体尺寸符合现实世界尺度，但造型必须**12°–25° 歪斜/弹性弯曲、内部比例极端反差、俯/平视冲突透视**，严禁自动扶正成端正写实速写；
   - 遵守 3D 实心物理：落在坐垫/扶手/桌面上的物体必须坐在表面上方；局部遮挡仅发生在真正遮挡边缘背后或真实洞口内，且视线/朝向必须精准指向互动目标。
6. **Hierarchy & Visual-Leading Extension**：严格 **1 主体组 + 0–2 处超迷你辅助（`1/6–1/10` 大小，总重心 ≤ 3）**。小主体用 **1 条松弛开放的长扫物理延展线**把视线引向主体并连进照片真实元素。
7. **Physical Pen (`Launch → Loss → Recovery`)**：快扫开放单笔 + 60–75% 留白借景成线（`Launch`）→ 1 处偏移、错位断点、断墨与停笔微聚墨（`Loss`）→ 仅在 **1 处紧凑识别结**集中极细反复轻描（`Recovery`）+ 可选极轻干炭粉落点阴影。
8. **Anti-Cliché Warm Wit & Zero Text (温暖松弛 · 反套路 · 零文字)**：
   - 毙掉最平庸安全的静态装饰第一反应，从 [interaction-playbook.md](./references/interaction-playbook.md) 的 **4 大抽象创意机制** 中自由发散（无固定例句限制）；
   - **温暖松弛底线**：整体氛围必须轻松、治愈、带冷幽默，**严禁恐怖谷、诡异或惊悚意象**（如暗角/镜中孤立盯人的写实断手或眼球）；
   - 优先非人物题材（小人 ≤ 15%，绝不连续重复）；**严禁任何文字/字母/数字/签名**。

---

## Verbatim v8.6 Style Kernel (High Signal — Include Verbatim)

> Medium & Calibration: strictly ONE dry matte monochrome color (deep matte black fine-pen ink on light areas, or crisp matte off-white dip-pen ink on dark areas) directly over the untouched photograph. Use Image 2 ONLY as a non-semantic physical pen calibration sheet: draw fast, thin, open single sweeps leaving 60–75% of contours unclosed while borrowing real photo edges (`Launch`); include one visible lateral drift, one missed or displaced junction, dry ink skips (`断墨`), blunt stops, and tiny dark ink-pooling dots (`Loss`); concentrate delicate, wispy, slightly offset multi-pass pen retracing ONLY at ONE compact recognition knot (`Recovery`), plus at most one whisper-faint dry-charcoal grounding smudge.
>
> Pure Abstract Line Shorthand & Warm Tone: render EVERY drawn subject (figures, animals, or objects) in ultra-simplified, pure minimalist line-contour shorthand—NEVER realistic anatomy, realistic 5-finger hands, detailed joints, or observational literal outlines. Keep the mood warm, lighthearted, whimsical, and cozy (never eerie, creepy, or uncanny).
>
> Form, Distortion & Scale: keep overall footprint at realistic world scale, linked to the real photo by a sweeping visual-leading extension when small, paired with 0–2 ultra-tiny (`1/6–1/10`) accents (total focal points <= 3). Enforce explicit anti-straightening distortion: 12–25° off-plumb tilt or elastic bend, extreme internal part-ratio contrast, conflicting mixed perspective, eccentric non-standard silhouette, and logical 3D solid-surface contact/occlusion.
>
> Reject: realistic anatomy, realistic hands or fingers, detailed observational outlines, eerie or horror imagery, closed cartoon outlines, upright symmetry, uniform hairy sketch lines, smooth Bezier curves, oversized giants, multiple colors, glow, text, signatures, and automatic line cleanup.

---

## Execution Workflow (Mandatory Stroke-Budget & Deletion Gate)

1. **Inspect Photo**: Identify the real subject, solid surfaces/occluding edges/shadows, and monochrome ink color (deep matte black vs. crisp matte off-white).
2. **One-Beat Warm Wit + Stroke-Budget & Deletion Gate**:
   - **Compress to ONE Lighthearted Visual Punchline (`单拍冷幽默`)**: Pick 1 abstract wit mechanism from [interaction-playbook.md](./references/interaction-playbook.md). **BAN multi-prop comic strips** and ensure the result is warm and charming (never creepy).
   - **Enumerate Exact Stroke Budget (≤ 5–8 Disconnected Abstract Marks Total)**: Explicitly list the exact minimal line-shorthand marks to draw—no realistic anatomy or detailed props.
   - **Write Explicit Structural Deletion List (`点名删除清单`)**: Explicitly name every connecting edge/body part that **MUST NOT EXIST** so 60–75% stays untouched photo space.
3. **Generate Once (Strict 2-Image Input)**:
   - **With image tool/subagent/MCP**: Attach **ONLY Image 1 (Base Photo) + Image 2 (`resources/style-refs/pen-calibration-sheet.png`)**, pass the Stroke-Budget + Deletion List + **Verbatim v8.6 Style Kernel** word-for-word, and enforce **"Generate ONCE and return immediately—no silent retries."**
   - **Without image tool**: Output the ready-to-paste v8.6 brief + the 2 image paths.
4. **Deliver**: Inspect via `read_file` and present concisely with 1–2 sentences.
