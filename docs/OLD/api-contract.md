# G.U.R.K.E - REST API v1 & Internal Interface Contract

> **Status:** Binding target contract for Milestone A1 (`v0.1-a1`). Not yet implemented in `Gurke-Deploy`.
> **References:** `Input/LV_Projektbeschreibung_2026_2027.pdf` (p. 4), `Gurke-Deploy/tests/referenzfaelle_2026.json`.

## 1. Global API Conventions

- **Base path:** `/api/v1`
- **Authentication:** `Authorization: Bearer <JWT>` on all endpoints except `POST /api/v1/auth/login`. Missing/invalid tokens return `401 Unauthorized`; insufficient role or foreign `person_id` returns `403 Forbidden`.
- **Monetary format:** Fixed-precision EUR decimal strings with two decimals (e.g., `"2500.00"`). Never JSON floating-point numbers.
- **Date format:** ISO-8601 (`"2026-01-01"`).
- **Error payload:** Uniform JSON object `{"error_code": "<UPPER_SNAKE_CASE>", "detail": "<human-readable message>"}`.
- **Consistent fictional IDs across examples:** `person_id: 101`, `contract_id: 201`, `profile_id: 302`, `run_id: 501`.

## 2. REST Endpoints Overview

| Method & Path | Role | Owner (Stories) | Purpose | Error Codes |
| --- | --- | --- | --- | --- |
| `POST /api/v1/auth/login` | Public | PH | Authenticate user and issue JWT + role | `401`, `422` |
| `GET /api/v1/users` | `ADMIN` | PH (US-17) | List user accounts (without password hashes) | `401`, `403` |
| `POST /api/v1/users` | `ADMIN` | PH (US-17) | Create user account and assign role | `401`, `403`, `409`, `422` |
| `PATCH /api/v1/users/{id}` | `ADMIN` | PH (US-17) | Update user role or deactivate account | `401`, `403`, `404`, `422` |
| `GET /api/v1/persons` | `PV` | DM (US-01/04) | Search and filter persons (Composite filter) | `401`, `403` |
| `POST /api/v1/persons` | `PV` | DM (US-01) | Create person and initial profile version | `401`, `403`, `409`, `422` |
| `PUT /api/v1/persons/{id}` | `PV` | DM (US-02/03) | Create new historized profile version | `401`, `403`, `404`, `409`, `422` |
| `PATCH /api/v1/persons/{id}/deactivate` | `PV` | DM (US-05) | Soft-deactivate person (`is_active = false`) | `401`, `403`, `404` |
| `GET /api/v1/contracts` | `PV` | EK (US-06/10) | List contracts and point-in-time history | `401`, `403` |
| `POST /api/v1/contracts` | `PV` | EK (US-06 to US-08) | Create contract version with overlap check | `401`, `403`, `409`, `422` |
| `PUT / PATCH /api/v1/contracts/{id}` | `PV` | EK (US-07/10) | End contract (`valid_to`) or create successor | `401`, `403`, `404`, `409`, `422` |
| `GET / POST / PUT /api/v1/tax-parameters` | `PV` | EK (US-09) | Read and version Vienna 2026 tariff parameters | `401`, `403`, `404`, `409`, `422` |
| `POST /api/v1/payroll/run` | `PV` | MG (US-11 to US-15) | Execute monthly payroll run & persist snapshot | `401`, `403`, `404`, `422` |
| `POST /api/v1/payroll/{run_id}/correct` | `PV` | MG (US-16) | Create correction version (`FINAL` / `CORRECTED`) | `401`, `403`, `404`, `422` |
| `GET /api/v1/payroll/runs` | `PV`, `MA` | PH (US-18) | List saved runs (`MA`: own only via `PortalAccessProxy`) | `401`, `403` |
| `GET /api/v1/reports/payslip/{run_id}/pdf` | `PV`, `MA` | PH (US-19) | Download historical monthly payslip PDF | `401`, `403`, `404` |
| `GET /api/v1/reports/annual/{person_id}` | `PV`, `MA` | PH (US-20) | Annual overview (`FINAL` runs + missing months) | `401`, `403`, `404` |
| `GET /api/v1/reports/company` | `PV` | PH (US-21) | Company-wide monthly gross & employer cost report (no `person_id`) | `401`, `403` |

## 3. Internal Module & Layer Boundaries

Dependencies strictly point inward toward the pure domain core (zero SQL or FastAPI imports inside `domain/`):

| Boundary | Owner | Typed Python Signature |
| --- | --- | --- |
| `Router -> Service` | All | `PayrollService.execute_run(cmd: PayrollCommand, actor: AuthUser) -> PayrollRunDTO` |
| `Service -> Repository` | EK / DM | `PayrollRepository.load_valid_context(person_id: int, target_date: date) -> PayrollContext \| None`<br>`PayrollRepository.insert_snapshot(run: PayrollRunRecord) -> int` |
| `Service -> Domain Core` | MG / EK | `ValidityStrategy.resolve(records: Sequence[T], target_date: date) -> T \| None`<br>`PayrollPipeline.run(inp: PayrollInput, params: TaxParameters) -> PayrollResult` |
| `PortalRouter -> Proxy -> ReportService` | PH | `IReportService.get_payslip(actor: AuthUser, run_id: int) -> bytes`<br>`IReportService.get_annual(actor: AuthUser, person_id: int, year: int) -> AnnualOverviewDTO`<br>`IReportService.get_company(actor: AuthUser, year: int) -> CompanyCostDTO` |

## 4. Concrete Request, Success, and Error Examples

