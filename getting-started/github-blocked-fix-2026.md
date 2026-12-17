# GitHub 打不开怎么排查：六个入口、三层故障、三档兜底（2026）

> ✅ **2026-12-18 复核：本文提到的「新华云」入口已恢复（12-16 起连续 3 天可访问，跳板域名会轮换，走站内入口即可）。** 文内套餐价与配置是撰写时的记录。

> 上周朋友的 `git clone` 卡在 92%，换节点还是 92%。我让他先用浏览器打开 `https://github.com/torvalds/linux/archive/refs/heads/master.tar.gz`——几秒就开始下载了。问题一下就清楚了：他卡住的不是 GitHub，是其中一个域名。**网页能开这件事，半点不能证明 git 能跑。**

**更新时间：2026 年 12 月 1 日 ｜ 价格与跳转关系核于 2026 年 12 月 1 日**

## 一、六个入口，各管一件事

GitHub 不是一台机器，是一堆域名各管一块。先分清你打不开的是哪一块，后面所有动作才不会走错方向。

| 入口 | 做什么用 | 打不开时长什么样 |
|:--|:--|:--|
| `github.com` | 网页、搜索、Star、Issue | 整站转圈，或「连接已重置」 |
| `raw.githubusercontent.com` | README 里的图片、单文件直链 | 网页能开，图片全是白框 |
| `codeload.github.com` | Download ZIP、源码 tarball | 点了没反应，或下到一半断 |
| `release-assets.githubusercontent.com` | Release 附件的真实下载域 | 进度条卡住、速度归零 |
| `api.github.com` | `gh` 命令、第三方工具、CI | 网页正常，工具报 403 或超时 |
| `gist.github.com`、`*.github.io` | 代码片段、Pages 站点 | 单点打不开，主站照常 |

两条实测出来的跳转关系（很多老文章还写旧名字，照错方向修）：

**Download ZIP / tarball 会先 302 到 `codeload.github.com`。**

```
HTTP/2 302
location: https://codeload.github.com/git/git/tar.gz/refs/heads/master
```

**Release 附件的落地域已经不是 `objects.githubusercontent.com`**，实测是 `release-assets.githubusercontent.com`，后面拖着长串签名参数：

```
HTTP/2 302
location: https://release-assets.githubusercontent.com/github-production-release-asset/...
```

那串参数里 `skt`（签名起始）与 `se`（过期）正好差一小时——这就是「复制下载链接贴给下载器、过十分钟重试变 403」的真相。要复制就给原始地址 `/releases/download/标签/文件名`，那个每次请求会重新签一次。

## 二、三条命令，把故障切成三段

顺序固定：解析 → 传输 → 应用层。

**① 解析有没有被改**

```bash
nslookup github.com 223.5.5.5
nslookup github.com 8.8.8.8
```

两个解析器结果差很远，或返回 `0.0.0.0`、`127.0.0.1` 这类明显不对的地址，就是解析这一环的问题。

**② 握手卡在哪**

```bash
curl -v -m 15 https://github.com
```

- 卡在 `Trying 140.82.x.x...` 之后没有回应 → TCP 层不通；
- 打出 `Connected` 但发出 `Client Hello` 后一片安静 → TLS 握手被切断。这种情况换 DNS、改 hosts **全部无效**。

**③ git 这一层**

```bash
git ls-remote https://github.com/git/git HEAD
```

这比 clone 轻得多。这条能过而 clone 卡住，多半是流量或大文件问题；这条就过不去，是代理没套到 git 头上。

## 三、第一档：hosts，能救的比你以为的少

`hosts` 跳过 DNS 直接绑 IP，对付「解析被改坏」这一类，改完立刻生效。

- Windows：`C:\Windows\System32\drivers\etc\hosts`（管理员权限）
- macOS / Linux：`/etc/hosts`
- 刷新：Windows `ipconfig /flushdns`；macOS `sudo dscacheutil -flushcache` + `sudo killall -HUP mDNSResponder`；Linux `sudo resolvectl flush-caches`

