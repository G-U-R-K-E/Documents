# Style Guide

| | |
| --- | --- |
| **Applies to** | All documentation in this repository; source PDFs are read-only |
| **Status** | Binding for new and changed documents |
| **Last updated** | 2026-12-03 |
| **Change history** | [`CHANGELOG.md`](../CHANGELOG.md) |

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Normative language and precedence](#2-normative-language-and-precedence)
3. [Project status](#3-project-status)
4. [Language and terminology](#4-language-and-terminology)
5. [Source material and domain facts](#5-source-material-and-domain-facts)
6. [Future product documentation](#6-future-product-documentation)
7. [Refactoring and verification records](#7-refactoring-and-verification-records)
8. [Markdown and links](#8-markdown-and-links)
9. [Commit messages](#9-commit-messages)
10. [Changing this guide](#10-changing-this-guide)
11. [References](#11-references)

## 1. Purpose and scope

This guide keeps the project documentation accurate, traceable to its
sources, and consistent with the
[Gurke-Deploy](https://github.com/G-U-R-K-E/Gurke-Deploy) code base. It
applies to everyone who changes this repository, including coding agents
(see [`AGENTS.md`](../AGENTS.md)).

The repository holds the supplied project brief and payroll reference
documents. They are source material, not implementation. Code style for the
application is defined in the Gurke-Deploy style guide.

## 2. Normative language and precedence

- The keywords **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY**
  are used as described in [BCP 14](https://www.rfc-editor.org/info/bcp14)
  ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119),
  [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when written in
  capitals.
- Precedence when rules conflict: explicit task requirements, then the
  supplied source documents for domain facts, then this guide.
- A deviation from a MUST rule needs a short justification in the review or
  commit body.

## 3. Project status

- Distinguish the existing Python/Tkinter baseline in `Gurke-Deploy` from the
  planned local product: a Python backend, React frontend, REST/JSON API, and
  persistent, historically reproducible data.
- Documents MUST NOT imply that planned features, team decisions, or legal
  rules are already implemented or settled.

## 4. Language and terminology

- Technical documentation MUST be written in English. README files MUST be
  German. Preserve the original language and wording of supplied source
  documents.
- Keep user-facing product text German, including labels and validation
  messages.
- Use Austrian payroll terms consistently. Expand abbreviations such as DN,
  DG, SV, LSt, J/6, AVAB/AEAB, and BV on first use in a document.
- Separate requirements, approved reference results, teaching assumptions,
  implementation decisions, and optional extensions.

## 5. Source material and domain facts

- Original PDF names and contents MUST be preserved. Do not edit, rename,
  OCR-replace, or regenerate supplied source documents.
- Every material value, rule, and requirement MUST cite its document and
  page, for example *Lohnverrechnung_Wien_2026.pdf, p. 12*.
- Use the seven approved Vienna 2026 examples as required reference cases;
  include concrete inputs, expected intermediate values, results, and rounding
  assumptions when documenting them.
- Do not infer a payroll rule from a table alone when the source does not
  establish it. Do not invent legal interpretations or present this project as
  legal advice or a complete payroll specification.
- If sources conflict, document the exact conflict and request a decision.
  Do not silently choose a date, rate, or interpretation.
- Format EUR amounts with two decimal places unless a cited source or an
  explicitly documented calculation step requires a different precision.
  Always state units and rounding points.
- Write dates in technical documents as ISO 8601 (`2026-12-03`). Quote dates
  from sources in their original format.

## 6. Future product documentation

Future architecture documents SHOULD be useful for implementation without
claiming that the architecture has already been built:

- **Architecture:** show the boundary between React presentation, HTTP/API
  handling, payroll domain logic, and persistence. Explain responsibilities and
  dependencies; do not prescribe extra services or repositories without a
  concrete need.
- **REST/API contracts:** document the purpose and owner, method and path,
  request fields and types, units and formats, success and error responses,
  authorization behavior where applicable, and complete success/error JSON
  examples. Keep provider and consumer contracts in sync.
- **Internal interfaces:** record important module/layer operations and
  signatures, responsibilities, inputs, outputs, errors, and the calling
  relationship. Include concrete examples where they help parallel work.
- **Data model:** document the selected database and rationale, entities,
  fields, types, keys, constraints, relationships, and migrations.
- **History and reproducibility:** describe validity periods, boundary rules,
  overlap handling, mid-period changes, and retroactive corrections. Explain
  how a closed payroll preserves the inputs, parameter versions, and results
  needed to reproduce it.
- **Roles and scope:** distinguish four-person-team requirements from the
  three-person-team exception; login, employee portal, reports, and PDF output
  are not universal requirements.

Use specific dates, IDs, money formats, and realistic fictional values in
examples. Mark unresolved decisions as open rather than using placeholders that
hide missing design work.

## 7. Refactoring and verification records

- Describe a code smell with its location, impact, intended change, and
  verification plan.
- Keep behavior-preserving refactors separate from domain bug fixes. Record
  before/after references and tests; do not preserve a known incorrect result
  simply because the baseline produced it.
- Document unit, integration, and system-test expectations with the related
  story or reference case, prerequisites, steps, expected result, actual
  result, and tested revision.
- Use fictional personnel data only. Do not add credentials, confidential
  material, or real payroll records.

## 8. Markdown and links

- Use one H1 heading per Markdown file, descriptive link text, and concise
  sections. Do not skip heading levels.
- Wrap prose at about 80 characters so diffs stay readable. Tables and long
  URLs MAY exceed this.
- Use fenced code blocks with a language tag (`text`, `json`, `powershell`).
- Prefer relative links for files in this repository. Check link targets and
  quoted source filenames after edits.
- Keep technical documents in English and update the German README only when
  its user-facing overview or navigation needs to change.

## 9. Commit messages

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
with a concise subject:

```text
<type>[optional scope][!]: <imperative summary>

[optional body explaining context and reason]

[optional footer(s)]
```

- Use a lowercase type. Prefer `docs` for this repository; use `fix` for a
  factual correction and `refactor` only for behavior-preserving restructuring.
- Add a short, lowercase scope when it clarifies the subject, such as
  `sources`, `requirements`, or `docs`.
- Write the summary in the imperative, name the actual change, and omit the
  final period. Aim for 50 characters or fewer for the complete subject line;
  omit the scope rather than make the subject vague or overly long.
- Keep each commit to one reviewable, logical change. Do not make separate
  commits merely for separate files.
- Add a body after a blank line when the reason, source decision, or impact is
  not clear from the subject. Explain why the change is needed rather than
  repeating a file list. Wrap body lines at about 72 characters.
- Add footers such as `Refs: #12` when useful. Mark an incompatible public
  contract or data-format change with `!` before the colon or a
  `BREAKING CHANGE: ...` footer; explain the migration impact.
- These messages improve review and history. No automatic release or version
  bumping is configured by this convention alone.

Examples:

```text
docs(sources): clarify the seven reference cases
fix(docs): correct the project start date

The brief gives different start dates in two sections.
Keep both references visible until the owner confirms the
authoritative date.

Refs: #12
```

## 10. Changing this guide

- Propose changes in one focused commit with type `docs(style)`, an entry in
  [`CHANGELOG.md`](../CHANGELOG.md), and an updated *Last updated* date.
- Keep rules shared with the Gurke-Deploy style guide (language, commit
  messages, normative language) consistent in both repositories.
- New rules SHOULD come from a real problem, such as a review finding or a
  repeated question, not from preference alone.

## 11. References

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [Pro Git: Commit Guidelines](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#_commit_guidelines)
- [Git: Submitting Patches](https://git-scm.com/docs/SubmittingPatches)
- [BCP 14 (RFC 2119, RFC 8174)](https://www.rfc-editor.org/info/bcp14)
- [ISO 8601 date and time format](https://www.iso.org/iso-8601-date-and-time-format.html)
