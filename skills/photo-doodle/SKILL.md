---
name: photo-doodle
description: >-
  Overlays a single, monochrome fine-physical-pen hand-drawn doodle directly onto
  any user-uploaded photograph—using a clean 2-image input (base photo + non-semantic
  pen calibration sheet) to guarantee authentic Launch-Loss-Recovery pen physics,
  60–75% open unclosed negative space & borrowed photo edges, realistic world scale
  with anti-straightening internal distortion, visual-leading extensions, logical
  3D occlusion, and strict hierarchy (1 hero group + 0–2 ultra-tiny accents, total
  focal points <= 3). Use when the user uploads a photo and asks for photo-doodle
  fusion, hand-drawn overlays, or interactive illustrations (照片融合插画、照片加手绘涂鸦、
  照片涂鸦互动、photo doodle). Defaults to 1 single-pass finished image with zero text.
---

# Photo-Doodle Fusion Skill v8.3 (2 图无污染 · 精简高信噪比物理细钢笔版)

Overlay a relaxed, witty, **strictly monochrome fine-physical-pen** drawing onto any real photograph—preserving the photo 100% while avoiding reference-image pose/outline leakage and prompt dilution.

## Core Rules

1. **Single-Pass Direct Output**：用户上传照片后，**默认全自动构思并单次直出 1 张成品图**（严禁后台静默多次重试）。仅当用户要求“先看备选”时先列 2–3 个脑洞。
2. **Strict 2-Image Input (零具象参考图污染)**：每次生图**只传 2 张图**：
   - **Image 1**：用户原照片（100% 保持不变）；
   - **Image 2**：`resources/style-refs/pen-calibration-sheet.png`（非语义纯物理钢笔校准图）。
   - **严禁**再附加带具体人物/动物/闭合漫画轮廓的第 3 张参考图（防止模型抄偏朝向或退化成封闭粗黑线）。
3. **Strict Single Monochrome Color**：整张图只用 **1 种纯干涩哑光单色**（亮区用深哑光黑细钢笔墨；暗区用哑光暖白蘸水笔墨），绝不混色。
4. **Realistic World Scale + Explicit Anti-Straightening Distortion + 3D Physics**：
   - 本体尺寸符合现实世界尺度，但必须用文字明确写出**12°–25° 歪斜/弹性弯曲轴线 + 极端内部比例反差（如极扁宽配极细长、扁土豆怪头配极长歪嘴）+ 俯/平视冲突透视**，严禁自动扶正；
   - 严格遵守 3D 实心物理：落在座椅/扶手/桌面上的物体必须坐在表面上方；局部遮挡仅发生在真正遮挡边缘背后或真实洞口内，且视线/朝向必须精准指向互动目标。
5. **Hierarchy & Visual-Leading Extension**：严格 **1 主体组 + 0–2 处超迷你辅助（`1/6–1/10` 大小，总重心 ≤ 3）**。小主体用 **1 条松弛长扫的物理延展结构**（如搭在扶手叠向真毛巾的手绘毛巾、长绳、风痕）把视线引向主体。
6. **Physical Pen (`Launch → Loss → Recovery`)**：快扫开放单笔 + 60–75% 留白借景成线（`Launch`）→ 1 处偏移、错位断点、断墨与停笔微聚墨（`Loss`）→ 仅在 **1 处紧凑识别结**集中极细反复轻描（`Recovery`）+ 可选极轻干炭粉落点阴影。
7. **Anti-Cliché Wit & Surprise Engine (反套路脑洞 · 拒绝平庸安全装饰)**：
   - **铁律：先毙掉第一个最“顺理成章”的安全想法！**（如海边绝不画风筝/帆船，街头绝不画挂花盆，咖啡绝不画普通热气）。
   - 每次构思必须优先从 [interaction-playbook.md](./references/interaction-playbook.md) 的 **4 大趣味反转引擎** 中挑一个制造“意料之外、情理之中”的幽默或脑洞：
     1. **物理属性劫持（错用现实物体）**：把海平线当晾衣绳挂衣服、把墙上斜阴影当滑梯、把斑马线当琴键、把铁轨当长猫身；
     2. **正在发生的意外/抓现行（Caught-in-the-Act）**：红绿灯箱里的小人正偷偷爬出来、小动物正把真实物体当玩具扒拉、即将掉落/打翻的惊险瞬间；
     3. **荒诞反差冷幽默（Deadpan Absurdity）**：极简海面伸出一根歪斜潜望镜或浴缸拉链塞、高冷空间里藏着一本正经的怪诞违和物；
     4. **打破次元壁/光影叛逆（4th-Wall / Shadow Rebel）**：利用照片里的真实阴影、灯光或画幅边缘制造“影子自己活了/逃跑了”的反转。
   - 优先 8 大非人物方向，抽象小人 ≤15%；**严禁任何文字/字母/数字/签名**。

