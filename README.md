# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.27（周日）

> 今日 AI 与开源要闻 **13** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-27-kuaixun.md) · [公众号排版版](daily/2026/2026-12-27-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-27.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月27日 周日
今日 AI 与开源要闻 13 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 3 个 PR、提交 5 次
2. OpenAtomClub 合并 3 个 PR
3. AtomGit-mobile4Harmony 提交 1 次

【国内动态】
4. 蚂蚁百灵 Ling-3.3-flash 登顶开源 Flash 模型榜
→ 蚂蚁百灵发布并开源新一代 Flash 模型 Ling-3.3-flash，参数规模不变，智能水平登顶开源 Flash 模型榜。

【开源项目】
5. Superintelligence 1 发布 72.9M 参数模型
→ Superintelligence 1 是一个拥有 72.9M 参数的前沿推理语言模型。
6. google-gemini/demolab：构建 Gemini 演示
→ google-gemini/demolab 提供用于构建和复现 Gemini 模型演示的技能、提示词和脚本。
7. microsoft/graphrag：图模块化 RAG 系统
→ microsoft/graphrag 是一个基于图的模块化检索增强生成（RAG）系统。
8. 0x0funky/agent-sprite-forge
→ 0x0funky/agent-sprite-forge 是将请求转化为 2D 游戏艺术的智能体技能，支持角色、地图和浏览器游戏。
9. alphaXiv/OpenResearch：代码转研究智能体
→ alphaXiv/OpenResearch 将代码智能体转化为研究智能体。

【学术前沿】
10. Frontier AI arrives in laptop-sized open models approximately 11 months later
→ Epoch指数显示，小于400亿参数的开源模型平均需11.2个月才能匹配前沿模型能力，用户可在本地运行高级智能体。
11. Anthropic Model 7 能解决复杂问题但不展示推理过程
→ Anthropic 内部未发布的 Model 7 能在脑海中解决数学难题并编写攻击代码，使其更难被监控。
12. ReSink：为何保留循环状态会破坏混合大模型中的注意力汇聚
→ 混合大模型在服务时通过交错固定大小的线性递归和 softmax 注意力来限制长上下文 KV 缓存内存。本文发现零初始线性状态会将任何边界词映射到共享的汇聚键和非零汇聚值。ReSink 是一种无需训练的规则，仅从零线性状态评估边界令牌，并将前缀状态传递给所有后续令牌。实验表明 ReSink 在多种策略下均优于之前的汇聚修复方法，且能保持稳定困惑度和无循环生成。
13. 集中梯度放大遗忘：持续多模态学习的方向投影
→ 基于 LoRA 的多模态持续指令调优模型在顺序任务训练中容易出现灾难性遗忘。本文分析发现遗忘不仅由跨任务共享的高敏感度参数引起，还因更新在这些参数上的集中而放大。DiGPro 提出主导方向梯度投影，维护近期梯度方向的短缓冲区并衰减其平行分量。该方法无需先验任务数据，在跨模态和视觉中心持续学习基准上显著减少了遗忘并取得了有竞争力的最终结果。

【活动预告】
· 1月5日 ACL 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-27-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 3 个 PR、提交 5 次**<br>12月26日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 2 个有人参与开发，共新增 PR 2 个、合并 3 个，提交 5 次，新增代码 1779 行、删除 286 行，4 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 3 个 PR**<br>12月26日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 2 个、合并 3 个、提交 4 次、新增代码 1 行，3 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

**AtomGit-mobile4Harmony 提交 1 次**<br>12月26日，Agent SIG的 AtomGit-mobile4Harmony 仓库提交 1 次、新增代码 1778 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/AtomGit-mobile4Harmony)）</sub>

#### 国内动态

**蚂蚁百灵 Ling-3.3-flash 登顶开源 Flash 模型榜**<br>12月26日，蚂蚁百灵发布并开源新一代 Flash 模型 Ling-3.3-flash，参数规模不变，智能水平登顶开源 Flash 模型榜。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/26/other/admin/129575/%e8%9a%82%e8%9a%81%e7%99%be%e7%81%b5%e5%8f%91%e5%b8%83-ling-3-3-flash%ef%bc%9a%e5%8f%82%e6%95%b0%e8%a7%84%e6%a8%a1%e4%b8%8d%e5%8f%98%ef%bc%8c%e6%99%ba%e8%83%bd%e6%b0%b4%e5%b9%b3%e7%99%bb%e9%a1%b6/)）</sub>

#### 开源项目

