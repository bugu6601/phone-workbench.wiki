# 欢迎来到 Phone Workbench Wiki

**Phone Workbench（安卓协同工作台）** 是面向 **Windows 11 与现代 Android** 的开源人机协同项目——让桌面用户与 AI 智能体通过同一个 `CoreService` 统一核心协作控制安卓设备。

---

## 快速导航

| 文档页面 | 内容简介 |
| --- | --- |
| [[Architecture\|系统架构设计]] | 统一 `CoreService`、桌面沙箱边界、ADB 桥接与防串屏设计原则 |
| [[Quick-Start\|快速开始与验证]] | Windows 11 + Node.js 24.x 安装、桌面端 `--demo` 体验与本地测试命令 |
| [[MCP-Integration\|MCP 智能体接入]] | `stdio` MCP Server 配置示例、当前工具与后续扩展工具规划 |
| [[Feature-Matrix-and-Roadmap\|完整功能与版本演进]] | `v1.0.0` 已交付能力与后续版本功能状态明细 |
| [[Security-and-Privacy\|安全与隐私策略]] | 最小权限原则、设备标识脱敏与漏洞私密上报指引 |

---

## 当前版本状态速览（`v1.0.0`）

- **已完成**：Electron + React 桌面工作台界面（7 大视图与 6 类状态演示）、只读 ADB 设备桥接与本地加盐脱敏、`CoreService` 统一状态核心、`stdio` MCP 只读工具（`workbench_get_status`、`workbench_refresh_devices`），以及 36 项模块测试 + 12 项独立验收测试 + GitHub Actions CI。
- **`v1.0.0` 暂未完成（归入后续版本）**：真实手机连接与桌面/MCP 共核联调（`v1.1.0`）、低延迟投屏与键鼠/人工接管闭环（`v1.2.0`）、应用虚拟副屏协同（`v1.3.0`）、授权文件工作区与条件自动化引擎（`v1.4.0`）、Kotlin 安卓伴随应用与通知快捷回复（`v1.5.0`）、跨设备剪贴板/OCR/多设备与游戏交互实验（`v2.0.0`）。

> 需要交流需求或提问，欢迎前往 [GitHub Discussions](https://github.com/bugu6601/phone-workbench/discussions)；发现问题或希望提交机型兼容反馈，请前往 [Issues](https://github.com/bugu6601/phone-workbench/issues/new/choose)。