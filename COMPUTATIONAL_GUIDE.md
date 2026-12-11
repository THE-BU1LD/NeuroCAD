# NeuroCAD — typed parametric CAD compiler

## Scope
Python application that parses natural-language dimensions into a typed representation and deterministic OpenSCAD, with geometry validation and reproducible exports.

## Source tour (pre-maintenance snapshot)

- [User-facing generation interface](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/text_to_cad.py)
- [Intermediate representation](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/core/ir.py)
- [Geometry](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/core/geometry.py)
- [Parametric parsing](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/core/conversational_parser.py)
- [Numerical validation tests](https://github.com/THE-BU1LD/NeuroCAD/blob/67a6cf389c11aa0d2277c7d900455f3957c873a9/tests/test_bore_numerical_admission.py)

## How to inspect
See README.md and docs/QUICKSTART.md for the release install, doctor check and harmless dimensioned plate example. Source review only during this pass.

## Recorded Git provenance
- GitHub repository creation: 2026-05-15 (not a completion or invention date).
- Source snapshot inspected: [67a6cf389c11](https://github.com/THE-BU1LD/NeuroCAD/commit/67a6cf389c11aa0d2277c7d900455f3957c873a9), 2026-12-03, GitHub author account `build-the-future-11`.
- File history for `text_to_cad.py`: the earliest entry returned by the file-history query is [3ffc35f5bd27](https://github.com/THE-BU1LD/NeuroCAD/commit/3ffc35f5bd27dc54218ee93b8b4ab3f03f5c9244) (2026-09-06, author `NeuroCAD Audit`, message: Establish audited NeuroCAD baseline).
- Most recent entry for that file in the same query: [14b99a631e01](https://github.com/THE-BU1LD/NeuroCAD/commit/14b99a631e01b9df0165980cd5f77e6911bfef7a) (2026-10-08, author `build-the-future-11`).
- [Full repository history](https://github.com/THE-BU1LD/NeuroCAD/commits/main/) remains the authoritative record; public Git author accounts, existing contributor records and disclosed AI/tool assistance are not proof of sole human authorship. No historical identity or credit has been changed.

## Research and engineering boundaries
Public alpha, not a certified fabrication tool. Preserve named contributors, license, existing citations, anonymous review materials and safety limitations.

## Maintenance verification (2026-12-11)
Repository, file inventory and history inspected; no runtime or new benchmark verification performed.

This navigation document and any new maintenance changes dated 2026-12-11 were prepared with AI assistance. They are not evidence of pre-existing human programming contributions; the pinned source history above can be inspected independently.
