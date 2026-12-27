# Mihomo 分流规则

[rules.yaml](rules.yaml) 包含分流、DNS 和嗅探配置。Google 和 Bing 搜索走代理，局域网与国内服务直连，广告域名拦截，其余流量默认代理。

## 使用

将 `rules.yaml` 中的 `dns`、`sniffer`、`rule-providers` 和 `rules` 替换到 Mihomo 配置的同名段，保留订阅中的节点与策略组，并使用规则模式。

规则统一引用 `PROXY`、`DIRECT` 和 `REJECT`。`PROXY` 组只放代理节点或代理组；节点增删、改名和均衡方式由订阅维护。

Google、Google CN、Google Play 和 YouTube 列表统一走 `PROXY`，优先于广告和国内直连规则。DNS 策略引用相同列表，经代理使用境外 DNS。

Bing 搜索、图片及相关接口用本地 `DOMAIN-SUFFIX` 规则指定 `PROXY`，排在广告拦截之后、通用代理和直连列表之前。规则不指定搜索地区或显示语言，地区偏好在 [Bing 设置](https://www.bing.com/account/general)中调整。

规则列表通过 `rule-providers` 引用上游，下载到本地缓存，每天通过 `PROXY` 检查更新。首次导入后，在客户端确认这些集合已加载；Google 集合缺失时，后面的国内直连规则可能接管相同域名。

## 来源

- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)：引用 `meta` 分支的 Google、Google CN、Google Play 和 YouTube 域名列表。
- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)：引用 `release` 分支的 Google、代理、直连、广告、局域网和 IP 列表，其中 Google 列表也走代理。

第三方规则数据沿用 GPL-3.0，许可证原文见 [LICENSE](LICENSE)。
