# Fake-IP 模式是什么：Redir-Host 怎么选、打不开网站怎么排（2026）

> 打开客户端设置勾上 Fake-IP，日志里满屏 198.18 开头的地址，ping 它还不通。有人以为被劫持，有人开了之后 NAS、路由器后台、酒店 Wi-Fi 登录页全打不开，最后把开关关掉回滚。这两种反应都不太对——Fake-IP 是一个很具体的取舍：**用一个不存在的地址，换一次不用等的解析。**

**更新时间：2026 年 12 月 9 日 ｜ 配置语义核于 mihomo 官方文档（DNS 配置页），价格取自各家公开套餐页（数据截 11 月 6 日至 12 月 9 日，四家更新时点不同）**

## 一、假 IP 假在哪：一次访问走六步

1. 浏览器问 `github.com` 对应哪个地址；
2. 查询被客户端接走（TUN 劫持 53，或客户端自己监听，mihomo 默认 `0.0.0.0:1053`）；
3. 客户端**不问上游**，直接回 `198.18.x.x`，同时在内存里记一笔：这个地址 ↔ `github.com`；
4. 浏览器拿假地址发起连接，因为 TUN 接管了整个网段，连接进内核；
5. 内核用目的地址回查表拿到域名 → 用域名匹配分流规则 → 决定走代理还是直连；
6. 真正建连时才替你去解析真实 IP，数据回来，浏览器以为自己一直在跟 `198.18.x.x` 说话。

「假」只假在 DNS 应答这一层：地址是假的，域名是真的。**分流拿到域名，这是 Fake-IP 最大的价值**，Redir-Host 给不了。

顺带算账：默认 `198.18.0.1/16` 有 65536 个地址，占的是「同时活着的域名」——家用几十台设备同一时刻几百到几千个域名，离六万五还差一截，不用操心不够用。

## 二、和 Redir-Host 的账

| 维度 | Fake-IP | Redir-Host |
|:--|:--|:--|
| 解析时机 | 立刻应答，0 等待 | 必须先真解析，多一跳 |
| 规则依据 | 域名，精确到后缀 | IP，域名规则退化 |
| 解析失败 | 建连后才暴露 | 直接打不开 |
| 内网设备 | 要写 filter 排除 | 天然真地址 |
| 兼容性 | ping、直连 IP、部分游戏犯迷糊 | 好 |
| 泄漏面 | 域名不出门（被过滤的除外） | 真解析出去了 |

「多一跳」多贵？我在自己机器上量过：`dig` 问阿里 223.5.5.5 拿 `github.com` 是 6 毫秒，腾讯 119.29.29.29 是 3 毫秒；换成加密 DNS，`curl` 现开连接问 Cloudflare DoH 三次是 0.63 / 0.75 / 0.80 秒，Google 是 5.84 / 1.19 / 0.71 秒（同一台机器上抖动能差八倍，别拿单次结果下结论），腾讯 doh.pub 是 0.15–0.17 秒。**境内明文几毫秒，境外加密要建 TLS、动辄几百毫秒**——Fake-IP 把这个等待挪出应用的等待路径，首屏手感就差在这。

注意一个常被搞反的点：**mihomo 里 `enhanced-mode` 的默认值是 `redir-host`，不是 `fake-ip`**。你觉得默认假 IP，是因为机场订阅模板里都手写了那一行。

## 三、filter-mode 三种模式

`fake-ip-filter` 的语义是「以下地址不会下发 fakeip 映射用于连接」，`fake-ip-filter-mode` 控制这张单子怎么用：

| 模式 | 语义 | 什么时候用 |
|:--|:--|:--|
| `blacklist`（默认） | 单子里拿真 IP，其余全假 | 绝大多数人 |
| `whitelist` | 只有单子里才假 | 内网全真解析、少数站点走代理 |
| `rule` | 规则逐行判断，行尾写 `fake-ip` / `real-ip` | 有 geosite / rule-set 要精细控制 |

`rule` 模式跟路由规则同一套语法，自己往下匹配，最后一行必须是 `MATCH,fake-ip` 或 `MATCH,real-ip`，漏了就有域名没结论；`RULE-SET` 引用的规则集 behavior 只能是 domain 或 classical，ipcidr 的那种在这里不生效。

该排的域名就三类：局域网（`*.lan`、`*.local`、路由器与 NAS 域名）、系统联网探测与门户认证（`msftconnecttest.com`、`msftncsi.com`）、游戏主机与语音的 STUN/NTP。

