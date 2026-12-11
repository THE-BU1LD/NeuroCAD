# Dependency maintenance — 11 December 2026

AI-assisted engineering maintenance only; original research evidence, protocol,
results and release v0.5.0a6 remain unchanged.

- PR #121 earlier dependency audit reported filelock 4.2.1; the later README
  compaction also failed the existing immutable-install documentation assertion.
  Neither test nor audit was weakened.
- Regenerated the CPython 3.12 research hash lock via
  `uv pip compile requirements-research.in --generate-hashes --universal --python-version 3.12 --output-file requirements-research.lock --upgrade-package filelock==4.3.2`.
- Marked the optional pip-audit dependency as Python >=3.11 and regenerated the
  universal lock with `uv lock --upgrade-package filelock==4.3.2 --no-build`.
  Core Python 3.10 support and bandit remain available. The development lock
  no longer contains filelock 4.1.0. No other package versions changed.
- Both lock freshness and local pip-audit checks on the research and exported
  development/security requirements passed with no known vulnerabilities.
  Runtime tests and native CAD fixture execution remain hosted-check gates.
- Restored the verified installation and anonymous-install gate references in
  the short README. The test assertion remains unchanged.

Generated lock SHA-256:

- uv.lock: fa5f1075ff1eae74e73fa42b555cdce929706dc8c3549644d74d47082ce12128
- requirements-research.lock: a6d3473ad883b64011f98de74c2654264488cf66c707f91950bdc057826491dd

No scientific run, protected outcome access, paper submission, or release change.
