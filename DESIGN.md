# tucaf design notes

These design notes explain why tucaf keeps its alt score report sorted, small and free of runtime dependencies.

Scope: alt score for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Setext headings (underlined with === or ---) are easy to miss with a regex, so the parser treats that case explicitly.
