# sharon-butlernhse-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m sharon_butlernhse_kit.cli --help
```

```python
from sharon_butlernhse_kit.core import SharonButlernhseTool

tool = SharonButlernhseTool()
print(tool)
```

## Layout

```
sharon_butlernhse_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 sharon-butlernhse
