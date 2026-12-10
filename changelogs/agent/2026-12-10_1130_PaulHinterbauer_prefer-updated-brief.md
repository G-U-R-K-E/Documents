# Agent Session Log - Prioritize Updated Project Brief

## Metadata

| Field | Value |
| --- | --- |
| **Timestamp (Europe/Vienna)** | `2026-12-10T11:30:00+01:00` |
| **Contributor** | `@PaulHinterbauer` |
| **Agent / Tool & Model** | `Antigravity (Gemini)` |
| **Repository & Branch** | `Documents` (`main`), `Gurke-Deploy` (`main`), `.github` (`main`) |
| **Commits** | `Documents`: `5096bbb`; `Gurke-Deploy`: `6dad31a`; `.github`: `cff03d2` |
| **Contributor Log** | [`PaulHinterbauer.md`](../contributors/PaulHinterbauer.md) |

## Summary & Goal

Updated AI agent instructions and central repository documentation across `Documents`, `Gurke-Deploy`, and `.github` so that agents and contributors always read both `Input/Verbesserte_Angabe.pdf` and `Input/LV_Projektbeschreibung_2026_2027.pdf`, while always preferring `Input/Verbesserte_Angabe.pdf` whenever information overlaps or differs between the two project briefs.

## User Prompts (Verbatim)

### Initial Prompt

```text
ich habe jetzt eine verbesserte angabe in den input ordner von documents hochgeladen. ich möchte dass du die agent.md und so alles so umänderst wo sinnvoll dass die neue verbesserte angabe immer der alten LV_Projektbeschreibung_2026_2027.pdf bevorzugt also die ki soll sich immer beide zwingend durchlesen aber die infos aus dem neuen verbesserten bevorzugen. commite und pushe alles unter meinem namen beachte aber alle guidelines etc.
```

### Follow-up Prompt

```text
ne das solltest du nicht als eigenen branch machen sondern direkt auf main move es auf main und lösche den branch
```

## Agent Response & Key Decisions

- **Response summary:** Read both `Input/Verbesserte_Angabe.pdf` (pp. 1-7) and `Input/LV_Projektbeschreibung_2026_2027.pdf` (pp. 1-11) along with all cross-repository guidelines and agent files. Initially created topic branches `docs/prefer-updated-brief` per `guidelines/git-and-commits.md`, then upon explicit user instruction fast-forwarded the commits directly onto `main`, pushed `main`, and deleted `docs/prefer-updated-brief` locally and remotely across all three repositories.
- **Key decisions:**
  - Updated `Documents/AGENTS.md` and `Gurke-Deploy/AGENTS.md` (automatically inherited by both `CLAUDE.md` files via `@AGENTS.md`) to mandate reading both project brief PDFs and explicitly establish `Input/Verbesserte_Angabe.pdf` as primary over `Input/LV_Projektbeschreibung_2026_2027.pdf`.
  - Updated `Documents/AGENTS.md` `Core Rules` (`Sources & accuracy`) and `Boundaries` (`Ask first`) so the precedence rule between the two briefs is internally consistent with the conflict-escalation rule for other domain sources.
  - Updated `Documents/README.md`, `Gurke-Deploy/README.md`, and `.github/CONTRIBUTING.md` so all onboarding and contribution entry points document `Input/Verbesserte_Angabe.pdf` and its precedence over `Input/LV_Projektbeschreibung_2026_2027.pdf`.
  - Appended to the existing `Documents/changelogs/contributors/PaulHinterbauer.md` file to keep contributor history consolidated, while committing under the user's configured Git identity (`PHinterbauer`).
- **Trade-offs / alternatives considered:**
  - Left `Documents/docs/data-model.md`, `Documents/docs/api-contract.md`, `Documents/docs/oop-gof-design.md`, `Documents/docs/project-plan/*.html`, and `Documents/guidelines/coding-standards.md` unmodified because their technical content (e.g., SQLite vs. PostgreSQL, Docker Compose setup, and test levels) was authored against the original brief; adding `Verbesserte_Angabe.pdf` as a reference without migrating their content would be inaccurate and out of scope for this task.

## Files Changed

| Repository | Path | Action | Summary |
| --- | --- | --- | --- |
| `Documents` | `AGENTS.md` | Modified | Added mandatory dual-brief reading rule and `Verbesserte_Angabe.pdf` precedence in Required Reading, Core Rules, and Boundaries |
| `Documents` | `README.md` | Modified | Added `Input/Verbesserte_Angabe.pdf` as primary project brief in Contents and Reference Sources |
| `Gurke-Deploy` | `AGENTS.md` | Modified | Added mandatory dual-brief reading and precedence rule under Required Reading |
| `Gurke-Deploy` | `README.md` | Modified | Added Project Briefs link and precedence note under Documentation & Standards |
| `.github` | `CONTRIBUTING.md` | Modified | Added project brief reading and precedence rule under Core Guidelines |
| `Documents` | `changelogs/contributors/PaulHinterbauer.md` | Modified | Prepended session entry across all three repositories |
| `Documents` | `changelogs/agent/2026-12-10_1130_PaulHinterbauer_prefer-updated-brief.md` | Added | Recorded full agent session log |

## Sources & References

- `Input/Verbesserte_Angabe.pdf`, pp. 1-7
- `Input/LV_Projektbeschreibung_2026_2027.pdf`, pp. 1-11
- `Documents/guidelines/git-and-commits.md`
- `Documents/guidelines/changelog-policy.md`
- `Documents/guidelines/coding-standards.md`

## Verification & Checks

- Verified `git status` and `git diff` across `Documents`, `Gurke-Deploy`, and `.github` to confirm only targeted documentation files were changed and `Input/` remained untouched.
- Verified all relative Markdown links in modified files (`Documents/AGENTS.md`, `Documents/README.md`, `Documents/changelogs/contributors/PaulHinterbauer.md`, `Documents/changelogs/agent/2026-12-10_1130_PaulHinterbauer_prefer-updated-brief.md`) resolve to existing files.
- Verified no em-dash characters (`\u2014`) were introduced in any modified or added files.
- Verified commit authorship matches the user's configured Git identity (`PHinterbauer`) and commit messages follow Conventional Commits.
- No Python application code was modified; `unittest` and `ruff` checks were not applicable.

## Open Issues & Follow-ups

- `Input/Verbesserte_Angabe.pdf` introduces updated technical requirements compared to `Input/LV_Projektbeschreibung_2026_2027.pdf` (including PostgreSQL instead of SQLite, Docker & Docker Compose deployment, numbered roles 1-4 with Projektleitung, and automatic reference test snapshot logging). Updating `Documents/docs/*` and `Documents/guidelines/coding-standards.md` to reflect those changes should be handled in a dedicated follow-up task.
