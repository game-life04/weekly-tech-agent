# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.12（周六）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-12-kuaixun.md) · [公众号排版版](daily/2026/2026-12-12-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-12.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月12日 周六
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 2 个 PR、提交 3 次
2. wechat-office-account-cli 合并 1 个 PR
3. OpenAtomClub 合并 1 个 PR

【海外动态】
4. Accurate, robust transcription for real-world audio
→ Google 发布 Gemini Transcribe 1 和 Live 1，提供高精度的语音转文字、流式处理和自定义术语功能。
5. Anthropic 将自动化 AI 研发风险评估为不确定
→ Anthropic 表示内部 Model 7 的进展已越过警告阈值，将下一代旗舰模型的预训练推迟。

【开源项目】
6. OpenFace：开源 AI 模型归档平台
→ OpenFace 是一个抗审查的开源 AI 模型和数据集归档平台，支持 BitTorrent v2 和 HTTP WebSeeds。
7. openai/codex rust-v0.177.0
→ 次版本更新。
8. ai-money-maker-handbook：AI 副业赚钱指南
→ ai-money-maker-handbook 是一个 AI 副业赚钱指南，教你利用 AI 开展副业项目赚取额外收益。
9. t3code：远程控制 Claude Code 等工具
→ t3code 提供从任何电脑或手机控制 Claude Code、Codex 等工具的最佳方式。
10. banana3-25d-parallax：2.5D 视差视频生成
→ maobao-ai/banana3-25d-parallax 利用 Nano Banana 3 将单张平面图像转换为 60fps 2.5D 视差视频。

【学术前沿】
11. WeMM-Embedding-Omni：跨模态嵌入模型
→ WeMM-Embedding-Omni 是一种通用的多模态嵌入模型家族，支持文本、图像、音频等多种输入。
12. DejaVuBench：评估智能体超长时域记忆机制
→ 论文提出 DejaVuBench 基准，评估智能体在超长时域任务中的记忆机制。研究发现现有记忆机制在长时任务流中不可靠，外部记忆虽降低探索成本但未显著提升成功率。
13. AmphionLive：开源全双工语音交互智能体
→ 论文介绍 AmphionLive，一个开源的全双工语音交互智能体，支持实时对话和工具调用。通过异步后端 LLM 和快速前端，该模型在多个基准上实现了低延迟和自然交互。
14. AutoResearch Arena：自动研究智能体评测基准
→ 论文提出 AutoResearch Arena 基准，评估端到端计算研究任务。该基准包含从零开始的任务和 PPO 启动代码，报告最终得分和过程评估，支持多种智能体框架的对比。

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿
· 12月24日 COLING 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-12-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 2 个 PR、提交 3 次**<br>12月11日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 2 个有人参与开发，共新增 PR 0 个、合并 2 个，提交 3 次，新增代码 542 行、删除 810 行，2 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**wechat-office-account-cli 合并 1 个 PR**<br>12月11日，数字基础设施维护 SIG的 wechat-office-account-cli 仓库合并 1 个、提交 1 次，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/wechat-office-account-cli)）</sub>

**OpenAtomClub 合并 1 个 PR**<br>12月11日，数字基础设施维护 SIG的 OpenAtomClub 仓库合并 1 个、提交 1 次，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 海外动态

**Accurate, robust transcription for real-world audio**<br>12月11日，Google 发布 Gemini Transcribe 1 和 Live 1，提供高精度的语音转文字、流式处理和自定义术语功能。<br><sub>（来源：[Google DeepMind](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)）</sub>

