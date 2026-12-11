# NeuroCAD

NeuroCAD turns dimensioned text prompts into editable parametric CAD programs. It checks the input, builds an intermediate representation and generates OpenSCAD.

## Try it

The currently verified installation path from a source checkout (Python 3.10+):

```bash
python -m pip install .
neurocad doctor
neurocad "a 120 x 80 x 4 mm plate with four 4 mm holes"
```

[Alpha v0.5.0a6](https://github.com/THE-BU1LD/NeuroCAD/releases/tag/v0.5.0a6) passed the anonymous-install gate. OpenSCAD is required for STL export; Python 3.11+ is required for security auditing.

[Parser](core/conversational_parser.py) · [Intermediate representation](core/ir.py) · [Geometry](core/geometry.py) · [Tests](tests/)

The generated designs are not certified for fabrication. [Quick start](docs/QUICKSTART.md) · [Status](CURRENT_STATUS.md) · [Development history](COMPUTATIONAL_GUIDE.md) · [Detailed documentation](PROJECT_REFERENCE.md)
