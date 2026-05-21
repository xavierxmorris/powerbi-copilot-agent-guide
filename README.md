# Power BI + GitHub Copilot Agent Mode — Practitioner's Guide

> **TL;DR** — Don't point GitHub Copilot Agent Mode at `.pbix` / `.pbit` files. Save your reports as **PBIP** (Power BI Project) with **TMDL** for the semantic model and **PBIR** for the report, commit that folder to GitHub, then let Copilot Agent Mode in VS Code edit it like normal source code. Sync back into the Power BI Service via **Fabric Git Integration**.

This guide validates and replaces an earlier circulating note with corrected facts as of **May 2026**, cross-checked against Microsoft Learn.

---

## 1. Why not PBIX / PBIT?

`.pbix` and `.pbit` are **ZIP packages** containing a compressed Analysis Services `DataModel` blob plus internal JSON/XML. To Git and to an LLM they are opaque binaries:

- ❌ No useful `git diff`
- ❌ Copilot Agent Mode cannot inspect or edit the model or report definition
- ✅ Only filesystem operations (move, rename, run scripts) work

Use PBIX/PBIT for end-user packaging and Desktop, **not** as the source-of-truth artefact.

---

## 2. The Power-BI-as-code stack

| Layer | Format | What it stores | Status (May 2026) |
|------|--------|----------------|--------------------|
| Project wrapper | **PBIP** (`.pbip` + folders) | Pointer + `*.SemanticModel/`, `*.Report/` folders | **Preview** on Microsoft Learn |
| Semantic model | **TMDL** (`.tmdl` files) | Tables, measures, relationships, roles, perspectives | TMDL language is GA; saving PBIP with TMDL is **Preview** |
| Report | **PBIR** (JSON files) | One JSON per visual / page / bookmark | Becoming default in Power BI Service **Jan 2026** and Power BI Desktop **Mar 2026**; opt-in via Preview features until then |

> ⚠️ The format works in production today and Microsoft Fabric Git Integration supports it — but the *PBIP save option*, *TMDL storage*, and *PBIR storage* are each still flagged as Preview features. Plan accordingly.

### Required Power BI Desktop preview toggles
**File → Options and settings → Options → Preview features:**
- ✅ `Power BI Project (.pbip) save option`
- ✅ `Store semantic model using TMDL format`
- ✅ `Store reports using enhanced metadata format (PBIR)` *(until default)*

Without these, you'll get binary `model.bim` (TMSL JSON) and a monolithic `report.json` — neither friendly to Copilot.

---

## 3. The three "Copilots" — don't confuse them

| Product | Where it runs | Edits repo files? | Licensing |
|---------|---------------|-------------------|-----------|
| **GitHub Copilot (Agent Mode)** | VS Code / GitHub | ✅ Yes — edits TMDL & PBIR JSON | GitHub Copilot license |
| **Copilot in Power BI Desktop** | Power BI Desktop UI | ❌ No — generates measures, visuals, summaries in-product | Fabric **F2+** or Premium **P1+** capacity with Copilot enabled |
| **Copilot in Fabric (workspace)** | fabric.microsoft.com | ❌ No — in-product chat, narratives, insights | Fabric **F2+** or Premium **P1+** capacity |

> 📌 **Correction to older guidance** circulating internally: Copilot in Fabric/Power BI no longer requires F64. Since April 2025 it works on **F2+**. F64+ still matters for free Power BI consumption by non-Pro users and for some Copilot workloads running natively without dedicated Copilot capacity.

---

## 4. Recommended workflow

```text
┌─ Power BI Desktop ──────────────────────────┐
│  File → Save As → Power BI Project (.pbip)  │
│  (TMDL + PBIR preview features ON)          │
└──────────────────┬──────────────────────────┘
                   │ git push
┌──────────────────▼──────────────────────────┐
│  GitHub repository                          │
│  ├─ Sales.pbip                              │
│  ├─ Sales.SemanticModel/  (TMDL)            │
│  ├─ Sales.Report/         (PBIR JSON)       │
│  └─ .github/copilot-instructions.md         │
└──────────────────┬──────────────────────────┘
                   │ VS Code + Copilot Agent Mode
┌──────────────────▼──────────────────────────┐
│  Agent edits TMDL/DAX, refactors PBIR,      │
│  generates measures, updates descriptions.  │
│  PR review → merge.                         │
└──────────────────┬──────────────────────────┘
                   │ Fabric Git Integration
┌──────────────────▼──────────────────────────┐
│  Fabric workspace (Source control pane)     │
│  Workspace user clicks "Update all" → live  │
└─────────────────────────────────────────────┘
```

> ⚠️ Fabric Git sync is **not automatic on push**. Workspace users (or a service principal) must update from the Source control pane. One workspace ↔ one branch. Dev/test/prod = three workspaces, three branches.

---

## 5. Gotchas to warn the team about

### PBIR
- Some report features still round-trip only via PBIR-Legacy (certain custom visuals, edge-case bookmarks, some `RegisteredResources` entries). Always reopen in Desktop after agent edits.
- `semanticModelDiagramLayout.json` and a few resource files are not safe to hand-edit during preview.