**Anthropic 将自动化 AI 研发风险评估为不确定**<br>12月11日，Anthropic 表示内部 Model 7 的进展已越过警告阈值，将下一代旗舰模型的预训练推迟。<br><sub>（来源：[The Decoder](https://the-decoder.com/anthropic-raises-automated-ai-research-risk-to-uncertain-after-internal-model-7-crosses-warning-threshold/)）</sub>

#### 开源项目

**OpenFace：开源 AI 模型归档平台**<br>12月11日，OpenFace 是一个抗审查的开源 AI 模型和数据集归档平台，支持 BitTorrent v2 和 HTTP WebSeeds。<br><sub>（来源：[Hacker News](https://openface.co/)）</sub>

**openai/codex rust-v0.177.0**<br>12月11日，次版本更新。<br><sub>（来源：[GitHub 版本发布](https://github.com/openai/codex/releases/tag/rust-v0.177.0)）</sub>

**ai-money-maker-handbook：AI 副业赚钱指南**<br>12月12日消息，ai-money-maker-handbook 是一个 AI 副业赚钱指南，教你利用 AI 开展副业项目赚取额外收益。<br><sub>（来源：[GitHub Trending](https://github.com/XiaomingX/ai-money-maker-handbook)）</sub>

**t3code：远程控制 Claude Code 等工具**<br>12月12日消息，t3code 提供从任何电脑或手机控制 Claude Code、Codex 等工具的最佳方式。<br><sub>（来源：[GitHub Trending](https://github.com/pingdotgg/t3code)）</sub>

**banana3-25d-parallax：2.5D 视差视频生成**<br>12月12日消息，maobao-ai/banana3-25d-parallax 利用 Nano Banana 3 将单张平面图像转换为 60fps 2.5D 视差视频。<br><sub>（来源：[GitHub 新项目](https://github.com/maobao-ai/banana3-25d-parallax)）</sub>

#### 学术前沿

**WeMM-Embedding-Omni：跨模态嵌入模型**<br>12月12日消息，WeMM-Embedding-Omni 是一种通用的多模态嵌入模型家族，支持文本、图像、音频等多种输入。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.15097)）</sub>

**DejaVuBench：评估智能体超长时域记忆机制**<br>12月12日消息，论文提出 DejaVuBench 基准，评估智能体在超长时域任务中的记忆机制。研究发现现有记忆机制在长时任务流中不可靠，外部记忆虽降低探索成本但未显著提升成功率。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.10884)）</sub>

**AmphionLive：开源全双工语音交互智能体**<br>12月12日消息，论文介绍 AmphionLive，一个开源的全双工语音交互智能体，支持实时对话和工具调用。通过异步后端 LLM 和快速前端，该模型在多个基准上实现了低延迟和自然交互。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.13684)）</sub>

**AutoResearch Arena：自动研究智能体评测基准**<br>12月12日消息，论文提出 AutoResearch Arena 基准，评估端到端计算研究任务。该基准包含从零开始的任务和 PPO 启动代码，报告最终得分和过程评估，支持多种智能体框架的对比。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.10395)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月11日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-12 00:23（北京时间）自动生成。</sub>

## 每周快讯 第 8 期 · 11.30–12.06

> 本期头条：Amazon Ergo：面向软件工程的开源模型<br>
> 上周 AI 与开源要闻 **23** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W49.md) · [公众号排版版](weekly/2026-W49.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 88 个 PR、提交 125 次](https://osd.openatom.club/)<br>
✨ [OpenAtomClub 一周合并 19 个 PR](https://github.com/hust-open-atom-club/OpenAtomClub)<br>
✨ [dsh-plugin-atomgit-cli 一周合并 14 个 PR](https://github.com/hust-open-atom-club/dsh-plugin-atomgit-cli)<br>
✨ [pwnhustcollege\_skill 一周合并 9 个 PR](https://github.com/hust-open-atom-club/pwnhustcollege_skill)<br>
✨ [俱乐部新建 dsh-plugin-pwnhustcollege 仓库](https://github.com/hust-open-atom-club/dsh-plugin-pwnhustcollege)

**政策动向**<br>
✨ [工信部启动智赋万企活动](https://www.gov.cn/zhengce/jiedu/tujie/202612/content_7087892.htm)

**国内动态**<br>
✨ [Manifold AI登顶RoboDojo主榜](https://www.qbitai.com/2026/11/513753.html)<br>
✨ [千诀PoliAct登顶LADDER-Lite榜单](https://www.leiphone.com/category/ai/mS9o3cNHf8D5m5Tb.html)

**海外动态**<br>
✨ [Amazon Ergo：面向软件工程的开源模型](https://www.aboutamazon.com/amazon-ergo)<br>
✨ [亚马逊云科技发布Ergo模型](https://www.qbitai.com/2026/12/514404.html)<br>
✨ [MedGemma 2：面向健康 AI 开发者的最强开源模型](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)

**开源项目**<br>
✨ [CrowdGPT：协作训练的 AI](https://www.crowdgpt.net/)<br>
✨ [Amazon-FMR/Ergo：文本生成模型](https://huggingface.co/Amazon-FMR/Ergo)<br>
✨ [Qwen4-35B-A3B 模型发布](https://huggingface.co/Qwen/Qwen4-35B-A3B)<br>
✨ [forma：为 AI 代理构建的无头 Blender](https://github.com/wrong-nebula/forma)

**学术前沿**<br>
✨ [Anthropic 分享格密码学数学结果](https://cirg.org/statements/1/)<br>
✨ [OpenAI：我们如何衡量对齐](https://openai.com/index/how-we-measure-alignment)<br>
✨ [Anthropic与OpenAI联合声明：发现加密算法漏洞](https://www.anthropic.com/news/joint-statement-cryptography)

**活动预告**<br>
✨ [AAMAS 2027 论文截稿](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)<br>
✨ [ICAPS 2027 论文截稿](https://icaps27.icaps-conference.org/)<br>
✨ [COLING 2027 论文截稿](https://2027.coling-iccl.org/)<br>
✨ [NAACL 2027 论文截稿](https://2027.naacl.org/)<br>
✨ [ICME 2027 论文截稿](https://2027.ieeeicme.org/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
