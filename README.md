<div align="center">

# Quantumult X 配置

基于墨鱼配置整理的个人版 Quantumult X 配置文件

[配置文件](https://raw.githubusercontent.com/Voya9e/QuantumultX-Config/main/QuantumultX.conf) · [上游项目](https://github.com/ddgksf2013/ddgksf2013) · [墨鱼原始配置](https://ddgksf2013.top/Profile/QuantumultX.conf)

</div>

---

## 配置简介

本仓库以 [@ddgksf2013（墨鱼）](https://github.com/ddgksf2013/ddgksf2013) 的配置为基础，结合个人使用习惯整理策略组与分流规则。

- 保留并调整常用代理策略组与区域测速组
- 将国际媒体策略组命名为 `Stream`，将 Twitter 策略组命名为 `X`
- X CDN 资源（`twimg.com` 及其子域名）统一使用 `Stream` 策略组
- 自动选择与地区测速组的检测周期为 900 秒
- 自动选择正则排除名称包含“网易”或“墨鱼”的节点
- 保留原有本地分流、远程分流及远程重写配置，默认 DNS 使用 DoH

- [BankHK](https://github.com/Voya9e/Rules/blob/main/BankHK/BankHK.list) 通过远程订阅绑定同名策略组，与 Mihomo 版覆盖相同的银行及相关服务。图标与规则均位于 `BankHK/` 目录。 `BankHK` 默认直连，可手动选区。升级后若保留了旧选择，请手动切回直连。
- [AppleMusicAPI](https://github.com/Voya9e/Rules/tree/main/AppleMusicAPI) 在规则分流模式下将指定接口交给 `AppleMusic` 手动策略组（默认美国，可独立切换地区或直连），音频 CDN 沿用现有规则。家庭 Wi-Fi 使用全局直连时由路由器分流。

## 使用方式

在 Quantumult X 中添加配置文件时，使用以下订阅地址：

```text
https://raw.githubusercontent.com/Voya9e/QuantumultX-Config/main/QuantumultX.conf
```

也可以直接打开 [QuantumultX.conf](https://github.com/Voya9e/QuantumultX-Config/blob/main/QuantumultX.conf) 查看配置内容。

## 说明

- 远程规则和重写资源由各自上游维护，具体功能及可用性以资源作者发布内容为准。
- 节点来自用户自己的订阅；请按实际节点名称检查策略组匹配情况。
- 修改前建议备份现有配置，并根据自己的节点与使用需求调整策略。

## 安全设计与使用注意事项

- MITM 恢复上游 TLS 证书验证；邮件、AI、账户认证及已知金融域名排除解密。排除列表不是完整的金融域名清单。
- 在 `[dns]` 的 `excluded_ssids` 中把 `wifi1, wifi2` 改为家庭 Wi-Fi 名称，并与本机 `running_mode_trigger` 保持一致。家庭网络使用系统 DNS，请确认 DHCP 下发的是路由器地址。其他网络默认使用阿里云（`223.5.5.5`）与腾讯 DNSPod（`1.12.12.12`）纯 IP DoH，避免国内直连海外 DoH 被阻断；Quantumult X 的 `[dns]` 模块固定走本地直连，而命中前置域名代理规则的海外域名会跳过本地 DNS，直接由远程代理节点在海外解析。保留 Apple 下载 alias，移除原有明文专用解析。
- 节点测速保留 Quantumult X 兼容的 HTTP HEAD 地址；免费订阅默认关闭。原有策略组和自动优选机制不变，请选择可信订阅；测速不等于可信度验证。
- 保留全部原有 Rewrite 订阅及本地重写配置；用户确认原远程资源实机测试通过，但部分源码未能独立安全审计。
- 远程 AI 规则改用 MetaCubeX `category-ai-!cn.list`、Apple Intelligence 统一使用 Sukka 规则源，并关闭原生 QX 远程规则多余的 `opt-parser` 解析；在细分代理规则之后、`ASN.China.list` 之前加入 `海外网站`（`Global.list`），用于减少海外域名触发本地 IP / GeoIP 预解析；`ASN.China.list` 置于远程规则末尾作国内 ASN 兜底。
- 移除会误将 Google FCM 推送与更新域名强行直连的 `Unbreak.list`，将真正需要的腾讯视频、微信 DoH、友盟推送防误杀规则以及 Google Voice、OneDrive (`skyapi.live.net`)、Copilot/ChatGPT 补充规则收敛至 `[filter_local]`；`ddgksf2013.top` 指向 `漏网之鱼`。
- 导入前备份配置和私有 CA；不要公开 p12 或 passphrase。导入后核对实际 MITM 主机名、节点及规则，测试邮件、AI、银行、去广告、局域网访问及下载；出现异常先关闭 MITM。

## 致谢

感谢 [@ddgksf2013（墨鱼）](https://github.com/ddgksf2013)、[@blackmatrix7](https://github.com/blackmatrix7)、[@KOP-XIAO](https://github.com/KOP-XIAO)、[@Orz-3](https://github.com/Orz-3) 及所有规则和脚本维护者。
