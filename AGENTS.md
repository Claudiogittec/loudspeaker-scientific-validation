# Instructions for AI agents and GPT tools

## Repository map

The project is **not stored at the repository root**. The canonical project directory is:

`loudspeaker-scientific-validation-starter/loudspeaker-scientific-validation/`

Do not report that project files are missing just because paths such as `/README.md`, `/VALIDATION_POLICY.md`, or `/audits/...` are absent at the repository root. Start from the root [`README.md`](README.md), then use the full paths under the canonical project directory above. The default branch is `main`.

Key files:

- Project overview: `loudspeaker-scientific-validation-starter/loudspeaker-scientific-validation/README.md`
- Validation rules and status taxonomy: `loudspeaker-scientific-validation-starter/loudspeaker-scientific-validation/VALIDATION_POLICY.md`
- Contribution guidance: `loudspeaker-scientific-validation-starter/loudspeaker-scientific-validation/CONTRIBUTING.md`
- Preliminary audit overview: `loudspeaker-scientific-validation-starter/loudspeaker-scientific-validation/audits/base-tecnica-expandida-v2/audit-overview.md`
- Equation register: `loudspeaker-scientific-validation-starter/loudspeaker-scientific-validation/audits/base-tecnica-expandida-v2/equation-audit.md`
- Source records: `loudspeaker-scientific-validation-starter/loudspeaker-scientific-validation/sources/`
- Reusable templates: `loudspeaker-scientific-validation-starter/loudspeaker-scientific-validation/templates/`

## Scientific safeguards

- Treat the repository as a research and validation workspace, not as an authority by default.
- Preserve the exact source claim/equation separately from your interpretation. Include complete provenance (edition/version, page/section, DOI/URL when available).
- Independently reconstruct equations; check symbols, units, conventions, assumptions, dimensions, limiting cases, validity domain, and uncertainty.
- Distinguish analytical, numerical, and experimental evidence. Do not claim validation that the recorded evidence does not establish.
- Use only the verdict taxonomy defined in `VALIDATION_POLICY.md`: `VALIDATED`, `VALIDATED_WITH_ASSUMPTIONS`, `HEURISTIC`, `CORRECTION_REQUIRED`, or `REJECTED`. State scope and limitations with every verdict.
- The Base Técnica Expandida v2.0 dossier is explicitly preliminary and in `SCIENTIFIC_QUARANTINE`. It may support study and hypothesis generation, but its unaudited claims are not approved for direct implementation. Do not silently upgrade its status or mark items closed based on the summary alone.
- Treat engineering rules of thumb as bounded heuristics, not universal laws. Do not fabricate citations, measurement results, or review approvals.
- Work on one equation, claim, method, or protocol per audit item. Use the existing templates and retain history when changing a verdict.
- If evidence is insufficient, clearly identify what is missing and propose a verification plan rather than presenting an unsupported conclusion as fact.

## When making changes

Read the project policy and contribution guide before editing. Keep the existing directory structure unless the user explicitly requests a restructure. Link to files using their full repository-relative paths. Avoid duplicating canonical documents at the root; the root README is an index and `AGENTS.md` provides these instructions.
