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

> 今日 AI 与开源要闻 **12** 条，3 分钟速读。<br>
> [单独打开](daily/2027/2027-01-02-kuaixun.md) · [公众号排版版](daily/2027/2027-01-02-kuaixun.html) · [完整日报（含热度和原题）](daily/2027/2027-01-02.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】1月2日 周六
今日 AI 与开源要闻 12 条，3 分钟速读

【国内动态】
1. Strands Evals 治理框架优化：提升成功率并减少 token 使用
→ 亚马逊云科技发布治理框架优化功能，可在约束条件下自动调整参数，提升智能体性能。

【海外动态】
2. Grok 5
→ Grok 5 是一款面向编码和知识工作的前沿模型，在 SpaceX 和 Tesla 工程基准测试中表现优异。
3. 黑客可能已访问你的私人录音和对话
→ Plaud AI 语音记录器发生数据泄露，黑客可能获取了用户的录音、转录和 AI 摘要。

【开源项目】
4. QwenLM/qwen-code 发布 v0.36.0 版本
→ QwenLM/qwen-code 发布 v0.36.0 版本，优化了会话管理和 Web Shell 的运行时动作。
5. DSPy：编程语言模型框架
→ DSPy是一个用于编程而非提示语言模型的框架，旨在优化大语言模型的调用方式。
6. Bleed：浏览器设计工具
→ Bleed是一个浏览器中的设计工具，支持布局、照片编辑、实时着色器和代码，无需账号。
7. Cherry Studio：开源AI工作区
→ Cherry Studio是一个开源的AI工作区，支持多模型聊天和工作流自动化，可构建AI智能体。
8. Awesome Free AI APIs收录库
→ Awesome Free AI APIs收录了3992+个经过验证的免费AI API，涵盖图像视频生成、解析和开发工具等。

【学术前沿】
9. FD-ToolBench：全双工语音智能体基准测试
→ FD-ToolBench基准包含1,420个实时对话场景，联合评估任务正确性与交互时机，揭示不同架构智能体的能力差距。
10. DLeap：通过条件上下文检索扩展并行推测解码
→ DLeap通过将块并行草稿重述为候选召回与并行条件上下文检索，在保持强因果依赖的同时实现单次并行速度。
11. webProgramBench基准测试
→ 论文提出首个基于执行的基准webProgramBench，评估编码智能体通过黑盒交互重构实时应用的能力。
12. Reelvolve：递归自进化的代码视频智能体
→ Reelvolve框架通过递归自进化机制让智能体在程序演化空间中调整控制粒度，提升场景构建与视频条件化能力。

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

**Strands Evals 治理框架优化：提升成功率并减少 token 使用**<br>1月1日，亚马逊云科技发布治理框架优化功能，可在约束条件下自动调整参数，提升智能体性能。<br><sub>（来源：[InfoQ 中文](https://www.infoq.cn/article/XUJczZGryHpMICzoBc2d?utm_source=rss&utm_medium=article)）</sub>

#### 海外动态

**Grok 5**<br>1月1日，Grok 5 是一款面向编码和知识工作的前沿模型，在 SpaceX 和 Tesla 工程基准测试中表现优异。<br><sub>（来源：[Hacker News](https://spacexsi.com/news/grok-5)）</sub>

**黑客可能已访问你的私人录音和对话**<br>1月2日，Plaud AI 语音记录器发生数据泄露，黑客可能获取了用户的录音、转录和 AI 摘要。<br><sub>（来源：[The Verge](https://www.theverge.com/tech/1064085/plaud-data-breach-december-2026-ai-recorder)）</sub>

#### 开源项目

**QwenLM/qwen-code 发布 v0.36.0 版本**<br>1月1日，QwenLM/qwen-code 发布 v0.36.0 版本，优化了会话管理和 Web Shell 的运行时动作。<br><sub>（来源：[GitHub 版本发布](https://github.com/QwenLM/qwen-code/releases/tag/v0.36.0)）</sub>

**DSPy：编程语言模型框架**<br>1月2日消息，DSPy是一个用于编程而非提示语言模型的框架，旨在优化大语言模型的调用方式。<br><sub>（来源：[GitHub Trending](https://github.com/stanfordnlp/dspy)）</sub>

**Bleed：浏览器设计工具**<br>1月2日消息，Bleed是一个浏览器中的设计工具，支持布局、照片编辑、实时着色器和代码，无需账号。<br><sub>（来源：[GitHub 新项目](https://github.com/anomalyco/bleed)）</sub>

**Cherry Studio：开源AI工作区**<br>1月2日消息，Cherry Studio是一个开源的AI工作区，支持多模型聊天和工作流自动化，可构建AI智能体。<br><sub>（来源：[GitHub Trending](https://github.com/CherryHQ/cherry-studio)）</sub>

**Awesome Free AI APIs收录库**<br>1月2日消息，Awesome Free AI APIs收录了3992+个经过验证的免费AI API，涵盖图像视频生成、解析和开发工具等。<br><sub>（来源：[GitHub 新项目](https://github.com/7shdcd77cb-ship-it/awesome-free-ai-apis)）</sub>

#### 学术前沿

**FD-ToolBench：全双工语音智能体基准测试**<br>12月31日，FD-ToolBench基准包含1,420个实时对话场景，联合评估任务正确性与交互时机，揭示不同架构智能体的能力差距。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.50110)）</sub>

**DLeap：通过条件上下文检索扩展并行推测解码**<br>12月31日，DLeap通过将块并行草稿重述为候选召回与并行条件上下文检索，在保持强因果依赖的同时实现单次并行速度。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.49871)）</sub>

**webProgramBench基准测试**<br>1月2日消息，论文提出首个基于执行的基准webProgramBench，评估编码智能体通过黑盒交互重构实时应用的能力。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.44359)）</sub>

**Reelvolve：递归自进化的代码视频智能体**<br>1月2日消息，Reelvolve框架通过递归自进化机制让智能体在程序演化空间中调整控制粒度，提升场景构建与视频条件化能力。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.45391)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

**ICME 2027 论文截稿**<br>1月11日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间1月11日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

**IJCAI 2027 论文截稿**<br>1月12日，International Joint Conference on Artificial Intelligence（IJCAI 2027，CCF-B 类，人工智能）Separate satellite event: August 15-17,…的论文提交截止时间为北京时间1月12日 19:59，摘要截止时间为1月5日 19:59。会议将于 August 7-13, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.ijcai.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2027-01-02 15:44（北京时间）自动生成。</sub>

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
