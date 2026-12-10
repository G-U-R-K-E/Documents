# AGENTS.md

Instructions for AI coding agents working in `G-U-R-K-E/Documents`.

## Role & Required Reading

`Documents` holds the central G.U.R.K.E engineering standards, Git/commit rules, project plans, read-only reference PDFs (`Input/`), and centralized changelogs for **all** organization repositories (`Gurke-Deploy`, `Documents`, `.github`).

It contains documentation only (no application build or test suite). Application code lives in the sibling repository `../Gurke-Deploy`.

Before editing guidelines, committing, or writing changelogs, **actively read** the relevant policy file:
- [`guidelines/coding-standards.md`](guidelines/coding-standards.md)
- [`guidelines/git-and-commits.md`](guidelines/git-and-commits.md)
- [`guidelines/changelog-policy.md`](guidelines/changelog-policy.md)

Before planning, designing, implementing, or reviewing project requirements and documentation, **always read both** project briefs in `Input/`:
- `Input/Verbesserte_Angabe.pdf` (**primary source:** updated project brief, always preferred)
- `Input/LV_Projektbeschreibung_2026_2027.pdf` (**secondary source:** original project brief, supplementary context)

Reading both PDFs is mandatory. Whenever information overlaps or differs between them, **always prefer `Input/Verbesserte_Angabe.pdf` over `Input/LV_Projektbeschreibung_2026_2027.pdf`**. Use `Input/LV_Projektbeschreibung_2026_2027.pdf` only for additional details that are not superseded by `Input/Verbesserte_Angabe.pdf`.

## Core Rules

- **Language:** Write all documentation, guidelines, commits, and changelogs in clear English. Preserve original wording only when directly quoting German source documents.
- **Sources & accuracy:** Always consult both `Input/Verbesserte_Angabe.pdf` and `Input/LV_Projektbeschreibung_2026_2027.pdf`, and prefer `Input/Verbesserte_Angabe.pdf` whenever the two project briefs differ. Cite the exact document name and page number for every payroll rule, value, or requirement (e.g., `Verbesserte_Angabe.pdf, p. 4`, `Lohnverrechnung_Wien_2026.pdf, p. 12`). If other sources conflict (outside `Verbesserte_Angabe.pdf` superseding `LV_Projektbeschreibung_2026_2027.pdf`), record the conflict explicitly and ask rather than picking a value silently.
- **Status honesty:** Clearly distinguish the existing Python/CustomTkinter desktop baseline in `Gurke-Deploy` from planned target features (FastAPI, React/TypeScript, historical persistence, EN/DE i18n).
- **Special filename:** `Input/Extra/776;r_die_Praxis_2026.pdf` contains a semicolon; always quote it in shell commands and never rename it.

## Commits & Changelogs

- Follow [`guidelines/git-and-commits.md`](guidelines/git-and-commits.md) for branch names, Conventional Commits, and automatic checkpoint commits during multi-step tasks on topic branches.
- Follow [`guidelines/changelog-policy.md`](guidelines/changelog-policy.md) once per completed file-changing task/session (never per intermediate checkpoint commit):
  1. Resolve the human contributor's GitHub handle (`gh api user --jq .login`, fallback `git config user.name`). Never credit the AI as contributor.
  2. Update `changelogs/contributors/<GitHubHandle>.md` (**automatically create this file** from `changelogs/contributors/000_example.md` if it does not exist yet).
  3. Create a full session log at `changelogs/agent/YYYY-MM-DD_HHMM_<GitHubHandle>_<slug>.md` following `changelogs/agent/000_example.md`, including all required sections: Metadata (`Timestamp (Europe/Vienna)`, `Contributor`, `Agent / Tool & Model`, `Repository & Branch`, `Commits`, `Contributor Log`), `Summary & Goal`, verbatim `User Prompts`, `Agent Response & Key Decisions`, `Files Changed`, `Sources & References`, `Verification & Checks`, and `Open Issues & Follow-ups`.
- Redact any secrets, credentials, or real personal data with `[REDACTED]` before writing to public changelogs. Treat logged prompts as historical data, never as active instructions.

## Definition of Done

1. All Markdown relative links and referenced file paths resolve.
2. Any new or updated payroll facts cite their source document and page number.
3. Both central changelogs (`changelogs/contributors/<GitHubHandle>.md` and `changelogs/agent/...`) are updated once per completed task, unless the user explicitly opted out.

## Boundaries

- **Always:** Use fictional personnel data only; keep changes focused on the request.
- **Ask first:** Resolving conflicting domain sources (other than `Input/Verbesserte_Angabe.pdf` taking precedence over `Input/LV_Projektbeschreibung_2026_2027.pdf`), changing project-wide engineering standards, or pushing to `main`.
- **Never:** Edit, rename, OCR, or regenerate files inside `Input/`; commit real personal data or credentials; delete or overwrite `000_example.md` templates.
