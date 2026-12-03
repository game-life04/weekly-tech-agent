# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.04（周五）

> 今日 AI 与开源要闻 **18** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-04-kuaixun.md) · [公众号排版版](daily/2026/2026-12-04-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-04.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月4日 周五
今日 AI 与开源要闻 18 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 13 个 PR、提交 10 次
2. oh-dsh 合并 7 个 PR
3. OpenSift 合并 3 个 PR

【海外动态】
4. WireGuard 项目关注 AI 对密码学的影响
→ WireGuard 项目关注 AI 在数学上的进展可能影响密码学安全，并正在探索前进路径。
5. Anthropic 和 OpenAI 应公开内部模型
→ Dario Amodei 建议立法限制 AI 自我改进的速度，并呼吁两家公司公开内部模型。
6. 我们如何衡量对齐
→ OpenAI 介绍通过静态评估、训练监控和对抗性审计来衡量模型对齐的方法。
7. 剖析 AI 杀戮链
→ 文章分析了军队如何将生死决策外包给有缺陷的技术，并构建了 AI 目标攻击链模型。
8. 开源模型与闭源模型差距有多大？
→ 文章对比了 2024 年至 2026 年开源模型与闭源前沿模型的差距，并使用了 Artificial Analysis 指数进行评估。
9. MedGemma 2：面向健康 AI 开发者的最强开源模型
→ Google Research 发布 MedGemma 2，基于 Gemma 4 构建并具备医疗工具调用能力。

【开源项目】
10. vLLM Semantic Router v0.5 Ariadne: Routing the World's Intelligence
→ vLLM 发布语义路由器 v0.5，支持单模型决策、无 Envoy 服务和可读路由证据。
11. 亚马逊发布开放权重模型“Amazon Ergo”：专为长时程任务设计、拥有 1.1 万亿参数
→ 亚马逊发布首个开放权重模型 Amazon Ergo，专为长时程任务和企业智能体设计。
12. PaddlePaddle/PaddleOCR v3.8.0
→ PaddleOCR 新增 PaddleOCR-VL-1.8 文档解析管道，在 OmniDocBench 等评测中排名第一。
13. wrong-nebula/forma
→ 这是一个为 AI 代理构建的 1.2 MB 纯 Rust 重写的无头 Blender，包含 3D B-rep 建模引擎、CLI 和 MCP 服务器。
14. xikhar/papercraft
→ 这是一个代理技能，能够以手工纸艺风格构建游戏、交互场景、网页和动画。

【学术前沿】
15. EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training
→ Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into…
16. Verified Numerics from Natural Language: Teaching a Small Language Model to Wri…
→ Large language models (LLMs) can write simulation code, yet a solver that runs may still converge at the wrong rate or…
17. Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation
→ Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can…
18. Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrie…
→ Retrieval-Augmented Generation (RAG) augments large language models with external knowledge, which in turn exposes thei…

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-04-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 13 个 PR、提交 10 次**<br>12月3日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 11 个有人参与开发，共新增 PR 2 个、合并 13 个，提交 10 次，新增代码 1037 行、删除 281 行，37 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**oh-dsh 合并 7 个 PR**<br>12月3日，Agent SIG的 oh-dsh 仓库合并 7 个，28 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/oh-dsh)）</sub>

**OpenSift 合并 3 个 PR**<br>12月3日，数字基础设施维护 SIG的 OpenSift 仓库合并 3 个，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenSift)）</sub>

#### 海外动态

**WireGuard 项目关注 AI 对密码学的影响**<br>12月3日，WireGuard 项目关注 AI 在数学上的进展可能影响密码学安全，并正在探索前进路径。<br><sub>（来源：[Hacker News](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)）</sub>

