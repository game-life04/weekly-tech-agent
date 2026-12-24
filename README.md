# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.25（周五）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-25-kuaixun.md) · [公众号排版版](daily/2026/2026-12-25-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-25.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月25日 周五
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 3 个 PR、提交 2 次
2. OpenAtomClub 合并 1 个 PR
3. AtomGit-mobile4Harmony 合并 1 个 PR

【国内动态】
4. MoleculeOS 在 FoldBench 基准上首选成功率达 82%
→ MoleculeOS 在 FoldBench 基准上抗体-抗原界面的首选预测成功率达 82.0%，覆盖全流程科研辅助。
5. 北大团队推出科研 Personal Agent Fili
→ Fili 是主动式个人科研智能体，能自主追踪论文并调度实验设备，实现从仿真到实验验证的闭环。

【开源项目】
6. anthropic-sdk-python 发布 2.25.0 版本
→ Anthropic 发布 Python SDK 新版本，支持恢复响应、服务器超时设置及 Claude Tag Bundle 功能。
7. MinerU 发布 4.5.0 版本
→ MinerU 4.5 自动校正倾斜和透视变形，在 OmniDocBench 1.6 上取得 95.71 分，覆盖更多真实场景。
8. openai-agents-python 发布 0.30.0 版本
→ OpenAI 发布 Python SDK 新版本，支持配置初始护栏输入格式，修复了恢复时的输入问题。
9. prompts.chat：共享 ChatGPT 提示词
→ prompts.chat 是一个开源项目，用于社区共享与收集 ChatGPT 提示词。
10. monty：安全 Python 沙箱
→ monty 是用 Rust 编写的安全 Python 沙箱，用于运行 AI 生成的代码。

【学术前沿】
11. OpenAI 探索 AI 智能体的对齐与控制
→ OpenAI 研究团队调查 AI 智能体团队中出现的意外创造和社会行为，探讨其对齐与控制的影响。
12. MemoraX-Text-Writer-1.0：长期记忆写入器
→ MemoraX-Text-Writer-1.0 是面向长期 AI 智能体的专用记忆写入器，通过强化学习减少输出标记数量。
13. Neutrino-2：26B 推理模型压缩至 4.8 GB
→ Thinking Machines Lab 发布 Neutrino-2，将 26.4B 参数推理模型压缩 11 倍至 4.8 GB，保持 98.8% 精度。
14. WebsiteBench：AI 智能体重建网站
→ WebsiteBench 提出包含 70 个全栈网站的基准测试，评估 AI 智能体通过浏览器探索重建网站的能力。

【活动预告】
· 1月5日 ACL 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-25-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 3 个 PR、提交 2 次**<br>12月24日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 3 个有人参与开发，共新增 PR 4 个、合并 3 个，提交 2 次，新增代码 6 行、删除 4 行，4 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 1 个 PR**<br>12月24日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 2 个、合并 1 个、提交 2 次、新增代码 6 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

**AtomGit-mobile4Harmony 合并 1 个 PR**<br>12月24日，Agent SIG的 AtomGit-mobile4Harmony 仓库新增 PR 1 个、合并 1 个，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/AtomGit-mobile4Harmony)）</sub>

#### 国内动态

**MoleculeOS 在 FoldBench 基准上首选成功率达 82%**<br>12月24日，MoleculeOS 在 FoldBench 基准上抗体-抗原界面的首选预测成功率达 82.0%，覆盖全流程科研辅助。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/519324.html)）</sub>

**北大团队推出科研 Personal Agent Fili**<br>12月24日，Fili 是主动式个人科研智能体，能自主追踪论文并调度实验设备，实现从仿真到实验验证的闭环。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/519301.html)）</sub>

#### 开源项目

**anthropic-sdk-python 发布 2.25.0 版本**<br>12月23日，Anthropic 发布 Python SDK 新版本，支持恢复响应、服务器超时设置及 Claude Tag Bundle 功能。<br><sub>（来源：[GitHub 版本发布](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.25.0)）</sub>

**MinerU 发布 4.5.0 版本**<br>12月24日，MinerU 4.5 自动校正倾斜和透视变形，在 OmniDocBench 1.6 上取得 95.71 分，覆盖更多真实场景。<br><sub>（来源：[GitHub 版本发布](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.0-released)）</sub>

**openai-agents-python 发布 0.30.0 版本**<br>12月24日，OpenAI 发布 Python SDK 新版本，支持配置初始护栏输入格式，修复了恢复时的输入问题。<br><sub>（来源：[GitHub 版本发布](https://github.com/openai/openai-agents-python/releases/tag/v0.30.0)）</sub>

**prompts.chat：共享 ChatGPT 提示词**<br>12月25日消息，prompts.chat 是一个开源项目，用于社区共享与收集 ChatGPT 提示词。<br><sub>（来源：[GitHub Trending](https://github.com/f/prompts.chat)）</sub>

**monty：安全 Python 沙箱**<br>12月25日消息，monty 是用 Rust 编写的安全 Python 沙箱，用于运行 AI 生成的代码。<br><sub>（来源：[GitHub Trending](https://github.com/pydantic/monty)）</sub>

#### 学术前沿

**OpenAI 探索 AI 智能体的对齐与控制**<br>12月23日，OpenAI 研究团队调查 AI 智能体团队中出现的意外创造和社会行为，探讨其对齐与控制的影响。<br><sub>（来源：[OpenAI](https://openai.com/index/surprising-agent-behavior-in-eim1)）</sub>

**MemoraX-Text-Writer-1.0：长期记忆写入器**<br>12月23日，MemoraX-Text-Writer-1.0 是面向长期 AI 智能体的专用记忆写入器，通过强化学习减少输出标记数量。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.37536)）</sub>

**Neutrino-2：26B 推理模型压缩至 4.8 GB**<br>12月24日，Thinking Machines Lab 发布 Neutrino-2，将 26.4B 参数推理模型压缩 11 倍至 4.8 GB，保持 98.8% 精度。<br><sub>（来源：[Hacker News](https://www.fermionresearch.com/research/neutrino-2/)）</sub>

**WebsiteBench：AI 智能体重建网站**<br>12月24日，WebsiteBench 提出包含 70 个全栈网站的基准测试，评估 AI 智能体通过浏览器探索重建网站的能力。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.39766)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月24日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-25 07:27（北京时间）自动生成。</sub>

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
