<div align="center">

# design-skills

**Claude Code skills that turn real-world design systems into pixel-perfect UI.**

58 curated design systems from Apple, Stripe, Linear, Vercel, Airbnb, Tesla and more — ready to use as Claude Code skills.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Design Systems](https://img.shields.io/badge/Design%20Systems-58-10b981?style=flat)
![Claude Skills](https://img.shields.io/badge/Claude%20Skills-4-7c3aed?style=flat)

</div>

---

## What is this?

Tell Claude Code **"build me a landing page like Stripe"** — and it actually builds one that matches Stripe's design system. Exact colors, typography, shadows, spacing, and component patterns.

This works because each design system is captured in a **DESIGN.md** file — a plain-text document containing the complete visual DNA of a brand: hex values, font hierarchies, shadow systems, spacing scales, component specs, and design guardrails. Claude reads these files and applies them precisely.

This repo packages 58 of these files with 4 Claude Code skills that know how to use them.

## Quick Start

```bash
# Clone into your project
git clone https://github.com/ItamarZand88/design-skills.git

# Copy the skills and design references into your project
cp -r design-skills/.claude/ your-project/.claude/
cp -r design-skills/design-md/ your-project/design-md/
```

Then just talk to Claude Code naturally:

```
> Build me a pricing page in Stripe's style
> Redesign my dashboard to look like Linear
> Give me Tailwind tokens from Apple's design system
> Create a DESIGN.md for my own app
```

The skills trigger automatically based on your prompt — no slash commands needed.

## Skills

| Skill | What it does | Example |
|-------|-------------|---------|
| **build-ui** | Generate new UI from any of the 58 design systems | *"Build a hero section like Apple"* |
| **redesign** | Restyle existing code to match a brand | *"Make my app look like Notion"* |
| **create-design-md** | Author a new DESIGN.md for any site or custom design | *"Create a DESIGN.md for my startup"* |
| **design-tokens** | Extract CSS variables, Tailwind config, or theme objects | *"Give me Vercel's design as CSS custom properties"* |

## How it works

Each DESIGN.md captures a complete design system in 9 sections:

| Section | What it captures |
|---------|-----------------|
| Visual Theme & Atmosphere | Mood, philosophy, key visual characteristics |
| Color Palette & Roles | Every color with hex value and semantic role |
| Typography Rules | Font families, complete size/weight/line-height hierarchy |
| Component Stylings | Buttons, cards, inputs, nav — with all states |
| Layout Principles | Spacing scale, grid system, whitespace approach |
| Depth & Elevation | Shadow definitions, surface hierarchy |
| Do's and Don'ts | Design guardrails that make it feel authentic |
| Responsive Behavior | Breakpoints, touch targets, collapsing strategy |
| Agent Prompt Guide | Quick reference for fast component generation |

The skills read these files on demand — they load the catalog first (`design-md/_index.md`), then load only the specific DESIGN.md you need (~15-20KB each, not all 894KB at once).

## Works without Claude Code too

Just copy any DESIGN.md into your project root:

```bash
cp design-skills/design-md/stripe/DESIGN.md ./DESIGN.md
```

Any AI coding agent that reads project files (Cursor, Windsurf, Copilot, Google Stitch) will pick it up.

## All 58 Design Systems

### AI & Machine Learning
| Design | Style |
|--------|-------|
| [Claude](design-md/claude/DESIGN.md) | Warm terracotta, parchment canvas, editorial serif |
| [Cohere](design-md/cohere/DESIGN.md) | Vibrant gradients, data-rich dashboard aesthetic |
| [ElevenLabs](design-md/elevenlabs/DESIGN.md) | Dark cinematic UI, audio-waveform aesthetics |
| [MiniMax](design-md/minimax/DESIGN.md) | Bold dark interface with neon accents |
| [Mistral AI](design-md/mistral.ai/DESIGN.md) | French-engineered minimalism, orange-toned |
| [Ollama](design-md/ollama/DESIGN.md) | Terminal-first, monochrome simplicity |
| [OpenCode AI](design-md/opencode.ai/DESIGN.md) | Developer-centric dark theme |
| [Replicate](design-md/replicate/DESIGN.md) | Clean white canvas, code-forward |
| [RunwayML](design-md/runwayml/DESIGN.md) | Cinematic dark UI, media-rich layout |
| [Together AI](design-md/together.ai/DESIGN.md) | Technical, blueprint-style design |
| [VoltAgent](design-md/voltagent/DESIGN.md) | Void-black canvas, emerald accent |
| [xAI](design-md/x.ai/DESIGN.md) | Stark monochrome, futuristic minimalism |

### Developer Tools & Platforms
| Design | Style |
|--------|-------|
| [Cursor](design-md/cursor/DESIGN.md) | Sleek dark interface, gradient accents |
| [Expo](design-md/expo/DESIGN.md) | Dark theme, tight letter-spacing, code-centric |
| [Linear](design-md/linear.app/DESIGN.md) | Ultra-minimal, precise, indigo accent |
| [Lovable](design-md/lovable/DESIGN.md) | Playful gradients, friendly dev aesthetic |
| [Mintlify](design-md/mintlify/DESIGN.md) | Clean, green-accented, reading-optimized |
| [PostHog](design-md/posthog/DESIGN.md) | Playful branding, developer-friendly |
| [Raycast](design-md/raycast/DESIGN.md) | Sleek dark chrome, vibrant gradient accents |
| [Resend](design-md/resend/DESIGN.md) | Minimal dark theme, monospace accents |
| [Sentry](design-md/sentry/DESIGN.md) | Dark dashboard, data-dense, pink-purple accent |
| [Supabase](design-md/supabase/DESIGN.md) | Dark emerald theme, code-first |
| [Superhuman](design-md/superhuman/DESIGN.md) | Premium dark UI, keyboard-first, purple glow |
| [Vercel](design-md/vercel/DESIGN.md) | Black and white precision, Geist font |
| [Warp](design-md/warp/DESIGN.md) | Modern terminal, dark IDE-like, block-based |
| [Zapier](design-md/zapier/DESIGN.md) | Warm orange, friendly illustration-driven |

### Infrastructure & Cloud
| Design | Style |
|--------|-------|
| [ClickHouse](design-md/clickhouse/DESIGN.md) | Yellow-accented, technical documentation style |
| [Composio](design-md/composio/DESIGN.md) | Modern dark with colorful integration icons |
| [HashiCorp](design-md/hashicorp/DESIGN.md) | Enterprise-clean, black and white |
| [MongoDB](design-md/mongodb/DESIGN.md) | Green leaf branding, developer docs focus |
| [Sanity](design-md/sanity/DESIGN.md) | Red accent, content-first editorial layout |
| [Stripe](design-md/stripe/DESIGN.md) | Signature purple, weight-300 elegance, blue-tinted shadows |

### Design & Productivity
| Design | Style |
|--------|-------|
| [Airtable](design-md/airtable/DESIGN.md) | Colorful, friendly, structured data aesthetic |
| [Cal.com](design-md/cal/DESIGN.md) | Clean neutral UI, developer-oriented simplicity |
| [Clay](design-md/clay/DESIGN.md) | Organic shapes, soft gradients, art-directed |
| [Figma](design-md/figma/DESIGN.md) | Vibrant multi-color, playful yet professional |
| [Framer](design-md/framer/DESIGN.md) | Bold black and blue, motion-first |
| [Intercom](design-md/intercom/DESIGN.md) | Friendly blue palette, conversational UI |
| [Miro](design-md/miro/DESIGN.md) | Bright yellow accent, infinite canvas aesthetic |
| [Notion](design-md/notion/DESIGN.md) | Warm minimalism, serif headings, soft surfaces |
| [Pinterest](design-md/pinterest/DESIGN.md) | Red accent, masonry grid, image-first |
| [Webflow](design-md/webflow/DESIGN.md) | Blue-accented, polished marketing aesthetic |

### Fintech & Crypto
| Design | Style |
|--------|-------|
| [Coinbase](design-md/coinbase/DESIGN.md) | Clean blue identity, trust-focused |
| [Kraken](design-md/kraken/DESIGN.md) | Purple-accented dark UI, data-dense dashboards |
| [Revolut](design-md/revolut/DESIGN.md) | Sleek dark, gradient cards, fintech precision |
| [Wise](design-md/wise/DESIGN.md) | Bright green accent, friendly and clear |

### Enterprise & Consumer
| Design | Style |
|--------|-------|
| [Airbnb](design-md/airbnb/DESIGN.md) | Warm coral, photography-driven, rounded UI |
| [Apple](design-md/apple/DESIGN.md) | Premium white space, SF Pro, cinematic imagery |
| [IBM](design-md/ibm/DESIGN.md) | Carbon design system, structured blue palette |
| [NVIDIA](design-md/nvidia/DESIGN.md) | Green-black energy, technical power aesthetic |
| [SpaceX](design-md/spacex/DESIGN.md) | Stark black and white, full-bleed imagery |
| [Spotify](design-md/spotify/DESIGN.md) | Vibrant green on dark, bold type |
| [Uber](design-md/uber/DESIGN.md) | Bold black and white, tight type, urban energy |

### Car Brands
| Design | Style |
|--------|-------|
| [BMW](design-md/bmw/DESIGN.md) | Dark premium surfaces, German engineering aesthetic |
| [Ferrari](design-md/ferrari/DESIGN.md) | Chiaroscuro editorial, Ferrari Red accents |
| [Lamborghini](design-md/lamborghini/DESIGN.md) | True black cathedral, gold accent |
| [Renault](design-md/renault/DESIGN.md) | Vivid aurora gradients, zero-radius buttons |
| [Tesla](design-md/tesla/DESIGN.md) | Radical subtraction, cinematic photography |

## What is DESIGN.md?

[DESIGN.md](https://stitch.withgoogle.com/docs/design-md/overview/) is a concept from Google Stitch — a plain-text design system document optimized for AI agents. Like how `AGENTS.md` tells coding agents *how to build*, `DESIGN.md` tells them *how things should look*.

The DESIGN.md files in this repo were extracted from real production websites. They capture publicly visible CSS values, not proprietary assets.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- **Improve existing designs** — Fix wrong colors, missing tokens, weak descriptions
- **Improve skills** — Better workflows, edge cases, output formats
- **Report issues** — Let us know if something looks off

## Credits

Design system files originally curated by the [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) project. Claude Code skills architecture and tooling by [@ItamarZand88](https://github.com/ItamarZand88).

## License

MIT — see [LICENSE](LICENSE)
