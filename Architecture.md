# 系统架构设计 · Architecture

Phone Workbench 的核心设计思想是 **“统一核心、显式绑定、失败安全、人工优先”**：让桌面界面（`apps/desktop`）与 AI 智能体（`packages/mcp-server`）共同接入同一个 `CoreService` 控制核心，而不是各自维护状态或绕过核心直接调用设备命令。

## 分层模块与版本现状

| 层级 / 包名 | 职责定位 | `v1.0.0` 完成状态 |
| --- | --- | --- |
| `packages/contracts` | 共享快照契约、设备状态枚举、能力描述与领域错误模型 | 已完成 |
| `packages/device-bridge` | ADB 设备列表解析、受限命令执行（`shell: false`）、本地加盐标识脱敏 | 已完成解析、安全封装与模拟测试；<sub>真机枚举联调于 v1.0.0 暂未完成（`v1.1.0`）</sub> |
| `packages/core` | `CoreService` 状态管理、并发发现合并、连接代次追踪、断线保留过期状态 | 已完成只读状态核心；<sub>跨端共享实例与动作租约于 v1.0.0 暂未完成（`v1.1.0`–`v1.2.0`）</sub> |
| `packages/mcp-server` | 基于 `stdio` 的标准 MCP 协议入口与结构化 Schema 校验 | 已完成只读工具（`workbench_get_status`、`workbench_refresh_devices`）；<sub>操控类 MCP 工具于 v1.0.0 暂未完成（`v1.2.0`+）</sub> |
| `apps/desktop` | Electron 45 + React 19 桌面端工作台界面、沙箱预加载与无障碍键盘导航 | 已完成界面与 `--demo` 状态演练；<sub>真实核心 IPC 连接于 v1.0.0 暂未完成（`v1.1.0`）</sub> |
| `packages/files` / `packages/automation` | 授权共享目录管理、文本冲突安全写回与可观察自动化脚本引擎 | <sub>`v1.0.0` 暂未完成（`v1.4.0`）</sub> |
| `apps/android-companion` | Kotlin 安卓伴随应用：通知监听、系统 `RemoteInput` 快捷回复与媒体状态 | <sub>`v1.0.0` 暂未完成（`v1.5.0`）</sub> |

## 四项关键架构约束

1. **目标强绑定**：每次观察（截图 / UI 树）与每次输入动作都绑定 `deviceId + session + displayTarget`，避免屏幕旋转、窗口切换或断开重连后误点到错误页面或屏幕。
2. **副屏失败绝不回退主屏**：当应用虚拟副屏不可用或权限受限时，必须返回显式错误，绝不静默降级为操作手机主屏。
3. **非幂等动作先核验后处理**：发送消息、删除文件等动作若遇断线或结果未知（`EFFECT_UNKNOWN`），必须停止后续步骤并提示先核对状态，禁止盲目重试。
4. **渲染进程严格沙箱**：Electron 页面禁止 `nodeIntegration`，启用 `contextIsolation` 与 `sandbox`，不能直接接触 shell、文件路径或原始 ADB 通道。