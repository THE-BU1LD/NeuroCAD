# NeuroCAD

NeuroCAD turns dimensioned text prompts into editable parametric CAD programs. It checks the input, builds an intermediate representation and generates OpenSCAD.

## Try it

The currently verified installation uses a source checkout. From the repository root in a fresh Python 3.10+ environment, run

```bash
python -m pip install .
neurocad doctor
neurocad "a 120 x 80 x 4 mm plate with four 4 mm holes"
```

The first prompt creates a user configuration and starts the local daemon. The example specifies a plate 120 mm long, 80 mm wide and 4 mm thick. Each of its four holes has a **diameter** of 4 mm. Check the dimensions and hole placement in the generated design before exporting.

## Follow a prompt through the compiler

1. The [parser](core/conversational_parser.py) reads the dimensions and features.
2. The [intermediate representation](core/ir.py) records the design parameters.
3. The [geometry code](core/geometry.py) defines geometric primitives and their dimensions.

### Inspect the design without running the daemon

Open the [Primitive and Node definitions](core/ir.py#L67-L98). A primitive holds its kind and parameters. A node adds placement and a role. A composite node can refer to children by ID. For the plate example, this separates the size of a hole from where it appears in the design.

## Release and safety

[Alpha v0.5.0a6](https://github.com/THE-BU1LD/NeuroCAD/releases/tag/v0.5.0a6) passed the anonymous-install gate. OpenSCAD is required for STL export. Python 3.11+ is required for security auditing.

The generated designs are not certified for fabrication.

[Tests](tests/) · [Quick start](docs/QUICKSTART.md) · [Status](CURRENT_STATUS.md) · [Development history](COMPUTATIONAL_GUIDE.md) · [Detailed documentation](PROJECT_REFERENCE.md)
