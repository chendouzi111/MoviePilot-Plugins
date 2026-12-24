# 安装教程（插件市场索引仓库）

## 用户：通过本索引安装插件

1. MoviePilot v3 → 插件管理 → 插件市场源，添加：
   `https://github.com/chendouzi111/MoviePilot-Plugins`
2. 刷新/搜索插件（如「微信互联网关版」「微信直连标准版」），选择版本安装。
3. 安装时 MoviePilot 会从本仓库对应 GitHub Release 下载 zip 资产；请确保本仓库网络可访问 GitHub。
4. 安装后按插件自身 `docs/install.md` 配置。

> 若市场源中已有旧版本，请在市场「强制刷新」或重启后再搜；索引条目通过 `release: true` 指向本仓库 Release 资产。

## 开发者：发布新版本

1. 更新插件项目仓库代码/版本号（`plugins.v3/<id>/__init__.py` 的 `plugin_version` 与项目 `package.v3.json` 的 `version`）。
2. 推送项目仓库；在本仓库创建 Release（tag `<PluginId>_v<version>`），上传 `<pluginid>_v<version>.zip`（zip 根目录为小写插件目录）。
3. 更新本仓库 `package.v3.json` 的对应条目（version、history、description、icon、plugin_readme、repo、project_url、`release: true`），提交推送。

安装教程/使用教程详见各插件仓库 `docs/`。
