# 第三方组件与再分发

项目锁定构建依赖及其完整依赖树，下表列出运行时组件及开发、测试与打包工具。扩展运行时打包 Mozilla PDF.js。其余列出的工具用于开发、测试或生成 ZIP。

| 组件 | 许可与分发 |
| --- | --- |
| Mozilla PDF.js 6.5.438 | Apache-2.0。扩展保留上游许可证和 Worker 及代码中的声明。 [版本与源码](https://github.com/mozilla/pdf.js/releases/tag/v6.5.438) |
| PDF.js 字体、CMap、ICC 和图像解码 WASM | 保留 npm 包目录中的许可证，包括 standard_fonts/LICENSE_FOXIT、LICENSE_LIBERATION、cmaps/LICENSE 及 wasm/LICENSE_*。 [PDF.js 分发包](https://www.npmjs.com/package/pdfjs-dist) |
| Vite、Vitest | MIT。仅开发与打包使用。 [Vite](https://github.com/vitejs/vite/blob/main/LICENSE) · [Vitest](https://github.com/vitest-dev/vitest/blob/main/LICENSE.md) |
| TypeScript、Playwright | Apache-2.0。仅类型检查及测试使用。 [TypeScript](https://github.com/microsoft/TypeScript/blob/main/LICENSE.txt) · [Playwright](https://github.com/microsoft/playwright/blob/main/LICENSE) |

构建将上游 PDF.js 文件按原有许可证分组收集到 dist/pdfjs，将这份说明放入 dist/licenses。分发修改后的上游文件时，应按照相应许可证保留版权、变更和通知。工程原创部分采用 [SciCapture Free Use License v1.0](LICENSE)（安装包内为同目录 LICENSE 文件）；该许可不限制第三方许可证已经授予的权利。测试科研图使用脚本生成的解析信号和色块。
