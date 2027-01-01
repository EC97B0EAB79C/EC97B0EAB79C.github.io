---
title: Python Package Cheat Sheet
tags:
  - CheatSheet
---
## Virtual Environment

On Arch and CachyOS, `pip` installs packages only in a virtual environment.

**Create a virtual environment**
```bash
python -m venv .venv
```

**Start it in bash**
```bash
source .venv/bin/activate
```

**Start it in fish**
```bash
source .venv/bin/activate.fish
```

## Install

**Install a package from the repository**
```bash
pip install A
```

**Install an exact version**
```bash
pip install A==1.2.3
```

**Install a `.whl` file**
```bash
pip install some-package.whl
```

**Install from a project folder with `pyproject.toml` or `setup.py`**
```bash
pip install .
```

**Upgrade a package**
```bash
pip install --upgrade A
```

## Freeze

**Save the packages of a virtual environment**
```bash
pip freeze > requirements.txt
```

**Install the packages from the file**
```bash
pip install -r requirements.txt
```

## Create a Package

The folder in `src/` and the project `name` must match, or the build finds no files.

Structure:
```
packaging_root/
├── LICENSE
├── pyproject.toml
├── README.md
├── src/
│   └── your_package/
│       ├── __init__.py
│       └── example.py
└── tests/
```

`pyproject.toml`:
```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "your-package"
version = "0.0.1"
requires-python = ">=3.8"
```

**Install the build tool**
```bash
pip install build
```

**Build the package**
```bash
cd packaging_root
python3 -m build
```
