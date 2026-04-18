# Financial Advisor Skills

A Claude Code plugin that turns foundational finance and investing books into callable skills.

Instead of re-reading the book every time you want to apply its frameworks, invoke a slash command and get the distilled reference material loaded into context — structured, scannable, and dense.

## Skills included

| Skill | Book | Author |
|---|---|---|
| `/psychology-of-money` | *The Psychology of Money* (2020) | Morgan Housel |
| `/art-of-spending-money` | *The Art of Spending Money* (2025) | Morgan Housel |
| `/most-important-thing` | *The Most Important Thing* (2011) | Howard Marks |

Each skill is a ~500-line SKILL.md covering every chapter's core framework, organized into modular components with tables, checklists, and a "when to use which piece" footer.

## Install

```bash
# From Claude Code
/plugin marketplace add chefjefff/financial-advisor-skills
/plugin install financial-advisor-skills
```

Or clone locally:

```bash
git clone https://github.com/chefjefff/financial-advisor-skills.git
# Then inside Claude Code:
/plugin install /path/to/financial-advisor-skills
```

## Usage

```
# Load the full framework into context
/psychology-of-money

# Then ask a question — Claude reasons using the book's frameworks
"I just got a $50K bonus. How should I think about this?"
```

## Philosophy

These are **raw book distillations** — faithful reference cards, not advisor scripts or client-facing overlays. Same pattern as `/mochary-method` or `/founding-sales`: the book, structured for recall.

Frameworks are paraphrased in our own words; direct quotes are used sparingly (<15% of content) and always attributed. Original books are **not** included in this repo — support the authors by buying their work.

## Adding new books

Each skill lives at `plugins/financial-advisor-skills/skills/<slug>/SKILL.md`. Follow the pattern of the existing three:

1. Frontmatter with `name` + `description` (description drives auto-discovery and search)
2. Source attribution line
3. Short thesis paragraph
4. At-a-glance overview
5. 5–9 modular components, each with tables/checklists
6. "When to use which piece" footer table

Then update the skill table in `README.md` and `plugins/financial-advisor-skills/CLAUDE.md`.

## License

MIT for the skill distillations themselves. The underlying books are © their respective authors and publishers — buy them.
