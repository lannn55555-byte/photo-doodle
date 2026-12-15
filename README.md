# photo-doodle (照片融合手绘插画 Skill · v8.2)

An AI Agent Skill that transforms any user-uploaded photograph into a **strictly single-color monochrome, fine-physical-pen hand-drawn mixed-media artwork**—preserving the original photograph 100% while overlaying 1 realistic-world-scale, boldly distorted interactive doodle with **zero text**.

## Style Highlights (v8.2)
- **Strict Single Monochrome Color**: Deep matte black fine-pen ink (light areas) or crisp matte off-white dip-pen ink (dark areas) with ≤20% subtle dry-charcoal grounding—zero multi-color clutter.
- **Physical Fine-Pen Behavior (`Launch → Loss → Recovery`)**: Calibrated with a non-semantic pen-stroke sheet (`ref-12-pen-calibration.png`)—fast open structural sweeps (`Launch`), visible lateral drift / missed junctions / dry breaks / minor ink pooling (`Loss`), and localized multi-pass retracing concentrated ONLY at ONE compact recognition knot (`Recovery`).
- **Realistic World Scale + Mandatory Anti-Straightening Distortion**: Keeps overall object footprint believable relative to real furniture/architecture while enforcing explicit geometric violations (12–25° off-plumb tilt/bend, extreme internal part-ratio contrast, and conflicting mixed perspective) + logical 3D solid-surface occlusion.
- **Visual-Leading Extensions & Strict Hierarchy**: Strictly 1 primary hero group (hero + optional sweeping visual-leading extension linking small heroes into the photo's main real object) + 0–2 ultra-tiny supporting accents (`1/6–1/10` scale, total focal points ≤ 3).
- **Single-Pass Anti-Quota-Burn**: Generates 1 finished image directly per request with no silent background retries.

## Repository Structure

```text
photo-doodle/
├── README.md
└── skills/
    └── photo-doodle/
        ├── SKILL.md
        ├── references/
        │   ├── style-bible.md
        │   └── interaction-playbook.md
        └── resources/
            └── style-refs/
                ├── ref-12-pen-calibration.png       # Image 2: non-semantic physical pen calibration sheet
                ├── ref-09-zero-crooked-objects.png  # Image 3: skewed/crooked vessels & objects
                ├── ref-10-authorial-weird-shape.jpg # Image 3: eccentric deadpan authorial shapes
                ├── ref-11-rubbery-eccentric.jpg     # Image 3: rubbery eccentric proportions
                ├── ref-08-lepont-distort.png        # Image 3: elastic stretched silhouettes
                ├── ref-07-zen-dog-leash.jpg         # Archive: Zen negative-space economy reference
                └── ref-06-broken-ink-cafe.jpg       # Archive: broken-ink pressure contrast reference
```

## Installation for Any Agent

Clone this repository and copy `skills/photo-doodle/` into your agent's skills directory:

- **Antigravity (Workspace)**: `<workspace>/.agents/skills/photo-doodle/`
- **Antigravity (Global)**: `~/.gemini/config/skills/photo-doodle/`
- **Codex**: `<workspace>/.agents/skills/photo-doodle/` or `~/.codex/skills/photo-doodle/`
- **Claude Code**: `<workspace>/.claude/skills/photo-doodle/` or `~/.claude/skills/photo-doodle/`
- **Cursor**: `<workspace>/.cursor/skills/photo-doodle/` or `~/.cursor/skills/photo-doodle/`

> **Note for agents without a built-in image generator**: If your agent has an image-generation/editing MCP or subagent, it will generate the finished image directly in a single pass. Otherwise, it outputs the complete, ready-to-paste v8.2 brief and the exact 3 image paths (base photo + 2 style references).

## Usage
Simply upload any photo and ask:
- `帮我给这张照片融合手绘插画` / `加个手绘涂鸦互动` / `photo doodle`
- Want to pick from multiple ideas first? Add `先给我几个创意方案`.
