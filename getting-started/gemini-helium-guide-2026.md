# Gemini Helium 怎么用：36 天换掉 Hydrogen，五档思考怎么调（2026）

> 11 月 12 日才发的 Gemini 4 Hydrogen，36 天就被 Gemini Helium 接替，名字里的「4」也去掉了，API 里就叫 `gemini-helium`。
>
> 这篇聊四件影响钱包和手感的事：比 Hydrogen 强在哪、五档思考怎么调、价格表怎么读、迁移要改哪几处。

**更新时间：2026 年 12 月 23 日 ｜ 参数与价格核于 ai.google.dev 的 Gemini Helium 模型页、What's new 页与定价页（今天）；第三方评测口径来自 Artificial Analysis，媒体口径已标注来源；套餐原文取自各家公开套餐页，价格以下单时官网为准**

## 一、先给结论

- **换的是 Hydrogen 的位**：官方原话「Helium succeeds Gemini Hydrogen」，主打高并发、并行子智能体、日常编码与知识工作。Carbon（硬架构、调试、安全验证）和 Neon（前沿智能快跑）不动。
- **单价一分没降**：每百万 token 输入 $1.50、输出 $7.50，100 万 token 上下文，和 Hydrogen 完全一致。省钱来自少吐 token。
- **省多少**：默认 high 档就能达到 Hydrogen 把思考拉满时的智能分，输出 token 少 40% 以上。Artificial Analysis 实测同样 50 分，单任务 $2.28 对 Hydrogen 的 $3.61。
- **五档思考，默认 high**：minimal / low / medium / high / xhigh，`minimal` 接近不思考，这次加回来的。
- **免费用户摸得到但看不见模型名**：Gemini 应用里免费账号走自动模型选择；AI Studio 与 API 的免费层在定价页写着「Free of charge」，限额另算。
- **坑在幻觉率**：AA 口径从 Hydrogen 的 8% 升到 18%，档位越低越高，`minimal` 档 59%。

## 二、四个模型怎么分工

| 模型 | 官方定位 | 适合的活 |
|:--|:--|:--|
| Gemini Carbon | 重型旗舰（$4 / $20） | 硬架构、疑难调试、科学计算、安全验证 |
| Gemini Neon | 腰部主力（$3 / $15） | 跨仓库复杂工程与知识工作 |
| **Gemini Helium** | **高频主力（$1.5 / $7.5）** | **并行子智能体、computer use、日常编码、批量任务** |
| Gemini 3.5 Flash-Lite | 最轻一档 | 高吞吐分类、路由、亚秒级延迟 |

官方给的组合玩法：让 Neon（或 Carbon）做规划那一轮，代码修改、并行子智能体、跑测试分给 Helium，多轮之间用 `previous_interaction_id` 切模型。

时间线补两句：12 月 17 日谷歌刚发面向网络安全的 Gemini Titanium；同月 Carbon 与 Argon 的首发优惠到期，API 价格翻倍（输入 $2 → $4、输出 $10 → $20）；Argon 据媒体 12 月 21 日的实测文已被下架。

## 三、价格表：四档计费方式

| 计费方式 | 输入 / 百万 | 输出 / 百万 | 缓存输入 | 免费层 |
|:--|--:|--:|--:|:--|
| Standard | $1.50 | $7.50 | $0.075 | 有 |
| Batch | $0.75 | $3.75 | $0.0375 | 无 |
| Flex | $0.75 | $3.75 | $0.0375 | 无 |
| Priority | $2.70 | $13.50 | $0.135 | 有 |

三个写在官方小字里的细节：**思考 token 按输出价计费**（原文 every token the model processes is counted and billed）；**只支持隐式缓存**（`cachedContents`、`caches.create` 都不支持，隐式缓存默认对 4,096 token 以上提示生效，命中部分按 $0.075 计，等于省 95%）；**联网搜索另算**（Grounding with Google Search 每月 5,000 次免费、所有 Gemini 3 以上模型共享，之后每 1,000 次 $14，每天上限 1,500 次）。

算一笔：中等编码任务输入 30 万 token、输出 2 万 token（含思考），Standard 档 0.45 + 0.15 = **$0.60**。比 Hydrogen 时代省的那截，来自被砍掉的思考 token，不是单价。

## 四、五档思考

| 档位 | token 消耗 | 官方建议用在 |
|:--|:--|:--|
| `minimal` | 几乎不思考，延迟最低 | 快问快答、抽取、分类 |
| `low` | 少量 token | 高吞吐、又要一点推理 |
| `medium` | 更省更快 | 交互式编码、实时 UI 原型、工具调用 |
| `high`（默认） | 平衡 | 多数任务：复杂编码、智能体执行、多模态知识工作 |
| `xhigh` | token 最多 | high 顶不住的硬核多步问题 |

