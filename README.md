# NeuroCAD

A Python compiler that turns dimensioned natural-language prompts into deterministic parametric CAD programs, with schema validation and optional geometry checks.

## Quick start

Use Python 3.10+ in a fresh virtual environment (Python 3.11+ for security auditing). The currently verified installation path from a source checkout is:

```bash
python -m pip install .
neurocad doctor
neurocad "a 120 x 80 x 4 mm plate with four 4 mm holes"
```

The [public alpha v0.5.0a6](https://github.com/THE-BU1LD/NeuroCAD/releases/tag/v0.5.0a6) passed its anonymous-install gate. OpenSCAD is optional for SCAD output and required for compiled STL exports. See [the quick-start guide](docs/QUICKSTART.md) for release installation and Windows support.

## Explore the code

- [Language parser](core/conversational_parser.py)
- [Intermediate representation](core/ir.py)
- [Geometry engine](core/geometry.py)
- [Tests](tests/)
- [Source history and computational guide](COMPUTATIONAL_GUIDE.md)

**Status:** Public alpha, not a certified engineering or fabrication tool. [Current status](CURRENT_STATUS.md) · [Full project reference](PROJECT_REFERENCE.md)