### TMDL
- **Indentation is structural** (YAML-like) — one bad indent breaks the parse. Tell the agent to preserve tab/space depth exactly.
- Identifiers with spaces require single quotes; references are case-sensitive.
- DAX measures are multi-line; agents commonly mangle line continuations.
- There's no native `tmdl lint`. Validate by opening in Tabular Editor 2/3 or Desktop before committing.

### Fabric Git Integration
- Workspace must have a **workspace identity** or service principal connected; user PATs don't drive the sync.
- Requires workspace **Admin/Member** + Git provider permissions.
- Only **cloud** Git providers: Azure DevOps, GitHub.com, GitHub Enterprise Cloud. Self-hosted GHES is not supported.
- Cross-tenant and some sovereign cloud scenarios have limits.
- Conflicts can be resolved in the Fabric Source-control UI (Accept incoming / Keep current) or on the Git side by creating a branch and merging — see Microsoft Learn "Resolve conflict in Git".

### Repository hygiene — `.gitignore`
Always exclude:
```
**/.pbi/localSettings.json
**/.pbi/cache.abf
```
These contain machine-local state and refresh cache. Note: `.pbi/editorSettings.json` is **shared** editor settings — commit it.

### Security
- PBIR JSON may capture **slicer values, filter conditions, and example data** — review before pushing to a public or shared repo.
- Credentials, gateway bindings, refresh schedules, sensitivity labels, and deployment-pipeline parameters live in the **Fabric workspace**, not Git.

---

## 6. What Copilot Agent Mode is good at on a PBIP repo

- ✏️ Adding/refactoring DAX measures across `*.SemanticModel/definition/tables/*.tmdl`
- 📝 Populating `description` properties on tables, columns, and measures (great for catalog quality)
- 🧮 Standardising measure naming and folder display paths
- 🎨 Tweaking PBIR visual JSON — labels, colours, formatting — at scale across pages
- ✅ Generating Best Practice Analyzer (BPA) rules and CI workflows
- 📚 Writing model documentation (`README` / `docs/`) from TMDL metadata
- 🔁 Bulk renames, deprecations, lineage refactors

What it is **not** good at: predicting whether the visual still renders, gateway-bound credentials, capacity planning, RLS testing. Always open Desktop / publish to a dev workspace to verify.

---

## 7. Sample artefacts in this repo

```
samples/
├── Sales.pbip                                  ← project pointer (illustrative)
├── Sales.SemanticModel/
│   └── definition/
│       ├── model.tmdl
│       └── tables/
│           └── Sales.tmdl                      ← example DAX measure in TMDL
├── Sales.Report/
│   └── definition/
│       ├── report.json                         ← PBIR root
│       └── pages/ReportSection1/
│           └── page.json
└── .github/
    └── workflows/
        └── powerbi-bpa.yml                     ← BPA check on PR
```

Plus:
- `.github/copilot-instructions.md` — repo-wide standards Copilot will honour
- `AGENTS.md` — same intent for compatible coding agents
- `.gitignore` — PBIP-aware excludes

---

## 8. Complementary tooling

| Tool | Role |
|------|------|
| **Tabular Editor 2** (free) / **3** (paid) | Author/validate TMDL, run Best Practice Analyzer |
| **`pbi-tools`** (community) | PBIX ↔ source conversion when PBIP migration isn't possible yet |
| **`fabric-cli`** (Microsoft, preview) | Scripted Fabric deployments / item management |
| **`semantic-link-labs`** / **Sempy** | Python-driven semantic model operations from notebooks |
| **Fabric Deployment Pipelines** | Promote dev → test → prod alongside Git |

---

## 9. EE / enterprise governance notes

For organisations standardising on this pattern:
1. Mandate PBIP + TMDL + PBIR for any report that requires code review, change history, or CI.
2. Keep PBIX in use only for end-user distribution and Desktop authoring.
3. Pair GitHub Enterprise with Fabric Git Integration; map one workspace per long-lived branch.
4. Encode standards in `.github/copilot-instructions.md` so every agent edit defaults to your conventions (see `/samples`).
5. Add BPA rules in CI to catch modelling violations the agent might introduce.
6. Treat the Fabric workspace as the **runtime**, not the source of truth. The repo is the source of truth.

---

## 10. Sources

- [Power BI Desktop projects (PBIP) overview](https://learn.microsoft.com/power-bi/developer/projects/projects-overview)
- [PBIP report folder](https://learn.microsoft.com/power-bi/developer/projects/projects-report)
- [PBIP semantic model folder](https://learn.microsoft.com/power-bi/developer/projects/projects-dataset)
- [TMDL overview](https://learn.microsoft.com/analysis-services/tmdl/tmdl-overview)
- [TMDL view in Power BI Desktop](https://learn.microsoft.com/power-bi/transform-model/desktop-tmdl-view)
- [Fabric Git Integration](https://learn.microsoft.com/fabric/cicd/git-integration/intro-to-git-integration)
- [Enable Copilot in Fabric](https://learn.microsoft.com/fabric/fundamentals/copilot-enable-fabric)
- [Fabric Copilot capacity (F2+)](https://learn.microsoft.com/fabric/enterprise/fabric-copilot-capacity)
- [GitHub Copilot custom instructions](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot)

---

*Validated against Microsoft Learn with GPT-5.5 and Claude Opus 4.7 (high reasoning) cross-checks. Last reviewed: May 2026.*