验证是否生效（强制把域名指到指定 IP）：

```bash
curl -sv --resolve github.com:443:140.82.113.4 https://github.com 2>&1 | head -20
```

**不推荐当长期方案**，三个理由：① GitHub 的 IP 会换，抄来的列表一两周就一半不通；② 救不了 TLS 层被切，你写多少行 hosts 都穿不过去；③ 写乱了很难查，几百行里混几颗过期 IP，症状变成「有的页面能开有的不能」，比一开始就打不开难查十倍。我的做法：确认解析被改、临时要用时写三五条，办完删掉。

## 四、第二档：加密解析，别只配一半

确认解析被改，正路是 DoH/DoT，而不是继续跟 hosts 搏斗。只提醒一个坑：**只开加密解析、不做分流，等于白配。** 客户端若保留「直连域名走本地 DNS」的规则，国内域名那份还是本地问的。配完跑一遍 DNS 泄漏检测，列表里出现你家宽带的名字，就是还在漏。

## 五、第三档：代理的三种形态，以及 git 那个坑

| 形态 | 原理 | 最容易漏的地方 |
|:--|:--|:--|
| 系统代理（HTTP/SOCKS） | 应用读系统设置里的代理 | 不读系统代理的应用完全不受影响——git 就是典型 |
| TUN / 虚拟网卡 | 所有 IP 流量从网卡层进隧道 | 需管理员权限；DNS 要单独配 |
| 客户端规则分流 | 按域名/IP 规则决定走不走 | 规则没覆盖新域名就走直连了 |

**git 不读系统代理**，这是 GitHub 相关问题里性价比最高的一条知识。浏览器能上、`git clone` 一动不动，很多人第一反应是「节点不行」，其实 git 从头到尾没走代理：

```bash
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

端口去客户端主页看「混合端口」，Clash 系常见 7890，Verge 新版常是 7897。用完取消：

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

注意 `git@github.com:` 这种 SSH 远程不吃这个配置。

## 六、SSH 和 LFS 两个坑

**22 端口。** `git@github.com:` 走 22，代理规则往往只覆盖 80/443，于是「https 能 clone，ssh 一直 timeout」。GitHub 给了 443 备用入口，实测 TCP 可通（我这边测的是 443，能连上）。写进 `~/.ssh/config`：

```
Host github.com
  Hostname ssh.github.com
  Port 443
  User git
