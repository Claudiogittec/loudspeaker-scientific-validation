# Contributing

## One investigation at a time
Work on a single equation, claim, method or experimental protocol per audit item. Avoid bundling unrelated conclusions.

## Before opening an audit
- Capture the claim without rewriting it as though it were already correct.
- Record exact source location and version.
- Define intended use and scope.
- List missing information.

## Audit and review
- Explain technical decisions, not only the result.
- Separate source-derived statements from interpretation and external research.
- Provide independent cross-checks where feasible.
- Add test cases before approving an implementation.
- Identify limitations, uncertainty and unresolved questions.

## Suggested branch / commit convention
- Branch: `audit/<topic>`
- Commit: `docs(audit): ...`, `test(validation): ...`, `data(experiment): ...`
- Pull requests should summarize scope, evidence, status changes, limitations and reviewers.

## Data handling
Preserve raw data as immutable artifacts where practical. Include metadata and scripts for derived data. Avoid uploading private data or copyrighted source documents without appropriate rights; cite sources and record page/section references instead.
