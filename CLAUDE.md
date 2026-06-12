# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

CHIRP is a cross-platform, cross-radio memory programming tool. It supports hundreds of amateur radio models via a plugin-based driver system. The GUI is built on wxPython; a headless CLI (`chirpc`) is also provided.

This repository is Kevin's personal fork of the upstream CHIRP project. Custom changes live on the `personal` branch. The `master` branch tracks upstream.

## Commands

### Testing

```bash
# Run all tox environments (style + unit + driver)
tox

# Run only unit tests
tox -e unit

# Run only style checks (flake8 + mypy)
tox -e style

# Run driver tests (requires test images in tests/images/)
tox -e driver

# Run a single unit test file
pytest --disable-warnings -v tests/unit/test_bitwise.py

# Run driver tests for a specific driver module
pytest --disable-warnings -v tests/test_drivers.py -k baofeng_uv5r

# Run driver tests in parallel (fast)
tox -e fast-driver
```

Environment variables for driver tests:

- `CHIRP_TESTIMG` — space-separated list of image paths to test (defaults to all `tests/images/*.img`)
- `CHIRP_DEBUG=y` — enables debug output during driver tests

### Linting

```bash
python tools/cpep8.py
mypy --config-file .mypy.ini chirp --exclude='chirp/share/*'
```

## Architecture

### Driver plugin system

Every radio model is a Python class in `chirp/drivers/`. Drivers are auto-discovered at import time via `chirp/drivers/__init__.py` (glob of `*.py`). `chirp/directory.py` is the registry — it maps `(VENDOR, MODEL, VARIANT)` tuples to classes via the `@register` decorator.

Base classes (all in `chirp/chirp_common.py`):

- `CloneModeRadio` — radios that upload/download a full memory image over serial. Most drivers inherit from this.
- `LiveRadio` — radios programmed channel-by-channel in real time.
- `FileBackedRadio` — radios whose state is a file (CSV, ICF, etc.) rather than a live serial device.

### Memory map and bitwise

`chirp/bitwise.py` implements a DSL for parsing binary radio memory maps. Drivers define a `MEM_FORMAT` string that describes their memory layout; `bitwise.parse()` returns an object tree where fields map directly to memory offsets. All new drivers must use `MemoryMapBytes` (not the legacy string-based `MemoryMap`).

### Driver required attributes

Each driver class must declare:

```python
VENDOR = "BrandName"
MODEL  = "Model XYZ"
VARIANT = ""        # empty string for the primary variant
BAUD_RATE = 9600    # serial baud rate for clone-mode radios
```

`RadioFeatures` (returned by `get_features()`) declares which memory fields the radio supports (bands, modes, tone types, channel counts, etc.).

### Settings system

`chirp/settings.py` defines `RadioSetting` / `RadioSettingGroup` — a tree of typed key/value nodes used to expose non-memory radio settings (squelch, power-on messages, etc.) in the UI without driver-specific UI code.

### Sources

`chirp/sources/` contains integrations with online repeater directories (RepeaterBook, RadioReference, etc.) that can import channels into the memory editor.

### GUI (`chirp/wxui/`)

The wxPython UI lives entirely in `chirp/wxui/`. `main.py` is the application frame; `memedit.py` is the memory grid; `radiothread.py` serializes radio I/O off the GUI thread. Entry point: `chirp.wxui:chirpmain`.

## Adding a new driver

1. Create `chirp/drivers/<yourdriver>.py`.
2. Subclass `CloneModeRadio` (typical) and set `VENDOR`, `MODEL`, `VARIANT`, `BAUD_RATE`.
3. Implement `get_features()`, `get_raw_memory()` / `set_raw_memory()`, and optionally `get_settings()` / `set_settings()`.
4. Decorate the class with `@directory.register`.
5. Add a test image to `tests/images/<VENDOR>_<MODEL>.img` — required for all new drivers.
6. Run `tox -e driver` to validate — the framework generates tests automatically from the image.

## mise.toml

Run `mise install && mise doctor` before each commit.