为什么加 `minimal`：Hydrogen 那代只有 low / medium / high / xhigh，再往前的 3.6 Flash、3.5 Flash-Lite 都带着它，这轮算加回来；官方给它写的定义是「接近不思考」（near-off thinking），吃的是快问快答、抽取、分类这类延迟敏感的回合，而亚秒级延迟那类活官方还是建议留给 3.5 Flash-Lite。代价填在幻觉率那一栏——**批量分类、格式化放 minimal；涉及判断和结论的一律从 high 起步。**

## 五、跑分里值得看的几个数

| 指标 | Helium | 对照 |
|:--|:--|:--|
| AA 智能指数 v5.1（xhigh） | 55 | Hydrogen 50 · GPT-6.2 Sol 54 · Claude Opus 5.5 55 |
| 同档单任务成本 | $3.80 | Opus 5.5 $11.99（约 32%） |
| AA 智能指数（默认 high） | 50 | Hydrogen 最高档 50，成本 $3.61 → $2.28 |
| Code Arena WebDev | 1,755 | Hydrogen 1,699（+56），前十最快 |
| HLE-Diamond | 64.7% | Hydrogen 58.8% |
| GraphWalks（长上下文） | 86.8% | Hydrogen 58.5% |
| Terminal-Bench 4.1 | 62% | 比上一代 +7 个百分点 |
| Zapier AutomationBench v1.5 | 52.0% | 官方称超过部分更大的前沿模型 |

官方另给一组「执行纪律」的数：擅自改动减少一半以上、凭空编造减少近半、重复读文件降 54%、开发者取消或回退改动降 40%。

**坏消息一条**：AA 测出幻觉率 8% → 18%（准确率反升 6 个百分点），档位越低越高，`minimal` 到 59%。想省钱用 medium 配 Batch 半价，别把档位压到底。

## 六、在哪能用

| 入口 | 现在的情况 |
|:--|:--|
| Gemini 应用 | AI Pro / Ultra 的原 Hydrogen 位已换成 Helium；免费用户走自动模型选择，界面不显示模型名 |
| Google AI Studio | 免费层与付费层都能用，下拉里可选 `gemini-helium` |
| Gemini API | GenerateContent 与 Interactions 两套接口都支持 |
| Google Antigravity | 据 12 月 19 日评测报道，免费版与 Pro 试用默认模型是它 |
| Gemini 企业版 / 新 Gemini Agent | 上线名单带企业版；媒体报道新 Gemini Agent 默认用它 |
| 搜索 AI Mode | AI Pro / Ultra 可用 |

它**不支持** Live API，也不能生成图片、音频。要语音对话还是走 Gemini 3.8 Live 那条线。

## 七、国内怎么用

今早我这边看到：`gemini.google.com` 200（标题 Google Gemini，HTML 879,740 字节）；`aistudio.google.com` 302 跳到 `/welcome`（标题 Google AI Studio | Build with the Gemini API，42,214 字节）。这是我这条出口的情况，不代表你那边。

要过三关：**出口 IP 归属地**（`gemini.google.com`、`aistudio.google.com`、`generativelanguage.googleapis.com` 都要求支持地区，API 那条更挑）；**Google 账号的地区设置**（跟着支付资料走，换节点不换账号没用）；**别频繁换出口**（同一账号几十分钟内在美西、日本、新加坡之间跳，登录态和风控都容易出事，这条是经验不是官方口径）。

## 八、迁移清单（九处）

| # | 要改什么 | 不改会怎样 |
|:--|:--|:--|
| 1 | `model` 改 `gemini-helium` | 新旧名字不通用 |
| 2 | 默认思考档变 `high`（3.8 Flash 是 `medium`） | 延迟与账单估算全对不上 |
| 3 | 上下文统一 100 万，单次默认输出 65,536 | 留着硬编码小 `max_output_tokens` 会被截断 |
| 4 | 删 `cached_content`、`caches.create` | 不支持显式缓存 |
| 5 | 删 `temperature`、`top_p`、`top_k` | 范围内被忽略、越界 400；`top_k` 在 Interactions API 无论填什么都 400 |
| 6 | 视频默认 `auto`（短片段静态、长录像智能体） | 长录像最多省 88% token；要固定 1 FPS 显式写 `"processing": "static"` |
| 7 | PDF 默认只发 288 DPI 页面图 | 要原文写 `content_layers: ["page_image","page_text"]`；只写 `page_text` 单独计费 |
| 8 | 工具原生声明，别用系统提示拼 raw JSON | 可能回 `MALFORMED_FUNCTION_CALL` |
| 9 | 无状态模式原样回传 `thought`、`processing_call`、`processing_result` | 多轮断链 |

