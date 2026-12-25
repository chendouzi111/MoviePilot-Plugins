# 版本功能与版本区别（插件市场索引）

## 当前索引插件

| 插件 | 版本 | 定位 |
| --- | --- | --- |
| AgentTrustRelay | 2.5.0 | 微信互联网关版（MP小程序公共版）：内置网关可开关 + ESA 可开关（默认关）+ 内置独立签到引擎 |
| AgentTrustRelayStd | 1.3.1 | 微信互联标准版（MP小程序公共版）：外部 Relay Gateway + 内置独立签到引擎 |
| AgentTrust | 2.2.0 | 微信直连标准版（MP小程序直连版）：直连接口服务 + 定时自动站点签到 + 内置独立签到引擎 |
| AgentTrustGateway | 1.2.0 | 微信直连网关版（MP小程序直连版）：直连 + ESA 可开关（默认关）+ 定时自动站点签到 + 内置独立签到引擎 |
| OpenCodeFreeProxy | 2.0.1 | 免费模型中转（本机 8787） |

## 版本区别

- 公共版链路用 `AgentTrustRelay` / `AgentTrustRelayStd`；直连版链路用 `AgentTrust` / `AgentTrustGateway`，两套小程序插件 ID 不混用。
- `AgentTrustRelay` 与 `AgentTrustGateway` 的 ESA 自动配置均默认关闭；关闭时页面不显示、后台不运行，开启后才有阿里云/域名/证书能力。
- 旧 openid 迁移功能已在 `AgentTrustRelay` / `AgentTrustRelayStd` 1.2.0+ 移除。
