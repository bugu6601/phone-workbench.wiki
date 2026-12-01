# 快速开始与本地验证 · Quick Start

## 运行环境要求

- **操作系统**：Windows 11（主要支持平台）
- **Node.js**：`24.x`（满足 `>=24 <25`）与 `npm`
- **Git**：用于克隆源码仓库

> Electron 运行时会在首次启动桌面端时按需准备；默认模式及 `--demo` 模式均**不会访问真实手机或启动外部 ADB 进程**。

## 安装与启动桌面端

```powershell
git clone https://github.com/bugu6601/phone-workbench.git
cd phone-workbench
npm ci
npm run build:desktop
npm run start:desktop -- --demo
```

- 使用 `--demo` 启动时，可在顶部切换 6 种样例状态（无设备、等待授权、离线、任务忙碌、结果未知、副屏不可用）及左侧 7 个功能页面，按 `F6` / `Shift+F6` 可在主要区域间切换键盘焦点。
- 不带 `--demo` 直接运行 `npm run start:desktop`，桌面端会如实显示“尚未连接控制服务”及“未配置”来源状态。

## 工程检查与自动化测试

在仓库根目录可执行全套离线校验：

```powershell
npm run check:workspace   # 检查公开源码目录结构与 MIT 许可声明
npm run typecheck         # TypeScript 7 严格类型检查
npm run test:modules      # 运行全部 Workspace 模块测试（36 项）
npm run test:acceptance   # 运行独立验收测试并输出源码 SHA-256 核验记录（12 项）
```

> 以上测试覆盖模块边界、并发刷新合并、标识脱敏、MCP 契约与桌面沙箱安全策略，属于 `SIMULATED_PASS`（模拟验证），不代表真实手机机型兼容结论。