输出超 64K 要开 `background` 并提高 `max_output_tokens`。Hydrogen 的文档页今天还开着，官方没写下线公告，别半夜批量切，先在测试集上对一遍。

## 九、订阅额度与免费版

SemiAnalysis 的测算（第三方，不是官方口径）：每月 200 美元的 Google AI Ultra，Helium 额度折合 API 价值约 $10,416（订阅价的 52 倍）、约 720 亿 token；ChatGPT Pro 的 GPT-6.3 Astra 约 $10,474 / 130 亿 token；Claude Ultra 的 Opus 5.5 约 $11,726 / 290 亿 token。

免费版三句：Gemini 应用能用但走自动路由、界面看不到模型名；AI Studio 与 API 免费层写「Free of charge」但限额另算；搜索 AI Mode 里的 Helium 只给 AI Pro 及以上。

## 十、推荐配置（只抄该档原文）

| 机场 | 档位 | 月费 | 流量 / 设备 | 该档原文要点 |
|:--|:--|--:|:--|:--|
| [自由猫](https://api.huanghaiwan.com/go/自由猫) | 田园猫 | ¥19.9 | 200GB / 10 台 | 「500Mbps」「解锁流媒体及AI」「90+节点」「仅官方客户端」 |
| [仙路湾](https://api.huanghaiwan.com/go/仙路湾) | 高级会员 | ¥20 | 100GB / 5 台 | 「专线」「ISP 住宅 IP」 |
| [瑶瑶领先](https://api.huanghaiwan.com/go/瑶瑶领先) | 大流量套餐 | ¥9.9 | 384GB / 3 台 | 「等级 Lv.1」「连接速度 300 Mbps」 |
| [大象网络](https://api.huanghaiwan.com/go/大象网络) | 高级套餐 | ¥35 | 300GB / 5 台 | 「核心节点全部是住宅IP，支持奈飞、ChatGPT、Claude」「120 Mbps」 |
| [卡里云](https://api.huanghaiwan.com/go/卡里云) | 每月300 G 白金全专线 | ¥29.9 | 300GB / 5 台 | 「包含全球节点与住宅IP」「含IEPL专线」 |
| [云起机场](https://api.huanghaiwan.com/go/云起机场) | AI组合包（直连+AI专用住宅） | ¥67.5 | 直连200GB+住宅500GB / 10 台 | 「直连+台湾AI专用住宅IP，ChatGPT/Claude/Gemini走住宅IP」 |

挑法：月付那五档里每 GB 最便宜是瑶瑶领先 ¥0.0258、最贵是仙路湾高级 ¥0.2（差将近八倍）；聊天一个月跑不到 5GB，钱该花在出口稳不稳上。要跑注册、开 Google 账号，看写着住宅 IP 的那几行（云起那档是双线路组合包，单说：大象那档原文写「核心节点全部是住宅IP」，卡里云写「包含全球节点与住宅IP」，仙路湾高级写「ISP 住宅 IP」，后两家是混合不是纯住宅）。

## 十一、常见问题

**Q：免费版能用吗？** 能用上但不能指定，Gemini 应用走自动模型选择；AI Studio 与 API 免费层有单独速率限制。

**Q：账单为什么没降？** 单价真没降。省的是输出 token；把思考拉到 xhigh 或大量走 grounding，账单照样上去——思考 token 与系统提示都计费。

**Q：删了 temperature 还报错？** 看 `top_p`（越界 400）和 `top_k`（Interactions API 无论填什么都 400），都删掉。

**Q：输出只有 64K？** 单次 65,536 是硬上限，开 `background: true` 并提高 `max_output_tokens`；上下文池 1,048,576 由输入、思考、输出共用。

**Q：它不能做什么？** 不能生成图片、音频，不支持 Live API。输入齐全：文字、图片、视频、音频、PDF/Office/OpenDocument。

**Q：国内必须挂节点吗？** 三个域名都要求在支持地区的出口；注意别让一个账号在多个国家来回跳。

**最后一句判断**：这一代不靠涨价，靠让模型「想得少」来省钱——但省下的 token 里有一部分是思考，省过头就开始编（幻觉率 8% → 18%，minimal 59%）。日常留 high，压成本用 medium 配 Batch。模型 36 天换代一次，按年锁定的东西都要重算，先按月来。

完整版见博客：[huanghaiwan.com/ai/gemini-helium-guide-2026/](https://huanghaiwan.com/ai/gemini-helium-guide-2026/)
