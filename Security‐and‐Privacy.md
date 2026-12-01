# 安全与隐私策略 · Security & Privacy

Phone Workbench 面向高权限桌面与移动设备协同场景，因此在设计早期便确立了以下不可妥协的安全与隐私边界：

## 1. 最小权限与受限执行

- **禁用通用 Shell**：`packages/device-bridge` 中的进程运行器强制设置 `shell: false` 并使用固定参数数组；MCP 工具与桌面渲染层均不可向系统发送任意 shell 命令。
- **输出与超时封顶**：所有外部桥接调用均受最大输出字节数与超时时间约束，并支持调用方主动取消（`AbortSignal` / `dispose()`）。

## 2. 设备与个人隐私脱敏

- **不透明设备 ID**：真实的硬件序列号不会直接暴露在快照或 MCP 输出中，而是使用本地盐值派生出稳定的不透明标识符。
- **脱敏错误信息**：命令标准错误输出（stderr）与异常消息在进入公共状态快照前会被脱敏处理。
- **不收集私人数据**：默认演示与自动化测试不读取手机短信、聊天数据库、通知正文、相册或位置信息。

## 3. 桌面渲染沙箱（Electron）

- 启用 `contextIsolation: true`、`sandbox: true`、`webSecurity: true`，关闭 `nodeIntegration`。
- 禁止未受信任页面导航、禁止 `window.open` 新窗口、禁止挂载 `<webview>`，并拦截非受信任来源的 IPC 请求。

## 4. 漏洞披露

如发现潜在安全风险或权限边界问题，请勿直接在公开 Issue 披露细节，请通过仓库的 [GitHub Security Advisories](https://github.com/bugu6601/phone-workbench/security/advisories/new) 提交私密报告。