---

## Verbatim v8.3 Style Kernel (~175 Words — High Signal, Include Verbatim)

> Medium & Calibration: strictly ONE dry matte monochrome color (deep matte black fine-pen ink on light areas, or crisp matte off-white dip-pen ink on dark areas) directly over the untouched photograph. Use Image 2 ONLY as a non-semantic physical pen calibration sheet: draw fast, thin, open single sweeps leaving 60–75% of contours unclosed while borrowing real photo edges (`Launch`); include one visible lateral drift, one missed or displaced junction, dry ink skips (`断墨`), blunt stops, and tiny dark ink-pooling dots (`Loss`); concentrate delicate, wispy, slightly offset multi-pass pen retracing ONLY at ONE compact recognition knot (`Recovery`), plus at most one whisper-faint dry-charcoal grounding smudge.
>
> Form, Distortion & Scale: keep overall footprint at realistic world scale, linked to the real photo by a sweeping visual-leading extension when small, paired with 0–2 ultra-tiny (`1/6–1/10`) accents (total focal points <= 3). Enforce explicit anti-straightening distortion: 12–25° off-plumb tilt or elastic bend, extreme internal part-ratio contrast, conflicting mixed perspective, eccentric non-standard silhouette, and logical 3D solid-surface contact/occlusion.
>
> Reject: closed cartoon outlines, upright symmetry, polite realism, uniform hairy sketch lines, smooth Bezier curves, oversized giants, multiple colors, glow, text, signatures, and automatic line cleanup.

---

## Execution Workflow (with Mandatory Stroke-Budget & Deletion Gate — v8.5)

1. **Inspect Photo**: Identify the real subject, solid surfaces/occluding edges/shadows, and monochrome ink color (deep matte black vs. crisp matte off-white).
2. **One-Beat Wit + Stroke-Budget & Deletion Gate (根治封闭与细节过多的硬闸门)**:
   - **Compress to ONE Single Visual Punchline (`单拍冷幽默`)**: Pick 1 anti-cliché wit twist (Reality Hijack / Caught-in-the-Act / Deadpan Absurdity / 4th-Wall Shadow Rebel). **BAN multi-prop comic strips** (never stack 3+ actions or extra props like "climbing + rope + dropped key").
   - **Enumerate Exact Stroke Budget (≤ 5–8 Disconnected Marks Total)**: Do NOT describe a full anatomical body or complete object! Explicitly list the **exact 4–7 disconnected marks to draw** (e.g., Mark 1: one open brow arc; Mark 2: two tiny dots; Mark 3: two open stretched arm lines pinching a real shadow).
   - **Write Explicit Structural Deletion List (`点名删除清单`)**: Explicitly name every connecting body part/edge that **MUST NOT EXIST** (e.g., *DELETE torso, belly, closed face outline, legs, feet, mouth, and extra props — leave 100% untouched photo between the marks!*).
3. **Generate Once (Strict 2-Image Input)**:
   - **With image tool/subagent/MCP**: Attach **ONLY Image 1 (Base Photo) + Image 2 (`resources/style-refs/pen-calibration-sheet.png`)**, pass the Stroke-Budget + Explicit Deletion List + **Verbatim v8.3 Style Kernel** word-for-word, and enforce **"Generate ONCE and return immediately—no silent retries."**
   - **Without image tool**: Output the ready-to-paste v8.5 brief + the 2 image paths.
4. **Deliver**: Inspect via `read_file` and present concisely with 1–2 sentences.
