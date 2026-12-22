# Twitch 打不开一直转圈怎么解决：十六个域名实测（2026-12-22）

> 本文是 [huanghaiwan.com 博客完整版](https://huanghaiwan.com/posts/twitch-blocked-fix-2026/)的压缩版。Twitch 不是一个网站：主站、接口、静态资源、图片、播放列表、视频分片、聊天室散在十来个域名上，坏一处只坏一段；而「首页能开、直播间转圈」八成是播放那一段没走代理。

## 太长不看版

| 症状 | 卡在哪 | 三十秒确认 |
|:--|:--|:--|
| 白屏 / 一直转圈 | 解析被换了答案或规则没命中 | `nslookup www.twitch.tv`，回 `199.59` 段就是被换了 |
| 首页能开、直播间转 | `usher.ttvnw.net` 或 `ttvnw.net` 没走代理 | F12 看红掉请求的域名 |
| 画面能出、几秒一卡 | 线路晚高峰带宽不够或 UDP 被限速 | 同线路切 720p 对照 |
| 视频正常、聊天框空 | `irc-ws.chat.twitch.tv` 没走代理 | 只有聊天框连不上 |
| 手机转圈电脑顺 | 手机没开 TUN 或分应用规则漏了 Twitch | 手机浏览器开 m.twitch.tv 对照 |
| 网页能开、App 转圈 | App 走 `gql.twitch.tv`、`api.twitch.tv` 两套接口 | 同网络下网页登录比一次 |
| 换韩国节点反而打不开 | Twitch 已退出韩国市场 | 换日本或新加坡节点 |
| 全世界都不行 | 平台自己挂了 | 看 status.twitch.tv |

## 十六个域名，今早实测

| 域名 | 管什么 | 四个明文解析器 | 阿里自家 DoH | Google / Cloudflare DoH |
|:--|:--|:--|:--|:--|
| www.twitch.tv | 主站 | 199.59.148.209（Twitter 旧段） | 199.59.148.201 | 151.101.194.214（Fastly） |
| twitch.tv | 301 到 www | 39.109.122.128（香港 YISU CLOUD） | 199.59.148.96 | 151.101.194.167（Fastly） |
| m.twitch.tv | 手机网页入口 | 108.160.163.117（Dropbox） | 未测 | 151.101.2.214（Fastly） |
| api.twitch.tv | App 与第三方客户端接口 | 103.73.161.52（香港 CACHETELECOMM） | 157.240.10.41（Facebook） | 18.65.125.56（CloudFront） |
| gql.twitch.tv | 网页与 App 的 GraphQL | 173.234.53.168（LeaseWeb 洛杉矶） | 199.59.149.234 | 151.101.2.214（Fastly） |
| static.twitchcdn.net | 静态资源 | 108.157.254.56（CloudFront 段） | 13.35.238.33 | 13.249.146.48（CloudFront） |
| static-cdn.jtvnw.net | 图片、表情 | 151.101.130.214（Fastly） | 151.101.90.214 | 151.101.130.214 |
| pubsub-edge.twitch.tv | 直播状态推送 | 198.27.124.186（OVH） | 202.160.128.205 | 18.65.148.65（CloudFront） |
| irc.chat.twitch.tv | 第三方客户端聊天 IRC | 208.31.254.33（Sprintlink） | 93.179.102.140（未分配段） | 34.212.92.60（AWS） |
| clips.twitch.tv | 切片页 | 98.159.108.61（IDC） | 202.182.98.125（Vultr 东京） | 151.101.2.167（Fastly） |
| player.twitch.tv | 内嵌播放器 | 148.163.48.215（IOFLOOD） | 211.104.160.39（Korea Telecom） | 151.101.2.167（Fastly） |
| hermes.twitch.tv | 内部上报 | 202.160.128.14（Twitter 亚太段） | 未测 | 3.163.218.43（AWS） |

另外四个：assets.twitch.tv 明文 199.59.149.238 → DoH 151.101.2.214（被换）；passport.twitch.tv 明文 69.63.181.12（Facebook TFBNET2）→ 3.163.224.83（被换）；irc-ws.chat.twitch.tv 明文 174.36.228.136（SoftLayer）→ 52.40.157.18（被换）；usher.ttvnw.net 明文 18.164.174.102、DoH 143.204.126.65，两边都在 CloudFront 段，**没被换**。

- 明文那列是 223.5.5.5、119.29.29.29、114.114.114.114、8.8.8.8 四个解析器发的查询，**同一刻四个答案一致**（16 个里 13 个是假的，三条例外见上）；假地址落在 Twitter 旧段、Facebook、Dropbox、OVH、LeaseWeb、香港两家小机房、IOFLOOD、Vultr 东京、韩国电信名下。IPv6 明文回 `2a03:2880:…:face:b00c:…`（脸书段），加密查询没有 AAAA 记录。
- 隔了十一分钟复测，答案没变——不像 X 那次十分钟就换；我八点再查已经换了一批、四个解析器之间也开始分岔。**但这不代表能抄 hosts**：有的域名换、有的不换，你赌不赢。
- `static.twitchcdn.net`、`static-cdn.jtvnw.net`、`usher.ttvnw.net` 明文和加密都是 CloudFront / Fastly 自己的段——**不是每条域名都被动手脚**。

## 真地址自报家门

- `www.twitch.tv` 200，HTML 226,522 字节，Brotli 后 80,810 字节；响应头写着 `twitch.lohp.countryCode=JP`（我这条出口在日本，地区按出口 IP 记）。
- 首页 preconnect 三条：`assets.twitch.tv`、`gql.twitch.tv`（crossOrigin）、`usher.ttvnw.net`（crossOrigin）；另有六条 dns-prefetch（passport、assets、gql、irc-ws.chat、hermes、usher）——**加上主站，光开首页就要连四个域名**。
- 全页引用：assets 118 处、www 34、gql 4、usher 2、static-cdn 2、passport / irc-ws / hermes / m.twitch.tv 各 1。
- 两个 preload 资源：settings.js 39,015 字节（压缩后 13,029）、core.css 101,404 字节（压缩后 14,064）；首页壳子压缩后约 107,903 字节。
- 根路径探活：`gql.twitch.tv` 400，JSON 原话是 `The "Client-ID" header is missing from the request.`；`usher.ttvnw.net` 403；assets 404；static-cdn 404；irc-ws 400——**400/403 说明域名活着**，别判死。

## 规则只写 twitch.tv，等于直播间没走代理

主站、接口、静态都吃 `.twitch.tv` 后缀，但另外三组不在树上：`*.ttvnw.net`（播放列表 + 视频分片）、`*.jtvnw.net`（图片表情）、`*.twitchcdn.net`（静态资源）。手写四条就够：

```
DOMAIN-SUFFIX,twitch.tv,PROXY
DOMAIN-SUFFIX,ttvnw.net,PROXY
DOMAIN-SUFFIX,jtvnw.net,PROXY
DOMAIN-SUFFIX,twitchcdn.net,PROXY
```

精简规则集常把这三条砍掉，砍的人是想省内存，受害的是你的直播间。CDN 主机名是随会话分的，别写死某一条主机名，用后缀盖整段。

## 手机端两个坑

分应用规则没把 Twitch 的 App 勾进去；没开增强模式（TUN），App 自己绕出去。拿浏览器开 m.twitch.tv 对照一次，十秒分清。App 走的 `gql.twitch.tv` 和 `api.twitch.tv` 今早明文分别被换成 LeaseWeb 洛杉矶与香港机房（阿里 DoH 给的 api 地址是 Facebook 的段）。

## 韩国节点别当首选

Twitch 在 2024 年 2 月 27 日关掉韩国业务，官方理由就是当地网络使用费太高，韩国用户退款也处理完了。画面中间插播那几秒黑屏是平台广告（mid-roll），换节点不会好。想不播广告可以用开源工具 Streamlink（官网 streamlink.github.io）把流交给本地播放器，但它不解决网络，域名还是那几个。

## 看直播很吃流量

- 1080p60 码率上限 6000 kbps = 750 KB/秒 = **一小时 2.7GB**；一天三小时 8.1GB，一个月 243GB。720p 约一半。
- 转码不是人人都有：Partner 有转码保证，Affiliate 排优先级，小频道可能只有源画质，连「切低画质省流量」的退路都没有（Twitch 合作伙伴权益说明口径）。
- 30GB 只够看 11 小时 1080p，100GB 约 37 小时，384GB 约 142 小时，768GB 约 284 小时。**「看 Twitch 不吃流量」是错的，跟刷社交媒体正好相反。**

## 按用途挑一档

| 机场 | 档位 | 价格 | 流量 | 设备 | 入口 |
|:----|----|----|----|----|----|
| 瑶瑶领先 | 超大流量套餐 | ¥19.8/月 | 768GB | 6 台 | [👉 看看](https://api.huanghaiwan.com/go/瑶瑶领先) |
| 贝雪云 | Premium 优质 | ¥19.8/月 | 320GB | 3 台 | [👉 看看](https://api.huanghaiwan.com/go/贝雪云) |
| 自由猫 | 田园猫 | ¥19.9/月 | 200GB | 10 台 | [👉 看看](https://api.huanghaiwan.com/go/自由猫) |
| SakuraCat | 巨量X进阶节点 | ¥13.8/月 | 210GB | 3 台 | [👉 看看](https://api.huanghaiwan.com/go/SakuraCat) |
| 仙路湾 | 旗舰会员 | ¥50/月 | 300GB | 10 台 | [👉 看看](https://api.huanghaiwan.com/go/仙路湾) |
| 扬帆云 | LV4 套餐 | ¥49.99/月 | 700GB | 6 台 | [👉 看看](https://api.huanghaiwan.com/go/扬帆云) |
| MESL | Premium 200G | ¥50/月 | 200GB | 5 台 | [👉 看看](https://api.huanghaiwan.com/go/MESL) |
| SS-ID | 500G月流量 | ¥72/月 | 500GB | 5 台 | [👉 看看](https://api.huanghaiwan.com/go/SS-ID) |

这 8 档里每 GB 单价最低的是瑶瑶领先（¥0.0258），最高的是 MESL 那一档（¥0.25），差九倍多。每行只抄该档原文：瑶瑶领先「等级 Lv.1；连接速度 600 Mbps」、贝雪云「Lv1节点：港/新/日/美，300Mbps，含ChatGPT(美国)」、自由猫「爆款；500Mbps；解锁流媒体及AI；90+节点；仅官方客户端」、SakuraCat「进阶节点26地区；限速较宽松」、仙路湾「每月流量 300 GB；设备限制 10 台设备；中转线路 专线；IP 类型 ISP 住宅 IP」、扬帆云「2Gbps·全等级节点含全IEPL专线·买3送1·解锁流媒体」、MESL「170+全球优质节点和家宽节点；最高10Gbps带宽，BGP+IPLC+IEPL专线中继」、SS-ID「IEPL专线加速；全球流媒体解锁；99.9%稳定运行保障」。

每天一两个小时：贝雪云 ¥19.8 的 320GB 或瑶瑶领先 ¥19.8 的 768GB。十台设备家里一起看：自由猫 ¥19.9（10 台，但原文写「仅官方客户端」，要上路由器或 Streamlink 就别选）或仙路湾旗舰 ¥50（10 台、专线）。一天三小时以上（月 240GB 起）要晚高峰稳：扬帆云 LV4 ¥49.99（700GB、全IEPL）、SS-ID ¥72（IEPL）；一天只看到两小时出头、预算紧的话 SakuraCat ¥13.8 的 210GB 够用（按 1080p60 只够 78 小时）。

## 更多阅读

- [机场推荐总表 2026](https://huanghaiwan.com/posts/airport-ranking-july-2026/)
- [直播跨境网络横评（推流那一侧）](https://huanghaiwan.com/posts/livestream-network-comparison-2026/)
- [YouTube 打不开：先分清卡在哪一层](https://huanghaiwan.com/posts/youtube-blocked-fix-2026/)
- [推特打不开：十个域名解析实测](https://huanghaiwan.com/posts/twitter-blocked-fix-2026/)
- [TUN 模式：开完断网的 6 类坑](https://huanghaiwan.com/posts/tun-mode-guide-2026/)
- [游戏玩家跨境网络横评](https://huanghaiwan.com/posts/gamer-network-comparison-2026/)

*域名解析与页面体积实测为 2026 年 12 月 22 日早上（广州联通出口；我这条出口挂着代理，不拿 curl 连通性当论据）。价格与档位为各家官网当前套餐页原文，以官网实时为准。完整版见 [huanghaiwan.com](https://huanghaiwan.com/posts/twitch-blocked-fix-2026/)。*
