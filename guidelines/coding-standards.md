# Engineering & Coding Standards

Central engineering standards for all **G.U.R.K.E** repositories. Formatting and syntax checks are enforced by automated tools (such as Ruff in `Gurke-Deploy/pyproject.toml`) rather than prose checklists; this document covers the conventions, architecture rules, and documentation standards that apply across the codebase.

## 1. Language & Internationalization

- **Internal language (English only):** Write all code identifiers, comments, docstrings, documentation, guidelines, commit messages, pull requests, and changelogs in clear, professional English. This rule applies to all existing and future files.
- **Domain terminology:** When referencing Austrian payroll concepts (e.g., *Jahressechstel (J/6)*, *Pendlerpauschale*, *Sozialversicherung (SV)*, *Lohnsteuer (LSt)*), introduce the official German term alongside an English explanation on first use, and expand abbreviations clearly.
- **End-user localization (i18n):** For the planned web application, never hardcode user-visible strings inside UI components. Route all labels, headings, and validation messages through localization keys (e.g., `react-i18next` with `en` and `de` resource bundles) so end users can switch between English and German.

## 2. Docstrings & Code Documentation

Every language that supports structured documentation comments must document its public API consistently. Describe **what** a unit does, its units/rounding/ranges, side effects, and exceptions callers should handle — not a line-by-line restatement of the implementation.

### Python (Google Style, PEP 257)

- Required on every **module**, **public class**, **public function**, and **public method** (including `@property`, `@classmethod`, and `@staticmethod`).
- **`__init__` is excluded:** Do not add a docstring to `__init__` when the enclosing class has one. Document constructor arguments in the class docstring's `Args:` section instead (enforced in Ruff via `convention = "google"` with `D107` ignored).
- Private helpers (`_helper`) should include a docstring whenever the behavior is not immediately obvious from the name and signature.
- Do not repeat type annotations inside docstrings; types live in Python type hints.

```python
class PayrollPeriod:
    """Represents a calendar month for Austrian payroll calculation.

    Args:
        year: Four-digit calendar year (e.g., 2026).
        month: Calendar month from 1 to 12.

    Attributes:
        year: Calendar year of the payroll period.
        month: Month number of the payroll period.

    Raises:
        ValueError: If ``month`` is outside 1 to 12.
    """

    def __init__(self, year: int, month: int) -> None:
        if not 1 <= month <= 12:
            raise ValueError("Month must be between 1 and 12.")
        self.year = year
        self.month = month


def calculate_employer_contribution(gross: Decimal, rate: Decimal) -> Decimal:
    """Calculate an employer contribution for one payroll month.

    Args:
        gross: Monthly gross salary in EUR.
        rate: Contribution rate as a decimal fraction (e.g., ``Decimal('0.037')``).

    Returns:
        Employer contribution in EUR, rounded to cents using ``ROUND_HALF_UP``.

    Raises:
        ValueError: If ``gross`` or ``rate`` is negative.
    """
```

### TypeScript & React (TSDoc / JSDoc)

- Required on all **exported functions**, **custom hooks**, **classes**, **API/domain services**, and **React components** using standard `/** ... */` TSDoc blocks.
- Document non-trivial component props directly on the `Props` interface so IDE hover tooltips stay informative.
- Use standard tags (`@param`, `@returns`, `@throws`, `@default`, `@example`) without repeating TypeScript types.

```tsx
/** Props for the {@link PayslipSummaryCard} component. */
interface PayslipSummaryCardProps {
  /** Monthly gross amount formatted as a decimal string in EUR (e.g., `"2500.00"`). */
  grossAmount: string;
  /** Callback triggered when the user requests a PDF export. */
  onExportPdf: () => Promise<void>;
}

/**
 * Displays the key gross-to-net totals for a single monthly payroll run.
 *
 * @example
 * ```tsx
 * <PayslipSummaryCard grossAmount="2500.00" onExportPdf={handleExport} />
 * ```
 */
export function PayslipSummaryCard({
  grossAmount,
  onExportPdf,
}: PayslipSummaryCardProps) {
  // ...
}
```

