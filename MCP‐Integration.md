# MCP 智能体接入指南 · MCP Integration

`packages/mcp-server` 实现了标准的 `stdio` **Model Context Protocol (MCP)** 服务入口，可与 Claude Code、Cursor、Codex 或其他支持 stdio MCP 的客户端配合使用。

## 客户端配置示例

将以下配置添加到对应 MCP 客户端配置文件（例如 `.cursor/mcp.json` 或桌面助手的 `mcpServers` 配置）：

```json
{
  "mcpServers": {
    "phone-workbench": {
      "command": "node",
      "args": [
        "C:/path/to/phone-workbench/node_modules/tsx/dist/cli.mjs",
        "C:/path/to/phone-workbench/packages/mcp-server/src/stdio.ts"
      ]
    }
  }
}
```

> 请将 `C:/path/to/phone-workbench` 替换为本机实际仓库绝对路径。也可以在仓库根目录直接运行 `npm run start --workspace @phone-workbench/mcp-server` 测试启动。

## 当前可用 MCP 工具（`v1.0.0`）

| 工具名 | 参数 | 注解 | 说明 |
| --- | --- | --- | --- |
| `workbench_get_status` | `{}`（空对象） | `readOnlyHint: true` | 读取当前核心快照，不触发设备扫描 |
| `workbench_refresh_devices` | `{}`（空对象） | `readOnlyHint: true` | 通过已配置的只读适配器刷新设备列表并更新快照 |

两个工具均返回精简的文本摘要与严格匹配 `workspaceSnapshotSchema` 的结构化 JSON（包含 `schemaVersion`、`runtimeId`、`revision`、`sourceKind`、`discoveryStatus`、`devices`、`controlOwner` 等字段）。默认 `stdio.ts` 入口启动未配置真实设备的受控核心。

## 后续版本 MCP 扩展清单（`v1.0.0` 暂未完成）

- **`v1.1.0`（R1-B）**：桌面 UI 与 MCP Server 通过本地 IPC 共享同一个运行中的 `CoreService` 实例，接入真实 ADB 发现状态。
- **`v1.2.0`–`v1.3.0`（R2–R3）**：新增屏幕观察（截图 / UI 结构树）、主屏/虚拟副屏点击滑动与中文输入工具，并支持任务租约与人工接管状态协同。
- **`v1.4.0`–`v1.5.0`（R4–R5）**：新增授权目录文件工具、条件脚本工具及通知查询与 `RemoteInput` 快捷回复工具。