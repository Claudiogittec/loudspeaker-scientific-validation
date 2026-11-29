# Loudspeaker Scientific Validation Lab

Independent, version-controlled investigation of loudspeaker/electroacoustic models, equations, measurement methods and engineering claims.

## Purpose
Reconstruct and audit scientific models; document assumptions and units; validate analytically, numerically and experimentally where feasible; maintain evidence and uncertainty; and transfer only reviewed conclusions to downstream engineering projects (e.g. BassForge).

## Scientific status
This repository is a research and validation workspace, **not an authoritative source by default**. Documents, equations and recommendations are not implementation-approved until they receive an explicit verdict and scope.

## Workflow
1. Register the source and provenance.
2. Open an audit item with the original statement/equation and citation details.
3. Reconstruct the model independently.
4. Check dimensions, assumptions, domain and limits.
5. Define analytical/numerical/experimental validation plans.
6. Record data, uncertainty and reproducibility.
7. Review and assign a verdict.
8. Transfer only appropriately validated models; preserve provenance and version.

## Verdicts
- `VALIDATED`
- `VALIDATED_WITH_ASSUMPTIONS`
- `HEURISTIC`
- `CORRECTION_REQUIRED`
- `REJECTED`

See [VALIDATION_POLICY.md](VALIDATION_POLICY.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## First audit
`audits/base-tecnica-expandida-v2/` — preliminary audit of Base Técnica Expandida v2.0. Its status is **scientific quarantine / auxiliary study source** pending item-level review.
