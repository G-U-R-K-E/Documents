# Style Guide

## Scope and project status

- This repository holds the supplied project brief and payroll reference
  documents. Treat them as source material, not as implementation.
- Distinguish the existing Python/Tkinter baseline in `Gurke-Deploy` from the
  planned local product: a Python backend, React frontend, REST/JSON API, and
  persistent, historically reproducible data.
- Do not imply that planned features, team decisions, or legal rules are
  already implemented or settled.

## Language and terminology

- Write technical documentation in English. README files are German. Preserve
  the original language and wording of supplied source documents.
- Keep user-facing product text German, including labels and validation
  messages.
- Use Austrian payroll terms consistently. Expand abbreviations such as DN,
  DG, SV, LSt, J/6, AVAB/AEAB, and BV on first use in a document.
- Separate requirements, approved reference results, teaching assumptions,
  implementation decisions, and optional extensions.

## Source material and domain facts

- Preserve original PDF names and contents. Do not edit, rename, OCR-replace,
  or regenerate supplied source documents.
- Cite the document and page for material values, rules, and requirements.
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

## Future product documentation

Keep future architecture documents useful for implementation without claiming
that the architecture has already been built:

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

## Refactoring and verification records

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

## Markdown and links

- Use one H1 heading per Markdown file, descriptive link text, and concise
  sections.
- Prefer relative links for files in this repository. Check link targets and
  quoted source filenames after edits.
- Keep technical documents in English and update the German README only when
  its user-facing overview or navigation needs to change.

## Commit messages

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

Further reading: [Pro Git: Commit Guidelines](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#_commit_guidelines)
and [Git: Submitting Patches](https://git-scm.com/docs/SubmittingPatches).
