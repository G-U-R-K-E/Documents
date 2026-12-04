# G.U.R.K.E — Relational Data Model & Historization Specification

> **Status:** Target architecture for Milestone A1 (`v0.1-a1`). The current baseline in `Gurke-Deploy` contains only legacy `PERSON` and `MITARBEITER` tables without historization or stored payroll runs.
> **References:** `Input/LV_Projektbeschreibung_2026_2027.pdf` (p. 3), `Input/Extra/Lohnverrechnung_Wien_2026.pdf` (p. 60).

## 1. Storage Conventions & Invariants

- **DBMS:** SQLite 3 with `PRAGMA foreign_keys = ON` enforced on every connection.
- **Monetary values:** Stored exclusively as integer cents (`INTEGER`, e.g., `250000` for `2,500.00 EUR`) — never binary `REAL`/`float`. Inside JSON snapshots (`input_json`, `result_json`), monetary amounts are serialized as fixed-precision decimal strings (`"2500.00"`).
- **Dates & timestamps:** Stored as ISO-8601 `TEXT` (`YYYY-MM-DD` for calendar dates, UTC ISO-8601 for `created_at`).
- **Boolean flags:** Stored as `INTEGER` (`0` = false, `1` = true).
- **Soft delete:** Persons and users are never hard-deleted (`is_active = 0`) so historical foreign keys remain intact.

## 2. Complete Relational Schema (SQLite)

### 2.1 `users` (Authentication & Roles — Owner: Paul Hinterbauer)

| Column | SQLite Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY` | Internal user ID |
| `person_id` | `INTEGER` | `NULL`, `FOREIGN KEY -> persons(id)` | Linked employee record (optional for pure `ADMIN` accounts) |
| `username` | `TEXT` | `UNIQUE NOT NULL` | Login identifier |
| `password_hash` | `TEXT` | `NOT NULL` | Salted Argon2 or bcrypt hash |
| `role` | `TEXT` | `NOT NULL CHECK(role IN ('ADMIN','PV','MA'))` | Server-side RBAC role |
| `is_active` | `INTEGER` | `NOT NULL DEFAULT 1 CHECK(is_active IN (0,1))` | Account status (`1` = active, `0` = deactivated) |

### 2.2 `persons` (Core Master Data — Owner: Dragoljub Mitrovic)

| Column | SQLite Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY` | Internal person ID |
| `personal_nr` | `TEXT` | `UNIQUE NOT NULL` | Unique company personnel number |
| `first_name` | `TEXT` | `NOT NULL` | Fictional first name |
| `last_name` | `TEXT` | `NOT NULL` | Fictional last name |
| `birth_date` | `TEXT` | `NOT NULL` | Date of birth (`YYYY-MM-DD`) |
| `is_active` | `INTEGER` | `NOT NULL DEFAULT 1 CHECK(is_active IN (0,1))` | Active flag (no hard delete) |

### 2.3 `person_profiles` (Historized Personal Payroll Attributes — Owner: Dragoljub Mitrovic)

| Column | SQLite Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY` | Profile version ID |
| `person_id` | `INTEGER` | `NOT NULL`, `FOREIGN KEY -> persons(id)` | Owning person |
| `address` | `TEXT` | `NOT NULL` | Street and house number |
| `postal_code` | `TEXT` | `NOT NULL` | Postal code (PLZ) |
| `city` | `TEXT` | `NOT NULL` | City |
| `children_u18_full` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Children under 18 (full Familienbonus Plus) |
| `children_u18_half` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Children under 18 (half Familienbonus Plus) |
| `children_ue18_full` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Children 18+ with family allowance (full FABO+) |
| `children_ue18_half` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Children 18+ with family allowance (half FABO+) |
| `avab_aeab_children` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Confirmed eligible children for AVAB/AEAB (*Alleinverdiener-/Alleinerzieherabsetzbetrag*) |
| `fabo_entitled` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(IN (0,1))` | Confirmed Familienbonus Plus entitlement |
| `tax_allowance_cents` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Monthly tax-free allowance (*Freibetragsbescheid*) in cents |
| `commuter_type` | `TEXT` | `NOT NULL DEFAULT 'NONE' CHECK(IN ('NONE','SMALL','LARGE'))` | *Pendlerpauschale* category |
| `commuter_distance_km` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | One-way commute distance in km |
| `commuter_allowance_cents` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Monthly *Pendlerpauschale* in cents |
| `commuter_euro_cents` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Monthly *Pendlereuro* in cents |
| `union_member` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(IN (0,1))` | Trade union membership (*ÖGB*, 1 %, max. `42.30 EUR`) |
| `valid_from` | `TEXT` | `NOT NULL` | Inclusive start date (`YYYY-MM-DD`) |
| `valid_to` | `TEXT` | `NULL` | Inclusive end date (`YYYY-MM-DD`); `NULL` = open-ended |

### 2.4 `contracts` (Historized Employment Contracts — Owner: Emir Keser)

| Column | SQLite Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY` | Contract version ID |
| `person_id` | `INTEGER` | `NOT NULL`, `FOREIGN KEY -> persons(id)` | Owning person |
| `gross_salary_cents` | `INTEGER` | `NOT NULL CHECK(gross_salary_cents > 0)` | Monthly gross salary in cents |
| `weekly_hours` | `REAL` | `NOT NULL CHECK(weekly_hours > 0)` | Agreed weekly working hours (e.g., `38.5`) |
| `kv_divisor` | `INTEGER` | `NOT NULL DEFAULT 143 CHECK(kv_divisor > 0)` | Collective agreement overtime divisor (*KV-Teiler*) |
| `benefit_in_kind_cents` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(>= 0)` | Monthly evaluated benefit in kind (*Sachbezug*, e.g., company car + parking) in cents |
| `bv_liable` | `INTEGER` | `NOT NULL DEFAULT 1 CHECK(IN (0,1))` | *Betriebliche Vorsorge* (`1.53 %`) liability |
| `dga_exempt` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK(IN (0,1))` | Explicit Vienna *Dienstgeberabgabe* exemption |
| `valid_from` | `TEXT` | `NOT NULL` | Inclusive start date (`YYYY-MM-DD`) |
| `valid_to` | `TEXT` | `NULL` | Inclusive end date (`YYYY-MM-DD`); `NULL` = open-ended |

