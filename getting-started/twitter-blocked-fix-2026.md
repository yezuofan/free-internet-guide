# 推特打不开一直转圈怎么解决：十个域名解析实测（2026-12-20）

> 本文是 [huanghaiwan.com 博客完整版](https://huanghaiwan.com/posts/twitter-blocked-fix-2026/)的压缩版。X 不是一个网站，是十个域名在分工：主站、接口、脚本、图片、视频、短链各在不同域名上，坏一处只坏一段。

## 太长不看版

| 症状 | 卡在哪 | 三十秒确认 |
|:--|:--|:--|
| 白屏 / 一直转圈 | 解析被换了答案或规则没命中 | `nslookup x.com`，回的不是 172.66 / 162.159 段就是被换了 |
| 图片全灰 | `pbs.twimg.com` 没进规则 | F12 看红掉那条的域名 |
| 视频转圈 | `video.twimg.com` 没走代理 | 图能看、视频不能播 |
| 手机转圈电脑顺 | 手机没开 TUN 或分应用规则漏了 X | 手机浏览器对照 |
| 装上了点没反应 | 华为这类没有谷歌服务的机器 | 看有没有 Google 服务框架 |
| 登录报错 / 429 | 出口 IP 被 X 标记，或地区来回跳 | 换固定地区节点再登 |
| 私信转半天 | `api.x.com` 没走代理，或撞限流 | 时间线能刷、只有私信转 |
| 全世界都不行 | 平台自己挂了 | 查 Downdetector |

## 十个域名，今早实测

| 域名 | 管什么 | 四个明文解析器 | 阿里自家 DoH | Google / Cloudflare DoH |
|:--|:--|:--|:--|:--|
| twitter.com | 老域名，跳 x.com | 69.171.235.22（Meta TFBNET3） | 69.171.235.22 | 162.159.140.229 |
| x.com | 主站 | 157.240.21.9（Meta THEFA-3），十分钟后变 104.16.252.55 | 128.242.240.20（NTT） | 172.66.0.227 |
| api.x.com | 网页和 App 接口 | 108.160.170.41（Dropbox） | 199.59.148.6（推特旧段） | 172.66.0.227 / 162.159.140.229 |
| api.twitter.com | 老接口 | 157.240.7.20（Meta） | 31.13.92.37 → 174.132.167.252 | 162.159.140.229 / 172.66.0.227 |
| abs.twimg.com | 网页脚本样式 | 108.160.170.33（Dropbox） | 103.214.168.106（东京机房） | 151.101.88.159（Fastly） |
| pbs.twimg.com | 图片 | 173.252.108.3（Facebook），十分钟后变 157.240.15.8 | 31.13.68.169（Facebook） | 151.101.88.159 |
| video.twimg.com | 视频 | 208.31.254.33（Sprintlink） | 199.59.150.44（推特旧段） | 151.101.88.158 |
| t.co | 短链 | 104.244.42.197（推特自有段） | 174.132.167.252（微软） | 162.159.140.229 |
| ton.twitter.com | 内部分发 | 157.240.7.20（Meta） | 104.244.42.197 | 172.66.0.227 |
| mobile.twitter.com | 手机老入口 | 69.171.235.22（Meta） | 157.240.7.20 | 172.66.0.227 / 162.159.140.229 |

- 明文那列是 223.5.5.5、119.29.29.29、114.114.114.114、8.8.8.8 四个解析器发的查询，**四个答案完全一致**——改 DNS 改的是「问谁」，改不了「路上被换答案」。
- 假地址全在 Meta、Facebook、Dropbox、微软、Sprintlink、东京一家云商名下。一家社交站不可能同时住在六家。IPv6 那一路回 `2001::1`（Teredo）和 `2a03:2880:…:face:b00c:…`（脸书招牌段）。
- **答案十分钟就换**：x.com 从 157.240.21.9 变 104.16.252.55，pbs.twimg.com 从 173.252.108.3 变 157.240.15.8，阿里 DoH 的 api.twitter.com 也换了；加密查询那三条一个字节没动。所以照文章抄 hosts，过两天就废。

## 拿真地址问，它自己会说域名分工

- `x.com` 真地址（172.66.0.227）回 200，页头 `server: cloudflare envoy`、`x-server: x-web`，`link:` 里明写要让浏览器预连 `abs.twimg.com`、`api.x.com`、`pbs.twimg.com`；`alt-svc: h3=":443"`（开了 HTTP/3）。
- HTML 13,280 字节，引用四个静态资源，全在 `abs.twimg.com`：未压缩合计 602,501 字节，压缩后传输 126,418 字节。
- `timing-allow-origin` 头里列了五个入口域名：twitter.com / mobile.twitter.com / x.com / mobile.x.com / lite.x.com。实测 `mobile.x.com` 302 回 x.com，`lite.x.com` 已 404。
- `api.x.com` 根路径 404，`abs/pbs/video` 根路径 400——**400 和 404 说明域名活着**，别判死。
- 用 Twitterbot UA 取 `x.com/X`：页面 43,624 字节，og:image 指向 pbs 头像 400×400 = 10,817 字节，横幅 1500×500 = 5,511 字节、600×200 = 1,741 字节。

## 规则只写 x.com，等于半个推特没走代理

图片在 `pbs.twimg.com`、视频在 `video.twimg.com`、脚本在 `abs.twimg.com`、短链在 `t.co`——没有一条带 twitter.com 后缀。手写五条就够：

```
DOMAIN-SUFFIX,x.com,PROXY
DOMAIN-SUFFIX,twitter.com,PROXY
DOMAIN-SUFFIX,twimg.com,PROXY
DOMAIN-SUFFIX,t.co,PROXY
DOMAIN-SUFFIX,syndication.twimg.com,PROXY
```

## 华为手机：先看有没有谷歌服务

2019 年 5 月 21 日央视网报道过谷歌暂停对华为部分业务，之后华为新机出厂不带谷歌服务框架（GMS）。X 的安卓 App 照谷歌服务那套写，装进去容易卡在登录或收不到推送。省事的做法：浏览器开 x.com，菜单里「添加到主屏幕」（缺点是没有推送）。这一条跟节点快慢无关，换节点解决不了。

苹果手机两个坑：分应用规则没把 X 的 App 勾进去；没开增强模式（TUN），App 自己绕出去。用 Safari 开 x.com 对照一次就能分清。

## 刷推特不吃流量

首屏四份资源压缩后 126,418 字节，头像 10,817 字节。配图按一张 100KB 估（假设），一天两百张 20MB，一个月 600MB——30GB 档都用不完。**冲着刷推特买大流量档是伪需求**；真正吃流量的是视频，真正卡人的是出口 IP 干不干净。第三方 2026 年的修复指南都提到 X 会拦被标成 VPN 或机房的出口 IP，频繁切地区也会触发验证。

## 按用途挑一档

| 机场 | 档位 | 价格 | 流量 | 设备 | 入口 |
|:----|----|----|----|----|----|
| SakuraCat | 微量X基础节点 | ¥3.8/月 | 10GB | 3 台 | [👉 看看](https://api.huanghaiwan.com/go/SakuraCat) |
| 自由猫 | 流浪猫 | ¥12/月 | 100GB | 3 台 | [👉 看看](https://api.huanghaiwan.com/go/自由猫) |
| 瑶瑶领先 | 大流量套餐 | ¥9.9/月 | 384GB | 3 台 | [👉 看看](https://api.huanghaiwan.com/go/瑶瑶领先) |
| 贝雪云 | Lite 轻量 | ¥9.9/月 | 100GB | 3 台 | [👉 看看](https://api.huanghaiwan.com/go/贝雪云) |
| 仙路湾 | 高级会员 | ¥20/月 | 100GB | 5 台 | [👉 看看](https://api.huanghaiwan.com/go/仙路湾) |
| SS-ID | 100G月流量 | ¥20/月 | 100GB | 5 台 | [👉 看看](https://api.huanghaiwan.com/go/SS-ID) |
| 云起机场 | VPS直连畅享版 | ¥22.5/月 | 200GB | 10 台 | [👉 看看](https://api.huanghaiwan.com/go/云起机场) |
| 大象网络 | 高级套餐 | ¥35/月 | 300GB | 5 台 | [👉 看看](https://api.huanghaiwan.com/go/大象网络) |

只刷图文：自由猫 ¥12 的 100GB 档够用（3 台设备）。要设备多：云起机场 ¥22.5 给 10 台，是这八行里最多的一档。要长期登号怕 IP 被标记：仙路湾 ¥20（机房 IP + ISP 住宅 IP）或大象网络 ¥35。

## 更多阅读

- [机场推荐总表 2026](https://huanghaiwan.com/posts/airport-ranking-july-2026/)
- [YouTube 打不开：先分清卡在哪一层](https://huanghaiwan.com/posts/youtube-blocked-fix-2026/)
- [Pixiv 打不开：解析实测与防盗链](https://huanghaiwan.com/posts/pixiv-blocked-fix-2026/)
- [GitHub 打不开：git 不读系统代理](https://huanghaiwan.com/posts/github-blocked-fix-2026/)
- [海外社交 App 横评（Telegram / Discord / WhatsApp / Instagram）](https://huanghaiwan.com/posts/overseas-social-app-access-guide-2026/)

*域名解析实测为 2026 年 12 月 20 日早上（广州联通出口）。价格与档位为各自官网当前套餐页原文，以官网实时为准。完整版见 [huanghaiwan.com](https://huanghaiwan.com/posts/twitter-blocked-fix-2026/)。*
