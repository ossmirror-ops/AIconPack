# AIconPack

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square)](https://www.python.org/)
[![Packaging](https://img.shields.io/badge/Packaging-PyInstaller-f59e0b?style=flat-square)](https://pyinstaller.org/)
[![Maintainer](https://img.shields.io/badge/Maintainer-%40ossmirror--ops-10b981?style=flat-square)](https://github.com/ossmirror-ops)

Cross-platform Python toolkit for AI-assisted application icon generation, batch image processing, and PyInstaller desktop packaging.

## Overview

AIconPack consolidates icon design and executable packaging into a single cohesive workflow (`aiconpack.py`), allowing developers to generate production icons and bundle standalone desktop executables in minutes.

## Core Modules

1. **IconGenerator**: Calls OpenAI-compatible image APIs with prompt templates, batch export, compression, and multi-resolution `.ico` / `.icns` conversion.
2. **PyInstallerPacker**: Wraps PyInstaller with clean presets for `onefile`, `noconsole`, UPX compression, hidden imports, and icon embedding.
3. **AIconPackGUI**: Desktop interface built with `customtkinter` for visual configuration and one-click builds.

## Quick Start

```bash
git clone https://github.com/ossmirror-ops/AIconPack.git
cd AIconPack
pip install -r requirements.txt
python aiconpack.py
```

## Maintainer

Maintained by [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org)
