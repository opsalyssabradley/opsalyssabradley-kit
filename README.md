# opsalyssabradley-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m opsalyssabradley_kit.cli --help
```

```python
from opsalyssabradley_kit.core import OpsalyssabradleyTool

tool = OpsalyssabradleyTool()
print(tool)
```

## Layout

```
opsalyssabradley_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 opsalyssabradley
