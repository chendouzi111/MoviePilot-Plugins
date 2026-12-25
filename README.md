# MoviePilot-Plugins · 插件市场索引仓库

本仓库是 MoviePilot v3 的**插件市场索引**（只放 `package.v3.json` 与说明文档，不放插件源码）；每个插件版本通过本仓库的 GitHub Release 资产分发。各插件的源码、完整文档与 Gateway 代码在各自独立项目仓库。

## 插件列表

| 插件 ID | 显示名称 | 版本 | 适用小程序 | 说明 | 源码仓库 |
| --- | --- | --- | --- | --- | --- |
| `AgentTrustRelay` | 微信互联网关版 | 2.8.0 | MP小程序公共版 | 内置 Relay Gateway（可开关）+ 可选 ESA 自动配置/证书（开关默认关）+ 全部小程序能力；内置独立签到引擎 | https://github.com/chendouzi111/moviepilot-agenttrust-relay-allinone |
| `AgentTrustRelayStd` | 微信互联标准版 | 1.4.0 | MP小程序公共版 | 出站 WSS 连接外部 Relay Gateway + 全部小程序能力；内置独立签到引擎 | https://github.com/chendouzi111/moviepilot-agenttrust-relay |
| `AgentTrust` | 微信直连标准版 | 2.3.0 | MP小程序直连版 | 直连小程序：授信/通知/微信推送/站点/插件/系统接口服务；内置独立签到引擎、定时自动站点签到 | https://github.com/chendouzi111/moviepilot-agenttrust |
| `AgentTrustGateway` | 微信直连网关版 | 1.4.0 | MP小程序直连版 | 直连标准版 + 阿里云 ESA 自动配置/免费 SSL 证书；内置独立签到引擎、定时自动站点签到 | https://github.com/chendouzi111/moviepilot-agenttrust-gateway |
| `OpenCodeFreeProxy` | 免费模型中转 | 2.0.1 | — | 本机 OpenCode 免费模型中转（OpenAI/Anthropic 兼容） | https://github.com/chendouzi111/moviepilot-opencode-free-proxy |

## 配套小程序仓库

- MP小程序公共版（微信互联中转版）：https://github.com/chendouzi111/mp-miniapp-public
- MP小程序直连版（直接登录 MoviePilot）：https://github.com/chendouzi111/moviepilot-agent-miniapp

## 安装教程

1. 打开 MoviePilot v3 → 插件管理 → 插件市场源，添加本仓库地址：
   `https://github.com/chendouzi111/MoviePilot-Plugins`
2. 在插件市场中搜索插件名称或 ID，选择上表版本安装。
3. 各插件详细安装/配置/使用教程见对应源码仓库的 `README.md` 与 `docs/`：
   - 安装：`docs/install.md`
   - 使用：`docs/usage.md`
   - 版本功能与版本区别：`docs/versions.md`
   - 接口文档：`docs/api.md`
   - 项目架构/连接架构：`docs/architecture.md`

## 版本区别速览

- **公共版链路**：`MP小程序公共版` 经 Relay Gateway 访问家里 MoviePilot，适合 NAS 无公网 IP/域名。
  - `AgentTrustRelayStd` 基础版：需要自己部署/使用外部 Relay Gateway。
  - `AgentTrustRelay` 互联网关版：插件内置 Relay Gateway（可开关）；可选阿里云 ESA 自动配置/证书。
- **直连链路**：`MP小程序直连版` 打开直接登录 MoviePilot，无需 NAS 绑定/扫码配对。
  - `AgentTrust` 直连标准版：只提供插件接口，公网 HTTPS 入口由你自行准备。
  - `AgentTrustGateway` 直连网关版：额外提供阿里云 ESA 自动配置、回源/CNAME 维护与免费 SSL 证书（开关默认关闭）。

## 插件开发者：发布新版本流程

1. 在对应插件项目仓库修改代码并同时提升 `plugins.v3/<id>/__init__.py` 的 `plugin_version` 与仓库 `package.v3.json` 的 `version`；版本历史必须按语义版本严格降序且第一项为当前版本。
2. 推送项目仓库代码。
3. 在本仓库创建 GitHub Release：
   - tag：`<PluginId>_v<version>`（区分大小写）
   - asset：`<pluginidlower>_v<version>.zip`，zip 根目录为小写插件目录（如 `agenttrustrelay/`），排除 `__pycache__`/`*.pyc`。
4. 更新本仓库 `package.v3.json` 对应条目（版本、history、说明、`release: true`、完整图标 URL、`plugin_readme`、`repo`/`project_url`），提交推送。
5. 插件市场检查：MP 强制刷新后应能看到新版本；条目字段说明：
   - `release: true`：告诉 MP 从本仓库 Release 资产安装（本仓库没有 `plugins.v3/` 源码目录）；
   - `icon` / `plugin_readme`：必须为可访问 raw URL；
   - `repo` / `project_url`：指向源码项目仓库。

## 发布与脱敏规范

- 本仓库与所有公开项目仓库不得包含真实 AccessKey、AppSecret、API Key、密码、个人域名、模板 ID、AppID（插件清单里的通用示例除外）或用户数据。
- 插件源码仓库保留真实部署配置为本地隐藏文件/占位符；文档用 `example.com` 等示例。
- 每次改动同步推送对应 GitHub 仓库，并在聊天中汇报仓库、commit、修改文件、改动内容、脱敏情况与是否重启。

## 许可证

MIT（各项目仓库以各自 LICENSE 为准）。
