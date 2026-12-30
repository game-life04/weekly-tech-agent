# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.30（周三）

> 今日 AI 与开源要闻 **13** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-30-kuaixun.md) · [公众号排版版](daily/2026/2026-12-30-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-30.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月30日 周三
今日 AI 与开源要闻 13 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 2 个 PR、提交 2 次
2. hustsync.rs 合并 2 个 PR
3. OpenAtomClub 新增 2 个 PR

【国内动态】
4. 蚂蚁开源 LLaDA3.0-Live 全双工语音模型
→ 蚂蚁开源中英双语全双工语音模型 LLaDA3.0-Live，支持边听边说。

【开源项目】
5. vLLM-Omni 发布 Cloud TPU 后端
→ vLLM-Omni 支持 Cloud TPU v7x 后端，可服务 FLUX、Qwen-Image 等模型。
6. google/langextract：从非结构化文本提取结构化信息
→ google/langextract 是一个 Python 库，使用大语言模型从非结构化文本中提取结构化信息，并带有精确来源和交互式可视化。
7. bytedance/deer-flow
→ bytedance/deer-flow 是一个开源长周期 SuperAgent 框架，通过沙箱、记忆、工具等组件处理从分钟到小时的任务。
8. infiniflow/ragflow：原生数据库 RAG 引擎
→ infiniflow/ragflow 是一个 agent-native 数据库，作为检索增强生成引擎演变为上下文基础设施。
9. andrew-babo/gflow4ai
→ andrew-babo/gflow4ai 是一个免费开源的 Windows 端工作室，支持 Claude、ChatGPT 等代理调用 Google Flow 账户生成图像和视频。

【学术前沿】
10. OmniRUA：统一实时全双工机器人操作智能体模型
→ OmniRUA通过统一连续监控、原生语音中断和有界内存，解决了多模态基础模型在实时交互中的盲听盲说问题。
11. LEND：仅需单一读者的超长上下文推测解码
→ LEND提出一种推测解码方法，利用目标模型的一组注意力头为起草层服务，从4K到1M tokens均能保持高效性能。
12. Langlands 程序证明：AI 辅助证明数学大统一理论
→ 匿名作者在 GitHub 上发布了一个涉及 1800 万行代码的 Langlands 程序证明。
13. WorldRUA：内置世界模型的零样本机器人操作智能体
→ WorldRUA 是一个零样本机器人操作智能体，通过在内置世界模型中排练程序，无需机器人数据即可操作机器人。

【活动预告】
· 1月5日 ACL 2027 论文截稿
· 1月11日 ICME 2027 论文截稿
· 1月12日 IJCAI 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-30-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 2 个 PR、提交 2 次**<br>12月29日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 3 个有人参与开发，共新增 PR 3 个、合并 2 个，提交 2 次，新增代码 4991 行、删除 202 行，3 位贡献者参与，其中 2 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**hustsync.rs 合并 2 个 PR**<br>12月29日，HUST OS Infra SIG的 hustsync.rs 仓库合并 2 个、提交 2 次、新增代码 4991 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hustsync.rs)）</sub>

**OpenAtomClub 新增 2 个 PR**<br>12月29日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 2 个，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 国内动态

**蚂蚁开源 LLaDA3.0-Live 全双工语音模型**<br>12月29日，蚂蚁开源中英双语全双工语音模型 LLaDA3.0-Live，支持边听边说。<br><sub>（来源：[智东西](https://zhidx.com/p/624896.html)）</sub>

#### 开源项目

**vLLM-Omni 发布 Cloud TPU 后端**<br>12月30日，vLLM-Omni 支持 Cloud TPU v7x 后端，可服务 FLUX、Qwen-Image 等模型。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu)）</sub>

**google/langextract：从非结构化文本提取结构化信息**<br>12月30日消息，google/langextract 是一个 Python 库，使用大语言模型从非结构化文本中提取结构化信息，并带有精确来源和交互式可视化。<br><sub>（来源：[GitHub Trending](https://github.com/google/langextract)）</sub>

**bytedance/deer-flow**<br>12月30日消息，bytedance/deer-flow 是一个开源长周期 SuperAgent 框架，通过沙箱、记忆、工具等组件处理从分钟到小时的任务。<br><sub>（来源：[GitHub Trending](https://github.com/bytedance/deer-flow)）</sub>

**infiniflow/ragflow：原生数据库 RAG 引擎**<br>12月30日消息，infiniflow/ragflow 是一个 agent-native 数据库，作为检索增强生成引擎演变为上下文基础设施。<br><sub>（来源：[GitHub Trending](https://github.com/infiniflow/ragflow)）</sub>

**andrew-babo/gflow4ai**<br>12月30日消息，andrew-babo/gflow4ai 是一个免费开源的 Windows 端工作室，支持 Claude、ChatGPT 等代理调用 Google Flow 账户生成图像和视频。<br><sub>（来源：[GitHub 新项目](https://github.com/andrew-babo/gflow4ai)）</sub>

#### 学术前沿

**OmniRUA：统一实时全双工机器人操作智能体模型**<br>12月29日，OmniRUA通过统一连续监控、原生语音中断和有界内存，解决了多模态基础模型在实时交互中的盲听盲说问题。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.45239)）</sub>

**LEND：仅需单一读者的超长上下文推测解码**<br>12月29日，LEND提出一种推测解码方法，利用目标模型的一组注意力头为起草层服务，从4K到1M tokens均能保持高效性能。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.45079)）</sub>

**Langlands 程序证明：AI 辅助证明数学大统一理论**<br>12月30日，匿名作者在 GitHub 上发布了一个涉及 1800 万行代码的 Langlands 程序证明。<br><sub>（来源：[The Decoder](https://the-decoder.com/someone-may-have-proved-part-of-the-grand-unified-theory-of-mathematics-with-ai/)）</sub>

**WorldRUA：内置世界模型的零样本机器人操作智能体**<br>12月30日消息，WorldRUA 是一个零样本机器人操作智能体，通过在内置世界模型中排练程序，无需机器人数据即可操作机器人。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.38306)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

**ICME 2027 论文截稿**<br>1月11日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间1月11日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

**IJCAI 2027 论文截稿**<br>1月12日，International Joint Conference on Artificial Intelligence（IJCAI 2027，CCF-B 类，人工智能）Separate satellite event: August 15-17,…的论文提交截止时间为北京时间1月12日 19:59，摘要截止时间为1月5日 19:59。会议将于 August 7-13, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.ijcai.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月29日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-30 08:36（北京时间）自动生成。</sub>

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
