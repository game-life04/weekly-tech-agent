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

> 今日 AI 与开源要闻 **20** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-08-kuaixun.md) · [公众号排版版](daily/2026/2026-12-08-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-08.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月8日 周二
今日 AI 与开源要闻 20 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 12 个 PR、提交 14 次
2. hustsync.rs 合并 5 个 PR
3. Open-Source-Dashboard 合并 2 个 PR

【国内动态】
4. 突发！OpenAI、Anthropic紧急声明，内部AI或威胁全网安全，两家急锁模型
→ 就在刚刚，OpenAI和Anthropic罕见联手，在官网上挂出了一份措辞完全一致的联合声明。
5. 一张显卡即可实现实时证明，蚂蚁链开源零知识证明虚拟机
→ 蚂蚁数科旗下蚂蚁链宣布开源其自主研发的零知识证明虚拟机zkDTVM。
6. 评测，正在成为端侧AI的“最后一公里”
→ 评测已经从研发流程末端的一道工序，变成与算力、模型并列的第三种产能。

【海外动态】
7. LLM UI 的坏味道及如何避免
→ LLM 生成的软件常出现无动机的代码插入，就像电影中无意义的运镜。
8. 智能体记忆的苦涩教训
→ 让智能体查询自身事件日志可在主要记忆基准测试中达到 SOTA。
9. OpenAI’s chief scientist: “We must establish a stopping point”
→ Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he did the…
10. Rubrics as Privileged Information for Open-Ended Generation
→ On-policy self-distillation (OPSD), where a single model acts as both student and teacher with different contexts, has…
11. Anthropic CEO Amodei says an investor used "mafia-style threats" to fight state…
→ Anthropic CEO Dario Amodei writes that an investor made "mafia-style" threats in 2024 to pressure the company to oppose…

【开源项目】
12. vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB
→ A sleeping vLLM engine now leaves 3 MiB per GPU, down from 16,730 MiB, with sleep in 3–6 s and wake in 4–7 s after the…
13. infiniflow/ragflow v1.1.0
→ 次版本更新。
14. wrong-nebula/sculta
→ 这是一个为 AI 智能体构建的 1.2 MB 纯 Rust 无头 Blender 重写版。
15. magnitudedev/magnitude
→ 开源推理引擎可将模型分布在 GPU、内存和 SSD 上，在普通电脑上运行。
16. BitterSecurity/Decepticon
→ Autonomous Hacking Agent for Red Team。

【学术前沿】
17. ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Compan…
→ Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to…
18. MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontie…
→ Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatical…
19. VoXtream3: Efficient Streaming Multilingual TTS
→ We present VoXtream3, a zero-shot text-to-speech (TTS) model that speaks 80 languages and streams both its text input a…
20. How Much Data Does Uzbek Speech Synthesis Need? Fine-Tuning F5-TTS Versus Train…
→ Uzbek has open speech corpora, but little is known about how much single-speaker data a modern text-to-speech (TTS) sys…

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-08-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 12 个 PR、提交 14 次**<br>12月7日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 5 个有人参与开发，共新增 PR 10 个、合并 12 个，提交 14 次，新增代码 2917 行、删除 278 行，7 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**hustsync.rs 合并 5 个 PR**<br>12月7日，镜像站运维 SIG的 hustsync.rs 仓库新增 PR 3 个、合并 5 个、提交 5 次、新增代码 566 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hustsync.rs)）</sub>

**Open-Source-Dashboard 合并 2 个 PR**<br>12月7日，数字基础设施维护 SIG的 Open-Source-Dashboard 仓库新增 PR 2 个、合并 2 个、提交 5 次、新增代码 1293 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/Open-Source-Dashboard)）</sub>

#### 国内动态

**突发！OpenAI、Anthropic紧急声明，内部AI或威胁全网安全，两家急锁模型**<br>12月7日，就在刚刚，OpenAI和Anthropic罕见联手，在官网上挂出了一份措辞完全一致的联合声明。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/07/other/admin/127013/%e7%aa%81%e5%8f%91%ef%bc%81openai%e3%80%81anthropic%e7%b4%a7%e6%80%a5%e5%a3%b0%e6%98%8e%ef%bc%8c%e5%86%85%e9%83%a8ai%e6%88%96%e5%a8%81%e8%83%81%e5%85%a8%e7%bd%91%e5%ae%89%e5%85%a8%ef%bc%8c%e4%b8%a4/)）</sub>

