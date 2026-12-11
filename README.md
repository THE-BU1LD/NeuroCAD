# NeuroCAD

A Python compiler that turns dimensioned natural-language prompts into deterministic parametric CAD programs, with schema validation and optional geometry checks.

## Quick start

Python 3.10+ and a fresh virtual environment. The current development dependency audit has a finding; review [CI](https://github.com/THE-BU1LD/NeuroCAD/actions) before installing or deployment.

```bash
python -m pip install .
neurocad doctor
neurocad "a 120 x 80 x 4 mm plate with four 4 mm holes"
```

OpenSCAD is optional for SCAD output and required for compiled STL exports. See [the quick-start guide](docs/QUICKSTART.md) for release installation and Windows support.

## Explore the code

- [Language parser](core/conversational_parser.py)
- [Intermediate representation](core/ir.py)
- [Geometry engine](core/geometry.py)
- [Tests](tests/)
- [Source history and computational guide](COMPUTATIONAL_GUIDE.md)

**Status:** Public alpha, not a certified engineering or fabrication tool. [Current status](CURRENT_STATUS.md) · [Full project reference](PROJECT_REFERENCE.md)
