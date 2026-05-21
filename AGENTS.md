# AGENTS.md

This repository follows the standards in [`.github/copilot-instructions.md`](.github/copilot-instructions.md).

Any agent (GitHub Copilot, Copilot Coding Agent, Cursor, Aider, etc.) editing this repo must:

1. Treat **TMDL whitespace as structural** — preserve indentation exactly.
2. Add/keep `description` on every measure, table, and column.
3. Use the measure naming convention `Domain_PascalCase` (e.g. `Sales_TotalRevenue`).
4. Never introduce calculated columns; use measures or Power Query.
5. Never commit machine-local files under `*.pbi/`.
6. Open changes as a PR; do not push directly to `main`.
7. When PBIR JSON is edited, list every page and visual affected in the PR description.

See the full ruleset in `.github/copilot-instructions.md`.
