# TAG 机场 2026 测评：六档逐档折价，加量靠重置比升档便宜三成

> 本文是 [huanghaiwan.com 博客完整版](https://huanghaiwan.com/posts/tag-review-2026/)的压缩版。TAG（TAG Internet）2018 年开站，Shadowsocks 协议，330+ 条线路，覆盖 100+ 国家和地区。

## 太长不看版

| 档位 | 价格 | 周期 | 流量 | 设备 | 每 GB |
|:----|----|----|----|----|----|
| Bronze 计划 | ¥185 | 季付 | 250GB/月 | 10 台 | ¥0.2467 |
| Silver 计划 | ¥114 | 月付 | 500GB/月 | 10 台 | ¥0.2280 |
| Gold 计划 | ¥219 | 月付 | 1000GB/月 | 10 台 | ¥0.2190 |
| Team 计划 | ¥658 | 月付 | 3000GB/月 | 30 台 | ¥0.2193 |
| Special 计划 | ¥162 | 年付 | 200GB 一次性，用完即止 | 5 台 | ¥0.8100 |
| 私人节点定制 | ¥999 起/月 | 月付 | 1000GB/月 | 不限 | ¥0.9990 |

## 四处结构上的事实

1. **加量先算重置**：重置一次折下来比原价便宜。Gold 花 ¥150 重置拿回 1000GB（¥0.15/GB，比该档 ¥0.219 便宜 31.5%）。这个月要 2000GB，Gold 加一次重置 ¥369（¥0.1845/GB），比升 Team ¥658 便宜 289 块；要 3000GB，Gold 加两次重置 ¥519（¥0.1730/GB），Team 是 ¥658。升 Team 唯一值得的是 30 台设备。
2. **Special 是低总价入场券，不是便宜流量**：¥162/年只给 200GB（一次性，用完即止），折 ¥0.81/GB 是 Gold 的 3.7 倍，临界点在每月 16.7GB。这一档原文还写着「无重置，可付费提前重置 92 CNY/次」，前后打架。
3. **六档六个周期**：Bronze 只季付、Silver/Gold/Team 只月付、Special 只年付、定制只月付，没得挑周期。
4. **设备数与带宽**：10 / 10 / 10 / 30 / 5 / 不限；Bronze、Silver、Gold、Team 四档写「最高可达 500Mbps」，Special 写「最高可达 300Mbps」，定制那档没写带宽。

## 流量倍率：家宽 5x、星链 10x

第三方测评站 VPSKnow 9 月 8 日首测记录：美国家宽 02–06 标 5x、美国星链 10x、加拿大家宽 03 是 1x、拉美多条 2x–5x。按这个倍率，Gold 的 1000GB 在 5x 节点只当 200GB 用（¥1.095/GB）、10x 只当 100GB 用（¥2.19/GB）。同一份记录还写到服务限中国大陆使用，海外、新疆及港澳台不可用。

## 入口：7 个域名里 5 个 403

12 月 19 日早实测：tagss.pro、user.tagss14.pro、tagss14.pro、1050540.l49.net、honven.l49.net 全 403（Cloudflare 人机验证或访问提示）；tagss06.pro 已 302 到别家（GreatFireVPN 英文站）；tagss01.pro 000 超时。403 不等于挂了，访问分流设计也会让外部探测超时——**别抄裸域名，走入口**。

## 官方入口

👉 **[走这个入口看 TAG 套餐](https://api.huanghaiwan.com/go/TAG)**

## 同期在跑的五档

| 机场 | 档位 | 价格 | 流量 | 设备 | 入口 |
|:----|----|----|----|----|----|
| WGetCloud | 精品专线服务 | ¥139/月 | 270GB | 5 台 | [👉 看看](https://api.huanghaiwan.com/go/getcloud) |
| TAG | Silver 计划 | ¥114/月 | 500GB | 10 台 | [👉 看看](https://api.huanghaiwan.com/go/TAG) |
| MESL | Premium 500G | ¥110/月 | 500GB | 5 台 | [👉 看看](https://api.huanghaiwan.com/go/MESL) |
| 自由猫 | 流浪猫 | ¥12/月 | 100GB | 3 台 | [👉 看看](https://api.huanghaiwan.com/go/自由猫) |
| 仙路湾 | 高级会员 | ¥20/月 | 100GB | 5 台 | [👉 看看](https://api.huanghaiwan.com/go/仙路湾) |

每 GB：WGetCloud ¥0.5148、TAG ¥0.2280、MESL ¥0.2200、仙路湾 ¥0.20、自由猫 ¥0.12。上面这 5 档里，TAG 的单价只比 WGetCloud 精品低，比另外三家都贵。

## 更多阅读

- [机场推荐总表 2026](https://huanghaiwan.com/posts/airport-ranking-july-2026/)
- [U1S1 机场测评：七档逐档折价](https://huanghaiwan.com/posts/u1s1-review-2026/)
- [E-IX 机场测评：年包总价看着低](https://huanghaiwan.com/posts/e-ix-review-2026/)
- [机场优惠码汇总：四种便宜怎么算](https://huanghaiwan.com/posts/airport-coupon-code-guide-2026/)

*数据截 2026 年 11 月 5 日（官网套餐页），入口实测 12 月 19 日早。价格以官网实时为准。完整版见 [huanghaiwan.com](https://huanghaiwan.com/posts/tag-review-2026/)。*
