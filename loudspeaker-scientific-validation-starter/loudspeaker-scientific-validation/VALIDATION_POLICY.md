# Validation Policy

## Core principle
A claim is not accepted solely because it appears in a book, manual, software package, web page or AI response. Its scope and evidence must be recorded.

## Status taxonomy
| Status | Meaning | Scope / restrictions |
|---|---|---|
| `VALIDATED` | Evidence satisfies the defined validation criteria within a stated scope | Authorized only within the documented scope |
| `VALIDATED_WITH_ASSUMPTIONS` | Correct under explicit assumptions and constraints | Restricted to those assumptions |
| `HEURISTIC` | Rule of thumb or empirical guideline without universal validity established | Informational/decision-support use only; no universal claims |
| `CORRECTION_REQUIRED` | Error or material deficiency identified | Blocked pending correction and re-review |
| `REJECTED` | Inadequate or unsupported for the specified purpose | Not to be used for that purpose |

Statuses do not imply universal truth. Every verdict specifies the scope, conditions, tolerances, evidence and review date.

## Required audit record
- Unique ID and title
- Source provenance (author, title, edition/version, page/section, DOI/URL when available)
- Original claim/equation, reproduced faithfully
- Definitions, units and conventions
- Independent derivation/reconstruction
- Dimensional check
- Physical interpretation and assumptions
- Domain of validity and limitations
- Analytical tests and reference cases
- Numerical tests and independent implementation, where appropriate
- Experimental protocol/data/results and uncertainty, where applicable
- Verdict, rationale, reviewer and revision history

## Evidence tiers
1. **Analytical:** derivation, algebra, dimensional consistency, limiting cases.
2. **Numerical:** independent implementation, reference comparisons, boundary and regression tests.
3. **Experimental:** repeatable measurements, equipment/setup details, calibration, environmental conditions, uncertainty and data provenance.

Not every claim requires all tiers. The audit must justify which are necessary based on the claim and intended use.

## Source hierarchy (policy for prioritization, not automatic truth ranking)
- Primary scientific papers, original derivations and reproducible research.
- Established engineering texts and recognized technical manuals, independently checked.
- Secondary manuals, summaries and heuristics: useful for learning and research discovery, but individual claims must be audited before implementation.

## Change control
A status change must include evidence and rationale. Approved records should not be silently overwritten; retain history. Downstream transfers include source audit ID and version.