**Anthropic 和 OpenAI 应公开内部模型**<br>12月3日，Dario Amodei 建议立法限制 AI 自我改进的速度，并呼吁两家公司公开内部模型。<br><sub>（来源：[Hacker News](https://www.dwarkesh.com/p/no-internal-external-gap)）</sub>

**我们如何衡量对齐**<br>12月3日，OpenAI 介绍通过静态评估、训练监控和对抗性审计来衡量模型对齐的方法。<br><sub>（来源：[OpenAI](https://openai.com/index/how-we-measure-alignment)）</sub>

**剖析 AI 杀戮链**<br>12月3日，文章分析了军队如何将生死决策外包给有缺陷的技术，并构建了 AI 目标攻击链模型。<br><sub>（来源：[Hacker News](https://ai-killchain.airwars.org)）</sub>

**开源模型与闭源模型差距有多大？**<br>12月4日，文章对比了 2024 年至 2026 年开源模型与闭源前沿模型的差距，并使用了 Artificial Analysis 指数进行评估。<br><sub>（来源：[Hacker News](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)）</sub>

**MedGemma 2：面向健康 AI 开发者的最强开源模型**<br>12月4日，Google Research 发布 MedGemma 2，基于 Gemma 4 构建并具备医疗工具调用能力。<br><sub>（来源：[Google Research](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)）</sub>

#### 开源项目

**vLLM Semantic Router v0.5 Ariadne: Routing the World's Intelligence**<br>12月2日，vLLM 发布语义路由器 v0.5，支持单模型决策、无 Envoy 服务和可读路由证据。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release)）</sub>

**亚马逊发布开放权重模型“Amazon Ergo”：专为长时程任务设计、拥有 1.1 万亿参数**<br>12月3日，亚马逊发布首个开放权重模型 Amazon Ergo，专为长时程任务和企业智能体设计。<br><sub>（来源：[开源中国](https://www.oschina.net/news/504039/amazon-ergo)）</sub>

**PaddlePaddle/PaddleOCR v3.8.0**<br>12月3日，PaddleOCR 新增 PaddleOCR-VL-1.8 文档解析管道，在 OmniDocBench 等评测中排名第一。<br><sub>（来源：[GitHub 版本发布](https://github.com/PaddlePaddle/PaddleOCR/releases/tag/v3.8.0)）</sub>

**wrong-nebula/forma**<br>12月4日消息，这是一个为 AI 代理构建的 1.2 MB 纯 Rust 重写的无头 Blender，包含 3D B-rep 建模引擎、CLI 和 MCP 服务器。<br><sub>（来源：[GitHub 新项目](https://github.com/wrong-nebula/forma)）</sub>

**xikhar/papercraft**<br>12月4日消息，这是一个代理技能，能够以手工纸艺风格构建游戏、交互场景、网页和动画。<br><sub>（来源：[GitHub 新项目](https://github.com/xikhar/papercraft)）</sub>

#### 学术前沿

**EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training**<br>12月4日消息，Data-centric recursive self-improvement (RSI) seeks to improve a model by repeatedly turning its evolving behavior into…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2611.41901)）</sub>

**Verified Numerics from Natural Language: Teaching a Small Language Model to Wri…**<br>12月4日消息，Large language models (LLMs) can write simulation code, yet a solver that runs may still converge at the wrong rate or…<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.01303)）</sub>

**Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation**<br>12月4日消息，Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.02084)）</sub>

**Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrie…**<br>12月4日消息，Retrieval-Augmented Generation (RAG) augments large language models with external knowledge, which in turn exposes thei…<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2611.41116)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月3日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-04 04:10（北京时间）自动生成。</sub>

## 每周快讯 第 7 期 · 11.23–11.29

> 本期头条：OpenAI GPT-6展现内在蛋白质设计能力<br>
> 上周 AI 与开源要闻 **24** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W48.md) · [公众号排版版](weekly/2026-W48.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 30 个 PR、提交 43 次](https://osd.openatom.club/)<br>
✨ [homebrew-tap 一周合并 15 个 PR](https://github.com/hust-open-atom-club/homebrew-tap)<br>
✨ [TranslateProject 一周合并 6 个 PR](https://github.com/hust-open-atom-club/TranslateProject)<br>
✨ [AtomGit-Mobile4Android 一周合并 3 个 PR](https://github.com/hust-open-atom-club/AtomGit-Mobile4Android)<br>
✨ [atomgit-cli 发布 v0.7.5](https://github.com/hust-open-atom-club/atomgit-cli/releases/tag/v0.7.5)

**国内动态**<br>
✨ [智谱AI发布GLM-5.4首个循环Transformer](https://z.ai/blog/glm-5.4)<br>
✨ [蚂蚁开源Ling-3.2-air模型](https://www.ithome.com/1/031/426.htm)<br>
✨ [蚂蚁开源LingBot-Map跨任务空间记忆基模](https://www.qbitai.com/2026/11/513227.html)<br>
✨ [豆包工作接入剪映官方插件](https://zhidx.com/p/615139.html)<br>
✨ [月之暗面向科学家提供最高2万美元Kimi API额度](https://www.solidot.org/story?sid=86015)

**海外动态**<br>
✨ [Shirudo开源运行时帮助保护Linux系统](https://openai.com/index/introducing-shirudo)

**开源项目**<br>
✨ [MoRI UMBP在NVMe上运行智能体KV缓存](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)<br>
✨ [llama.cpp发布1.1.0版本](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.0)<br>
✨ [llama-cpp-rdna-boosts 优化 AMD 显卡推理](https://devnull.land/amd-specific-llama-cpp)<br>
✨ [llm.asm 实现 Qwen3-0.6B 推理](https://github.com/alesha-pro/llm.asm)

**学术前沿**<br>
✨ [OpenAI提出衡量AI进展的新指标Perplexity](https://openai.com/index/perplexity-and-intelligence)<br>
✨ [OpenAI GPT-6展现内在蛋白质设计能力](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities)<br>
✨ [Google 发布 Cogentic 研究论文](https://github.com/google-research/google-research/tree/master/cogentic_research_papers)

**产业纵横**<br>
✨ [MiniMax内部模型MIM破译密码学悬案](https://www.leiphone.com/category/yanxishe/T2xmmiMAC6WbuuCM.html)

**活动预告**<br>
✨ [EuroVis 2027 论文截稿](https://eurovis27.github.io/web/)<br>
✨ [AAMAS 2027 论文截稿](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)<br>
✨ [ICAPS 2027 论文截稿](https://icaps27.icaps-conference.org/)<br>
✨ [COLING 2027 论文截稿](https://2027.coling-iccl.org/)<br>
✨ [NAACL 2027 论文截稿](https://2027.naacl.org/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
