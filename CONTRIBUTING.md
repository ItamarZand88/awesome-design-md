# Contributing to Awesome Design MD

Thanks for contributing.

This repository is a curated collection of DESIGN.md files extracted from popular websites, plus Claude Code skills that use them to generate UI.

## How to Contribute

### Improve an Existing DESIGN.md

If you notice issues with an existing file:

1. **Open an issue first** to describe what you'd like to change and get feedback from maintainers
2. Open the site's `DESIGN.md`
3. Compare against the live site
4. Fix incorrect hex values, missing tokens, or weak descriptions
5. Update the `preview.html` and `preview-dark.html` if your changes affect displayed tokens
6. Open a PR with before/after rationale

We cannot accept new DESIGN.md pull requests to maintain the quality of the existing collection.

### Improve a Skill

The Claude Code skills live in `.claude/skills/`. If you find a skill workflow that could be better:

1. **Open an issue first** describing the improvement
2. Edit the relevant `SKILL.md` file
3. Test the skill by running it in Claude Code with a realistic prompt
4. Open a PR explaining what changed and why

Skill improvements might include:
- Better handling of edge cases (partial redesigns, unusual tech stacks)
- Clearer instructions that produce more accurate output
- New output format support (for design-tokens skill)
- Improved quality checklist or verification steps

### Update the Catalog

If you modify a DESIGN.md, also update `design-md/_index.md` to reflect any changes to the design's category, theme, accent color, or description.

## License

By contributing, you agree your contributions are provided under the repository license terms.
