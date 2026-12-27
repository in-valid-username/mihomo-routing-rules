# Mihomo 分流规则

[rules.yaml](rules.yaml) 包含 Mihomo 的分流、DNS 和域名嗅探配置。整体采用白名单思路：局域网、国内服务和 Apple / iCloud 走直连，广告域名拦截，Google 与 Bing 强制走代理，其余未命中的流量默认走代理。

## 使用方法

将 [rules.yaml](rules.yaml) 中的 `dns`、`sniffer`、`rule-providers` 和 `rules` 四部分替换到 Mihomo 配置的对应位置，保留订阅原有的节点和策略组，并将客户端切换到规则（Rule）模式。

规则只用到 `PROXY`、`DIRECT` 和 `REJECT`，确保配置里有一个名为 `PROXY` 的策略组，把代理节点或代理组放进去即可。后续节点增删、改名或调整均衡方式都由订阅维护，不需要修改规则文件。

## 规则说明

Google、Google CN、Google Play 和 YouTube 相关列表排在最前面，优先级高于广告拦截和国内直连。DNS 策略同样引用这批列表，经由代理使用境外 DNS 解析，避免部分域名被误判直连或解析异常。

Bing 搜索、图片及相关接口通过本地 `DOMAIN-SUFFIX` 规则指定走 `PROXY`，排在广告拦截之后、通用代理和直连列表之前。规则不限制搜索地区或显示语言，地区偏好可在 [Bing 设置](https://www.bing.com/account/general)中自行调整。

上游规则列表会缓存到本地，默认每天通过 `PROXY` 检查更新。首次导入后，建议在客户端确认这些规则集均已正常加载；如果 Google 相关列表未能拉取成功，后面的国内直连规则可能会接管部分相同域名。

## 规则来源

- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)：使用 `meta` 分支的 Google、Google CN、Google Play 和 YouTube 域名列表。
- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)：使用 `release` 分支的 Google、代理、直连、Apple / iCloud、广告拦截、局域网以及 Telegram / 国内 IP 列表，其中 Google 列表同样走代理。

第三方规则数据沿用 GPL-3.0 协议，详见 [LICENSE](LICENSE)。
