# Kimi K3 完全指南 2026：2.8万亿参数开源模型

> **Moonshot AI 于 2026-07-16 发布 Kimi K3，2.8T 参数 MoE 模型，AA 智能指数 #3，Arena.ai 前端开发 #1，开源权重 7/27 前放出。**
>
> 博客原文：[Kimi K3 完全指南 2026](https://huanghaiwan.com/ai/kimi-k3-guide-2026/)

---

> 🚨 **2026-11-08 状态更新**：本文提到的 **万达云**、**SKYLUMO**、**光年梯** 已经停运（万达云 2026-10-19 被短链后台标 dead，已停止运营、节点断供；SKYLUMO 2026-11-03 起已确认跑路；光年梯 已停运，短链无可用转化入口）。`/go/万达云`、`/go/SKYLUMO`、`/go/光年梯` 现在跳转的是停运风险提示页，**别照文中的价格去新购或续费**。
> 「太长不看版」里把 **万达云**、**SKYLUMO**、**光年梯** 放在首选/备选推荐位的那几行，请直接按停运处理；对应场景现在能接的是 自由猫（IEPL + MPTCP，¥8/30GB 起）或 SS-ID（IEPL 专线，稳定优先）。正文里的价格与评价按发布时的状态保留，只作历史对照。

## 核心数据（太长不看）

| 维度 | 数据 |
|:----|:-----|
| 参数 | 2.8T（MoE，16/896 专家激活） |
| 架构 | KDA + AttnRes + Stable LatentMoE |
| 上下文 | 100 万 tokens |
| 定价 | API $3/$15 MTok；订阅 $15-159/月；免费版可用 |
| 排名 | AA #3（仅次 Fable 5 / GPT-5.6 Sol） |
| 最强项 | 🥇 前端开发(Arena #1)、编码、Agent、中文原生 |
| 开源 | ✅ 7/27 前放权重，史上最大开源模型 |
| 中国访问 | ✅ **kimi.com 直接可用，无需任何网络工具** |

## 三种使用方式

**Web 端（最简单）：** [kimi.com](https://www.kimi.com/) 注册即用，默认 max thinking

**Kimi Code 终端：** `npm install -g @kimi/cli` → `kimi code` → `/model kimi-k3`

**API 接入：** `platform.kimi.ai`，OpenAI 兼容 SDK

## 竞品定位速览

| 需求 | 推荐 |
|:----|:-----|
| 前沿性能+中国可用 | ✅ Kimi K3 |
| 绝对性能极限 | Claude Fable 5（需网络工具） |
| 平价API | DeepSeek V4 Pro |
| 国内AI日常 | 免费版 Kimi K3 |

---

> 📍 本文发布于 2026-07-18。开源权重预计 2026-07-27 放出。
>
> **网络工具推荐：** [自由猫](https://api.huanghaiwan.com/go/自由猫)（¥8/月体验）· [光年梯](https://api.huanghaiwan.com/go/光年梯)（¥18/月入门 🚨 **已停运**）· [万达云](https://api.huanghaiwan.com/go/万达云)（¥16.8/月性价比 🚨 **已停运**）· [SKYLUMO](https://api.huanghaiwan.com/go/SKYLUMO)（¥6.99/月备用 🚨 **已停运**）
>
> 🚨 **2026-12-06 状态更新：** 上面三家（光年梯 / 万达云 / SKYLUMO）均已停运，原链接现在跳转到停运说明页，**请勿按原价新购或续费**。本行保留为历史记录，当前可用的仍是自由猫。 
