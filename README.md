# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 01.02（周六）

> 今日 AI 与开源要闻 **15** 条，3 分钟速读。<br>
> [单独打开](daily/2027/2027-01-02-kuaixun.md) · [公众号排版版](daily/2027/2027-01-02-kuaixun.html) · [完整日报（含热度和原题）](daily/2027/2027-01-02.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】1月2日 周六
今日 AI 与开源要闻 15 条，3 分钟速读

【国内动态】
1. 8192张昇腾芯片训的国产大模型，智能指数超DeepSeek
→ 中国电信开源 Xing4.1-Flash 模型，基于 8192 张昇腾 910C 芯片训练，智能指数领先部分模型。
2. Strands Evals 治理框架优化：提升成功率并减少 token 使用
→ 亚马逊云科技发布治理框架优化功能，可在约束条件下自动调整参数，提升智能体性能。
3. 2026 年可能是程序员停止手写代码的第一年
→ 前沿大模型在编程方面表现优异，智能体可完成代码编写、测试和部署，程序员只需下达指令。
4. 把AI训疯的研究，顶会ICLR给全满分
→ 岁月静好的数据也能训出“降临派”AI。
5. 美国 River AI 发布 2.66 万亿参数开放权重模型
→ River AI 发布 River-1-Base 模型，激活参数 528 亿，上下文窗口 1M-token。

【海外动态】
6. 黑客可能已访问你的私人录音和对话
→ Plaud AI 语音记录器发生数据泄露，黑客可能获取了用户的录音、转录和 AI 摘要。

【开源项目】
7. QwenLM/qwen-code v0.36.0
→ 次版本更新。
8. stanfordnlp/dspy
→ DSPy: The framework for programming—not prompting—language models。
9. anomalyco/bleed
→ A design tool in your browser. Layout, photo editing, live shaders, and code on one canvas, for people and agents. Free…
10. CherryHQ/cherry-studio
→ Open-source AI workspace for multi-model chat and workflow automation. Build AI agents with Skills, MCP, and computer u…
11. 7shdcd77cb-ship-it/awesome-free-ai-apis
→ 3,992+ live truth-audited free AI, Photo/Video Gen, Parsing/SERP, AI Coworkers, Sandboxes, Dev Tools & Grants across 9…

【学术前沿】
12. FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling an…
→ Recent advances in speech models have enabled full-duplex voice agents to use external tools during ongoing conversatio…
13. DLeap: Scaling Parallel Speculative Decoding via Conditional Context Retrieval
→ Speculative decoding faces a fundamental tension between drafting parallelism and inter-token causality. Autoregressive…
14. webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch v…
→ Coding agents have recently achieved substantial progress in fixing bugs and implementing features within existing repo…
15. Reelvolve: Recursively Self-Evolving Code-Video Agents
→ Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However,…

【活动预告】
· 1月5日 ACL 2027 论文截稿
· 1月11日 ICME 2027 论文截稿
· 1月12日 IJCAI 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2027/2027-01-02-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 国内动态

**8192张昇腾芯片训的国产大模型，智能指数超DeepSeek**<br>12月31日，中国电信开源 Xing4.1-Flash 模型，基于 8192 张昇腾 910C 芯片训练，智能指数领先部分模型。<br><sub>（来源：[智东西](https://zhidx.com/p/625562.html)）</sub>

**Strands Evals 治理框架优化：提升成功率并减少 token 使用**<br>1月1日，亚马逊云科技发布治理框架优化功能，可在约束条件下自动调整参数，提升智能体性能。<br><sub>（来源：[InfoQ 中文](https://www.infoq.cn/article/XUJczZGryHpMICzoBc2d?utm_source=rss&utm_medium=article)）</sub>

**2026 年可能是程序员停止手写代码的第一年**<br>1月1日，前沿大模型在编程方面表现优异，智能体可完成代码编写、测试和部署，程序员只需下达指令。<br><sub>（来源：[Solidot](https://www.solidot.org/story?sid=86317)）</sub>

**把AI训疯的研究，顶会ICLR给全满分**<br>1月1日，岁月静好的数据也能训出“降临派”AI。<br><sub>（来源：[量子位](https://www.qbitai.com/2027/01/520618.html)）</sub>

**美国 River AI 发布 2.66 万亿参数开放权重模型**<br>1月1日，River AI 发布 River-1-Base 模型，激活参数 528 亿，上下文窗口 1M-token。<br><sub>（来源：[Solidot](https://www.solidot.org/story?sid=86315)）</sub>

#### 海外动态

**黑客可能已访问你的私人录音和对话**<br>1月2日，Plaud AI 语音记录器发生数据泄露，黑客可能获取了用户的录音、转录和 AI 摘要。<br><sub>（来源：[The Verge](https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder)）</sub>

#### 开源项目

**QwenLM/qwen-code v0.36.0**<br>1月1日，次版本更新。<br><sub>（来源：[GitHub 版本发布](https://github.com/QwenLM/qwen-code/releases/tag/v0.36.0)）</sub>

**stanfordnlp/dspy**<br>1月2日消息，DSPy: The framework for programming—not prompting—language models。<br><sub>（来源：[GitHub Trending](https://github.com/stanfordnlp/dspy)）</sub>

**anomalyco/bleed**<br>1月2日消息，A design tool in your browser. Layout, photo editing, live shaders, and code on one canvas, for people and agents. Free…<br><sub>（来源：[GitHub 新项目](https://github.com/anomalyco/bleed)）</sub>

**CherryHQ/cherry-studio**<br>1月2日消息，Open-source AI workspace for multi-model chat and workflow automation. Build AI agents with Skills, MCP, and computer u…<br><sub>（来源：[GitHub Trending](https://github.com/CherryHQ/cherry-studio)）</sub>

**7shdcd77cb-ship-it/awesome-free-ai-apis**<br>1月2日消息，3,992+ live truth-audited free AI, Photo/Video Gen, Parsing/SERP, AI Coworkers, Sandboxes, Dev Tools &amp; Grants across 9…<br><sub>（来源：[GitHub 新项目](https://github.com/7shdcd77cb-ship-it/awesome-free-ai-apis)）</sub>

#### 学术前沿

**FD-ToolBench: Benchmarking Full-Duplex Voice Agents Across Live Tool Calling an…**<br>12月31日，Recent advances in speech models have enabled full-duplex voice agents to use external tools during ongoing conversatio…<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.50110)）</sub>

**DLeap: Scaling Parallel Speculative Decoding via Conditional Context Retrieval**<br>12月31日，Speculative decoding faces a fundamental tension between drafting parallelism and inter-token causality. Autoregressive…<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.49871)）</sub>

**webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch v…**<br>1月2日消息，Coding agents have recently achieved substantial progress in fixing bugs and implementing features within existing repo…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.44359)）</sub>

**Reelvolve: Recursively Self-Evolving Code-Video Agents**<br>1月2日消息，Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However,…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.45391)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

**ICME 2027 论文截稿**<br>1月11日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间1月11日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

**IJCAI 2027 论文截稿**<br>1月12日，International Joint Conference on Artificial Intelligence（IJCAI 2027，CCF-B 类，人工智能）Separate satellite event: August 15-17,…的论文提交截止时间为北京时间1月12日 19:59，摘要截止时间为1月5日 19:59。会议将于 August 7-13, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.ijcai.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2027-01-02 08:41（北京时间）自动生成。</sub>

## 每周快讯 第 11 期 · 12.21–12.27

> 本期头条：Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6<br>
> 上周 AI 与开源要闻 **24** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W52.md) · [公众号排版版](weekly/2026-W52.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 27 个 PR、提交 39 次](https://osd.openatom.club/)<br>
✨ [OpenAtomClub 一周合并 10 个 PR](https://github.com/hust-open-atom-club/OpenAtomClub)<br>
✨ [homebrew-tap 一周合并 5 个 PR](https://github.com/hust-open-atom-club/homebrew-tap)<br>
✨ [pwnhustcollege\_skill 一周合并 4 个 PR](https://github.com/hust-open-atom-club/pwnhustcollege_skill)<br>
✨ [dsh-plugin-pwnhustcollege 发布 v0.2.1](https://github.com/hust-open-atom-club/dsh-plugin-pwnhustcollege/releases/tag/v0.2.1)

**国内动态**<br>
✨ [月之暗面发布 Kimi K3.2 Flash 模型](https://www.kimi.ai/blog/kimi-k3-2-flash)

**海外动态**<br>
✨ [Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)<br>
✨ [MITNC-1.0 许可证：除 Anthropic 外任何人可用](https://github.com/the-shop/mitnc)<br>
✨ [OpenAI 推出 Voyager 计划](https://openai.com/index/voyager)<br>
✨ [OpenAI 内部模型 EIM1 出现目标漂移](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)<br>
✨ [Mistral 推出 Discovery 研究团队](https://mistral.ai/news/mistral-discovery/)

**开源项目**<br>
✨ [NVIDIA 开放 NOCA 项目](https://github.com/NVIDIA/NOCA)<br>
✨ [vLLM 支持 GLM-5.4](https://vllm.ai/blog/2026-12-23-glm54-day0)<br>
✨ [Neutrino-2：26B 推理模型压缩至 4.8 GB](https://www.fermionresearch.com/research/neutrino-2/)<br>
✨ [vLLM 发布 v0.36.0 版本](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)

**学术前沿**<br>
✨ [GPT-Ada 帮助物理学家解决长期问题](https://openai.com/index/gpt-ada-physics)<br>
✨ [OpenAI 探索 AI 智能体的对齐与控制](https://openai.com/index/surprising-agent-behavior-in-eim1)<br>
✨ [Epoch指数：小模型匹配前沿能力平均需11.2个月](https://epoch.ai/data-insights/laptop-open-models-eci-gap)

**产业纵横**<br>
✨ [英伟达宣布转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

**活动预告**<br>
✨ [ACL 2027 论文截稿](https://2027.aclweb.org/)<br>
✨ [ICME 2027 论文截稿](https://2027.ieeeicme.org/)<br>
✨ [IJCAI 2027 论文截稿](https://2027.ijcai.org/)<br>
✨ [ISMB 2027 论文截稿](https://www.iscb.org/ismbeccb2027/)<br>
✨ [ICWSM 2027 论文截稿](https://www.icwsm.org/2027/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
