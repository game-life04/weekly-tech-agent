# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.08（周二）

> 今日 AI 与开源要闻 **12** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-08-kuaixun.md) · [公众号排版版](daily/2026/2026-12-08-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-08.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月8日 周二
今日 AI 与开源要闻 12 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 19 个 PR、提交 14 次
2. hustsync.rs 合并 12 个 PR
3. Open-Source-Dashboard 合并 2 个 PR

【开源项目】
4. vLLM Sleep Now 释放GPU资源
→ vLLM引擎休眠后每GPU仅剩3 MiB内存，唤醒时间在4-7秒，准确率不变。
5. ragflow 发布 1.1.0 版本
→ ragflow 发布 1.1.0 版本，包含界面重设计、新增模型支持及部署模式。
6. wrong-nebula/sculta
→ 这是一个为 AI 智能体构建的 1.2 MB 纯 Rust 无头 Blender 重写版。
7. magnitudedev/magnitude
→ 开源推理引擎可将模型分布在 GPU、内存和 SSD 上，在普通电脑上运行。
8. BitterSecurity/Decepticon
→ Autonomous Hacking Agent for Red Team。

【学术前沿】
9. 智能体记忆的苦涩教训
→ 让智能体查询自身事件日志可在主要记忆基准测试中达到 SOTA。
10. ORGWorld：在真实公司环境中评测协作型 AI 智能体
→ 现有智能体基准测试难以评估其在复杂组织环境下的可靠性。本文提出 ORGWorld，包含 56 个模拟公司环境，每个环境有 9 小时工作日、9 个业务系统和 15 个模拟同事。评测结果显示，Claude Fable 5.2 解决了 69.6% 的工作日，而 13 个前沿模型解决率低于 20%。
11. MiniMax Sparse Attention 2：前沿规模下的高效长上下文建模
→ 稀疏注意力在 GPU 上的实际效率受算术强度和硬件吞吐量影响。本文提出 MSA2，通过共享 KV MQA 和索引分支优化硬件利用率。在 MiniMax-M4 模型中，MSA2 将每层每 token 的 KV 缓存减少 4 倍，并开发了高效的稀疏注意力内核。
12. VoXtream3：高效流式多语言语音合成
→ VoXtream3 是一个零样本文本转语音模型，支持 80 种语言流式输入输出。

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-08-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 19 个 PR、提交 14 次**<br>12月7日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 5 个有人参与开发，共新增 PR 12 个、合并 19 个，提交 14 次，新增代码 2917 行、删除 278 行，7 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**hustsync.rs 合并 12 个 PR**<br>12月7日，镜像站运维 SIG的 hustsync.rs 仓库新增 PR 5 个、合并 12 个、提交 5 次、新增代码 566 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hustsync.rs)）</sub>

**Open-Source-Dashboard 合并 2 个 PR**<br>12月7日，数字基础设施维护 SIG的 Open-Source-Dashboard 仓库新增 PR 2 个、合并 2 个、提交 5 次、新增代码 1293 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/Open-Source-Dashboard)）</sub>

#### 开源项目

**vLLM Sleep Now 释放GPU资源**<br>12月7日，vLLM引擎休眠后每GPU仅剩3 MiB内存，唤醒时间在4-7秒，准确率不变。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)）</sub>

**ragflow 发布 1.1.0 版本**<br>12月7日，ragflow 发布 1.1.0 版本，包含界面重设计、新增模型支持及部署模式。<br><sub>（来源：[GitHub 版本发布](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)）</sub>

**wrong-nebula/sculta**<br>12月8日消息，这是一个为 AI 智能体构建的 1.2 MB 纯 Rust 无头 Blender 重写版。<br><sub>（来源：[GitHub 新项目](https://github.com/wrong-nebula/sculta)）</sub>

**magnitudedev/magnitude**<br>12月8日消息，开源推理引擎可将模型分布在 GPU、内存和 SSD 上，在普通电脑上运行。<br><sub>（来源：[GitHub Trending](https://github.com/magnitudedev/magnitude)）</sub>

**BitterSecurity/Decepticon**<br>12月8日消息，Autonomous Hacking Agent for Red Team。<br><sub>（来源：[GitHub Trending](https://github.com/BitterSecurity/Decepticon)）</sub>

#### 学术前沿

**智能体记忆的苦涩教训**<br>12月6日，让智能体查询自身事件日志可在主要记忆基准测试中达到 SOTA。<br><sub>（来源：[Hacker News](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)）</sub>

**ORGWorld：在真实公司环境中评测协作型 AI 智能体**<br>12月8日消息，现有智能体基准测试难以评估其在复杂组织环境下的可靠性。本文提出 ORGWorld，包含 56 个模拟公司环境，每个环境有 9 小时工作日、9 个业务系统和 15 个模拟同事。评测结果显示，Claude Fable 5.2 解决了 69.6% 的工作日，而 13 个前沿模型解决率低于 20%。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.04464)）</sub>

**MiniMax Sparse Attention 2：前沿规模下的高效长上下文建模**<br>12月8日消息，稀疏注意力在 GPU 上的实际效率受算术强度和硬件吞吐量影响。本文提出 MSA2，通过共享 KV MQA 和索引分支优化硬件利用率。在 MiniMax-M4 模型中，MSA2 将每层每 token 的 KV 缓存减少 4 倍，并开发了高效的稀疏注意力内核。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.07395)）</sub>

**VoXtream3：高效流式多语言语音合成**<br>12月8日消息，VoXtream3 是一个零样本文本转语音模型，支持 80 种语言流式输入输出。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.07804)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月7日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-08 14:28（北京时间）自动生成。</sub>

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
