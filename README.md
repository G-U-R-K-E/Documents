# G.U.R.K.E Documents

[![Docs: English](https://img.shields.io/badge/Docs-English-2563EB?style=flat-square)](guidelines/coding-standards.md)
[![Conventional Commits](https://img.shields.io/badge/Commits-Conventional-FE5196?style=flat-square)](guidelines/git-and-commits.md)
[![Reference: Vienna 2026](https://img.shields.io/badge/Payroll%20Reference-Vienna%202026-0F766E?style=flat-square)](#reference-sources)

Central documentation, engineering guidelines, reference materials, and changelogs for the G.U.R.K.E payroll project.

## Contents

| Path | Description |
| --- | --- |
| [`guidelines/coding-standards.md`](guidelines/coding-standards.md) | Language, docstring, Python/FastAPI, TypeScript/React, REST, security, and test standards |
| [`guidelines/git-and-commits.md`](guidelines/git-and-commits.md) | Branching, Conventional Commits, checkpoint commits, and PR rules |
| [`guidelines/changelog-policy.md`](guidelines/changelog-policy.md) | Format and rules for contributor and AI agent changelogs |
| [`changelogs/`](changelogs/README.md) | Central per-contributor and per-session AI changelogs across all repositories |
| [`docs/`](docs/project-plan/index.html) | Project plan drafts (PDF and modular HTML) and technical design specifications |
| [`docs/data-model.md`](docs/data-model.md) | Complete SQLite relational schema, constraints, and historization rules |
| [`docs/api-contract.md`](docs/api-contract.md) | Complete REST API v1 specification, layer signatures, and JSON examples |
| [`docs/oop-gof-design.md`](docs/oop-gof-design.md) | GoF-23 design patterns, SOLID rationale, and legacy refactoring plan |
| `Input/` | Original project brief and Vienna 2026 reference PDFs (read-only) |
| [`gurke.code-workspace`](gurke.code-workspace) | Multi-root VS Code / Antigravity workspace loading all three repositories |

## Reference Sources

Files in `Input/` are original teaching documents. Keep their filenames and contents untouched, and respect their copyright outside this project.

| File | Scope |
| --- | --- |
| `Input/LV_Projektbeschreibung_2026_2027.pdf` | Project brief, scope, milestones, and acceptance criteria |
| `Input/Extra/Lohnverrechnung_Wien_2026.pdf` | Slides covering the seven Vienna 2026 calculation examples |
| `Input/Extra/776;r_die_Praxis_2026.pdf` | 2026 payroll values and monthly wage tax table |
| `Input/Extra/Abrechnungsformular.pdf` | Payslip layout template |

## Other Repositories

- [Gurke-Deploy](https://github.com/G-U-R-K-E/Gurke-Deploy) (application code, tests, and Ruff config)
- [.github](https://github.com/G-U-R-K-E/.github) (organization profile, `CONTRIBUTING.md`, and PR template)
