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

> 今日 AI 与开源要闻 **13** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-04-kuaixun.md) · [公众号排版版](daily/2026/2026-12-04-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-04.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月4日 周五
今日 AI 与开源要闻 13 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 13 个 PR、提交 10 次
2. oh-dsh 合并 7 个 PR
3. OpenSift 合并 3 个 PR

【海外动态】
4. Google 发布 MedGemma 2 医疗模型
→ Google Research 发布 MedGemma 2，基于 Gemma 4 构建并具备医疗工具调用能力。

【开源项目】
5. vLLM 发布 Semantic Router v0.5
→ vLLM 发布语义路由器 v0.5，支持单模型决策、无 Envoy 服务和可读路由证据。
6. Ai2 发布 Molmo 3 视觉模型
→ Ai2 发布 Molmo 3，在保留通用图像视频理解能力的同时，增强场景几何理解和 3D 定位能力。
7. 亚马逊发布 Amazon Ergo 模型
→ 亚马逊发布首个开放权重模型 Amazon Ergo，拥有 1.1 万亿参数，专为长时程任务设计。
8. PaddleOCR 发布 v3.8.0 版本
→ PaddleOCR 新增 PaddleOCR-VL-1.8 文档解析管道，在 OmniDocBench 等评测中排名第一。
9. forma：为 AI 代理构建的无头 Blender
→ forma 是一个 1.2 MB 纯 Rust 重写的无头 Blender，包含 3D B-rep 建模引擎、CLI 和 MCP 服务器。

【学术前沿】
10. OpenAI 介绍对齐评估方法
→ OpenAI 介绍通过静态评估、训练监控和对抗性审计来衡量模型对齐的方法。
11. Anthropic Claude 攻克数学悬案
→ Anthropic 的 Claude 研究模型构造出首个没有非平凡闭不变子空间的有界线性算子。
12. EnvOpt：智能体后训练的闭环环境优化
→ EnvOpt 通过可追踪的训练目标组织环境演化，结合可追踪行为图、迭代环境构建和目标条件上下文细化，将环境生成转化为闭环数据改进过程。
13. 从自然语言到验证数值：教小模型写地下水流求解器
→ 研究显示小模型可以通过在经过验证的数据上训练，学会从自然语言描述中编写正确的地下水流求解器。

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

**Google 发布 MedGemma 2 医疗模型**<br>12月4日，Google Research 发布 MedGemma 2，基于 Gemma 4 构建并具备医疗工具调用能力。<br><sub>（来源：[Google Research](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)）</sub>

#### 开源项目

**vLLM 发布 Semantic Router v0.5**<br>12月2日，vLLM 发布语义路由器 v0.5，支持单模型决策、无 Envoy 服务和可读路由证据。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release)）</sub>

**Ai2 发布 Molmo 3 视觉模型**<br>12月3日，Ai2 发布 Molmo 3，在保留通用图像视频理解能力的同时，增强场景几何理解和 3D 定位能力。<br><sub>（来源：[Hugging Face 博客](https://huggingface.co/blog/allenai/molmo3)）</sub>

**亚马逊发布 Amazon Ergo 模型**<br>12月3日，亚马逊发布首个开放权重模型 Amazon Ergo，拥有 1.1 万亿参数，专为长时程任务设计。<br><sub>（来源：[开源中国](https://www.oschina.net/news/504039/amazon-ergo)）</sub>

**PaddleOCR 发布 v3.8.0 版本**<br>12月3日，PaddleOCR 新增 PaddleOCR-VL-1.8 文档解析管道，在 OmniDocBench 等评测中排名第一。<br><sub>（来源：[GitHub 版本发布](https://github.com/PaddlePaddle/PaddleOCR/releases/tag/v3.8.0)）</sub>

**forma：为 AI 代理构建的无头 Blender**<br>12月4日消息，forma 是一个 1.2 MB 纯 Rust 重写的无头 Blender，包含 3D B-rep 建模引擎、CLI 和 MCP 服务器。<br><sub>（来源：[GitHub 新项目](https://github.com/wrong-nebula/forma)）</sub>

#### 学术前沿

**OpenAI 介绍对齐评估方法**<br>12月3日，OpenAI 介绍通过静态评估、训练监控和对抗性审计来衡量模型对齐的方法。<br><sub>（来源：[OpenAI](https://openai.com/index/how-we-measure-alignment)）</sub>

**Anthropic Claude 攻克数学悬案**<br>12月3日，Anthropic 的 Claude 研究模型构造出首个没有非平凡闭不变子空间的有界线性算子。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/514860.html)）</sub>

**EnvOpt：智能体后训练的闭环环境优化**<br>12月4日消息，EnvOpt 通过可追踪的训练目标组织环境演化，结合可追踪行为图、迭代环境构建和目标条件上下文细化，将环境生成转化为闭环数据改进过程。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2611.41901)）</sub>

**从自然语言到验证数值：教小模型写地下水流求解器**<br>12月4日消息，研究显示小模型可以通过在经过验证的数据上训练，学会从自然语言描述中编写正确的地下水流求解器。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.01303)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月3日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-04 05:13（北京时间）自动生成。</sub>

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
