# awam-file 扩展使用指南（`awam.file-gateway`）

> 本指南讲「把本扩展装进 A File Manager（AFM）并使用」，面向最终用户与集成者。
> 本项目独立运行、URI 规范与二次开发见 [README](../README.md)（English）。
> AFM 安装包内操作手册的权威副本随 A File Manager 仓维护在 `packs/file-gateway/docs/usage.md`；本文件是上游仓库侧的同步副本，修改 AFM 手册请以权威副本为准。

## 1. 扩展定位

统一 `awam://` 资源网关：把本地盘 / UNC、Everything 搜索、rclone 远程、Logseq 知识库、
qBittorrent 下载、Prowlarr、浏览器书签、回收站 / 最近 / 下载等 places、WSL / Docker /
Kopia / HF 缓存……收进同一套 URI 与 API（MCP stdio + localhost HTTP + CLI 三个面）。

作为 AFM 扩展时（`extensionKind: service`），AFM 负责经共享 Python 运行时拉起网关
HTTP 服务（sidecar）；AFM 侧用到它的两处能力：

- **Providers（资源提供程序）**：经网关做动态后端发现（`/api/backends`）与 `awam://` 寻址；
- **浏览器书签提供程序**：Chrome / Edge 书签经网关读取，网关离线时该提供程序提示不可用。

## 2. 安装与启用（AFM 内）

1. 打开 AFM「扩展」→ Packs，从商店安装 **awam 资源网关**（`awam.file-gateway`）；
2. **安装即启用**：装完直接落 `Enabled`；同一个 id 再装一次就是更新；
3. 在扩展页点击「连接 / 启动」拉起托管网关；服务已在运行时按钮变为「重启」（停掉自启实例
   再拉起，使改过的配置 / 环境变量生效）；
4. 依赖：随包 `deps/` 优先，本机 `<pack>/.venv` 兜底。

## 3. 功能与入口

| 入口 | 说明 |
| --- | --- |
| 扩展页「资源网关」分区 | 扩展自带 Webview 页面：网关在线状态、启动 / 附着（托管模式地址只读）、Prowlarr API Key 配置 |
| Providers 页 | 网关在线时按 `/api/backends` 发现可用后端（Everything、rclone、qB、Prowlarr、浏览器书签等），缺失外部工具的后端优雅降级 |
| 搜索 / 地址栏 | `awam://...` URI 经网关解析（详见 [uri-spec.md](uri-spec.md)） |

## 4. 配置

| 配置项 | 生效设置键 | 说明 |
| --- | --- | --- |
| file 网关地址 | `power.awamGatewayUrl` | 默认 `http://127.0.0.1:18787`；托管模式只读（由宿主写入） |
| Prowlarr API Key | `ext.awam.file-gateway.prowlarr-api-key` | 注入 `AWAM_PROWLARR_API_KEY`；留空则 Prowlarr 后端不可用，**保存后重启网关生效** |

可执行文件覆盖（`AWAM_ES_EXE` / `AWAM_RCLONE_EXE` 等）见 [README](../README.md#configuration)。

## 5. 后端服务与端口

| 项 | 值 |
| --- | --- |
| sidecar | `awam-resource-gateway`：`src/awam_resource_gateway/__main__.py http` |
| 默认监听 | `http://127.0.0.1:18787`（`AWAM_GATEWAY_PORT`） |
| 健康与能力发现 | `GET /api/backends` |
| MCP | `python -m awam_resource_gateway mcp`（stdio，供 AI 客户端；工具清单见 README） |
| 安全 | 破坏性远程操作必须显式传 `allow_destructive=true`；密钥只放 `.env` / 设置，绝不入库 |

## 6. 故障排查

- **页面显示离线**：点页面上的启动按钮（`managed_dependency_ensure`）；网关与 AFM 共用
  `127.0.0.1:18787`，自跑实例与托管实例附着同一端口。
- **浏览器书签不出现**：书签提供程序依赖网关在线；启动网关后重试。
- **Prowlarr 搜索为空**：确认已填 API Key 并重启网关（保存只落设置，不热加载）。
- **某后端报 `configured executable not found`**：对应外部工具（`es.exe`、`rclone` 等）
  不在 PATH 或覆盖路径失效；后端会优雅降级，不影响其它后端。

## 7. 相关文档

- [README](../README.md)：特性、CLI、MCP 工具、环境变量（English）
- [uri-spec.md](uri-spec.md)（URI 规范）· [browser-bookmarks.md](browser-bookmarks.md) · [qbittorrent-webui.md](qbittorrent-webui.md)
- AFM 侧：`docs/feature-pack-format.md`（扩展清单与分发格式）
