# Photo-to-Doodle Interaction Playbook v8.4 (笔触锁死 v8.3 · 新增反套路趣味脑洞引擎)

Always attach **ONLY 2 images** (Base Photo + `pen-calibration-sheet.png`) and paste the **Verbatim v8.3 Style Kernel** from `../SKILL.md` word-for-word.

---

## Anti-Cliché Wit & Surprise Engine (先毙掉第一个安全想法！)

**Rule #0 — Kill the First Safe Cliché**:
- ❌ Beach / Sea → kite, sailboat, seagull *(too predictable—ban!)*
- ❌ Street / Lamp / Traffic Light → hanging potted plant, book *(too safe—ban!)*
- ❌ Coffee / Drink → plain steam, spoon *(too boring—ban!)*

Instead, pick **1 of these 4 Wit Engines** to make the viewer smile or say *"wait, that's genius!"*:
1. **Reality Hijack (错用照片里的真实物理元素)**：
   - Treat the **razor-straight ocean horizon as a clothesline** (hanging 1–2 crooked garments/socks right off the horizon!) or a zipper;
   - Treat a **sharp diagonal wall shadow as a playground slide** or a cliff edge;
   - Treat **curved railway tracks as a 5× stretched cat's body**, or **crosswalk stripes as piano keys / a treadmill**.
2. **Caught-in-the-Act / Precarious Timing (正在发生的搞笑小意外)**：
   - The **little glowing figure inside a pedestrian traffic light climbing out of the box**;
   - A crooked creature caught stealing/poking/balancing a real object right on the brink of toppling.
3. **Deadpan Absurd Juxtaposition (一本正经的荒诞冷幽默)**：
   - A **crooked periscope or giant bathtub drain-plug chain** emerging from a moody minimalist ocean;
   - A deadpan eccentric creature doing something hilariously mundane in a dramatic architectural space.
4. **4th-Wall / Rebellious Shadow (破壁与叛逆影子)**：
   - Give a real object a **rebellious shadow** that doesn't match it (a cup's shadow turning into a cat, a pole's shadow running away), or have a crooked hand/claw reach in from outside the photo edge to flick a real switch/light.

## Non-Human Motif × Wit Matrix (非人物题材必须绑定脑洞反转，禁止静态摆拍！)

Never draw a static "pretty decoration" (no polite hanging plants, plain teacups, or safe sailboats). Every non-human motif MUST execute one of the 4 Wit Engines above (human figures ≤ 15%, never consecutive):
- **错用物体/道具（Reality-Hijacking Props）**：海平线夹歪袜子/晾衣夹、大海里的浴缸拉链塞或潜望镜、把斜阴影当滑梯的歪斜小滑板、把斑马线当琴键按下去的怪手；
- **抓现行的小动物（Mischievous Abstract Animals）**：把红绿灯箱当逗猫棒拍打的歪猫爪、偷拽路人影子的怪鸟、顺着铁轨拉长成列车的怪猫、从杯洞偷喝的扁头海鸟；
- **破壁的浮空怪手 / 叛逆影子（4th-Wall Hands & Rebellious Shadows）**：从画幅外伸手去拉海平线拉链/按红绿灯按钮、或者照片里真实物体的影子自己长出意外轮廓偷偷溜走；
- **越狱/活过来的画面内元素（Escaping Photo Elements）**：红绿灯箱里的发光小人正撑开灯箱往外爬、书封上的鱼跳出书页、路灯灯光被一根歪衣架吊起来。

---

## Compact v8.3 Brief Template (2-Image & Single-Pass)

```text
Task: Overlay a strictly single-color monochrome fine-physical-pen hand-drawn doodle onto the untouched base photograph.

Strict Execution Rule:
- Generate ONCE and return the saved file path immediately. Do NOT silently self-retry or create multiple variants.

Strict 2-Image Input Roles:
- Image 1 (Base Photo — PRESERVE 100%): <ABSOLUTE_PATH_TO_USER_PHOTO>
  Keep the photograph completely intact. Draw only a dry, matte 2D fine-pen layer on top.
- Image 2 (Non-Semantic Pen Calibration Sheet ONLY): <SKILL_DIR>/resources/style-refs/pen-calibration-sheet.png
  Controls ONLY physical pen behavior (fast drifting sweeps, missed junctions, dry breaks, ink pooling at stops, localized retracing at one knot). Ignore all shapes/positions in the sheet.

Concise One-Beat Scene Plan (Stroke-Budget & Deletion Gate — v8.5):
- Ink Color: Strictly ONE dry matte color — <Deep Matte Black Fine-Pen Ink / Crisp Matte Off-White Dip-Pen Ink>.
- One-Beat Visual Punchline (NO multi-prop comic strips!): <1 sentence witty interaction using one of the 4 Wit Engines.>
- Exact Stroke Budget (ONLY 4–7 Disconnected Marks Total — DO NOT ADD EXTRA PARTS):
  1. <Mark 1: e.g., 1 broken open upper arc...>
  2. <Mark 2: e.g., 2 tiny deadpan dot eyes...>
  3. <Mark 3: e.g., 1–2 open elongated lines reaching out to tug a real shadow/edge...>
  (Include exact gaze/orientation, 12–25° tilt/distortion, and ONE compact recognition knot for localized retracing.)
- EXPLICIT DELETION LIST (MUST NOT EXIST — LEAVE 100% UNTOUCHED PHOTO HERE):
  - DELETE <e.g., entire torso, belly, back, closed head/face outline, mouth, legs, feet, fingers, extra props>.

[PASTE VERBATIM v8.3 STYLE KERNEL FROM SKILL.md HERE WORD-FOR-WORD]

Output:
- Generate ONCE and return the exact saved file path.
```
