# Zephyr IP PURE

[English](README.md) | [简体中文](README.zh-CN.md)

一个免费的 IP 纯净度检测站，交叉引用最多 12 个数据源，看一个 IP 地址到底有多「干净」——是机房还是住宅、有没有上黑名单、路由怎么走、暴露了什么。

**在线站点：https://pure.kurisu0721.dpdns.org**

不用注册、没有广告。打开自动测你当前出口 IP，也可以手动输入任意 IP 查询。

![Zephyr IP PURE](https://pure.kurisu0721.dpdns.org/og.png)

## 查什么

- **身份判定** — VPN / 代理 / 机房 IP 检测、原生 IP 还是广播 IP、ASN 和运营商
- **信誉** — DNSBL 黑名单（多张表）、AbuseIPDB 举报记录
- **路由层** — BGP 前缀与 ASN 邻居、RPKI 校验状态、路由历史（走 RIPEstat）
- **暴露面** — Shodan InternetDB：这个 IP 开了哪些端口、有什么已知漏洞标记
- **注册信息** — RDAP 查注册商和网段归属
- **浏览器侧** — WebRTC 泄漏检测、系统时区与 IP 所在地是否一致
- **AI 服务连通性** — 测到 Claude / OpenAI 等服务的连通性（边界见下面的诚实说明）

结果汇总成一个 5–99 的纯净度分，附每一项扣分的明细；还有历史记录、收藏、两个 IP 的 PK 对比，报告可以导出。

## 分数怎么算

身份类信号（VPN + 代理 + 机房）经常是同一个事实的不同说法，所以合并成一个惩罚、上限 −45，不再重复叠加扣分。黑名单、滥用举报、路由异常是独立信号，单独计算。最终分数钳制在 5–99。部分数据源不可用时，页面会标注「低置信度」，不会拿缺失的数据硬凑一个看起来很精确的分。

> **诚实说明 — 连通性 ≠ 解锁。** AI 服务那一栏只能测你的网络能不能连通到那些服务。浏览器跨域限制下，`no-cors` 探针里 403 和 200 看起来是一样的，所以任何前端工具都测不出 Claude / Netflix 到底给不给你服务。这个站写的就是「连通性」，因为它测的确实只有这个。

## 数据源

| 数据源 | 提供什么 | 访问方式 |
|---|---|---|
| IP2Location (.io) | 地理位置、运营商、代理标记 | 经 Worker 中继（key 隐藏） |
| AbuseIPDB | 滥用举报记录、置信分 | 经 Worker 中继（key 隐藏） |
| IPQualityScore | 欺诈 / VPN 评分 | 经 Worker 中继（key 隐藏；可能未激活，页面会降级） |
| ipapi.is | VPN / 代理 / 机房 / 威胁标记 | 公开 API |
| RIPEstat | BGP 路由状态与历史、RPKI 校验、ASN 邻居 | 公开 API |
| Shodan InternetDB | 开放端口、主机名、漏洞标记 | 公开 API |
| RDAP (rdap.org) | 注册与网段数据 | 公开 API |
| DNSBL 列表 | 黑名单成员 | DNS-over-HTTPS |
| ip.sb / GeoJS | 地理位置交叉核对 | 公开 API |
| 浏览器 | WebRTC 泄漏、时区一致性 | 本地 |

各数据源走免费额度，可能限流；页面会显示每次实际命中的源数。

## 技术栈

- **前端**：单文件 HTML，液态玻璃 UI，托管在 Cloudflare Pages
- **中继**：Cloudflare Worker 代理需要 key 的 API，key 只放在 Worker 环境变量里、不进页面；带 1 小时边缘缓存、单 IP 限流和 Origin 白名单
- 其余数据源由浏览器直连公开的免 key API

## 隐私

- 你查询的 IP 会发给上面列出的第三方 API——这是 IP 查询的必然代价，页面上有说明。
- 历史记录和收藏只存你浏览器的 `localStorage`；服务端不建数据库存查询记录（走 Worker 中继的请求，Cloudflare 侧会有常规的边缘日志）。

## 关于

由 **KuriSu** 独立开发维护（学生）。非常欢迎对评分权重的反馈——如果你信任的 IP 被打了低分（或反过来），开个 issue 把 IP 和分数贴出来。