```

用 `ssh -T git@github.com` 验证，正常会回一句带你用户名的欢迎语。

**大文件。** Git LFS 的实际文件不走 `github.com`，走另一批存储域（视仓库配置而定，见过 `github-cloud.s3.amazonaws.com` 和 `media.githubusercontent.com`）。所以会出现「仓库克隆成功、`git lfs pull` 一直卡」。先单独拉一次并打开 trace：

```bash
GIT_TRACE=1 git lfs pull
```

它会打印实际请求地址，看卡在哪个域名上，比猜快得多。

## 七、镜像站和加速站：只读能用，写操作别碰

能用：临时看 README、下一份 Release、拉只读源码包。不能碰：① 别在镜像里登录账号、输 token；② 别用加速前缀 push，有些「一键加速」会顺手改你的 `git remote`，代码就跑到别人服务器上；③ 别当长期依赖，这类服务生命周期普遍很短。

判断标准一句话：**要求你装来路不明根证书的加速站，直接放弃。** 它要你信任它的中间人，风险比打不开 GitHub 大得多。

## 八、克隆到底吃多少流量

| 仓库 | 体积 | 100GB 档能克隆 | 110GB 档 | 384GB 档 |
|:--|--:|--:|--:|--:|
| `git/git` | 319 MB | 321 次 | 353 次 | 1232 次 |
| `microsoft/vscode` | 1.73 GB | 57 次 | 63 次 | 221 次 |
| `torvalds/linux` | 6.18 GB | 16 次 | 17 次 | 62 次 |

（体积取自 GitHub 仓库 API 的 `size` 字段，2026 年 12 月 1 日。）多数人每天 pull 几次小仓库、一周下一个 Release，一个月几个 GB 撑死。真吃流量的是三种人：动辄完整克隆几个 GB 仓库的、天天跑 CI 拉依赖的、把 GitHub 当网盘下素材的。**所以选线路先问自己一句：稳优先还是量优先。**

## 九、按用量挑线路：这几档在售

价格核于 2026 年 12 月 1 日。「这一档原文写了什么」只抄官网该档自己的表述——品牌级卖点不能当某一档的承诺。

| 服务 | 档位 | 月付 | 流量 / 设备 | 这一档原文写了什么 |
|:--|:--|--:|:--|:--|
| [自由猫](https://api.huanghaiwan.com/go/自由猫) | 流浪猫 | ¥12 | 100GB / 3 台 | 200Mbps；解锁主流流媒体及AI；60+节点；仅官方客户端 |
| [仙路湾](https://api.huanghaiwan.com/go/仙路湾) | 高级会员 | ¥20 | 100GB / 5 台 | IEPL专线；机房IP + ISP住宅IP |
| [新华云](https://api.huanghaiwan.com/go/新华云) | vip3 110G | ¥14.29 | 110GB / 3 台 | 解锁 [VIP3] 全部节点；支持 Gemini / ChatGPT / Netflix 等 AI 与流媒体；无限制速度 |
| [瑶瑶领先](https://api.huanghaiwan.com/go/瑶瑶领先) | 大流量套餐 | ¥9.9 | 384GB / 3 台 | 等级 Lv.1；连接速度 300 Mbps |
| [WGetCloud](https://api.huanghaiwan.com/go/getcloud) | 基础专线 | ¥119 | 230GB / 3 台 | 入门首选，轻度浏览；带宽200Mbps；15个基础节点 |

按单价算，这五档里瑶瑶领先 ¥0.0258/GB 最低、WGetCloud ¥0.5174/GB 最高，差二十倍。但两类东西：前者便宜量大够用就行，后者是高客单稳定首选，贵、稳、出问题有人管。拿它拉 Linux 内核，前者随便拉，后者一个月 37 次就到顶；拿它跑每天的 CI 拉依赖，前者半夜断一次你第二天才知道，后者断了自己会报。

仙路湾 ¥20 那档值一提的是同价位里写明了 IEPL 专线 + ISP 住宅 IP。新华云更值得记：vip1 的 20G 档 ¥5.19 只解锁部分节点，vip3 的 20G 档 ¥10.39 才给全部节点，多花五块二换的是整个节点池，我一般劝人跳过 vip1。

更全的名单和逐档价比看[机场跨境线路总表](airport-ranking-july-2026.md)。

## 十、几个被问烂的问题

**网页能开、git 就是不动，是节点不行？** 十次里七次不是。先给 git 单独配代理，再测 `git ls-remote` 看层。

**改了 hosts 时好时坏？** IP 过期了，hosts 写死是有保质期的，一两周就该复核。

**开 TUN 后国内网站也走隧道，很慢？** 分流没配好，让国内域名走直连。

**公司网络完全打不开、家里正常？** 出口设备做了拦截，换 DNS、改 hosts 都无效，只能走代理。

**Release 下到一半断了，重试从头开始？** 用支持断点续传的下载器，并且用 `/releases/download/` 原始地址，别用带签名的一小时临时直链。

## 写在最后

这类问题最大的感受是：**大部分人不是修不好，是一开始就修错了地方。** 换节点最省事，所以大家先换节点；但「GitHub 打不开」这件事里，至少三分之一根本不是线路的事——是 git 没走代理、22 端口不通、签名过期、DNS 还漏着。

养成一个顺序：先分入口（哪个域名），再判段（解析/握手/应用），最后才动线路。前两步不到五分钟，能省掉后面半小时瞎试。

完整版（含每条命令的输出解读、镜像站取舍、逐档价的横向判断）见博客：https://huanghaiwan.com/posts/github-blocked-fix-2026/