**一张显卡即可实现实时证明，蚂蚁链开源零知识证明虚拟机**<br>12月7日，蚂蚁数科旗下蚂蚁链宣布开源其自主研发的零知识证明虚拟机zkDTVM。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/515845.html)）</sub>

**评测，正在成为端侧AI的“最后一公里”**<br>12月7日，评测已经从研发流程末端的一道工序，变成与算力、模型并列的第三种产能。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/515814.html)）</sub>

#### 海外动态

**LLM UI 的坏味道及如何避免**<br>12月6日，LLM 生成的软件常出现无动机的代码插入，就像电影中无意义的运镜。<br><sub>（来源：[Hacker News](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)）</sub>

**智能体记忆的苦涩教训**<br>12月6日，让智能体查询自身事件日志可在主要记忆基准测试中达到 SOTA。<br><sub>（来源：[Hacker News](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)）</sub>

**OpenAI’s chief scientist: “We must establish a stopping point”**<br>12月7日，Each time I speak to OpenAI’s chief scientist, Jakub Pachocki, he sounds more worried about the future than he did the…<br><sub>（来源：[MIT 科技评论](https://www.technologyreview.com/2026/12/07/1151253/openais-chief-scientist-we-must-establish-a-stopping-point/)）</sub>

**Rubrics as Privileged Information for Open-Ended Generation**<br>12月7日，On-policy self-distillation (OPSD), where a single model acts as both student and teacher with different contexts, has…<br><sub>（来源：[Apple 机器学习研究](https://machinelearning.apple.com/research/rubrics-privileged-information)）</sub>

**Anthropic CEO Amodei says an investor used "mafia-style threats" to fight state…**<br>12月8日，Anthropic CEO Dario Amodei writes that an investor made "mafia-style" threats in 2024 to pressure the company to oppose…<br><sub>（来源：[The Decoder](https://the-decoder.com/anthropic-ceo-amodei-says-an-investor-used-mafia-style-threats-to-fight-state-safety-rules/)）</sub>

#### 开源项目

**vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB**<br>12月7日，A sleeping vLLM engine now leaves 3 MiB per GPU, down from 16,730 MiB, with sleep in 3–6 s and wake in 4–7 s after the…<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)）</sub>

**infiniflow/ragflow v1.1.0**<br>12月7日，次版本更新。<br><sub>（来源：[GitHub 版本发布](https://github.com/infiniflow/ragflow/releases/tag/v1.1.0)）</sub>

**wrong-nebula/sculta**<br>12月8日消息，这是一个为 AI 智能体构建的 1.2 MB 纯 Rust 无头 Blender 重写版。<br><sub>（来源：[GitHub 新项目](https://github.com/wrong-nebula/sculta)）</sub>

**magnitudedev/magnitude**<br>12月8日消息，开源推理引擎可将模型分布在 GPU、内存和 SSD 上，在普通电脑上运行。<br><sub>（来源：[GitHub Trending](https://github.com/magnitudedev/magnitude)）</sub>

**BitterSecurity/Decepticon**<br>12月8日消息，Autonomous Hacking Agent for Red Team。<br><sub>（来源：[GitHub Trending](https://github.com/BitterSecurity/Decepticon)）</sub>

#### 学术前沿

**ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Compan…**<br>12月8日消息，Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.04464)）</sub>

**MiniMax Sparse Attention 2: Hardware-Efficient Long-Context Modeling at Frontie…**<br>12月8日消息，Sparse attention bounds the number of tokens each query attends to, yet reducing theoretical FLOPs does not automatical…<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.07395)）</sub>

**VoXtream3: Efficient Streaming Multilingual TTS**<br>12月8日消息，We present VoXtream3, a zero-shot text-to-speech (TTS) model that speaks 80 languages and streams both its text input a…<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.07804)）</sub>

**How Much Data Does Uzbek Speech Synthesis Need? Fine-Tuning F5-TTS Versus Train…**<br>12月8日消息，Uzbek has open speech corpora, but little is known about how much single-speaker data a modern text-to-speech (TTS) sys…<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.07608)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月7日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-08 01:01（北京时间）自动生成。</sub>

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
