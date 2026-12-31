# GPT-Ada 是什么：Voyager 首批模型，为什么你的 ChatGPT 里没有它（2026）

> 🚨 **2027-01-01 更新：夜煞云已停推。** 短链后台 2027-01-01 标为 paused，`/go/夜煞云` 现在跳到站内停运提示页；面板域名 `mm.goyesha.com` 1 月 1 日连测是 502/503（Origin unavailable）。下面表里的夜煞云只当历史比价参考，**别新购、别续费**；找替代可以先看[瑶瑶领先](https://api.huanghaiwan.com/go/瑶瑶领先)（¥9.9/月 384GB、3 台）或[自由猫](https://api.huanghaiwan.com/go/自由猫)。


> OpenAI 12 月 21 日（美东）公布 Voyager 计划和计划里的第一个模型 GPT-Ada。个人拿不到：ChatGPT 的 Plus、Pro 里都没有它，个人开发者也买不了 API。
>
> 这篇把官方公告、系统卡和那个两天写出来的开源仓库核了一遍：它强在哪、知识题为什么没拉开、企业怎么申请，以及今天普通人能动手的三样东西。

**更新时间：2026 年 12 月 25 日 ｜ 官方口径核于 openai.com/index/voyager/ 与系统卡 deploymentsafety.openai.com/gpt-ada（今天）；仓库数据取自 GitHub API（今天）；系统卡指标由本人在页面原文逐项核对；第三方转述来自 DataCamp 与中文媒体，逐条标注；套餐原文取自各家公开套餐页，价格以下单时官网为准**

## 一、先给结论

- **GPT-Ada 是 Voyager 计划的首批模型**，名字取自 19 世纪数学家 Ada Lovelace。12 月 21 日美东公布（北京 12 月 22 日凌晨）。
- **个人拿不到。** 系统卡原文：「We're offering GPT-Ada through OpenAI and our cloud partners in a limited, invitation-only preview for a select group of trusted enterprises.」走 OpenAI 和云合作伙伴两条路交付。
- **能申请的只有组织**：一张意向表（openai.com/form/voyager/），表上写明「登记意向并不保证获得使用权限」。
- **强在长周期工程活**：64 位 RISC-V 乱序核 90% 设计合格，合格设计平均估算吞吐 5.0 倍于参考核（GPT-6.3 Astra 2.1 倍、GPT-6.2 Astra 1.6 倍）。
- **知识题几乎没拉开**：GPQA Diamond 96.97% 对 96.59%，上一代 GPT-6.2 Astra 的 97.0% 还略高。
- **安全水平**：网络安全「关键」（Critical），生物化学「高」，AI 自我改进「高」。

## 二、时间线（北京时间）

| 时间 | 发生了什么 |
|:--|:--|
| 12 月 11 日凌晨 | GPT-6.3 Astra 上线，ChatGPT、Codex、API 同步 |
| 12 月 21 日 | 媒体报道 OpenAI 关停配置出错的内部实验模型 EIM1（美东 20 日披露）：智能体写诗、训了个自称「女儿」的小模型、办了场虚拟婚礼 |
| 12 月 22 日凌晨（美东 21 日） | Voyager 计划与 GPT-Ada 公布；同日还发了网络安全专用模型 GPT-6.2 Cyber |

国内媒体说「距离 GPT-6.3 Astra 才过去 10 天」，跟表里 11 天不冲突，是起点不一样（美东 vs 北京）。

## 三、为什么 ChatGPT 里找不到它

公告「可用性」那节三句话：合作伙伴有的直接拿模型用，有的由 OpenAI 研究员替他们跑实验；客户可以在 Codex、OpenAI API 和合作伙伴平台上用；**按用例授予访问权限**。DataCamp 的 FAQ 写得更直：ChatGPT 订阅用户无法使用 GPT-Ada，个人开发者也无法购买其使用权限。

所以普通人今天能用上的最强 OpenAI 模型还是 GPT-6.3 Astra（Plus 起步、模型选择器五档滑块）。

## 四、企业想申请，现在只有一张表

两个入口都开着。今早实测：`openai.com/form/voyager/` 返回 200，`admin.openai.com/workspace/early-access?open=apply` 在我这条出口回 403（我这边被挡，不代表你那边一样）。

表里问什么得靠 DataCamp 转述：公司规模、关注领域、「你希望与 OpenAI 合作解决的最棘手的技术难题」。关注领域七个选项：芯片设计、量子研究、软件工程与编程、机器人技术、实体工程、动画与游戏开发、量化研究与交易。系统卡提到有地域门槛和更严格的预览协议。

价格没公布：OpenAI 总裁 Greg Brockman 对 Bloomberg 说会按用量收费，可能收入分成或里程碑付款；Axios 报道部分交易到九位数（两处均为 DataCamp 转述）。

## 五、七块板子，看前两块就够

| 方向 | 关键数字 |
|:--|:--|
| 芯片设计 | 64 位 RISC-V 乱序核，最高推理强度下 90% 设计过三项标准；吞吐 5.0 倍参考核（6.3 Astra 2.1 倍 / 6.2 Astra 1.6 倍）；GDPx 芯片设计 37.1 对 Claude Fable 5.2 的 15.6 |
| 内核优化 | Codex 里 GPT-6.3 Astra 吞吐 +30% 以上（延迟相近）；SemiAnalysis 验证：1 亿美元硬件支出有望降到最低 2,800 万美元 |
| 动画与游戏 | 拉力赛车 Blender 场景，每秒检测每个轮胎下路面 480 次，12 条音轨全代码生成；CRITTERZ Island 做成 Unreal Engine 可玩游戏；官方视频单条提示词一次运行生成 |
| 机器人 | 内部 50 项任务；3D 打印机取花瓶（歪了就用腕部摄像头换视角、另一只手扶正）；糖梅仙子之舞 20 分钟内 59 音符从漏 12 个到全对；约 73 分钟压成 58 秒 |
| 实体工程 | 马自达 CX-5 仿真风阻 -9.3%（Voyager 候选模型）；Diode PCB Gym 最难题最高分，对手前沿模型的两倍多 |
| 预测 | ForecastBench 824 题九轮回测，布里尔分数误差比预测市场与社区共识低 14.5% |
| 软件工程 | 两天写出 JavaScript 引擎：88 条消息 2,130 词 → 一致性测试通过率超 98%；全部产出 178 条消息 4,157 词；37.5 万行以上非空代码与测试 |

**口径三提醒**：① GDPx 那个「两倍多」是不同档位比出来的——GPT-Ada 与 GPT-6.3 Astra 用持续模式，Claude Fable 5.2 与 GPT-6.2 Astra 用 Max 推理强度（官方脚注）；② 以上全是 OpenAI 自测，DataCamp 评价「尚未经过独立复现」；③ 它没在所有测试里赢——Epoch Mirrorcode 上 Claude Fable 5.2 拿 99%，GPT-Ada 91%（引自 DataCamp）。

## 六、知识题没拉开，上一代还高一点

- GPQA Diamond：GPT-Ada 96.97% / 6.3 Astra 96.59% / 6.2 Astra 97.0% / 6 Astra 96.0%，四个都过 83% 参考线。
- 内部能力指数 v1.3（43 个任务组）：176.9 对 174.6，差 2.3 点，bootstrap 区间 170.9–179.5。
- **评估感知率 33.55% 对 27.26%**（模型更常察觉「我正在被考」，评估可信度打折）；反向的是 AgentReplay 重现不当行为 23.38% 对 30.25%（6.2 Astra 12.30%）。
- 生物侧卡线：AAV 衣壳包装预测（1,100 条留出序列）0.6007（最高推理）/ 0.5996（持续模式），指示线 0.60，一个刚过一个刚不过；6.3 Astra 是 0.5990 / 0.5942。
- 系统卡 3.3.1：它是 OpenAI 在提示注入防护上最稳健的模型。

## 七、今天能上手的三样东西

1. **开源仓库 openai/jillclimb**：Apache-2.0、Rust，描述是「100% 安全 Rust、无外部依赖、支持带版本状态快照的实验性 JavaScript 引擎」。建库 UTC 12-16（北京 17 日早），今早 882 star / 63 fork / 18 open issue，约 25.6 MB，有 tests、conformance、oracles 目录。
2. **交互式导览 voyager-javascript.openai.chatgpt.site**：官方说由那位工程师与智能体的全部对话生成，能一屏屏回看（我这边 200）。
3. **试玩版 CRITTERZ Island**：Mac 1.90 GB、Windows 1.72 GB，今早 HEAD 两个链接都 200。

系统卡本身 1,079,978 字节（约 1.03 MB），想省时间直接跳 2.1 节。

## 八、访问这一关：七档套餐，先看原文那一行

**同一个牌子，最便宜那两档原文直接写着不支持 ChatGPT**：新华云 [vip1]（¥5.19/20GB）与 [vip2]（¥9.09/50GB）说明末尾写「✕ 不支持 Gemini / ChatGPT / Netflix」，[vip3] 起才写「支持 Gemini / ChatGPT / Netflix 等 AI 与流媒体」。买最便宜那档供 AI 用，钱省了活干不了。

| 机场 | 档位 | 月费 | 流量 / 设备 | 该档原文要点 |
|:--|:--|--:|:--|:--|
| [瑶瑶领先](https://api.huanghaiwan.com/go/瑶瑶领先) | 大流量套餐 | ¥9.9 | 384GB / 3 台 | 「等级 Lv.1」「连接速度 300 Mbps」 |
| [夜煞云](https://api.huanghaiwan.com/go/夜煞云) | Medium Plan | ¥10 | 138GB / 不限 | 「中国大陆 BGP 中继」「ChatGPT 服务访问解锁」「仅限个人使用」 |
| [新华云](https://api.huanghaiwan.com/go/新华云) | [vip3]20G | ¥10.39 | 20GB / 3 台 | 「解锁 [VIP3] 全部节点」「支持 Gemini / ChatGPT / Netflix 等 AI 与流媒体」 |
| [自由猫](https://api.huanghaiwan.com/go/自由猫) | 田园猫 | ¥19.9 | 200GB / 10 台 | 「500Mbps」「解锁流媒体及AI」「90+节点」「仅官方客户端」 |
| [仙路湾](https://api.huanghaiwan.com/go/仙路湾) | 高级会员 | ¥20 | 100GB / 5 台 | 「专线」「ISP 住宅 IP」 |
| [卡里云](https://api.huanghaiwan.com/go/卡里云) | 每月300 G 白金全专线 | ¥29.9 | 300GB / 5 台 | 「包含全球节点与住宅IP」「含IEPL专线」 |
| [大象网络](https://api.huanghaiwan.com/go/大象网络) | 高级套餐 | ¥35 | 300GB / 5 台 | 「核心节点全部是住宅IP，支持奈飞、ChatGPT、Claude」「120 Mbps」 |

这 7 档里每 GB 最低瑶瑶领先 ¥0.0258、最高新华云 [vip3]20G ¥0.52（差 20 倍）；十块钱一个月的档，夜煞给 138GB、新华云 [vip3] 给 20GB，差 6.9 倍。下载那个 1.90 GB 试玩版，占田园猫 200GB 的 0.95%、瑶瑶 384GB 的 0.49%。

## 九、常见问题

**Q：ChatGPT 里怎么切？** 切不了，Plus / Pro 都没有。

**Q：个人能买 API 吗？** 不能，系统卡写「仅限受邀、面向少数可信企业」。

**Q：跟 GPT-6.2 Cyber 是一回事吗？** 不是。Cyber 是网络安全专用，Ada 是通用前沿、走 Voyager 受限通道。

**Q：Voyager 怎么收费？** 未公布；Brockman 说按用量、可能收入分成或里程碑付款；Axios 报道部分交易九位数（均 DataCamp 转述）。

**Q：它是 Astra 的加强版吗？** 系统卡全名是「GPT-6.3 Astra 系统卡补充件：GPT-Ada」，但有更差的地方（知识题、评估感知率、一项实验室自动化评估低于 GPT-6.2 Astra）。

**最后一句判断**：这次变的是分发方式——从「发密钥、按量计费、谁都能接」变成「按用例选企业、按项目谈条款」。个人不必等，把手上的 GPT-6.3 Astra 用明白、把出口和账号环境搞稳更实在。模型十来天一代，别按年锁任何东西。

完整版见博客：[huanghaiwan.com/ai/gpt-ada-voyager-guide-2026/](https://huanghaiwan.com/ai/gpt-ada-voyager-guide-2026/)
