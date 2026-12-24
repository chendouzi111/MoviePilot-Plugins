# 项目架构与连接架构（插件市场索引仓库）

```text
GitHub: chendouzi111/MoviePilot-Plugins（本仓库）
 ├─ package.v3.json    插件清单（5 个插件）：版本/标签/图标/README 地址/项目仓库
 └─ Releases/          每个插件版本的 zip 资产（<pluginid>_v<version>.zip）
        ▲
        │ 下载 Release 资产安装
MoviePilot v3 插件市场
        │
        ├─ AgentTrustRelay / AgentTrustRelayStd ──▶ MP小程序公共版 ──▶ Relay Gateway ──▶ NAS 插件
        └─ AgentTrust / AgentTrustGateway ─────────▶ MP小程序直连版 ──▶ MoviePilot（可选 ESA 边缘）
```

- 源码项目仓库通过 `repo`/`project_url` 关联；`plugin_readme` 指向源码仓库 raw README。
- 索引不存插件源码；发布流程见 `docs/install.md`。
- 连接架构取决于具体插件版本（见各项目仓库 `docs/architecture.md`）。
