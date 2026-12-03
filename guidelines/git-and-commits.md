# Git & Commit Workflow

Shared branching, commit, and pull request rules for all **G.U.R.K.E** repositories (`Gurke-Deploy`, `Documents`, `.github`).

## 1. Branching Model

- Keep `main` always in a working, reviewable state.
- Create a short-lived topic branch for every change:
  - `feat/<short-topic>` — new user-visible functionality
  - `fix/<short-topic>` — bug fix
  - `refactor/<short-topic>` — behavior-preserving code restructuring
  - `docs/<short-topic>` — documentation, guidelines, or changelog updates
  - `test/<short-topic>` — test additions or test-only fixes
  - `chore/<short-topic>` — tooling, dependencies, or repository maintenance
- Open a pull request into `main` once the branch is ready for review. Never force-push `main` or push directly to `main` unless explicitly requested.

## 2. Commit Message Format

All repositories use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) in English:

```text
<type>(<optional-scope>): <imperative summary>

[optional body explaining why the change was made and any trade-offs]

[optional footer(s), e.g. Refs: #14 or BREAKING CHANGE: ...]
```

### Allowed Types

| Type | When to use |
| --- | --- |
| `feat` | New feature or user-visible capability |
| `fix` | Bug fix or factual correction |
| `refactor` | Code restructuring that preserves existing behavior |
| `docs` | Documentation, guidelines, READMEs, or changelogs |
| `test` | Adding or updating tests |
| `style` | Formatting or lint-only changes with no logic change |
| `build` | Dependencies, packaging, or build configuration |
| `ci` | GitHub Actions or automation workflows |
| `perf` | Performance improvement |
| `chore` | Routine maintenance that does not affect app code |
| `revert` | Reverting a previous commit |

### Subject & Body Rules

- Write the summary in the **imperative mood** ("add validation", not "added validation" or "adds validation").
- Keep the subject concise (aim for <= 50 characters, hard cap 72), lowercase, with no trailing period.
- Use a short lowercase scope when it adds clarity (`payroll`, `contracts`, `api`, `frontend`, `db`, `tests`, `changelog`, `guidelines`).
- Add a body separated by a blank line whenever the **reason** or **impact** is not obvious from the subject. Explain *why*, not just a list of files.
- Mark incompatible API, schema, or contract changes with `!` before the colon (e.g., `feat(api)!: return monetary amounts as strings`) and describe migration steps in a `BREAKING CHANGE:` footer.

### Examples

```text
refactor(payroll): isolate wage tax calculation into dedicated service
feat(contracts): add half-open validity interval overlap check
fix(db): enable SQLite foreign key enforcement per connection
docs(changelog): log payroll tax refactor session
```

## 3. When to Commit (Atomic & Automatic Checkpoint Commits)

Good Git history is built from small, logical, reviewable commits — not one massive commit at the end of a multi-hour session.

### Rules for Humans and AI Agents

1. **One logical change per commit:** Keep unrelated changes (such as formatting untouched legacy files alongside a bug fix) in separate commits.
2. **Automatic checkpoint commits during large tasks:** When working on a multi-step feature, refactor, or long AI session on a **topic branch**, create clean checkpoint commits automatically after each self-contained, verified milestone — for example:
   - Commit 1: `feat(db): add contract validity schema and Alembic migration`
   - Commit 2: `feat(contracts): implement overlap validation and unit tests`
   - Commit 3: `feat(api): expose contract CRUD endpoints and integration tests`
3. **Never commit broken state:** Run the relevant checks (`ruff check`, `unittest`/`pytest`, etc.) before each checkpoint commit so every commit on the branch builds and passes its tests.
4. **Never push without permission:** AI agents may create local checkpoint commits on a feature branch when working on large tasks, unless the user says otherwise, but must never push to remotes or commit directly to `main` unless explicitly asked.

## 4. How Commits Relate to Changelogs

Commit frequency and changelog updates are intentionally decoupled:

- **Intermediate checkpoint commits do NOT update changelogs.** Do not write a new changelog entry for every checkpoint commit.
- **Update central changelogs once per completed task or session:** When a task is complete (or before opening a PR), update the contributor changelog and AI agent session log in `Documents/changelogs/` **once**, listing all relevant commit SHAs from the session, and record that update as a single clean commit in `Documents`:

```text
docs(changelog): log <short-topic>
```

See [`changelog-policy.md`](changelog-policy.md) for the exact templates and cross-repository workflow.