### SQL & Database Migrations

- Include a concise top-of-file comment or Alembic revision docstring explaining the migration's purpose, affected tables, and data invariants.

### Inline Comments

- Explain **why**, not **what**.
- Cite the exact source document and page number next to every payroll constant or legal/teaching rule (e.g., `# Lohnverrechnung_Wien_2026.pdf, p. 12`).
- Never leave commented-out code behind; Git preserves history.

## 3. Python & Backend Standards

### Tooling & Style

- **Authoritative config:** `Gurke-Deploy/pyproject.toml` configures **Ruff** for PEP 8 formatting (`line-length = 88`), import sorting (`I`), modern Python 3.11+ syntax (`UP`), bug prevention (`B`, `SIM`), naming (`N`), Google docstrings (`D` minus `D107`), and type annotations (`ANN`).
- Run `ruff check <modified_files>` and `ruff format --check <modified_files>` before committing Python changes. Once the legacy baseline modules are refactored, run `ruff check .` across the entire repository.
- Target **Python 3.11 and 3.12** compatibility (`X | None`, built-in generics `list[str]`, no Python 3.12-only syntax such as `type` aliases while 3.11 is supported).
- **Legacy baseline rule:** Existing prototype modules (`modules/*.py`) predate these rules. Apply the full standard to all new files and modified code; do not mix unrelated legacy reformatting into functional commits (use a dedicated `style` or `refactor` commit instead).

### Money, Dates & Safety

- **Exact monetary arithmetic:** Use `decimal.Decimal` constructed from strings (`Decimal("0.2038")`) and explicit `ROUND_HALF_UP` cent rounding at documented calculation steps. Never use binary `float` for monetary values.
- **Dates:** Use `datetime.date` internally and ISO 8601 (`YYYY-MM-DD`) across APIs, databases, and logs. Format dates to locale strings only in the UI layer.
- **Error handling:** Raise explicit domain or validation exceptions. Never use bare `except:`. Catch broad `Exception` only at top-level UI/HTTP boundaries to log and return a structured error response.
- **No I/O in domain logic:** Calculation functions must never call `print()` or `input()`, and must not depend on GUI widgets or database connections.

### Target Backend Architecture (FastAPI + SQLAlchemy 2.0 + Pydantic v2)

As the baseline is refactored into the modular monolith:

- **Layer boundaries:** Dependencies point inward toward the pure domain core:
  1. `router.py` — Thin FastAPI endpoints (HTTP status codes, `Depends(...)`, Pydantic schemas only).
  2. `service.py` — Application orchestration, transaction boundaries, and server-side RBAC checks.
  3. `domain/` — Pure payroll calculation, validation chains, and value objects (100% unit-testable without HTTP or DB).
  4. `models.py` / `repositories.py` — SQLAlchemy 2.0 persistence using parameterized queries only.
- **Pydantic DTO separation:** Never expose SQLAlchemy ORM models directly in API responses. Define dedicated `*Create`, `*Update`, and `*Response` schemas.
- **SQLAlchemy & Alembic:** Define an explicit `MetaData(naming_convention=...)` so constraints and foreign keys have deterministic names across SQLite/Alembic migrations. Always enable `PRAGMA foreign_keys = ON` for SQLite.

## 4. TypeScript & React Frontend Standards (Target)

Once the frontend is initialized:

