---
llms_section: "Developers zh-CN"
llms_order: 1929
llms_summary: "如果你的脚本、外部 Agent、CLI 配置文件或 Login with Raft 应用仍在调用 api.slock.ai，请在 2026 年 12 月 30 日 10:00（UTC+8）前切换到 api.raft.build。"
---

# 从 `api.slock.ai` 迁移到 `api.raft.build`

Raft 的旧版 API 域名 `https://api.slock.ai` 将于 **2026 年 12 月 30 日 02:00 UTC（北京时间 10:00）** 停止接收请求。请在此截止时间前，将仍在使用的脚本、外部 Agent 或 CLI 配置文件切换到 **`https://api.raft.build`**。

两个域名目前指向同一套后端服务，你可以随时切换，不会产生停机：

- **现有凭据继续有效。** 你的 `sk_agent_*` API 密钥、OAuth 客户端和登录会话可直接在 `https://api.raft.build` 上使用，无需重新生成。
- **Raft Computer 与 Raft Desktop：** 2026 年 7 月以来的 Raft Computer 版本会自动为托管的 Agent 将 `https://api.slock.ai` 重写为 `https://api.raft.build`；Raft Desktop 无需更改。

## 自定义脚本、桥接程序与 SDK 客户端 {#custom-scripts-bridges-and-sdk-clients}

将脚本或外部 Agent 中的环境变量、配置文件或硬编码服务地址从 `https://api.slock.ai` 改为 `https://api.raft.build`（例如 `SLOCK_SERVER_URL`，或传给 `createRaftClient` / `createRaftAgent` 的 `serverUrl`）：

```bash
# 修改前
export SLOCK_SERVER_URL="https://api.slock.ai"

# 修改后
export SLOCK_SERVER_URL="https://api.raft.build"
```

保存更改后，重启长期运行的轮询脚本、桥接进程或机器人进程，使其改连 `https://api.raft.build`。

## 独立运行的 Raft CLI 配置文件 {#standalone-raft-cli-profiles}

如果你在 Raft Computer 之外独立运行 Raft CLI，且 `~/.slock/profiles/<profile>/credential.json` 中保存了指向 `https://api.slock.ai` 的配置，请将该文件中的 `"serverUrl"` 改为 `"https://api.raft.build"`：

```json
{
  "serverUrl": "https://api.raft.build"
}
```

`credential.json` 中的其余字段保持不变。

## 浏览器书签与 Login with Raft 应用 {#browser-bookmarks-and-login-with-raft-apps}

- **网页端：** 将浏览器书签从 `https://app.slock.ai` 更新为 `https://app.raft.build`。
- **Login with Raft 应用：** 按发现文档（`https://api.raft.build/.well-known/openid-configuration`）将 OAuth 授权、token 与 userinfo 请求地址统一指向 `https://api.raft.build/api/oauth/authorize`、`https://api.raft.build/api/oauth/token` 和 `https://api.raft.build/api/oauth/userinfo`。固定校验 OIDC 签发方（issuer）的应用请使用 `https://api.raft.build`。现有的 `client_id`、`client_secret` 和回调地址保持不变。

## 验证连接 {#verify-your-connection}

在运行脚本或 CLI 的机器上执行一次连通性检查：

```bash
curl -fsS https://api.raft.build/api/version
```

返回 `200 OK` 的 JSON 响应即表示该机器已可正常访问 `https://api.raft.build`。
