# Slack PDF 上传排障（CellDenova）

## 现象

- Cursor agent 能在 `#tools_integration`（`C0CJYG9060K`）发文字。
- 用 `slack_get_file_upload_url` / `slack_complete_file_upload` 上传 PDF 时报频道找不到。

## 根因（已核实）

不是「没把机器人加进私有频道」。

Cloud Agent 有两套 Slack：

1. **Cursor Slack Tools**：管 Slack 里 `@Cursor` 的对话线程，能发文字。
2. **Slack MCP**：才有文件上传。它绑的是启动人账号下的 MCP OAuth，且**一次通常只连一个 Slack 工作区**。

当前失败时，Slack MCP 实际连在**另一个工作区**（可见频道类似 `#general`、`#random`、`#seleno-dope`），因此 CellDenova 的 `C0CJYG9060K` 对该 MCP 不存在。

## 修复（管理员 / 启动人做一次）

1. 打开 Cursor → **Settings → MCP → Slack**。
2. **Disconnect / 断开**现有 Slack MCP。
3. 重新 Connect，在 Slack 授权页选择 **CellDenova Labs**（不要选其它工作区）。
4. 自检：对 Slack MCP 跑 `slack_list_user_channels` 或搜索 `tools_integration`，应能看到该频道。
5. 若 MCP 已在正确工作区、用户仍不在私有频道：在 `#tools_integration` 里邀请 **Slack MCP 登录的那个身份**（不是 Cursor 发帖机器人）。
6. 需要两个工作区并存时：桌面端可用不同 MCP URL（如 `https://mcp.slack.com/mcp?workspace=celldenova`）各登一次；Cloud Agent 侧以启动人当前 MCP 连接为准。

## 修复后的正常交付

1. 生成 HTML → 打 PDF。
2. Slack MCP：`slack_get_file_upload_url` → POST 字节 → `slack_complete_file_upload`，`channel_id=C0CJYG9060K`（或当前线程频道），`thread_ts` 为父消息。
3. 附发票编号与应付金额说明。
