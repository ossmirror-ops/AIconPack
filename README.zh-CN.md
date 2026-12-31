<div align="center">

# AIconPack

<p>集 AI 图标生成、批量图像处理与 PyInstaller 桌面打包于一体的跨平台 Python 工具箱。</p>

<p>
<img src="https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square" alt="Python"> <img src="https://img.shields.io/badge/Packager-PyInstaller-f59e0b?style=flat-square" alt="PyInstaller">
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

<p><a href="README.md">English</a> · <strong>简体中文</strong></p>

</div>

---

## 项目简介

AIconPack 将 AI 图标生成、多分辨率 ICO/ICNS 导出与 PyInstaller 桌面程序打包整合进单文件模块化架构（`aiconpack.py`），帮助开发者快速完成从图标设计到成品发布的全流程。

## 核心特性

| 模块 / 能力 | 说明 |
|---|---|
| **IconGenerator** | 调用 OpenAI 兼容图像接口按模板批量生成图标，自动压缩并输出 `.ico`/`.icns`。 |
| **PyInstallerPacker** | 封装 `onefile`、`noconsole`、UPX、隐藏依赖与图标嵌入等常用打包参数。 |
| **AIconPackGUI** | 基于 `customtkinter` 构建的现代化桌面界面，可视化配置一键打包。 |

## 快速开始

```bash
git clone https://github.com/ossmirror-ops/AIconPack.git
cd AIconPack
pip install -r requirements.txt
python aiconpack.py
```

## 安全披露

如发现安全漏洞，请参阅 [SECURITY.md](SECURITY.md) 或发邮件至 `security@ossmirror.org`。

## 开源协议

本项目基于 [MIT 许可证](LICENSE) 发布。Copyright &copy; 2026 [David Martinez (`@ossmirror-ops`)](https://github.com/ossmirror-ops) · [ossmirror.org](https://ossmirror.org)。
