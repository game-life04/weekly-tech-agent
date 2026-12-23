# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.24（周四）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-24-kuaixun.md) · [公众号排版版](daily/2026/2026-12-24-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-24.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月24日 周四
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 3 个 PR、提交 5 次
2. homebrew-tap 合并 2 个 PR
3. OpenAtomClub 合并 1 个 PR

【国内动态】
4. 月之暗面 Kimi K3.2 Flash 模型发布
→ Kimi K3.2 Flash 模型提供 1M token 上下文窗口，支持流式输出、视觉输入和工具调用。

【海外动态】
5. Claude 5.6：不再保证 JSON 输出，失败需付费
→ Anthropic 放弃了 Claude 5.5 之后的结构化 JSON 输出保证，开发者需为失败回复付费。

【开源项目】
6. GLM-5.4 on vLLM: Day-0 Support for Large Looped Model
→ vLLM 支持 GLM-5.4，754B 循环 MoE 模型，支持 GB300、AMD、Ascend 等硬件。
7. PycKamil/skyfall：本地 macOS 计算机使用智能体
→ 基于 Gemma 和 Apple Core AI 的本地 macOS 计算机使用智能体，无需上传数据即可理解屏幕并执行操作。
8. Everything You Need to Take an Agent to Production
→ 提供将智能体部署到生产环境的预构建清单和七项设计问题。
9. erfanzar/inferrax：Apple Silicon 推理引擎
→ 专为 Apple Silicon 设计的 Rust + Metal 4.1 推理引擎，可在约 23 GiB 内存中运行 95B MoE 模型。
10. meta-models/Muse-Glimmer-1.5-30B
→ meta-models 发布的图文理解模型，许可证为 apache-2.0。

【学术前沿】
11. MiniSkydive：开源全双工智能体用于实时电脑交互
→ 针对现有开源智能体仅支持回合制的问题，本文提出 MiniSkydive 训练无关的全双工智能体，实现实时桌面协作。
12. WorkX：隐私优先且成本高效的 AI 助手
→ 本文提出 WorkX 混合推理桌面智能体，根据任务复杂度选择本地或云端模型，优化设备性能。
13. 构建数学黄金库的工具
→ 工程师与数学家合作在 Lean 中形式化量子拓扑学，探讨 AI 生成数学的严谨性。
14. 将原始 NMR 光谱转化为精确分子结构
→ 科学家指导的 AI 系统结合规则化学、3D 机器学习和多智能体技术解码 NMR 光谱。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿
· 1月5日 ACL 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-24-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 3 个 PR、提交 5 次**<br>12月23日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 3 个有人参与开发，共新增 PR 3 个、合并 3 个，提交 5 次，新增代码 10 行、删除 10 行，2 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**homebrew-tap 合并 2 个 PR**<br>12月23日，Agent SIG的 homebrew-tap 仓库新增 PR 1 个、合并 2 个、提交 3 次、新增代码 4 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/homebrew-tap)）</sub>

**OpenAtomClub 合并 1 个 PR**<br>12月23日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 1 个、合并 1 个、提交 2 次、新增代码 6 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 国内动态

**月之暗面 Kimi K3.2 Flash 模型发布**<br>12月23日，Kimi K3.2 Flash 模型提供 1M token 上下文窗口，支持流式输出、视觉输入和工具调用。<br><sub>（来源：[Hacker News](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart)）</sub>

#### 海外动态

**Claude 5.6：不再保证 JSON 输出，失败需付费**<br>12月23日，Anthropic 放弃了 Claude 5.5 之后的结构化 JSON 输出保证，开发者需为失败回复付费。<br><sub>（来源：[Hacker News](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html)）</sub>

#### 开源项目

**GLM-5.4 on vLLM: Day-0 Support for Large Looped Model**<br>12月23日，vLLM 支持 GLM-5.4，754B 循环 MoE 模型，支持 GB300、AMD、Ascend 等硬件。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-23-glm54-day0)）</sub>

**PycKamil/skyfall：本地 macOS 计算机使用智能体**<br>12月24日消息，基于 Gemma 和 Apple Core AI 的本地 macOS 计算机使用智能体，无需上传数据即可理解屏幕并执行操作。<br><sub>（来源：[GitHub 新项目](https://github.com/PycKamil/skyfall)）</sub>

**Everything You Need to Take an Agent to Production**<br>12月24日，提供将智能体部署到生产环境的预构建清单和七项设计问题。<br><sub>（来源：[LangChain 博客](https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production)）</sub>

**erfanzar/inferrax：Apple Silicon 推理引擎**<br>12月24日消息，专为 Apple Silicon 设计的 Rust + Metal 4.1 推理引擎，可在约 23 GiB 内存中运行 95B MoE 模型。<br><sub>（来源：[GitHub 新项目](https://github.com/erfanzar/inferrax)）</sub>

**meta-models/Muse-Glimmer-1.5-30B**<br>12月24日消息，meta-models 发布的图文理解模型，许可证为 apache-2.0。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)）</sub>

#### 学术前沿

**MiniSkydive：开源全双工智能体用于实时电脑交互**<br>12月22日，针对现有开源智能体仅支持回合制的问题，本文提出 MiniSkydive 训练无关的全双工智能体，实现实时桌面协作。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.35593)）</sub>

**WorkX：隐私优先且成本高效的 AI 助手**<br>12月22日，本文提出 WorkX 混合推理桌面智能体，根据任务复杂度选择本地或云端模型，优化设备性能。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.36899)）</sub>

**构建数学黄金库的工具**<br>12月23日，工程师与数学家合作在 Lean 中形式化量子拓扑学，探讨 AI 生成数学的严谨性。<br><sub>（来源：[Anthropic 研究](https://www.anthropic.com/research/tools-for-a-golden-library)）</sub>

**将原始 NMR 光谱转化为精确分子结构**<br>12月23日，科学家指导的 AI 系统结合规则化学、3D 机器学习和多智能体技术解码 NMR 光谱。<br><sub>（来源：[Google Research](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月23日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-24 07:43（北京时间）自动生成。</sub>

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
