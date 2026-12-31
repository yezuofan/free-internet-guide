# 谷歌邮箱打不开怎么办？四层分诊：线路、登录、附件、收信（2026）

> 🚨 **2027-01-01 更新：夜煞云已停推。** 短链后台 2027-01-01 标为 paused，`/go/夜煞云` 现在跳到站内停运提示页；面板域名 `mm.goyesha.com` 1 月 1 日连测是 502/503（Origin unavailable）。下面表里的夜煞云只当历史比价参考，**别新购、别续费**；找替代可以先看[瑶瑶领先](https://api.huanghaiwan.com/go/瑶瑶领先)（¥9.9/月 384GB、3 台）或[自由猫](https://api.huanghaiwan.com/go/自由猫)。


> 本文是 [huanghaiwan.com 博客完整版](https://huanghaiwan.com/posts/gmail-blocked-fix-2026/)的压缩版。「谷歌邮箱打不开」不是一件事：中间夹着出口线路、账号登录、附件下载、收信配额四层，每层坏掉的样子不一样，解法还互相冲突。

## 太长不看版

- **这次 Gmail 的域名没被换地址。** 12 月 27 日早上用 223.5.5.5、114.114.114.114、119.29.29.29、8.8.8.8 四个明文解析器查 mail.google.com，答案 `142.251.215.165`（Google LLC，AS15169）；dns.google 加密查询回 `142.251.119.83` 一组，同样是 Google 段。改 DNS、写 hosts 都没用。
- **被换的是同牌子的另两个域**：www.google.com 明文回 `174.132.167.252`（微软 AS8075，Redmond），accounts.youtube.com 回 `69.171.235.22`（Meta AS32934）。跟上个月 YouTube、Pixiv 那两篇（明文全线假地址）正好相反。
- **断在握手层。** 跳转链：gmail.com 301 到 mail.google.com，未登录再 302 到 accounts.google.com/ServiceLogin?service=mail。所谓「邮箱打不开」和「谷歌账号登不上」是同一个门。
- **附件打不开是另一层。** Google 官方帮助原文点名：附件托管在 mail-attachment.googleusercontent.com，「您的网络管理员或互联网提供商可能屏蔽了」这个域。
- **25MB 是所有附件加起来**（个人账号），超了不会失败，Gmail 自动把它换成云端硬盘链接。
- **QQ 邮箱侧**：官方升级通告原文收发 50M 普通附件，还写了「一些外部邮箱不一定能收这么大的附件」；超大附件走文件中转站，3G 容量、单文件最大 3G、只保存 30 天。
- **收不到信先查容量**：15GB 由 Gmail、云端硬盘、相册、安卓 WhatsApp 备份共用，满了收发全停、来信退回；配额是单封 500 个收件人、一天 500 封。
- **时间点**：12 月 16 日 Google 更新帮助页确认，2027 年 1 月网页版 Gmail 移除 Gmailify 与「查收其他账号的邮件（POP）」，2026 年 1 月起已不接受新配置。

## 一、把「打不开」拆成八种

| 你看到的样子 | 卡在哪层 | 三十秒怎么确认 |
|:--|:--|:--|
| 白屏，提示「无法访问此网站」（ERR_CONNECTION_RESET） | 握手层，首个包带域名出门就被打断 | 切手机流量，同样打不开就是出口这一段 |
| 一直转到超时（ERR_CONNECTION_TIMED_OUT） | 同上，包被丢没回音 | `curl -v -m 10 https://mail.google.com`，看停在 Trying 还是 Client hello |
| 提示「找不到服务器 IP 地址」（ERR_NAME_NOT_RESOLVED） | 解析层 | `nslookup mail.google.com 223.5.5.5`，回 142.251 段说明解析正常 |
| 登录页能开，输密码转圈或提示「此浏览器或应用可能不安全」 | 账号与风控 | 同账号换手机流量或换设备比一次 |
| 正文能看，点附件一直转 | 附件域没走代理 | F12 看红掉的请求是不是 mail-attachment.googleusercontent.com |
| 附件提示已过期、无法访问 | 超大附件过了 30 天，或云端硬盘链接没权限 | 问发件人用的是哪种附件 |
| 收不到 QQ 邮箱发来的信 | 代收设置、垃圾邮件夹、容量、配额 | 看「查收其他账号的邮件」还在不在；看存储空间满没 |
| 手机 App 打不开，电脑正常 | 手机侧没走代理或没开增强模式 | 手机浏览器开 gmail.com 对照 |

还有第九种：全世界都不行，看 Google Workspace 状态信息中心（www.google.com/appsstatus）。官方帮助把它写在「前期准备」第一条。

## 二、十六个域名，今早实测

采集方式：`dig` 直问 223.5.5.5 / 114.114.114.114 / 119.29.29.29 / 8.8.8.8 四个明文解析器；最右列是 dns.google 加密查询。前五个域四家全问，其余问阿里 223.5.5.5 与谷歌 8.8.8.8。我这条出口挂着代理，所以不给连通性结论，只摆解析与跳转。

| 域名 | 管什么 | 明文解析 | 加密查询 |
|:--|:--|:--|:--|
| mail.google.com | 网页版邮箱主体 | 142.251.215.165（Google） | 142.251.119.83 等四条 |
| accounts.google.com | 登录 | 142.251.2.84（Google） | 未测 |
| gmail.com | 老入口 301 | 142.251.34.69（Google） | 未测 |
| google.com | 主站 | 142.251.33.206（Google） | 未测 |
| imap.gmail.com | 客户端收信 | 142.250.141.108 / 109 | 未测 |
| smtp.gmail.com | 客户端发信 | 74.125.137.109 | 未测 |
| pop.gmail.com | POP 收信 | 142.251.2.108 / 109 | 未测 |
| mail-attachment.googleusercontent.com | 附件下载 | 142.251.150–157.13（八个） | 142.251.155.13 等 |
| lh3.googleusercontent.com | 邮件内嵌图片 | 同上一组八个 | 未测 |
| googleusercontent.com | 内容托管总域 | 142.251.45.1 | 未测 |
| googlemail.com | 老别名域 | 142.251.214.101 | 未测 |
| myaccount.google.com | 账号设置 | 142.250.101.84 | 未测 |
| clients6.google.com | 网页接口 | 142.251.45.14 | 未测 |
| googleapis.com | 接口总域 | 142.251.215.164 | 未测 |
| www.google.com | 搜索首页 | **174.132.167.252（微软 AS8075）** | 142.251.151.119（Google） |
| accounts.youtube.com | 登录 YouTube 的桥 | **69.171.235.22（Meta AS32934）** | 142.251.118.113（Google） |

mail.google.com 的 IPv6 是 `2607:f8b0:4007:80b::2005`，Google 自家段。十六个里十四个在 Google 段，两个被换成微软与 Meta 的地址——这跟 Pixiv（12 月 11 日）、YouTube（12 月 14 日）两次明文全线回假地址完全不同。

## 三、为什么换浏览器、改 DNS 都没用

1. `gmail.com` 301 → `https://mail.google.com/mail/u/0/`；
2. `mail.google.com/mail/u/0/` 未登录 302 → `https://accounts.google.com/ServiceLogin?service=mail&passive=1209600&osid=1&continue=...&emr=1`；
3. 落点登录页 HTML 量到 918,054～971,822 字节（三个入口各拉一次）。

| 错误码 | 意思 | 落在哪层 |
|:--|:--|:--|
| ERR_CONNECTION_RESET | 连接被重置，握手第一口被切 | 握手层 |
| ERR_CONNECTION_TIMED_OUT | 包丢出去没回音 | 握手层 |
| ERR_NAME_NOT_RESOLVED | 名字解不出来 | 解析层（这次不是） |
| ERR_TOO_MANY_REDIRECTS | 循环跳转，多半扩展或 Cookie | 浏览器层 |

官方《Gmail 无法加载》的清单是：换受支持浏览器、更新、逐个关扩展、无痕模式、清缓存和 Cookie；网络侧重启设备、关开 Wi-Fi、重启路由器、换网络。它没提 DNS，也没提换线路。

## 四、账号层：应用专用密码 16 位，改密码会被全撤

官方《将 Gmail 添加到其他电子邮件客户端》原文：Gmail 不再支持需要您提供 Google 用户名和密码的第三方应用或设备；自 2025 年 1 月起「启用 IMAP」「停用 IMAP」选项也不能用了，IMAP 一直开着。所以在 Foxmail、QQ 邮箱 App 里填 Gmail 密码报「用户名和密码被拒绝」，八成是这条路被关了。

两条出路：客户端里找「使用 Google 账号登录」（OAuth）；或者开两步验证后建应用专用密码——官方原文：应用专用密码是一个 16 位数的密码，只能与已开启两步验证的账号搭配使用，每个只能查看一次，**改密码之后会被全部撤销**。别一晚上改五次密码，越改越乱。注册、手机号验证那套在[谷歌账号注册那篇](https://huanghaiwan.com/posts/google-account-airport-recommendation-2026/)，不重复。

## 五、附件打不开：QQ 邮箱发来的那种

**一、附件域没走代理。** 官方原文：「您的网络管理员或互联网提供商可能屏蔽了 mail-attachment.googleusercontent.com，这是 Google 用来托管附件的网域。」今早该域解析正常（八个地址全是 Google LLC）。国内多半是规则只写了 google.com 和 gmail.com，漏了 `googleusercontent.com` 这一段。

**二、25MB 是所有附件合计。** 个人 Gmail 上限 25MB；超了 Gmail 把附件挖掉改成云端硬盘链接，收件人点不开就成了「附件打不开」。Workspace 接收侧官方写企业标准版 50MB、企业 Plus 70MB，并注明「这些值是编码后的限制，编码后大约会增加 37%」。

**三、QQ 邮箱侧。** 官方升级通告：「QQ邮箱全面支持收取、发送 50M 的普通附件了。一些外部邮箱不一定能收这么大的附件，这时可发向朋友的QQ邮箱、或用超大附件功能来发送。」超大附件 = 文件中转站（官方帮助：3G 容量、单文件最大 3G、保存 30 天、续期次数不限但得自己去点）。过期就是死链。中转站容量和邮箱容量是两回事。

**四、跟网络无关的两条。** 机密模式下发件人能让附件不能复制下载（官方原文）；.exe 等可执行文件不许附。另有一条给发件人的：上传失败时官方建议「停用浏览器代理」——别当收信方的通用解法。

## 六、收不到信、发不出去：容量和配额

退信先找 `mailer-daemon@googlemail.com`，主题「Delivery Status Notification (Failure)」（官方原文）。官方六类原因：收件人邮箱不存在、被判垃圾或被暂时遭拒、已达发送上限、收件箱暂时有问题、收件箱空间不足、HELO/EHLO 错误。

额度：单封收件人总数超 500 或一天超 500 封，提示「已达到发送邮件的上限」，1 至 24 小时后可再发（官方原文只写「收件人总数」）。容量：15GB 由云端硬盘、Gmail、相册共用，安卓 WhatsApp 备份也吃这 15GB；满了无法收发、**发给您的邮件被退回给发件人**；最快恢复是清空「已删除邮件」和「垃圾邮件」两个文件夹（不清空仍占额度），文档说 30 分钟内更新；超配额满 2 年可能删内容。接收侧也有每日上限，限制约 24 小时自动重置，期间邮件无法恢复（官方原文）。

## 七、2027 年 1 月：网页版不再代收别的邮箱

| 时间 | 变化 |
|:--|:--|
| 2025 年 9 月 | 宣布网页版 Gmailify 与 POP 收信要变更 |
| 2026 年 1 月 | 发产品内通知，同时停止接受新的 Gmailify / POP 配置；已有配置过渡期可用 |
| 2026 年 12 月 | 确认继续支持「用这个地址发送邮件」 |
| 2027 年 1 月 | 网页版移除 Gmailify 与「查收其他账号的邮件」（POP 导入） |

不受影响的：手机 Gmail App（Android/iOS/iPad）仍能 IMAP 加账号、安卓还能 POP；Outlook / Apple Mail / Thunderbird 用 IMAP 或 POP 读 Gmail 照旧；Gmail API 照旧；已导入的邮件不删（官方 FAQ 原文「不会」）。要继续在 Gmail 看 QQ 邮箱：官方建议在 QQ 邮箱侧设自动转发；或者把 QQ 邮箱加进手机 Gmail App（QQ 侧开 POP3/SMTP/IMAP 拿授权码）。

## 八、客户端和手机端

今早解析：imap.gmail.com 142.250.141.108 / 109、smtp.gmail.com 74.125.137.109、pop.gmail.com 142.251.2.108 / 109；端口 IMAP 993、POP 995、SMTP 465 / 587。官方列的客户端报错：「用户名和密码被拒绝」「凭据无效」、反复要求输入密码 → 先升级客户端（旧版不一定支持新安全标准），再用「使用 Google 账号登录」。手机打不开、通知慢：多半是手机侧代理没覆盖 App，手机浏览器开 gmail.com 对照十秒能分清（安卓常漏分应用规则与 TUN，见 [TUN 模式那篇](https://huanghaiwan.com/posts/tun-mode-guide-2026/)）。

## 九、邮箱吃多少流量，怎么挑一档

- 纯文本邮件 10～20KB；一天五十封一个月 30MB 上下；一封 25MB 附件来回是 50MB。
- 未登录打开 gmail.com，落点登录页 HTML 919,761 字节（约 0.9MB）；mail.google.com 那条 971,822 字节。
- 按一个月 0.5GB 算，384GB 能用 768 个月。

挑的是出口 IP 稳不稳、代理覆盖不覆盖 accounts.google.com / mail.google.com / googleusercontent.com、设备数够不够。八档现行月付（12 月 27 日逐档核，只抄该档原文）：

| 机场 | 档位 | 月付 | 流量 | 设备 | 每 GB | 该档原文 |
|:--|:--|--:|:--|:--|--:|:--|
| [瑶瑶领先](https://api.huanghaiwan.com/go/瑶瑶领先) | 大流量套餐 | ¥9.9 | 384GB | 3 台 | ¥0.0258 | 等级 Lv.1；连接速度 300 Mbps |
| [贝雪云](https://api.huanghaiwan.com/go/贝雪云) | Premium 优质 | ¥19.8 | 320GB | 3 台 | ¥0.0619 | Lv1节点：港/新/日/美，300Mbps，含ChatGPT(美国) |
| [夜煞云](https://api.huanghaiwan.com/go/夜煞云) | Medium Plan | ¥10 | 每30天138GB | 不限 | ¥0.0725 | 中国大陆 BGP 中继；最高可达 2000Mbps；ChatGPT 服务访问解锁 |
| [卡里云](https://api.huanghaiwan.com/go/卡里云) | 每月300 G 白金全专线 | ¥29.9 | 300GB | 5 台 | ¥0.0997 | 包含全球节点与住宅IP；含IEPL专线 |
| [大象网络](https://api.huanghaiwan.com/go/大象网络) | 高级套餐 | ¥35 | 300GB | 5 台 | ¥0.1167 | 核心节点全部是住宅IP，支持奈飞、ChatGPT、Claude；速度限制 120 Mbps |
| [自由猫](https://api.huanghaiwan.com/go/自由猫) | 流浪猫 | ¥12 | 100GB | 3 台 | ¥0.12 | 200Mbps；解锁主流流媒体及AI；60+节点；仅官方客户端 |
| [仙路湾](https://api.huanghaiwan.com/go/仙路湾) | 高级会员 | ¥20 | 100GB | 5 台 | ¥0.20 | 专线；ISP 住宅 IP |
| [SS-ID](https://api.huanghaiwan.com/go/SS-ID) | 100G月流量 | ¥20 | 100GB | 5 台 | ¥0.20 | IEPL专线加速；全球流媒体解锁 |

这 8 档里每 GB 最低是瑶瑶领先 ¥0.0258，最高是仙路湾与 SS-ID 并列 ¥0.20（差 7.8 倍）。只求能开网页手机：瑶瑶领先那档够；天天登录、怕风控：挑该档原文写住宅 IP 的（仙路湾高级、大象网络高级、卡里云 300G 白金）。年付：仙路湾高级 ¥204（折 ¥17/月，比按月省 36）、自由猫流浪猫 ¥122（折 ¥10.17/月，省 22）、贝雪云 Premium 优质 ¥198（折 ¥16.5/月）；表里那两档（夜煞云 Medium、SS-ID 100G）只挂月付价，别猜年付。

总榜见 [机场推荐总表](https://huanghaiwan.com/posts/airport-ranking-july-2026/)。同型排障文：[YouTube 打不开](https://huanghaiwan.com/posts/youtube-blocked-fix-2026/)、[Pixiv 打不开](https://huanghaiwan.com/posts/pixiv-blocked-fix-2026/)、[GitHub 打不开](https://huanghaiwan.com/posts/github-blocked-fix-2026/)、[DNS 污染怎么判断](https://huanghaiwan.com/posts/dns-pollution-guide-2026/)。
