# photo-doodle (照片融合手绘插画 Skill · v8.3)

An AI Agent Skill that transforms any user-uploaded photograph into a **strictly single-color monochrome, fine-physical-pen hand-drawn mixed-media artwork**—preserving the original photograph 100% while overlaying 1 realistic-world-scale, boldly distorted interactive doodle with **zero text**.

## What Makes v8.3 Reliable
- **Clean 2-Image Input (Zero Reference Leakage)**: Passes ONLY the user's base photo + a non-semantic physical pen calibration sheet (`ref-12-pen-calibration.png`), eliminating pose hijacking and closed cartoon-outline leakage from concrete character references.
- **High-Signal ~175-Word Verbatim Kernel**: Lean, zero-bloat instructions that keep full model attention on physical pen texture, open negative space, exact gaze/interaction, and distortion.
- **Physical Fine-Pen Tempo (`Launch → Loss → Recovery`)**: Fast open sweeps leaving 60–75% unclosed negative space & borrowing photo edges (`Launch`), visible drift / missed junctions / dry breaks / ink-pooling stop dots (`Loss`), and localized multi-pass retracing ONLY at ONE compact recognition knot (`Recovery`).
- **Realistic World Scale + Anti-Straightening Distortion + Visual-Leading Extension**: Believable object footprint with explicit 12–25° tilt/bend, extreme internal part-ratio contrast, logical 3D occlusion, and a sweeping physical extension linking small heroes into the real photo.
- **Strict Hierarchy & Single-Pass Anti-Quota-Burn**: Strictly 1 hero group + 0–2 ultra-tiny accents (`1/6–1/10` scale, total focal points ≤ 3), generated in a single pass with no silent retries.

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
                └── ref-12-pen-calibration.png  # Active runtime calibration sheet (non-semantic)
```

## Installation for Any Agent

Clone this repository and copy `skills/photo-doodle/` into your agent's skills directory:

- **Antigravity (Workspace)**: `<workspace>/.agents/skills/photo-doodle/`
- **Antigravity (Global)**: `~/.gemini/config/skills/photo-doodle/`
- **Codex**: `<workspace>/.agents/skills/photo-doodle/` or `~/.codex/skills/photo-doodle/`
- **Claude Code**: `<workspace>/.claude/skills/photo-doodle/` or `~/.claude/skills/photo-doodle/`
- **Cursor**: `<workspace>/.cursor/skills/photo-doodle/` or `~/.cursor/skills/photo-doodle/`

> **Note for agents without a built-in image generator**: If your agent has an image-generation/editing MCP or subagent, it will generate the finished image directly in a single pass. Otherwise, it outputs the complete, ready-to-paste v8.3 brief and the 2 image paths (base photo + calibration sheet).

## Usage
Simply upload any photo and ask:
- `帮我给这张照片融合手绘插画` / `加个手绘涂鸦互动` / `photo doodle`
- Want to pick from multiple ideas first? Add `先给我几个创意方案`.
