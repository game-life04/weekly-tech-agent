# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.05（周六）

> 今日 AI 与开源要闻 **15** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-05-kuaixun.md) · [公众号排版版](daily/2026/2026-12-05-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-05.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月5日 周六
今日 AI 与开源要闻 15 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 17 个 PR、提交 21 次
2. OpenAtomClub 合并 5 个 PR
3. linux-insides-zh 合并 4 个 PR

【国内动态】
4. Ash：专为边缘设计的物理 AI 模型
→ Multiverse Computing 发布 Ash，一种紧凑的视觉-语言-动作模型，适合在边缘设备运行。
5. Qwen 4：端侧前沿智能
→ 阿里巴巴 Qwen 团队发布 Qwen4-35B-A3B，支持文本、图像和视频输入，上下文窗口达 1M。

【海外动态】
6. Sierra 用 Codex 在 2 天内完成 3 个月的工作
→ Sierra 使用 Codex 构建内部 AI 平台，帮助员工查找答案、准备会议和编写代码。

【开源项目】
7. Qwen4-35B-A3B 发布 57B 参数模型
→ Qwen4-35B-A3B 是一个包含 57B 参数的图像-文本到文本模型，支持 Hugging Face Transformers 等多种框架。
8. vLLM 原生支持 Qwen4-35B-A3B
→ vLLM 原生支持 Qwen4-35B-A3B，支持混合 Gated DeltaNet 和稀疏注意力，单请求吞吐量达 514 tokens/s。
9. huggingface/transformers v5.26.0
→ Hugging Face Transformers v5.26.0 添加 Qwen4 模型支持，包括文本生成和图像视频输入处理。
10. SGLang 发布 1.0.0 版本
→ SGLang 1.0.0 清理了不支持的设置，移除了已弃用的选项，并改进了请求处理。
11. dictator-win：Windows AI 打字代理
→ dictator-win 是 Windows 上的 AI 代理，可在任何应用中根据语音输入进行打字。

【学术前沿】
12. Seoul World Model 2：城市模拟
→ Seoul World Model 2 通过智能体工作流从地形和建筑记录中推导场景约束并规划相机路径，实现了从地面到空中的城市模拟。
13. Anthropic 用损失曲线衡量前沿模型能力
→ Anthropic 分享了预训练损失曲线，探讨用损失来衡量前沿 AI 的优缺点。
14. Agentic Geometric Perception：智能体几何感知
→ Agentic Geometric Perception 提出一种智能体在测试时搜索推理过程的框架，利用现有方法作为工具动态编写程序。
15. Google 提出无需标注推理过程的承诺调优
→ Google 提出一种后训练损失函数，让模型无需标注推理过程也能学习复杂推理。

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-05-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 17 个 PR、提交 21 次**<br>12月4日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 10 个有人参与开发，共新增 PR 17 个、合并 17 个，提交 21 次，新增代码 4349 行、删除 1008 行，11 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 5 个 PR**<br>12月4日，数字基础设施维护 SIG的 OpenAtomClub 仓库新增 PR 3 个、合并 5 个、提交 9 次、新增代码 253 行，3 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

**linux-insides-zh 合并 4 个 PR**<br>12月4日，Linux内核SIG的 linux-insides-zh 仓库新增 PR 1 个、合并 4 个、提交 3 次、新增代码 58 行，3 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/linux-insides-zh)）</sub>

#### 国内动态

**Ash：专为边缘设计的物理 AI 模型**<br>12月4日，Multiverse Computing 发布 Ash，一种紧凑的视觉-语言-动作模型，适合在边缘设备运行。<br><sub>（来源：[Hugging Face 博客](https://huggingface.co/blog/MultiverseComputingCAI/ash-a-compact-robot-model)）</sub>

**Qwen 4：端侧前沿智能**<br>12月4日，阿里巴巴 Qwen 团队发布 Qwen4-35B-A3B，支持文本、图像和视频输入，上下文窗口达 1M。<br><sub>（来源：[Hugging Face 博客](https://huggingface.co/blog/qwen4)）</sub>

#### 海外动态

**Sierra 用 Codex 在 2 天内完成 3 个月的工作**<br>12月4日，Sierra 使用 Codex 构建内部 AI 平台，帮助员工查找答案、准备会议和编写代码。<br><sub>（来源：[OpenAI](https://openai.com/business/customer-stories/sierra-internal-ai-codex)）</sub>

#### 开源项目

**Qwen4-35B-A3B 发布 57B 参数模型**<br>12月4日，Qwen4-35B-A3B 是一个包含 57B 参数的图像-文本到文本模型，支持 Hugging Face Transformers 等多种框架。<br><sub>（来源：[Hacker News](https://huggingface.co/Qwen/Qwen4-35B-A3B)）</sub>

**vLLM 原生支持 Qwen4-35B-A3B**<br>12月4日，vLLM 原生支持 Qwen4-35B-A3B，支持混合 Gated DeltaNet 和稀疏注意力，单请求吞吐量达 514 tokens/s。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)）</sub>

**huggingface/transformers v5.26.0**<br>12月4日，Hugging Face Transformers v5.26.0 添加 Qwen4 模型支持，包括文本生成和图像视频输入处理。<br><sub>（来源：[GitHub 版本发布](https://github.com/huggingface/transformers/releases/tag/v5.26.0)）</sub>

**SGLang 发布 1.0.0 版本**<br>12月5日，SGLang 1.0.0 清理了不支持的设置，移除了已弃用的选项，并改进了请求处理。<br><sub>（来源：[GitHub 版本发布](https://github.com/sgl-project/sglang/releases/tag/v1.0.0)）</sub>

**dictator-win：Windows AI 打字代理**<br>12月5日消息，dictator-win 是 Windows 上的 AI 代理，可在任何应用中根据语音输入进行打字。<br><sub>（来源：[GitHub 新项目](https://github.com/sarvarbekabdupattoyev/dictator-win)）</sub>

#### 学术前沿

**Seoul World Model 2：城市模拟**<br>12月3日，Seoul World Model 2 通过智能体工作流从地形和建筑记录中推导场景约束并规划相机路径，实现了从地面到空中的城市模拟。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.05086)）</sub>

**Anthropic 用损失曲线衡量前沿模型能力**<br>12月4日，Anthropic 分享了预训练损失曲线，探讨用损失来衡量前沿 AI 的优缺点。<br><sub>（来源：[Anthropic 研究](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)）</sub>

**Agentic Geometric Perception：智能体几何感知**<br>12月4日，Agentic Geometric Perception 提出一种智能体在测试时搜索推理过程的框架，利用现有方法作为工具动态编写程序。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.06322)）</sub>

**Google 提出无需标注推理过程的承诺调优**<br>12月5日，Google 提出一种后训练损失函数，让模型无需标注推理过程也能学习复杂推理。<br><sub>（来源：[Google Research](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月4日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-05 11:09（北京时间）自动生成。</sub>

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
