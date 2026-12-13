# mihomo 国内直连候选名单

[direct-cn.yaml](direct-cn.yaml) 只匹配列出的完整主机名。例如 `www.baidu.com` 命中，`new.baidu.com` 不命中。一个网站的登录、图片、下载和视频可能使用不同主机，未列出的主机继续按后续规则处理。按需逐项补充，避免为加速一个页面放行整个云平台或 CDN。

首批按常见服务及 [Mainland_Domestic](../Rules/Mainland_Domestic.list)、[WeChat](../Rules/WeChat.list)、[Bilibili](../Rules/Bilibili.list) 中的候选域名人工挑选。没有导入整份列表。新增条目只用 `DOMAIN`，不按地区、IP、ASN、关键词、顶级域或后缀扩大范围。公开名单不要写入内部地址、个人租户或凭据。

## 在多台机器间同步

从 `zzgosh/rule-set` 选择同一个已核对的提交，比较新旧名单，将文件复制到各机 mihomo 配置目录下的 `rules/direct-cn.yaml`。记录提交号和文件校验值，更新前保留上一版。使用本地文件可以避免远端提交自动改变直连范围。

以下片段说明如何引用，不能直接替换完整配置。把现有 SSH、Tailscale、局域网、DNS 和强制代理规则放在这条例外之前。示例只对 TCP 80、443 端口放行，其他端口（如 SSH 的 22）和 UDP 不命中。端口不能识别应用协议，复用 443 的 SSH 等连接仍需优先单独处理。

```yaml
rule-providers:
  direct-cn:
    type: file
    behavior: classical
    format: yaml
    path: ./rules/direct-cn.yaml

rules:
  # 放在更高优先级的例外之后、普通公网流量的兜底规则之前。
  - AND,((NETWORK,TCP),(DST-PORT,80/443),(RULE-SET,direct-cn)),DIRECT
```

名单自身不指定出口。若目标是让未列出的公网主机默认走代理，必须另外检查原配置中的直连规则和最终出口，尤其是 `GEOSITE,cn`、`GEOIP,CN` 和 UDP 规则。SSH、Tailscale、DNS 和代理节点的连通性应独立验证，不依赖这份业务名单。发布或下载文件不会自动启用它。
