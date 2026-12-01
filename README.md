<div align="center">

# Shadowrocket 分流配置

面向中国大陆网络的日常配置，涵盖服务分流、加密 DNS 与广告域名拦截。

[快速导入](#快速导入) · [查看分流策略](#分流策略) · [下载配置](https://raw.githubusercontent.com/zswsvv/shadowrocket-config/main/%E5%B0%8F%E7%81%AB%E7%AE%AD%E9%85%8D%E7%BD%AE%E8%A7%84%E5%88%99TG@zswsv.conf) · [问题反馈](https://github.com/zswsvv/shadowrocket-config/issues/new)

</div>

## 快速导入

<img src="assets/import-qr.png" width="176" height="176" alt="Shadowrocket 配置导入二维码">

在电脑上打开本页，用 iPhone 扫码导入。手机上也可以复制下面的地址，在 Shadowrocket 的 **配置 → ＋** 中粘贴并下载。

```text
https://raw.githubusercontent.com/zswsvv/shadowrocket-config/main/%E5%B0%8F%E7%81%AB%E7%AE%AD%E9%85%8D%E7%BD%AE%E8%A7%84%E5%88%99TG@zswsv.conf
```

下载后选中 `小火箭配置规则TG@zswsv.conf`，点击 **使用配置**。回到首页选择自己的节点，将 **全局路由** 设为 **配置**，然后重新连接。

## 分流策略

| 流量 | 默认策略 | 可以在哪里调整 |
| :--- | :--- | :--- |
| 局域网、国内服务 | 直连 | 私有网络、国内服务 |
| Apple、Microsoft | 服务组默认直连，Apple 推送单独分流 | 苹果服务、苹果推送、微软服务 |
| Google、YouTube、AI、Telegram、GitHub、邮件 | 通过已选代理节点 | 各服务对应的策略组 |
| 命中广告或追踪规则 | 拒绝连接 | 广告拦截 |
| 其他境外流量、未命中规则的流量 | 通过已选代理节点 | 非中国、漏网之鱼 |

配置内置香港、台湾、日本、美国、新加坡和韩国的自动测速组。保持服务组的默认选项即可使用首页节点，需要指定地区时再单独调整。

## DNS 路径

```mermaid
flowchart LR
    A["Shadowrocket 处理的域名查询"]
    A -->|局域网名称| L["系统 DNS"]
    A -->|直连域名| D["国内 DoH"]
    A -->|代理域名| P["经代理访问 DoH"]
```

直连使用阿里云和 DNSPod 的 DoH，代理 DNS 使用 Cloudflare 和 Google。导入配置无需安装 HTTPS 解密证书。

## 使用说明

<details>
<summary><strong>YouTube 为什么还有视频广告？</strong></summary>

域名规则可以拦截独立的广告与追踪请求。片头和插播广告有时与正片共用播放域名，仅靠域名规则无法可靠区分。 [AdGuard 技术说明](https://adguard.com/fc/uk/blog/youtube-ads-in-safari-explained.html)

</details>

<details>
<summary><strong>遇到广告误拦或服务走错策略怎么办？</strong></summary>

在 Shadowrocket 的连接日志里核对域名和命中的策略。若确认是「广告拦截」误拦，可临时切到 `DIRECT` 验证。反馈时请提供目标域名、实际策略和预期策略，提交前请删掉日志里的订阅链接和节点凭据。 [提交 Issue](https://github.com/zswsvv/shadowrocket-config/issues/new)

</details>

<details>
<summary><strong>规则如何更新？</strong></summary>

外部规则引用固定到 Git 提交。仓库发布新版配置后，使用同一个导入地址重新下载即可。首次加载需要手机能够访问 GitHub 的规则下载地址。

</details>

## 规则来源

策略编排参考 [Johnshall 的懒人配置](https://johnshall.github.io/Shadowrocket-ADBlock-Rules-Forever/lazy_group.conf)。外部规则来自 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 和 [LingJingMaster/Shadowrocket-Rules](https://github.com/LingJingMaster/Shadowrocket-Rules)。介绍结构参考 [h2y/Shadowrocket-ADBlock-Rules](https://github.com/h2y/Shadowrocket-ADBlock-Rules)。
