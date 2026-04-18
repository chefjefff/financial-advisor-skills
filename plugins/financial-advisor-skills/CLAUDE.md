# Financial Advisor Skills

A Claude Code plugin that turns finance and investing books into instantly-callable skills.

Each skill is a dense, scannable distillation of a single book — frameworks, mental models, and decision heuristics you can tap with a slash command instead of re-reading the whole book.

## Available skills

| Skill | Book | Author | Year | Use for |
|---|---|---|---|---|
| `/psychology-of-money` | The Psychology of Money | Morgan Housel | 2020 | Behavioral finance, relationship with money, long-term wealth |
| `/art-of-spending-money` | The Art of Spending Money | Morgan Housel | 2025 | Spending philosophy, lifestyle inflation, "rich life" design |
| `/most-important-thing` | The Most Important Thing | Howard Marks | 2011 | Value investing, risk, second-level thinking, market cycles |

## How to use

Invoke any skill by name in Claude Code — e.g. `/psychology-of-money` — and Claude will load the full framework as reference context. Ask a question afterwards (e.g. "how should I think about this bonus?") and Claude will reason using the book's frameworks.

Skills are pure reference distillations. No advisor-specific overlay, no client scripts — they're the books, structured for recall.

## Source attribution

All skills paraphrase the authors' frameworks with sparing direct quotes (<15%) and explicit source lines at the top of each SKILL.md. Original books are not bundled with this plugin — buy them, the authors deserve it.
