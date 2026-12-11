# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.11（周五）

> 今日 AI 与开源要闻 **15** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-11-kuaixun.md) · [公众号排版版](daily/2026/2026-12-11-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-11.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月11日 周五
今日 AI 与开源要闻 15 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 3 个 PR、提交 4 次
2. AtomGit-Mobile4Android 合并 2 个 PR
3. hustsync.rs 合并 1 个 PR

【国内动态】
4. Grafana 推出可观测性开源模型
→ Grafana 推出用于可观测性的开源模型，支持基于文本的查询和日志分析。
5. 智源北大发布 StreamDLM 流式视频理解模型
→ 智源和北大联合发布首个基于扩散语言的流式视频理解模型，在五大公开基准取得多项第一。

【开源项目】
6. Qwen-SVG：统一多模态语义表示
→ Qwen-SVG 提供显式、统一且可解释的多模态语义表示，旨在解决跨模态语义对齐难题。
7. vLLM 优化 Kimi K3.1 Pro
→ vLLM 在 NVIDIA Vera Rubin 上优化 Kimi K3.1 Pro，吞吐量提升至 GB300 的 8 倍。
8. Dify 发布 1.21.0 版本
→ Dify 1.21.0 开放工作空间，支持个人代理、外部 A2A 代理及更严格的代理护栏。
9. covex-neuron：AWS Trainium 推理引擎
→ covex-neuron 是基于 vLLM 的 AWS Trainium 高性能生产 LLM 推理引擎和 NKI 内核栈。
10. LangChain 发布 1.6.0 版本
→ LangChain 1.6.0 新增原生工具搜索模式，支持工具搜索的加载与分发。

【学术前沿】
11. Multi-LoRA 训练：无需设备间同步
→ MintZero 异步系统通过消除 GPU 间集体通信，在 Qwen3.5-9B 和 Qwen3.8-27B 上实现高吞吐量。
12. Google DeepMind 发布 AlphaFold Kinome
→ Google DeepMind 利用 3D 蛋白质结构绘制六种物种间细胞信号传递的内部线路。
13. 代码智能体能构建搜索引擎吗？
→ Search-Engine Bench 首次评估代码智能体构建搜索引擎的能力，发现其在特定需求满足上存在局限。
14. Coding2Anything：代码即生成接口
→ Coding2Anything 范式将代码视为生成与控制的接口，涵盖媒体生产、交互世界构建等领域。

【产业纵横】
15. DeepSeek 估值 2500 亿美元
→ DeepSeek 正在评估 2500 亿美元的 IPO 估值，计划于 2 月初提交文件。

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿
· 12月24日 COLING 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-11-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 3 个 PR、提交 4 次**<br>12月10日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 2 个有人参与开发，共新增 PR 4 个、合并 3 个，提交 4 次，新增代码 1542 行、删除 75 行，2 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**AtomGit-Mobile4Android 合并 2 个 PR**<br>12月10日，Agent SIG的 AtomGit-Mobile4Android 仓库新增 PR 2 个、合并 2 个、提交 2 次、新增代码 1528 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/AtomGit-Mobile4Android)）</sub>

**hustsync.rs 合并 1 个 PR**<br>12月10日，镜像站运维 SIG的 hustsync.rs 仓库新增 PR 1 个、合并 1 个、提交 1 次、新增代码 5 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hustsync.rs)）</sub>

#### 国内动态

**Grafana 推出可观测性开源模型**<br>12月11日，Grafana 推出用于可观测性的开源模型，支持基于文本的查询和日志分析。<br><sub>（来源：[Hacker News](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)）</sub>

**智源北大发布 StreamDLM 流式视频理解模型**<br>12月11日，智源和北大联合发布首个基于扩散语言的流式视频理解模型，在五大公开基准取得多项第一。<br><sub>（来源：[雷峰网](https://www.leiphone.com/category/industrynews/KQJfVNKO4tbigD84.html)）</sub>

#### 开源项目

**Qwen-SVG：统一多模态语义表示**<br>12月10日，Qwen-SVG 提供显式、统一且可解释的多模态语义表示，旨在解决跨模态语义对齐难题。<br><sub>（来源：[Hacker News](https://github.com/QwenLM/Qwen-SVG)）</sub>

**vLLM 优化 Kimi K3.1 Pro**<br>12月10日，vLLM 在 NVIDIA Vera Rubin 上优化 Kimi K3.1 Pro，吞吐量提升至 GB300 的 8 倍。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-10-kimi-k31-pro-vera-rubin)）</sub>

**Dify 发布 1.21.0 版本**<br>12月11日，Dify 1.21.0 开放工作空间，支持个人代理、外部 A2A 代理及更严格的代理护栏。<br><sub>（来源：[GitHub 版本发布](https://github.com/langgenius/dify/releases/tag/1.21.0)）</sub>

**covex-neuron：AWS Trainium 推理引擎**<br>12月11日消息，covex-neuron 是基于 vLLM 的 AWS Trainium 高性能生产 LLM 推理引擎和 NKI 内核栈。<br><sub>（来源：[GitHub 新项目](https://github.com/Covex-Code/covex-neuron)）</sub>

**LangChain 发布 1.6.0 版本**<br>12月11日，LangChain 1.6.0 新增原生工具搜索模式，支持工具搜索的加载与分发。<br><sub>（来源：[GitHub 版本发布](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.6.0)）</sub>

#### 学术前沿

**Multi-LoRA 训练：无需设备间同步**<br>12月9日，MintZero 异步系统通过消除 GPU 间集体通信，在 Qwen3.5-9B 和 Qwen3.8-27B 上实现高吞吐量。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.15016)）</sub>

**Google DeepMind 发布 AlphaFold Kinome**<br>12月10日，Google DeepMind 利用 3D 蛋白质结构绘制六种物种间细胞信号传递的内部线路。<br><sub>（来源：[Google DeepMind](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)）</sub>

**代码智能体能构建搜索引擎吗？**<br>12月10日，Search-Engine Bench 首次评估代码智能体构建搜索引擎的能力，发现其在特定需求满足上存在局限。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.16984)）</sub>

**Coding2Anything：代码即生成接口**<br>12月11日消息，Coding2Anything 范式将代码视为生成与控制的接口，涵盖媒体生产、交互世界构建等领域。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.11844)）</sub>

#### 产业纵横

**DeepSeek 估值 2500 亿美元**<br>12月11日，DeepSeek 正在评估 2500 亿美元的 IPO 估值，计划于 2 月初提交文件。<br><sub>（来源：[Hacker News](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月10日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-11 17:43（北京时间）自动生成。</sub>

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
