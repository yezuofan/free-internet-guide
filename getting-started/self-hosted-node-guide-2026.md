# 自建节点教程：VPS 怎么选、协议装哪个、怎么导入 Clash（2026）

> 本文是 [huanghaiwan.com 博客完整版](https://huanghaiwan.com/posts/self-hosted-node-guide-2026/)的压缩版。12 月 31 日把 5 家 VPS 的 8 档官网现价、搬瓦工价目目录和 8 档机场套餐放到同一口径下除了一遍：最便宜的年付机折 ¥0.028/GB，机场最低 ¥0.0258/GB 还更低，优化线路贵到 26 倍。

## 太长不看

- **装什么**：VLESS + Reality，流控 `xtls-rprx-vision`，不用域名不用证书。
- **多少钱**：最便宜的年付机 ¥15/月（500GB/月）；CN2 GIA 优化线路 ¥167/月起（年付折月）。
- **省不省钱**：不省。年付机 ¥0.028/GB 还比机场最低的 ¥0.0258/GB 贵 8%。
- **有免费的吗**：Oracle Always Free 能用，2 个 OCPU / 12GB 内存 + 每月 10TB 出站。
- **多久装好**：会 SSH 的人半小时起步，推荐 3x-ui 面板。

## 一、自建买到的不是机场平替

一台机器、一个 IP、一份要你自己付的时间。机场一家动辄 60 个、90 个、110 个节点，封几个还能换；自建就这一个地址，封了全封。十块钱一个月买的是别人把「换 IP」从你生活里拿走了。

## 二、VPS 报价（12 月 31 日核，美元按 6.6754 折算）

| 机器 | 官网现价 | 流量 | 折 ¥/GB |
|:--|:--|:--|:--|
| RackNerd 512MB | $26.99/年 | 500GB/月 | ¥0.030 |
| 搬瓦工 Basic 40G（2GB 内存） | $99.99/年（半年 $52.99） | 2TB/月 | ¥0.028 |
| Amazon Lightsail 0.5GB | $5/月 | 1TB/月 | ¥0.033 |
| DigitalOcean Basic 512MiB | $4/月 | 500GiB/月 | ¥0.053 |
| Oracle Always Free（Ampere A1） | 免费 | 10TB/月（整账户） | ¥0 |
| 搬瓦工 CN2 GIA ECOMMERCE 40G | $299.99/年 | 2TB/月 | ¥0.083 |
| 搬瓦工 CN2 GIA 大阪 40G | $49.99/月 | 500GB/月 | ¥0.667 |
| 搬瓦工 CN2 GIA 香港 40G | $89.99/月 | 500GB/月 | ¥1.201 |

**三条分水岭**：① 线路——搬瓦工 Basic 40G 年付 $99.99、CN2 GIA ECOMMERCE 同配置 $299.99、香港同配置 $89.99/月，差的全在出口，机场卖的是中转和专线（[仙路湾](https://api.huanghaiwan.com/go/仙路湾) 高级会员写「中转线路 专线」，[自由猫](https://api.huanghaiwan.com/go/自由猫) 走 IEPL + MPTCP）；② 流量是硬上限，500GB 用满就限速，YouTube 4K 一小时 6.1GB（2160p VP9 13,466 kbps）；③ 年付单价好看但押一年，第一次折腾建议买能按小时删的。

**Oracle 官方文档现在的四行**：两台 AMD 微机型（VM.Standard.E2.1.Micro）+ Ampere A1 每月 1,500 OCPU 小时与 9,000 GB 小时（文档明写「对 Always Free 账户来说等于 2 个 OCPU 和 12GB 内存」）+ 200GB 块存储 + 每月 10TB 出站。开机报「out of host capacity」是那个地区没空闲免费机型，换可用域或等一会儿。

## 三、把账除一遍

| 选项 | 月成本 | 每月给的量 | 折 ¥/GB |
|:--|:--|:--|:--|
| 自建 RackNerd 512MB（年付） | ¥15.0 | 500GB | ¥0.030 |
| 自建 搬瓦工 Basic 40G（年付） | ¥55.6 | 2TB | ¥0.028 |
| 自建 搬瓦工 CN2 GIA 大阪（月付） | ¥333.7 | 500GB | ¥0.667 |
| [瑶瑶领先](https://api.huanghaiwan.com/go/瑶瑶领先) 大流量套餐 | ¥9.9 | 384GB | ¥0.0258 |
| [自由猫](https://api.huanghaiwan.com/go/自由猫) 流浪猫 | ¥12.0 | 100GB | ¥0.12 |
| [仙路湾](https://api.huanghaiwan.com/go/仙路湾) 基础会员 | ¥10.0 | 50GB | ¥0.20 |
| [大象网络](https://api.huanghaiwan.com/go/大象网络) 高级套餐 | ¥35.0 | 300GB | ¥0.1167 |

自建最便宜那档单价还贵 8%；大阪那台 ¥0.667 是机场最低价的 26 倍，香港那台 1.20 是 46 倍。还有一层：¥15/月 的 500GB 听着豪气，只用 100GB 摊下来就是 ¥0.15/GB，比自由猫 ¥0.12 还贵；用 30GB 就是 ¥0.50/GB。要「东京 + 新加坡 + 美国」三条线，自建就买三台。

## 四、协议：只装 VLESS + Reality

Xray-core 12 月 31 日发了 v26.12.31（43,821 星）；3x-ui 面板 52,472 星、sing-box 41,514 星、Hysteria 23,480 星（仓库已从 `apernet` 迁到 `HyNetworks`）。

官方文档原话：「REALITY 是对 TLS 的一种修改，通过借用目标站点的 TLS 外观与握手特征来完成伪装」「目前最安全的传输安全方案之一」，配 XTLS Vision 流控可带来「数倍甚至十几倍的性能提升」；只支持 RAW、XHTTP、gRPC 三种传输。

**服务端四个必填**：`target`（真实大站 `域名:443`，旧称 dest）、`serverNames`（SNI 列表，不支持通配符）、`privateKey`（`xray x25519` 生成）、`shortIds`。客户端填 `serverName`、`fingerprint`、`password`（公钥）、`shortId`，加 `xtls-rprx-vision`。

**官方警告的三个坑**：① target 别挑 CDN 前面的站——鉴权失败的流量会被**直接转发**到 target，你的服务器等于替它做端口转发，「可能造成被扫描后偷跑流量」，要么前置 Nginx 过滤 SNI、要么配 `limitFallbackUpload` / `limitFallbackDownload` 限速，文档说最佳实践是「偷同 ASN 的证书」；② `target` 不要写进客户端配置，核心靠它判断是服务端还是客户端；③ 开 `mldsa65Seed` 后 target 返回的证书长度必须大于 3500。

Hysteria2（UDP/QUIC）当备胎：强在丢包网络，弱在国内对 UDP 的限速。

## 五、装：面板或官方脚本

**3x-ui（新手推荐）**

```bash
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```

装的过程随机生成用户名、密码、访问路径，装完敲 `x-ui` 进菜单；指定版本在命令后接 tag（如 `v3.7.0`），跟开发版接 `dev-latest`。面板里选 VLESS + Reality、填 target、生成密钥、填 shortId，链接和二维码它自己出。管理端口记得换掉。

**官方脚本（干净，但要读文档）**

```bash
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

2026-10-18 起三处破坏性变化：数据源从 Loyalsoldier 换成 `XTLS/Xray-rules-dat`（要别的国家 GeoIP 得跑 `update-geodata`）；日志轮转只用自带 `--logrotate`；服务改由专用 `xray` 用户运行，配置目录 `/usr/local/etc/xray/`（`root:xray` 0640）、日志 `/var/log/xray/`（`xray:xray` 0700），手写的配置文件要按这张权限表放。生成钥匙：`xray uuid`、`xray x25519`。443 端口安全组和系统防火墙两边都要放行。

## 六、怎么导入 Clash

3x-ui 导出的链接长这样：

```
vless://UUID@你的IP:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=目标域名&fp=chrome&pbk=公钥&sid=shortId&type=tcp#自建
```

Mihomo（Clash Meta）系客户端拆成字段：

```yaml
proxies:
  - name: "自建-东京"
    type: vless
    server: 你的IP
    port: 443
    uuid: 你的UUID
    network: tcp
    tls: true
    flow: xtls-rprx-vision
    servername: 目标域名
    client-fingerprint: chrome
    reality-opts:
      public-key: 服务端私钥对应的公钥
      short-id: "服务端 shortIds 里的一个"
    udp: true
```

**三个最常见的错**：① 公私钥填反（服务端放 privateKey，客户端要 public-key），填反没有任何报错；② `flow` 漏填，能连但 Vision 没生效，速度明显吃亏；③ `short-id` 自己拍一串，必须在服务端 `shortIds` 列表里（空串也算一项）。Mihomo wiki 另有一条：它的 `xtls-*` 流控等价于 Xray 的 `xtls-*-udp443`，拦 443 的 UDP 得自己写逻辑规则。

手机：iOS 支持 Reality 的基本是收费客户端（Shadowrocket、Stash 那类），安卓 v2rayNG 或 sing-box 官方客户端，Windows 用 v2rayN。

## 七、自建节点安全吗

- **协议层**：Reality 扛主动探测——不合法的握手会被转给 target，探测者看到的是一个真站点。
- **IP 层**：一个 IP 是硬短板，被封是 IP 级，SSH 一起断；机场几十上百节点，这家不行换那家。
- **别指望它解决「干净 IP」**：自建 VPS 的独享 IP 的 ASN 归 IDC，再独享也是机房段，做不了住宅身份。
- 加密保护内容、不保护元数据：VPS 商看得到连接时间、流量大小、来源 IP。

## 八、自建最不好救的三件事

1. **IP 被封，SSH 一并进不去**——下单前确认商家有面板控制台，能开 IPv6 就开。
2. **年付的钱是一次性押出去的**——第一次买月付或按小时，多花点钱买退路。
3. **只有一个出口**——晚高峰那个机房挤不挤全看线路档次，想稳就得升到 ¥0.667 那档，价格就再也回不到「便宜」。

第四件事最磨人：家里的网你在管，谁连不上都打给你。

## 九、八档机场入门档（该档原文，月付口径）

| 家 | 档位 | 月付 | 流量 | 设备 | 折 ¥/GB | 该档原文要点 |
|:--|:--|--:|:--|:--|--:|:--|
| [SakuraCat](https://api.huanghaiwan.com/go/SakuraCat) | 微量X基础节点 | ¥3.8 | 10GB | 3 台 | ¥0.38 | 基础节点5个热门地区；解锁当地流媒体 |
| [新华云](https://api.huanghaiwan.com/go/新华云) | vip1 20G | ¥5.19 | 20GB | 1 台 | ¥0.26 | 20GB/月 解锁 [VIP1] 部分节点；超低门槛体验套餐 |
| [瑶瑶领先](https://api.huanghaiwan.com/go/瑶瑶领先) | 大流量套餐 | ¥9.9 | 384GB | 3 台 | ¥0.0258 | 等级 Lv.1；连接速度 300 Mbps |
| [贝雪云](https://api.huanghaiwan.com/go/贝雪云) | Lite 轻量 | ¥9.9 | 100GB | 3 台 | ¥0.099 | Lv0节点：港/新/日，200Mbps，高速隧道，流媒体解锁，不含ChatGPT(美国) |
| [仙路湾](https://api.huanghaiwan.com/go/仙路湾) | 基础会员 | ¥10 | 50GB | 3 台 | ¥0.20 | 中转线路 普通线路；IP 类型 机房 IP |
| [自由猫](https://api.huanghaiwan.com/go/自由猫) | 流浪猫 | ¥12 | 100GB | 3 台 | ¥0.12 | 200Mbps；解锁主流流媒体及AI；60+节点；仅官方客户端 |
| [云起机场](https://api.huanghaiwan.com/go/云起机场) | VPS直连畅享版 | ¥22.5 | 200GB | 10 台 | ¥0.1125 | 直连5地区（东京/首尔/新加坡/香港/美国），不含住宅IP，Hysteria2，大陆实测约85ms |
| [大象网络](https://api.huanghaiwan.com/go/大象网络) | 高级套餐 | ¥35 | 300GB | 5 台 | ¥0.1167 | 核心节点全部是住宅IP；速度限制 120 Mbps |

这 8 档里每 GB 最低的是瑶瑶领先 ¥0.0258，最高的是 SakuraCat 那档 ¥0.38（小包税）。同日对比：¥0.028 是自建能到的最好成绩，还是年付押一年的价。

## 十、结论

自建省不省钱？把单价除完是不省；把时间算进去更不省。那为什么还搭？因为有三件事机场给不了——独占的 IP、完全自己控制的配置、折腾本身。要这三样就自建，只是安安静静上网就买机场。

全部在役机场见 [每月维护的推荐总表](https://huanghaiwan.com/posts/airport-ranking-july-2026/)；[机场免费试用那篇](https://huanghaiwan.com/posts/airport-free-trial-guide-2026/)列了 32 家官网实况。
