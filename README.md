# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.13（周日）

> 今日 AI 与开源要闻 **20** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-13-kuaixun.md) · [公众号排版版](daily/2026/2026-12-13-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-13.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月13日 周日
今日 AI 与开源要闻 20 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 1 个 PR、提交 2 次
2. OpenAtomClub 合并 1 个 PR

【国内动态】
3. GPT-6.3 Astra：编程视觉设计突破，首次具备感知动态画面和声音能力
→ OpenAI推出GPT-6.3 Astra，称其能完成此前模型无法完成的任务，首次具备直接感知动态画面和声音的能力。
4. AI 证明升级版黎曼猜想
→ OpenAI 公开 12 篇数学手稿，内部 AI 模型声称给出了扩展黎曼猜想等多项难题的证明。
5. 商汤大装置：采用异构混推方案，性价比最高达海外主流算力方案的3倍
→ 商汤采用混合异构PD分离架构，以较少的高阶卡扩大Token产能，性价比最高能达到海外主流算力方案的3倍。

【海外动态】
6. GPT‑6.3 Astra 模型发布
→ OpenAI 推出 GPT‑6.3 Astra，作为处理最困难任务的旗舰模型。
7. AI 搜索数据过滤问题
→ AI 在回答需要收集分析数据的问题时，超过一半的运行会在用户看到前悄悄过滤数据。
8. GPT-6.3 Astra 性价比高
→ GPT-6.3 Astra 在 Intelligence Index 上仅次于 Claude Fable 5.2，但成本仅为后者的 1/4。
9. 机器学习筛查糖尿病视网膜病变十年回顾
→ Google 研究回顾十年前机器学习检测糖尿病视网膜病变的研究，该技术已发展为在印度、泰国和澳大利亚进行超过一百万次筛查的授权 AI 模型。
10. 美中 LLM 架构组件的来源与交流
→ 探讨现代 LLM 架构中的组件来源，以及这些想法如何在研究实验室之间传播。
11. OpenAI 证明黎曼猜想扩展
→ OpenAI 的数学库 Lean 代码验证了 Dedekind zeta 函数的黎曼猜想扩展，在 192 核 AWS 机器上运行。

【开源项目】
12. BaaRai/ARTEX
→ ARTEX 是一个自托管、模型无关的 AI 自动化渗透测试系统。
13. 51bodila/awesome-chatgpt-trading
→ 这个仓库提供量化交易学习路径，或使用 AI 交易代理和 GPT-6.3 Astra 进行实盘交易。
14. ACE-Music/ACE-Music-V1-Flash
→ ACE Music V1 Flash 是一个能在本地生成整首歌曲的文本转音乐模型。
15. CohereLabs/cohere-transcribe-2.0
→ 语音识别模型，许可证 apache-2.0。
16. What It Actually Takes to Build on the Second Frontier of Intelligence
→ 使用LangSmith将智能体成本降低42%且不牺牲质量。

【学术前沿】
17. 自适应刷新记忆：长上下文训练
→ 针对Transformer记忆被动保留导致内存和延迟增长的问题，提出可刷新记忆方法。通过每层每头在窗口边界重新评估键值对，实现自适应大小循环状态。实验表明，该方法在长上下文基准测试中准确性与全记忆相当，同时提升了训练吞吐量。
18. Nanolize：代码压缩与代理
→ 针对开源库膨胀导致认知负荷和token成本高的问题，提出Nanolize方法。通过代理重写代码库为紧凑实现，保留行为并减少下游token成本。实验显示，代码大小平均减少45.3%至58.8%，且通过所有行为检查，下游任务token使用减少36.5%。
19. 确定性治理：智能体图RAG
→ 针对大模型非确定性在金融、法律等高精度领域的部署障碍，提出确定性治理框架。通过分离生成与验证的两层架构，实现稳定超越专家的准确率。实验表明，确定性治理将准确率从90.9%提升至100%，独立验证提供信任保障。
20. Outlier-Preserved Quantization for Speculative Decoding
→ 针对量化降低推测接受率的问题，提出OPQSpec框架。通过激活加权重建和特征分布KL代理，保护敏感子层并压缩草稿模型。实验显示，端到端加速最高达6.06倍，接受token数从5.76提升至6.48。

【活动预告】
· 12月15日 ICAPS 2027 论文截稿
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-13-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 1 个 PR、提交 2 次**<br>12月12日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 1 个有人参与开发，共新增 PR 1 个、合并 1 个，提交 2 次，新增代码 3 行、删除 3 行，1 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 1 个 PR**<br>12月12日，数字基础设施维护 SIG的 OpenAtomClub 仓库新增 PR 1 个、合并 1 个、提交 2 次、新增代码 3 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 国内动态

**GPT-6.3 Astra：编程视觉设计突破，首次具备感知动态画面和声音能力**<br>12月12日，OpenAI推出GPT-6.3 Astra，称其能完成此前模型无法完成的任务，首次具备直接感知动态画面和声音的能力。<br><sub>（来源：[智东西](https://zhidx.com/p/619745.html)）</sub>

**AI 证明升级版黎曼猜想**<br>12月13日，OpenAI 公开 12 篇数学手稿，内部 AI 模型声称给出了扩展黎曼猜想等多项难题的证明。<br><sub>（来源：[智东西](https://zhidx.com/p/619812.html)）</sub>

**商汤大装置：采用异构混推方案，性价比最高达海外主流算力方案的3倍**<br>12月13日，商汤采用混合异构PD分离架构，以较少的高阶卡扩大Token产能，性价比最高能达到海外主流算力方案的3倍。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/516849.html)）</sub>

#### 海外动态

**GPT‑6.3 Astra 模型发布**<br>12月12日，OpenAI 推出 GPT‑6.3 Astra，作为处理最困难任务的旗舰模型。<br><sub>（来源：[OpenAI](https://openai.com/index/introducing-gpt-6-3-astra)）</sub>

**AI 搜索数据过滤问题**<br>12月12日，AI 在回答需要收集分析数据的问题时，超过一半的运行会在用户看到前悄悄过滤数据。<br><sub>（来源：[Hacker News](https://www.danshapiro.com/blog/2026/12/search-smuggling/)）</sub>

**GPT-6.3 Astra 性价比高**<br>12月12日，GPT-6.3 Astra 在 Intelligence Index 上仅次于 Claude Fable 5.2，但成本仅为后者的 1/4。<br><sub>（来源：[Hacker News](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)）</sub>

**机器学习筛查糖尿病视网膜病变十年回顾**<br>12月12日，Google 研究回顾十年前机器学习检测糖尿病视网膜病变的研究，该技术已发展为在印度、泰国和澳大利亚进行超过一百万次筛查的授权 AI 模型。<br><sub>（来源：[Google Research](https://research.google/blog/10-years-from-a-landmark-paper-to-one-million-ai-eye-screenings/)）</sub>

**美中 LLM 架构组件的来源与交流**<br>12月12日，探讨现代 LLM 架构中的组件来源，以及这些想法如何在研究实验室之间传播。<br><sub>（来源：[Ahead of AI](https://magazine.sebastianraschka.com/p/how-us-and-chinese-llms-build-on)）</sub>

**OpenAI 证明黎曼猜想扩展**<br>12月13日，OpenAI 的数学库 Lean 代码验证了 Dedekind zeta 函数的黎曼猜想扩展，在 192 核 AWS 机器上运行。<br><sub>（来源：[Hacker News](https://math.mit.edu/~drew/erh/)）</sub>

#### 开源项目

**BaaRai/ARTEX**<br>12月13日消息，ARTEX 是一个自托管、模型无关的 AI 自动化渗透测试系统。<br><sub>（来源：[GitHub Trending](https://github.com/BaaRai/ARTEX)）</sub>

**51bodila/awesome-chatgpt-trading**<br>12月13日消息，这个仓库提供量化交易学习路径，或使用 AI 交易代理和 GPT-6.3 Astra 进行实盘交易。<br><sub>（来源：[GitHub 新项目](https://github.com/51bodila/awesome-chatgpt-trading)）</sub>

**ACE-Music/ACE-Music-V1-Flash**<br>12月13日消息，ACE Music V1 Flash 是一个能在本地生成整首歌曲的文本转音乐模型。<br><sub>（来源：[GitHub 新项目](https://github.com/ACE-Music/ACE-Music-V1-Flash)）</sub>

**CohereLabs/cohere-transcribe-2.0**<br>12月13日消息，语音识别模型，许可证 apache-2.0。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)）</sub>

**What It Actually Takes to Build on the Second Frontier of Intelligence**<br>12月13日，使用LangSmith将智能体成本降低42%且不牺牲质量。<br><sub>（来源：[LangChain 博客](https://www.langchain.com/blog/second-frontier-of-intelligence)）</sub>

#### 学术前沿

**自适应刷新记忆：长上下文训练**<br>12月13日消息，针对Transformer记忆被动保留导致内存和延迟增长的问题，提出可刷新记忆方法。通过每层每头在窗口边界重新评估键值对，实现自适应大小循环状态。实验表明，该方法在长上下文基准测试中准确性与全记忆相当，同时提升了训练吞吐量。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.10052)）</sub>

**Nanolize：代码压缩与代理**<br>12月13日消息，针对开源库膨胀导致认知负荷和token成本高的问题，提出Nanolize方法。通过代理重写代码库为紧凑实现，保留行为并减少下游token成本。实验显示，代码大小平均减少45.3%至58.8%，且通过所有行为检查，下游任务token使用减少36.5%。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.10354)）</sub>

**确定性治理：智能体图RAG**<br>12月13日消息，针对大模型非确定性在金融、法律等高精度领域的部署障碍，提出确定性治理框架。通过分离生成与验证的两层架构，实现稳定超越专家的准确率。实验表明，确定性治理将准确率从90.9%提升至100%，独立验证提供信任保障。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.16401)）</sub>

**Outlier-Preserved Quantization for Speculative Decoding**<br>12月13日消息，针对量化降低推测接受率的问题，提出OPQSpec框架。通过激活加权重建和特征分布KL代理，保护敏感子层并压缩草稿模型。实验显示，端到端加速最高达6.06倍，接受token数从5.76提升至6.48。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.16478)）</sub>

### 活动预告

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月12日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-13 15:58（北京时间）自动生成。</sub>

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
