# Changelog - @PaulHinterbauer

## 2026-12-10 - Prioritize Updated Project Brief in Agent Guides

- **Repository:** `Documents` (`main`), `Gurke-Deploy` (`main`), `.github` (`main`)
- **Commits:** `Documents`: `5096bbb`; `Gurke-Deploy`: `6dad31a`; `.github`: `cff03d2`
- **Agent Log:** [`2026-12-10_1130_PaulHinterbauer_prefer-updated-brief.md`](../agent/2026-12-10_1130_PaulHinterbauer_prefer-updated-brief.md)

### Changed
- Updated `Documents/AGENTS.md` and `Gurke-Deploy/AGENTS.md` so AI agents must always read both `Input/Verbesserte_Angabe.pdf` and `Input/LV_Projektbeschreibung_2026_2027.pdf`, preferring `Verbesserte_Angabe.pdf` whenever the two briefs overlap or differ.
- Updated `Documents/README.md`, `Gurke-Deploy/README.md`, and `.github/CONTRIBUTING.md` to list `Input/Verbesserte_Angabe.pdf` as the primary project brief alongside `Input/LV_Projektbeschreibung_2026_2027.pdf`.

## 2026-12-04 - Add Technical Design Specifications & Shorten Project Plan

- **Repository:** `Documents` (`docs/technical-specs`), `.github` (`docs/clean-ai-markers`), `Gurke-Deploy` (`docs/clean-ai-markers`)
- **Commits:** `Documents`: `34884d8`, `5cb128a`; `.github`: `fe1566b`; `Gurke-Deploy`: `e6e4813`
- **Agent Log:** [`2026-12-04_1926_PaulHinterbauer_add-technical-specs.md`](../agent/2026-12-04_1926_PaulHinterbauer_add-technical-specs.md)

### Added
- Created `docs/data-model.md` with the complete SQLite relational schema, constraints, historization rules, and binding test scenarios.
- Created `docs/api-contract.md` with the complete REST API v1 contract (all 15 endpoints), internal layer signatures, and concrete JSON success/error examples.
- Created `docs/oop-gof-design.md` with full GoF-23 pattern justifications, SOLID decisions, and legacy code-smell refactoring plan.

### Changed
- Updated `README.md` to link the three new technical specification documents in `docs/`.
- Shortened the Google Docs project plan (`G.U.R.K.E - Projektplan 2026/27`) to reference the repository specs and replaced the bordered list-of-figures table with a normal list.
- Audited all three repositories and removed standard AI writing markers (em-dashes and buzzwords) across editable documentation and config files, then pushed the topic branches.