## 四、开了打不开网站：六个原因，按频率排

1. **内网设备与路由器后台**——管理域名被换成假 IP，客户端不知道往哪送。把域名写进 filter，或直接用 IP 访问（IP 不会被伪装）。
2. **系统提示「无 Internet」、酒店 Wi-Fi 登录页不弹**——连通性探测域名被伪装。加进 filter，或临时关掉 Fake-IP 连 Wi-Fi。
3. **只开了系统代理没开 TUN**——应用压根不用客户端 DNS；反过来，`dig` 出来是 198.18 开头、网页却打不开，就是「DNS 被接管、流量没被接管」。
4. **浏览器自带安全 DNS 抢答**——Chrome / Edge / Firefox 自己发 DoH，绕开客户端。表现是别的软件正常、就浏览器某个站打不开。
5. **客户端重启后的旧缓存**——映射表在内存里，重启清空，浏览器缓存里还留着昨天的假地址。刷 DNS 缓存、重启浏览器。
6. **网段冲突**——`198.18.0.0/15` 是 RFC 2544 的基准测试保留段，共 131072 个地址，公司 VPN / 容器网段偶尔也用。撞了就换 `fake-ip-range`，注意 TUN 默认地址跟着它走。

低频但真实：`ipv6: false` 时 AAAA 回空解析，只走 IPv6 的服务不可达。

## 五、一份能直接抄的配置

```yaml
dns:
  enable: true
  ipv6: false
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter-mode: blacklist
  fake-ip-filter:
    - '*.lan'
    - '+.msftconnecttest.com'
    - '+.msftncsi.com'
  default-nameserver:            # 必须是 IP，用来解析下面的 DoH 域名
    - 223.5.5.5
    - 119.29.29.29
  proxy-server-nameserver:       # 专供节点域名，防"解析节点要走节点"
    - https://doh.pub/dns-query
  nameserver:
    - https://doh.pub/dns-query
    - https://dns.alidns.com/dns-query
  nameserver-policy:
    'rule-set:cn':
      - https://doh.pub/dns-query
  fallback:
    - tls://8.8.4.4
    - tls://1.1.1.1
```

`fallback` 配上之后，`fallback-filter` 默认按 `geoip-code: cn` 生效：解析结果不在国内才用 fallback。`fake-ip-ttl` 别动，文档明说非必要不改。

## 六、怎么确认真的生效

1. 问客户端自己的 DNS，别问系统：`dig @127.0.0.1 -p 1053 github.com`，回 `198.18.x.x` 才算通；
2. 看客户端连接列表，应该显示域名而不是 IP；
3. 挑一个写的是 `DOMAIN-SUFFIX` 规则、却被判成 `GEOIP` 的站，看它是否命中域名规则。

只做第一步最常见的错觉是：DNS 层通了、流量没进内核，结果还是打不开。

## 七、入门档对照（价格截 11 月 6 日–12 月 9 日，只抄该档原文）

| 服务 | 入门档 | 流量 / 设备 | 该档原文要点 | 年付 |
|:--|:--|:--|:--|:--|
| [自由猫](https://api.huanghaiwan.com/go/自由猫) | 流浪猫 ¥12/月 | 100GB / 3 台 | 200Mbps；解锁主流流媒体及 AI；60+ 节点；仅官方客户端 | ¥122 |
| [新华云](https://api.huanghaiwan.com/go/新华云) | vip3 110G ¥14.29/月 | 110GB / 3 台 | 解锁 VIP3 全部节点；支持 Gemini / ChatGPT / Netflix | ¥157.76 |
| [仙路湾](https://api.huanghaiwan.com/go/仙路湾) | 基础会员 ¥10/月 | 50GB / 3 台 | 普通入口；机房 IP + ISP 住宅 IP | ¥102 |
| [扬帆云](https://api.huanghaiwan.com/go/扬帆云) | LV1 ¥19.99/月 | 100GB / 2 台 | 200Mbps；等级一节点 | ¥239.88（=月付×12） |

年付差别很大：自由猫省 22 元（月付乘 12 是 144 元）、仙路湾省 18 元（120 → 102），扬帆云精确的 12 倍一分折扣没有。

一句提醒：用「仅官方客户端」那类服务（比如自由猫），DNS 参数由提供方定死，你能改的只有开和关，这篇里的大部分操作对你没意义。

完整版（含 fake-ip-filter 完整清单、rule 模式示例、六类故障的判据细节）见博客正文。
