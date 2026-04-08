# awesome-design-md

Curated collection of 58 DESIGN.md files + Claude Code skills for generating UI that matches real-world design systems.

## Structure

- `design-md/` — Design system reference files (58 brands)
- `design-md/_index.md` — Catalog of all available designs with metadata
- `.claude/skills/` — Claude Code skills for working with designs

## Key Conventions

- DESIGN.md files follow a strict 9-section format (Visual Theme, Colors, Typography, Components, Layout, Depth, Do's/Don'ts, Responsive, Agent Prompt Guide)
- Design directory names are lowercase, matching the brand/site (e.g., `stripe`, `linear.app`, `x.ai`)
- All color values are hex codes with backtick formatting: `#hex`
- Typography hierarchies are complete markdown tables with Size, Weight, Line Height, and Letter Spacing columns
- Each design directory contains: `DESIGN.md`, `README.md`, `preview.html`, `preview-dark.html`

## Available Skills

| Skill | Purpose |
|-------|---------|
| `build-ui` | Generate new UI from a design system |
| `redesign` | Restyle existing code to match a design system |
| `create-design-md` | Author new DESIGN.md files |
| `design-tokens` | Extract CSS vars, Tailwind config, or theme objects from a DESIGN.md |