### 2.5 `tax_parameters` (Historized Tariff & Contribution Parameters — Owner: Emir Keser)

| Column | SQLite Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY` | Parameter version ID |
| `year` | `INTEGER` | `NOT NULL` | Calendar tariff year (e.g., `2026`) |
| `sv_hbgl_cents` | `INTEGER` | `NOT NULL CHECK(sv_hbgl_cents > 0)` | Monthly SV contribution cap (*Höchstbeitragsgrundlage*, `693000` = `6,930.00 EUR`; annual SZ cap = `2 * sv_hbgl_cents` = `1386000`) |
| `sv_rates_json` | `TEXT` | `NOT NULL` | JSON object of DN/DG social insurance rates & AV brackets (Vienna 2026) |
| `lst_brackets_json` | `TEXT` | `NOT NULL` | JSON array of effective monthly wage tax (*Lohnsteuer*) brackets & SZ tiers |
| `dg_rates_json` | `TEXT` | `NOT NULL` | JSON object of employer contribution rates (`DB`, `DZ`, `KommSt`, `BV`, `DGA`) |
| `valid_from` | `TEXT` | `NOT NULL` | Inclusive start date (`YYYY-MM-DD`) |
| `valid_to` | `TEXT` | `NULL` | Inclusive end date (`YYYY-MM-DD`); `NULL` = open-ended |

### 2.6 `payroll_runs` (Immutable Payroll Snapshots & Correction Trail — Owner: Mateja Gvozdenac)

| Column | SQLite Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `INTEGER` | `PRIMARY KEY` | Payroll run ID |
| `person_id` | `INTEGER` | `NOT NULL`, `FOREIGN KEY -> persons(id)` | Employee |
| `profile_id` | `INTEGER` | `NOT NULL`, `FOREIGN KEY -> person_profiles(id)` | Profile version used |
| `contract_id` | `INTEGER` | `NOT NULL`, `FOREIGN KEY -> contracts(id)` | Contract version used |
| `param_id` | `INTEGER` | `NOT NULL`, `FOREIGN KEY -> tax_parameters(id)` | Tax parameter version used |
| `year` | `INTEGER` | `NOT NULL` | Payroll year (`2026`) |
| `month` | `INTEGER` | `NOT NULL CHECK(month BETWEEN 1 AND 12)` | Payroll month (`1..12`) |
| `version` | `INTEGER` | `NOT NULL DEFAULT 1 CHECK(version >= 1)` | Sequential correction version per `(person_id, year, month)` |
| `status` | `TEXT` | `NOT NULL CHECK(status IN ('FINAL','CORRECTED'))` | Active final run vs. superseded run |
| `input_json` | `TEXT` | `NOT NULL` | Frozen JSON snapshot of all calculation inputs & resolved attributes |
| `result_json` | `TEXT` | `NOT NULL` | Frozen JSON snapshot of all intermediate values, DN deductions, and DG costs |
| `created_at` | `TEXT` | `NOT NULL` | Creation timestamp (ISO-8601 UTC) |

## 3. Historization Rules & Binding Test Scenarios

1. **Combined approach:** Every completed payroll run stores both versioned foreign keys (`profile_id`, `contract_id`, `param_id`) and an immutable JSON snapshot (`input_json`, `result_json`).
2. **Inclusive daily boundaries:** Intervals are stored as closed `[valid_from, valid_to]` with `valid_to IS NULL` for currently active records. When a change takes effect on date `D`, the predecessor is closed with `valid_to = D - 1 day`, so day `D` connects seamlessly without gaps or overlaps (`HTTP 409 Conflict` on overlap).
3. **Intra-month changes (end-of-month cutoff):** Payroll runs cover whole calendar months using the last calendar day of the month as the cutoff date, without intra-month proration (*Aliquotierung*). This matches the seven binding Vienna 2026 reference cases (`Input/LV_Projektbeschreibung_2026_2027.pdf`, p. 3).
4. **Retroactive corrections:** Existing rows in `payroll_runs` are never overwritten. A correction inserts a new run with `version + 1` (`status = 'FINAL'`) and marks the previous run `status = 'CORRECTED'`. Annual and company reports aggregate `FINAL` runs only.
5. **Binding test scenarios:**
   - **Address change:** Move effective `2026-04-01` closes prior profile on `2026-03-31`; March PDF retains old address, April uses new address.
   - **Salary increase:** Contract change effective `2026-07-01` (`2,500.00 EUR -> 3,000.00 EUR`); June stays `2,500.00 EUR`, July uses `3,000.00 EUR`.
   - **Parameter update:** New `tax_parameters` version effective `2026-07-01` leaves prior runs untouched.
   - **Overlap, missing record, deactivation & correction:** Overlapping contract returns `HTTP 409`; missing contract/parameters returns `HTTP 422`; deactivating a person preserves all historical runs; correction run creates `version = 2 (FINAL)` and marks `version = 1` as `CORRECTED`.