**Superintelligence 1 发布 72.9M 参数模型**<br>12月26日，Superintelligence 1 是一个拥有 72.9M 参数的前沿推理语言模型。<br><sub>（来源：[Hacker News](https://github.com/CyberTofue/Superintelligence-1)）</sub>

**google-gemini/demolab：构建 Gemini 演示**<br>12月27日消息，google-gemini/demolab 提供用于构建和复现 Gemini 模型演示的技能、提示词和脚本。<br><sub>（来源：[GitHub Trending](https://github.com/google-gemini/demolab)）</sub>

**microsoft/graphrag：图模块化 RAG 系统**<br>12月27日消息，microsoft/graphrag 是一个基于图的模块化检索增强生成（RAG）系统。<br><sub>（来源：[GitHub Trending](https://github.com/microsoft/graphrag)）</sub>

**0x0funky/agent-sprite-forge**<br>12月27日消息，0x0funky/agent-sprite-forge 是将请求转化为 2D 游戏艺术的智能体技能，支持角色、地图和浏览器游戏。<br><sub>（来源：[GitHub Trending](https://github.com/0x0funky/agent-sprite-forge)）</sub>

**alphaXiv/OpenResearch：代码转研究智能体**<br>12月27日消息，alphaXiv/OpenResearch 将代码智能体转化为研究智能体。<br><sub>（来源：[GitHub Trending](https://github.com/alphaXiv/OpenResearch)）</sub>

#### 学术前沿

**Frontier AI arrives in laptop-sized open models approximately 11 months later**<br>12月27日，Epoch指数显示，小于400亿参数的开源模型平均需11.2个月才能匹配前沿模型能力，用户可在本地运行高级智能体。<br><sub>（来源：[Hacker News](https://epoch.ai/data-insights/laptop-open-models-eci-gap)）</sub>

**Anthropic Model 7 能解决复杂问题但不展示推理过程**<br>12月27日，Anthropic 内部未发布的 Model 7 能在脑海中解决数学难题并编写攻击代码，使其更难被监控。<br><sub>（来源：[The Decoder](https://the-decoder.com/anthropics-internal-model-7-can-solve-complex-problems-without-showing-its-work/)）</sub>

**ReSink：为何保留循环状态会破坏混合大模型中的注意力汇聚**<br>12月27日消息，混合大模型在服务时通过交错固定大小的线性递归和 softmax 注意力来限制长上下文 KV 缓存内存。本文发现零初始线性状态会将任何边界词映射到共享的汇聚键和非零汇聚值。ReSink 是一种无需训练的规则，仅从零线性状态评估边界令牌，并将前缀状态传递给所有后续令牌。实验表明 ReSink 在多种策略下均优于之前的汇聚修复方法，且能保持稳定困惑度和无循环生成。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.32186)）</sub>

**集中梯度放大遗忘：持续多模态学习的方向投影**<br>12月27日消息，基于 LoRA 的多模态持续指令调优模型在顺序任务训练中容易出现灾难性遗忘。本文分析发现遗忘不仅由跨任务共享的高敏感度参数引起，还因更新在这些参数上的集中而放大。DiGPro 提出主导方向梯度投影，维护近期梯度方向的短缓冲区并衰减其平行分量。该方法无需先验任务数据，在跨模态和视觉中心持续学习基准上显著减少了遗忘并取得了有竞争力的最终结果。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.32044)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月26日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-27 06:47（北京时间）自动生成。</sub>

## 每周快讯 第 10 期 · 12.14–12.20

> 本期头条：最强AI在CT报告生成上表现不佳<br>
> 上周 AI 与开源要闻 **19** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W51.md) · [公众号排版版](weekly/2026-W51.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 61 个 PR、提交 97 次](https://osd.openatom.club/)<br>
✨ [Open-Source-Dashboard 一周合并 14 个 PR](https://github.com/hust-open-atom-club/Open-Source-Dashboard)<br>
✨ [OpenAtomClub 一周合并 13 个 PR](https://github.com/hust-open-atom-club/OpenAtomClub)<br>
✨ [pwn.hust.college 一周合并 8 个 PR](https://github.com/hust-open-atom-club/pwn.hust.college)

**国内动态**<br>
✨ [DeepSeek-V4.1-Flash-1214 模型发布](https://api-docs.deepseek.com/zh-cn/updates/)<br>
✨ [国产开源 2B 模型集成全模态交互](https://aiera.com.cn/2026/12/17/other/admin/128166/chatgpt-skydive%e6%9c%88%e8%b4%b9500%e5%88%80%e5%8f%aa%e5%a4%9f%e7%94%a82-7%e5%b0%8f%e6%97%b6%ef%bc%9f%e5%9b%bd%e4%ba%a7%e5%bc%80%e6%ba%902b%e6%8a%8a%e5%85%a8%e6%a8%a1%e6%80%81%e4%ba%a4%e4%ba%92/)

**海外动态**<br>
✨ [Anthropic 提供最高 1 亿美元验证 AI 生成的生物学猜想](https://www.solidot.org/story?sid=86206)

**开源项目**<br>
✨ [Don't Let One NPU Stall Your MoE Cluster: Inside vLLM Ascend's Async EPLB](https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb)<br>
✨ [在 RTX 3090 上以 107.9 tok/s 运行 Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp)<br>
✨ [cinetic：生成电影级launch影片](https://github.com/Leonxlnx/cinetic)<br>
✨ [bob：专为AI代理构建的3D引擎](https://github.com/Bndrwe/bob)

**学术前沿**<br>
✨ [LingSante-3.1-flash：医疗智能](https://arxiv.org/abs/2612.16318)<br>
✨ [最强AI在CT报告生成上表现不佳](https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/)<br>
✨ [AI 动摇了数十年的有效问题解决研究](https://www.fast.ai/posts/2026-12-09-problem-finding/)

**活动预告**<br>
✨ [COLING 2027 论文截稿](https://2027.coling-iccl.org/)<br>
✨ [NAACL 2027 论文截稿](https://2027.naacl.org/)<br>
✨ [ICME 2027 论文截稿](https://2027.ieeeicme.org/)<br>
✨ [ACL 2027 论文截稿](https://2027.aclweb.org/)<br>
✨ [IJCAI 2027 论文截稿](https://2027.ijcai.org/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
