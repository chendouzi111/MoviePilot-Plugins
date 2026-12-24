# 使用教程（插件市场索引仓库）

- 本仓库不直接运行，只作为 MoviePilot 插件市场索引；`package.v3.json` 中每个条目对应一个插件及源码项目仓库。
- 安装后在 MoviePilot 插件管理页配置/启用；各插件的使用方法见条目中 `plugin_readme` 与项目仓库 `README.md`。
- 版本选择：MoviePilot 会按 `version` 与 `history` 展示；更新索引后可在插件市场刷新。
- 遇到「插件源码目录不存在」：通常是本仓库缺少对应 Release zip 资产，检查 Release 资产名与 tag。
- 图标/README 不显示：检查 `icon`/`plugin_readme` 的 raw URL 是否可访问、分支是否为 `main`。
