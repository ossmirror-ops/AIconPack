<div align="center">

# AIconPack

<p>Cross-platform Python toolkit for AI icon generation, image processing, and PyInstaller builds.</p>

<p>
<img src="https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/Packager-PyInstaller-f59e0b?style=flat-square" alt="PyInstaller">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

<p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

</div>

---

## Overview

AIconPack unifies AI-assisted icon synthesis, multi-size ICO/ICNS export, and PyInstaller executable packaging inside a single modular Python codebase (`aiconpack.py`).

## Key Features

| Capability | Description |
|---|---|
| **IconGenerator** | Generates icons via OpenAI-compatible image APIs with prompt templates and batch `.ico`/`.icns` export. |
| **PyInstallerPacker** | Clean wrapper for `onefile`, `noconsole`, UPX compression, hidden imports, and icon embedding. |
| **AIconPackGUI** | Modern desktop GUI powered by `customtkinter` for one-click visual builds. |

## Quick Start

```bash
git clone https://github.com/ossmirror-ops/AIconPack.git
cd AIconPack
pip install -r requirements.txt
python aiconpack.py
```

## Security

Please review [SECURITY.md](SECURITY.md) or email `security@ossmirror.org` for responsible disclosure.

## License

Distributed under the [MIT License](LICENSE). Copyright &copy; 2026 [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org).
