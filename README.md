# Windows ↔ WSL Path Converter

A zero-dependency, single-file web tool to batch convert file paths between Windows (`C:\...`) and WSL2 (`/mnt/c/...`).
一个零依赖、纯前端的单文件网页工具，用于在 Windows 盘符路径和 WSL2 挂载路径之间进行批量转换。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![HTML5](https://img.shields.io/badge/HTML-5-orange)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)]()

## 🌐 在线体验 / Live Demo

👉 **[点击这里直接使用 (Click here to try it out)](https://Ma-En-Na.github.io/wsl-path-converter/)** 

*(无需安装，直接在浏览器中运行。No installation required. Runs directly in the browser.)*

## ✨ 功能特点 / Features

- **双向转换 (Bidirectional)**: 支持 Windows → WSL (`C:\` 转为 `/mnt/c/`)，以及 WSL → Windows (`/mnt/c/` 转为 `C:\`)。
- **批量处理 (Batch Processing)**: 支持多行输入，一键批量转换。 (Supports multi-line input and one-click batch conversion.)
- **自动识别 (Auto-detect)**: 智能识别输入路径的格式，自动选择转换方向。 (Smartly detects path format and automatically chooses the conversion direction.)
- **完全本地 (100% Local)**: 纯前端实现，零依赖，不发送任何网络请求，保护隐私。 (Pure frontend, zero-dependency, no network requests, ensuring 100% privacy.)
- **兼容性好 (Compatibility)**: 完美处理包含空格、中文字符以及正反斜杠混合的路径。 (Seamlessly handles paths containing spaces, Chinese characters, and mixed slashes.)

## 🚀 如何使用 / How to Use

1. 将你的路径粘贴到输入框（每行一个）。 
   *(Paste your paths into the input box, one per line.)*
2. 选择“转换方向”，或者保持默认的“自动识别”。 
   *(Select the "Conversion Direction", or keep the default "Auto-detect".)*
3. 点击“转换”按钮，然后点击“复制结果”。 
   *(Click the "Convert" button, then click "Copy Results".)*
4. 将结果粘贴到你的代码配置、命令行或 VS Code 中。 
   *(Paste the results into your code config, command line, or VS Code.)*

## ⚠️ 已知限制 / Known Limitations

本工具只处理标准的盘符路径和 WSL 挂载路径，以下情况**不会**被转换，会输出原样或标记为“无法识别”：
*This tool only handles standard drive paths and WSL mount paths. The following cases **will not** be converted (marked as "Unrecognized" or kept as is):*

- **UNC 网络路径 (UNC Network Paths)**: 如 `\\server\share\...`
- **WSL 原生 Linux 路径 (Native WSL Linux Paths)**: 如 `/home/user/...`、`/etc/...` 等，不会转为 Windows 盘符路径。 *(e.g., `/home/user/...`, `/etc/...`. Not converted to Windows drive paths.)*
- **尾部斜杠 (Trailing Slashes)**: 转换结果会自动去除路径末尾的 `/` 或 `\`。 *(Trailing slashes are automatically removed.)*
- **首尾引号 (Surrounding Quotes)**: 成对的单引号/双引号会被自动剥离。 *(Paired single or double quotes will be stripped.)*

## 💻 本地运行 / Run Locally

无需安装任何环境。直接下载 `index.html`，双击在浏览器中打开即可使用。
*No environment setup required. Simply download `index.html` and double-click to open it in your browser.*

## 📄 开源协议 / License

This project is licensed under the [MIT License](LICENSE).
本项目基于 [MIT License](LICENSE) 开源。

---
*如果这个工具帮到了你，欢迎点个 ⭐ Star！*
*If this tool helps you, feel free to give it a ⭐ Star!*
