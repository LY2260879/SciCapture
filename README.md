# SciCapture · PDF 高清截图

[中文](#安装) · [English](#english) · [下载 / Download](https://github.com/LY2260879/SciCapture/releases/latest) · [反馈 / Issues](https://github.com/LY2260879/SciCapture/issues)

SciCapture 是一款面向科研图表与文献阅读的 Chrome / Edge 扩展。它可以从原始 PDF 按目标 DPI 渲染单页选区，也可以按当前可见像素截取网页。PDF 渲染和截图处理在浏览器本地完成。

## 安装

1. 打开 [Releases](https://github.com/LY2260879/SciCapture/releases/latest)，在 **Assets** 下载 `SciCapture-extension-0.1.0.zip` 并解压到固定目录。
2. 在 Chrome 打开 `chrome://extensions`，或在 Edge 打开 `edge://extensions`，启用「开发者模式」。
3. 选择「加载已解压的扩展程序」，指向直接包含 `manifest.json` 的文件夹。可在浏览器工具栏固定「PDF 高清截图」。

适用于 Chromium 140 及以上的 Chrome 和 Edge。下载免费，无须登录 GitHub。安装包自带运行资源，无须安装 Node.js 或 Python。

## 使用

- **PDF 高清截图**。从扩展弹窗打开本地或在线 PDF，按 **Alt + Shift + S**，在同一页内框选。默认 600 DPI，可预览、复制或保存为 PNG / JPEG。PNG 写入 DPI 元数据。源文件中的位图细节受其原始分辨率限制。
- **网页区域截图**。在目标网页按相同快捷键，或从弹窗点击「网页区域截图」。在冻结画面中框选所需区域，保存或复制实际可见像素。
- **访问权限**。直接打开在线 PDF 时，浏览器可能提示授予站点读取权限。可先下载有权访问的 PDF，再通过文件选择器或拖放打开。

欢迎通过 [GitHub Issues](https://github.com/LY2260879/SciCapture/issues) 提交使用建议或问题。报错时可以附上浏览器版本和复现步骤。

## 使用许可

SciCapture 原创部分采用 [SciCapture Free Use License v1.0](LICENSE)。允许免费使用、修改和非收费再分发。未经版权所有者事先书面许可，禁止收费再分发。第三方组件继续遵循[各自的许可证](THIRD_PARTY_NOTICES.md)。

Copyright © 2026 LY2260879. All rights reserved.

## English

SciCapture is a Chrome and Edge extension for capturing figures from research papers and other PDFs. It renders a selection directly from the PDF at your chosen DPI and captures the visible pixels of ordinary web pages. Rendering and image processing run locally in the browser.

### Install

1. Open [Releases](https://github.com/LY2260879/SciCapture/releases/latest) and download `SciCapture-extension-0.1.0.zip` under **Assets**. Extract it to a folder you can keep.
2. Open `chrome://extensions` in Chrome or `edge://extensions` in Edge and enable **Developer mode**.
3. Choose **Load unpacked** and select the folder that directly contains `manifest.json`. You can pin **PDF Hi-Res Capture** to your toolbar.

Requires Chrome or Edge based on Chromium 140 or later. The download is free and requires no GitHub sign-in. The ZIP includes the runtime resources.

### Capture and export

- Open a local or online PDF from the extension popup and press **Alt + Shift + S**. Select an area on one page, then preview, copy, or save it. The default is 600 DPI. PNG exports include DPI metadata, and you can also save as JPEG.
- To capture a web page, use the same shortcut or choose the screen capture action from the popup. Draw a selection on the frozen page image to capture its actual visible pixels.
- An online PDF may require site permission. You can also download a PDF that you have access to and open it locally.

Use [GitHub Issues](https://github.com/LY2260879/SciCapture/issues) for feedback and bug reports. SciCapture's original work is distributed under the [SciCapture Free Use License v1.0](LICENSE). Paid redistribution requires prior written permission. [Third-party licenses](THIRD_PARTY_NOTICES.md) continue to apply.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=LY2260879/SciCapture&type=Date)](https://www.star-history.com/#LY2260879/SciCapture&Date)

