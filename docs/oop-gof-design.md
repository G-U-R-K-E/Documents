# G.U.R.K.E - Object-Oriented Design, GoF Patterns & Refactoring Specification

> **Status:** Target OOP architecture for Milestone A1 (`v0.1-a1`). Pattern choices and details are reviewed with the OOP instructors prior to implementation.
> **References:** `Input/LV_Projektbeschreibung_2026_2027.pdf` (p. 5), Gamma et al. (1994).

## 1. GoF-23 Pattern Allocation (8 Implementations across 7 Pattern Types)

Each team member implements two GoF-23 design patterns independently in their vertical slice. The `Strategy` pattern is intentionally applied twice by Emir Keser and Mateja Gvozdenac to solve two distinct design problems (validity resolution vs. tax/SV calculation rules), as permitted by `Input/LV_Projektbeschreibung_2026_2027.pdf` (p. 5).

### 1.1 Dragoljub Mitrovic (Personal Master Data)
- **Builder (`PersonProfileBuilder`):** Constructs validated `PersonProfile` value objects step-by-step (address, children U18/18+, AVAB/AEAB, FABO+, tax allowance, commuter data) instead of a telescoping constructor with 15+ optional parameters. *Alternative:* Plain dataclass with manual post-init validation.
- **Composite (`FilterCriterion`):** Combines atomic filters (`NameFilter`, `PersonalNrFilter`, `ActiveFilter`) via `AndCriterion` / `OrCriterion` implementing `matches(p: Person) -> bool`. *Alternative:* Nested `if/elif` filter chains.

### 1.2 Emir Keser (Contracts & Historization)
- **Memento (`Contract` / `ContractMemento` / `PayrollRepository`):**
  - *Originator:* `Contract` creates frozen snapshots via `createMemento() -> ContractMemento` and restores historical contract state via `restore(m: ContractMemento) -> None` when re-rendering historical payslips or initializing retroactive correction runs.
  - *Memento:* `ContractMemento` encapsulates immutable JSON state (`- stateJson: str`), exposing only metadata publicly (`+ getCreatedAt()`) and restricting state access to the originator (`~ _getState()`).
  - *Caretaker:* `PayrollRepository` persists and retrieves mementos without inspecting internal contract fields.
  - *Alternative:* Untyped `dict` copies leaking internal representation.
- **Strategy (`ValidityStrategy`):** Encapsulates interchangeable point-in-time resolution (`resolve(date)`) and overlap detection (`checkOverlap(range)`), allowing future switching from end-of-month cutoff to intra-month proration without modifying calling services. *Alternative:* Hardcoded branching in services.

### 1.3 Mateja Gvozdenac (Payroll Engine)
- **Template Method (`PayrollPipeline`):** Defines the invariant Austrian payroll workflow (`run(inp, params) -> PayrollResult`) while delegating calculation hooks (`# calcSv`, `# calcLst`, `# calcSz`) to well-defined steps. *Alternative:* Monolithic `calc_brutto2netto()` function.
- **Strategy (`TaxRuleStrategy` / `Wien2026TaxStrategy`):** Encapsulates year- and region-specific SV, wage tax, and special-payment rules (`calcSv`, `calcLst`, `calcSz`, all using `Decimal`) so additional tariff years (e.g., 2025) can be added cleanly under OCP. *Alternative:* `if year == 2026` conditionals.

### 1.4 Paul Hinterbauer (Reporting, PDF & Access Control)
- **Factory Method (`ReportExporter`):** Abstract creator `ReportExporter` defines template operation `+ export(data) -> bytes` and abstract factory method `# createReport(data) -> ReportDocument`. Concrete creator subclasses (`MonthlyPayslipExporter`, `AnnualOverviewExporter`, `CompanyCostExporter`) override `createReport()` to instantiate their matching document product, avoiding a Simple Factory `switch` statement.
- **Proxy (`PortalAccessProxy` / `IReportService` / `ReportService`):** Both `PortalAccessProxy` and the real subject `ReportService` implement the shared interface `IReportService` (`getPayslip`, `getAnnual`, `getCompany`). The proxy holds `- target: IReportService`, enforces role and `person_id` ownership checks (raising `HTTP 403 Forbidden` on unauthorized access), and delegates valid requests to `target`. *Alternative:* Duplicated authorization checks across routers.

## 2. SOLID Principles & Legacy Code-Smell Refactoring

| Legacy Location (`Gurke-Deploy`) | Code Smell | Target Refactoring |
| --- | --- | --- |
| `modules/Abrechnung.py` (ll. 11-41, `calc_brutto2netto`) | Hardcoded 2026 constants, >30 parameters, monolithic calculation | Externalize rates into `tax_parameters`; split into `PayrollPipeline` + `Wien2026TaxStrategy` |
| `modules/employee.py` (ll. 12-55) | `mitarbeiter` inherits from `person`, SQL inside domain class, integer salary, bare `except` | Composition (`Person` + `Contract`), cent `INTEGER` / `Decimal`, dedicated repositories (SRP/LSP/DIP) |
| `modules/dbms.py` (ll. 25-120) | Unparameterized SQL helpers, `print()` error handling | Parameterized SQLAlchemy 2.0 / SQLite queries with typed domain exceptions |
| `modules/gui.py` (28 KB) | UI, DB access, and calculation tightly coupled | FastAPI routers + React/TypeScript feature slices |