- **Strict compiler settings:** Enable `"strict": true`, `"noUncheckedIndexedAccess": true`, and `"jsx": "react-jsx"` in `tsconfig.json`. Avoid `any`; use `unknown` with type narrowing.
- **Components:** Type props directly on function components — do not use `React.FC`. Organize code by domain slice (`src/features/personal/`, `src/features/contracts/`, `src/features/payroll/`, `src/features/reporting/`) plus `src/shared/`.
- **Monetary values in the browser:** Treat all payroll amounts from the API strictly as `string` values. Never perform arithmetic in JavaScript floating-point `number` types; keep all authoritative calculation and validation on the backend.
- **HTTP & UI states:** Centralize API calls in a typed client and handle loading, empty, success, validation-error, and server-error states consistently.
- **Tooling:** Enforce formatting, linting, and TSDoc checks via **Biome** (or ESLint + Prettier + `eslint-plugin-jsdoc`) and test components/workflows with **Vitest + React Testing Library**.

## 5. REST API & Historical Data Contracts

- **Routing:** Version all routes under `/api/v1/` with plural resource nouns (`/api/v1/persons`, `/api/v1/contracts`, `/api/v1/payrolls`).
- **Serialization:** Represent monetary amounts as fixed-precision decimal strings (`"2500.00"`) and dates as ISO 8601 strings (`"2026-12-03"`).
- **Errors:** Map domain exceptions globally to a consistent JSON error payload (never leak Python tracebacks to clients).
- **Historical persistence:** Model time-dependent master data, contracts, and tariff parameters with half-open validity intervals `[valid_from, valid_to)` (`valid_to IS NULL` for active records). Never overwrite historical records used by completed payroll runs; store immutable payroll snapshots alongside versioned references so any historical run can be reproduced identically.

## 6. Security, Refactoring & Dependencies

### Security & Authentication

- **Password hashing:** Always hash passwords with **Argon2** or **bcrypt** — never store plaintext or fast-hash (MD5/SHA-256) passwords.
- **Secrets management:** Load JWT signing keys, database URLs, and environment configuration exclusively via environment variables (`pydantic-settings`). Commit a sanitized `.env.example`, never real `.env` files, tokens, or credentials.
- **Server-side authorization:** Enforce role-based access control (`Admin`, `PV`, `MA`) on the backend for every protected endpoint via FastAPI dependencies. Frontend route guards improve UX only and are never a security boundary.
- **Safe logging:** Never write secrets, tokens, passwords, or real personal data into application logs, error responses, or public changelogs.

### Refactoring & Design Patterns

- Apply **SOLID** principles and **GoF design patterns** only where they solve a concrete design problem (e.g., Strategy for payroll tax/SV variants, Memento for immutable payslip snapshots, Adapter for PDF export). Do not add layers or abstractions without a clear purpose.
- Keep **behavior-preserving refactors** strictly separate from **domain bug fixes** so reviewers can verify each change cleanly against tests.

### Dependency Hygiene

- Prefer the standard library and existing project dependencies.
- Any new Python or npm dependency must solve a concrete need, be pinned to a controlled version range in `pyproject.toml`/`requirements.txt` or `package.json`, and be agreed upon by the team.

## 7. Testing & Reference Data

- All seven Vienna 2026 cases in `Gurke-Deploy/tests/referenzfaelle_2026.json` are binding reference results. Never modify expected values just to make a test pass; domain changes require a cited source and team review.
- Tests must be deterministic and isolated (use in-memory or temporary databases, never rely on local developer files).
- Name test functions after the behavior under test (e.g., `test_rounds_half_up_to_cent`). Cover both happy paths and validation/boundary failures.
- Use fictional personnel data exclusively across tests, fixtures, seed scripts, and examples.

## 8. Markdown Documentation Style

- Write in clean, direct English. Use one `# H1` per document without skipping heading levels.
- Use standard paragraph wrapping (do not hard-wrap prose at 80 characters).
- Always give Markdown tables explicit, descriptive column headers — never use empty header rows (`| | |`).
- Always add a language tag to fenced code blocks (`python`, `tsx`, `powershell`, `json`, `text`).
- Prefer relative links within the same repository and verify that all links resolve after edits.