### 4.1 Authentication & User Management (`POST /api/v1/auth/login`, `/api/v1/users`)

```json
// POST /api/v1/auth/login (Request)
{"username": "m.muster", "password": "[REDACTED]"}

// 200 OK
{"access_token": "eyJhbGciOiJIUzI1NiIs...", "token_type": "bearer", "role": "MA", "person_id": 101}

// 401 Unauthorized
{"error_code": "INVALID_CREDENTIALS", "detail": "Invalid username or password."}
```

```json
// POST /api/v1/users (Request, ADMIN token)
{"username": "m.muster", "password": "[REDACTED]", "role": "MA", "person_id": 101}

// 201 Created
{"user_id": 7, "username": "m.muster", "role": "MA", "person_id": 101, "is_active": true}

// 409 Conflict (duplicate) / 403 Forbidden (non-admin)
{"error_code": "DUPLICATE_USERNAME", "detail": "Username 'm.muster' already exists."}
```

### 4.2 Persons & Profiles (`PUT /api/v1/persons/101`, `PATCH /api/v1/persons/101/deactivate`)

```json
// PUT /api/v1/persons/101 (Request, PV token)
{
  "address": "Wexstraße 19",
  "postal_code": "1200",
  "city": "Wien",
  "children_u18_full": 1,
  "avab_aeab_children": 1,
  "fabo_entitled": true,
  "tax_allowance": "119.00",
  "commuter_type": "SMALL",
  "commuter_distance_km": 24,
  "valid_from": "2026-04-01"
}

// 200 OK
{"person_id": 101, "profile_id": 302, "valid_from": "2026-04-01", "valid_to": null}

// 409 Conflict
{"error_code": "VALIDITY_OVERLAP", "detail": "Profile validity overlaps with an existing version."}
```

### 4.3 Contracts & Tax Parameters (`POST /api/v1/contracts`, `POST /api/v1/tax-parameters`)

```json
// POST /api/v1/contracts (Request, PV token)
{
  "person_id": 101,
  "gross_salary": "2500.00",
  "weekly_hours": "38.5",
  "kv_divisor": 143,
  "benefit_in_kind": "0.00",
  "valid_from": "2026-01-01",
  "valid_to": null
}

// 201 Created
{"contract_id": 201, "person_id": 101, "gross_salary": "2500.00", "valid_from": "2026-01-01", "valid_to": null}

// 409 Conflict
{"error_code": "VALIDITY_OVERLAP", "detail": "Contract overlaps with contract_id=201 (valid from 2026-01-01)."}
```

```json
// POST /api/v1/tax-parameters (201 Created)
{"param_id": 12, "year": 2026, "sv_hbgl": "6930.00", "valid_from": "2026-01-01", "valid_to": null}

// 409 Conflict
{"error_code": "VALIDITY_OVERLAP", "detail": "Tariff parameters overlap with param_id=12 for year 2026."}
```

### 4.4 Payroll Run & Correction (`POST /api/v1/payroll/run`, `POST /api/v1/payroll/501/correct`)

```json
// POST /api/v1/payroll/run (Request, Reference Case 1, PV token)
{"person_id": 101, "year": 2026, "month": 6, "overtime_50": "0.00", "overtime_100": "0.00", "special_pay": "0.00", "ecard": false}

// 201 Created
{
  "run_id": 501,
  "person_id": 101,
  "period": "2026-06",
  "version": 1,
  "status": "FINAL",
  "gross": "2500.00",
  "sv_bmg": "2500.00",
  "sv_dn": "434.25",
  "lst_bmg": "2007.75",
  "lst": "136.78",
  "net_payout": "1928.97",
  "sv_dg": "530.75",
  "bv": "38.25",
  "db": "92.50",
  "dz": "9.00",
  "kommst": "75.00",
  "dga": "10.00",
  "dg_total": "3255.50"
}

// 422 Unprocessable Entity
{"error_code": "MISSING_CONTRACT", "detail": "No valid contract for person_id=101 in period 2026-06."}
```

```json
// POST /api/v1/payroll/501/correct (201 Created)
{"run_id": 502, "person_id": 101, "period": "2026-06", "version": 2, "status": "FINAL", "supersedes_run_id": 501}

// 404 Not Found
{"error_code": "RUN_NOT_FOUND", "detail": "Payroll run 999 does not exist."}
```

### 4.5 Employee Portal, Payslip PDF, Annual & Company Reports

```json
// GET /api/v1/payroll/runs?person_id=101&year=2026 (200 OK)
[{"run_id": 501, "period": "2026-06", "version": 1, "status": "FINAL", "net_payout": "1928.97"}]

// 403 Forbidden (MA requesting another employee's person_id)
{"error_code": "FORBIDDEN_RESOURCE", "detail": "Access to foreign employee records is prohibited."}
```

```json
// GET /api/v1/reports/payslip/501/pdf (200 OK)
// Content-Type: application/pdf (binary PDF stream from frozen snapshot)

// 404 Not Found / 403 Forbidden
{"error_code": "RUN_NOT_FOUND", "detail": "Payslip for run_id=999 not found."}
```

```json
// GET /api/v1/reports/annual/101?year=2026 (200 OK)
{
  "person_id": 101,
  "year": 2026,
  "months_present": [6],
  "missing_months": [1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 12],
  "total_gross": "2500.00",
  "total_net_payout": "1928.97"
}

// GET /api/v1/reports/company?year=2026 (200 OK, PV only; MA receives 403 Forbidden)
{
  "year": 2026,
  "months": [{"month": 6, "employee_count": 1, "gross_total": "2500.00", "dg_total": "3255.50"}]
}
```
