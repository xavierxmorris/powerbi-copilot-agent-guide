# Power BI repo — Copilot agent standards

You are editing a **Power BI Project (PBIP)** repository. The semantic model is stored as **TMDL** under `*.SemanticModel/definition/`. The report is stored as **PBIR** JSON under `*.Report/definition/`.

## TMDL editing rules
- **Preserve indentation exactly.** TMDL is whitespace-structural (YAML-like). Use tabs as already present in the file. One bad indent breaks the parse.
- Identifiers containing spaces or special characters must be wrapped in single quotes: `'Sales Order'`.
- Object references are **case-sensitive**.
- Multi-line DAX expressions begin with `=` on the line after the property name and continue indented.

## Semantic model conventions
- All **measures**, **tables**, and **columns** must have a non-empty `description` property.
- Measure names: `PascalCase`, domain-prefixed (`Sales_`, `Fin_`, `Ops_`). Example: `Sales_TotalRevenue`.
- No **calculated columns**. Use measures or Power Query (M) instead.
- Every table must have a `displayFolder` set for its measures (e.g. `KPIs\Revenue`).
- Hidden helper tables/columns must be flagged `isHidden: true` and have a description explaining why.
- Format DAX in the daxformatter.com style: multi-line, tab indent, function names UPPERCASE.

## PBIR (report) conventions
- Visual titles must use the report-wide title text style (don't override locally).
- Don't bake slicer values, filter conditions, or example data into committed PBIR JSON unless intentional.
- Page display names use Title Case.
- Bookmarks must have a `displayName` that describes the captured state, not "Bookmark 1".

## Things you must NOT do
- Do not edit `*.pbi/localSettings.json`, `*.pbi/cache.abf`, or `*.pbi/editorSettings.json` — these are excluded from Git and machine-local.
- Do not invent new dependencies (custom visuals, external libraries) without an issue/PR discussion.
- Do not modify `semanticModelDiagramLayout.json` or `RegisteredResources/` by hand — round-trip via Power BI Desktop instead.
- Do not commit secrets, connection strings, gateway credentials, or service principal IDs.

## Validation expectations
After any edit, the agent should:
1. Confirm the affected TMDL files still parse (look for matching indent and balanced blocks).
2. Note any DAX measures touched so the reviewer can validate in Tabular Editor / Desktop.
3. List the visuals or pages affected if PBIR JSON was changed.
4. If a Best Practice Analyzer (BPA) CI workflow exists, expect it to run on PR.

## Preferred refactors
- Adding measures, descriptions, display folders, format strings.
- Standardising naming.
- Generating model/measure documentation in `docs/`.
- Adding/refining BPA rules under `.bpa/`.
- Tweaking PBIR visual formatting at scale across pages.
