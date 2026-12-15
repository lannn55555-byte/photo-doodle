# photo-doodle (照片融合手绘插画 Skill · v7.5)

An AI Agent Skill that transforms any user-uploaded photograph into a **monochrome, fountain-pen-dominant × dry-chalk hand-drawn mixed-media artwork**—preserving the original photograph 100% while overlaying an eccentric, boldly distorted, ultra-sparse interactive illustration with **zero text**.

## Style Highlights (v7.5)
- **Strict Single Monochrome Color**: Deep matte black ink + charcoal chalk on light photos, or crisp matte off-white dip-pen ink + dry chalk on dark photos (zero multi-color clutter).
- **Fountain-Pen Dominant (75–80%) × Dry Chalk (20–25%)**: Clearly separates **open, unclosed primary recognition lines** (60–75% un-drawn negative space + borrowed photo edges) from **needle-fine (`1/3–1/4` width), wispy multi-pass fountain-pen drafting hairlines**, accented by subtle powdery dry-chalk rubbed shadows.
- **Eccentric Authorial Distortion & Dynamic Viewpoints**: Anti-clip-art, non-standard stretched/skewed silhouettes, dynamic camera angles (front, side, top-down, low-angle), and natural partial occlusion behind real objects in the photograph.
- **Strict Visual Hierarchy**: 1 primary hero subject + at most 1–2 ultra-tiny supporting accents (total visual focal points ≤ 3) with extreme big-vs-tiny scale contrast.
- **Single-Pass Anti-Quota-Burn**: Generates 1 finished image directly per request with no silent background retries.

## Repository Structure

```text
photo-doodle-skill/
├── README.md
└── skills/
    └── photo-doodle/
        ├── SKILL.md
        ├── references/
        │   ├── style-bible.md
        │   └── interaction-playbook.md
        └── resources/
            └── style-refs/
                ├── ref-07-zen-dog-leash.jpg
                ├── ref-08-lepont-distort.png
                ├── ref-09-zero-crooked-objects.png
                ├── ref-10-authorial-weird-shape.jpg
                ├── ref-11-rubbery-eccentric.jpg
                └── ...
```

## Installation for Any Agent

Clone this repository and copy `skills/photo-doodle/` into your agent's skills directory:

- **Antigravity (Workspace)**: `<workspace>/.agents/skills/photo-doodle/`
- **Antigravity (Global)**: `~/.gemini/config/skills/photo-doodle/`
- **Codex**: `<workspace>/.agents/skills/photo-doodle/` or `~/.codex/skills/photo-doodle/`
- **Claude Code**: `<workspace>/.claude/skills/photo-doodle/` or `~/.claude/skills/photo-doodle/`
- **Cursor**: `<workspace>/.cursor/skills/photo-doodle/` or `~/.cursor/skills/photo-doodle/`

> **Note for agents without a built-in image generator**: If your agent has an image-generation/editing MCP or subagent, it will generate the finished image directly. Otherwise, it outputs the complete, ready-to-paste v7.5 brief and the exact 3 image paths (base photo + 2 style references).

## Usage
Simply upload any photo and ask:
- `帮我给这张照片融合手绘插画` / `加个手绘涂鸦互动` / `photo doodle`
- Want to pick from multiple ideas first? Add `先给我几个创意方案`.
