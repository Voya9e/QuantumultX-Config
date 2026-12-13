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
- 默认 DNS 使用阿里与腾讯双服务商 DoH；保留 iCloud、腾讯及微信原有专用 DNS 和 Apple 下载 alias。
- 节点测速保留 Quantumult X 兼容的 HTTP HEAD 地址；免费订阅默认关闭。原有策略组和自动优选机制不变，请选择可信订阅；测速不等于可信度验证。
- 保留全部原有 Rewrite 订阅及本地重写配置；用户确认原远程资源实机测试通过，但部分源码未能独立安全审计。
- 远程 AI 规则改用 MetaCubeX `category-ai-!cn.list`、Apple Intelligence 统一使用 Sukka 规则源，并关闭原生 QX 远程规则多余的 `opt-parser` 解析；`ASN.China.list` 移至远程规则末尾作国内 ASN 兜底。
- 移除会误将 Google FCM 推送与更新域名强行直连的 `Unbreak.list`，将真正需要的腾讯视频、微信 DoH、友盟推送防误杀规则以及 Google Voice、OneDrive (`skyapi.live.net`)、Copilot/ChatGPT 补充规则收敛至 `[filter_local]`；`ddgksf2013.top` 指向 `漏网之鱼`。
- 导入前备份配置和私有 CA；不要公开 p12 或 passphrase。导入后核对实际 MITM 主机名、节点及规则，测试邮件、AI、银行、去广告、局域网访问及下载；出现异常先关闭 MITM。

## 致谢

感谢 [@ddgksf2013（墨鱼）](https://github.com/ddgksf2013)、[@blackmatrix7](https://github.com/blackmatrix7)、[@KOP-XIAO](https://github.com/KOP-XIAO)、[@Orz-3](https://github.com/Orz-3) 及所有规则和脚本维护者。
