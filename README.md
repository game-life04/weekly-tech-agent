# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.03（周四）

> 今日 AI 与开源要闻 **18** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-03-kuaixun.md) · [公众号排版版](daily/2026/2026-12-03-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-03.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月3日 周四
今日 AI 与开源要闻 18 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 7 个 PR、提交 19 次
2. OpenAtomClub 合并 6 个 PR
3. pwn.hust.college 新增 1 个 PR

【国内动态】
4. Motubrain 2.0 全家桶开源
→ Motubrain 2.0 开源 20B 与 8B 模型权重、代码及推理工具，启动千小时真机数据开源计划。
5. 千诀 PoliAct 登顶具身智能榜单
→ 千诀 PoliAct 登顶长程任务榜单，跑通具身智能第三条路。

【海外动态】
6. Cloudflare开源Clairic模型
→ Cloudflare将Clairic和Clairic-flash模型转为开源权重，并宣布成为Workers AI超级智能团队。
7. Amazon发布Ergo开源模型
→ Amazon Frontier Model Research发布了Ergo，这是一个面向软件工程和智能体工作流的快速且低成本的前沿开源模型。
8. Mistral 引入生成式 AI 内容检测
→ Mistral 在产品中引入生成式输出标记和检测，结合水印和元数据识别 AI 内容。
9. 亚马逊云科技发布开源模型 Amazon Ergo
→ 亚马逊云科技发布首个开源前沿模型 Amazon Ergo，采用 1.1T MoE 架构，上下文窗口 100 万 Token。

【开源项目】
10. vLLM 支持 Amazon Ergo
→ vLLM 宣布对 Amazon Ergo 提供零日支持，覆盖多种硬件平台。
11. transformers v5.25.0 发布
→ transformers v5.25.0 版本发布，新增 Amazon Ergo 模型支持。
12. Google DeepMind 开源 CellGemma 模型
→ Google DeepMind 发布 Gemma 系列新模型 CellGemma，用于预测细胞对药物的反应。
13. 百度开源 Unlimited SVG 模型
→ 百度开源 Unlimited SVG，可将任何图片重绘成可编辑的 SVG 矢量图。
14. Amazon-FMR/Ergo：文本生成模型
→ Amazon-FMR/Ergo是一个文本生成模型，许可证为other。

【学术前沿】
15. Mistral AI 推出无损水印方法 Keyrings
→ Mistral AI 推出 Keyrings 无损水印方法和 TextOrca 检测器，在推测解码下运行。
16. Freehand：通用智能体框架
→ 论文提出Freehand框架，仅赋予模型外壳、内存和计时器，让其自主决策，实验显示其表现更优且成本更低。
17. Ai2 发布 MolmoWeb 2 视觉网页智能体
→ Ai2 发布 MolmoWeb 2，支持长程浏览任务，开源 4B 至 27B 模型权重。
18. AgentDoG2：长时任务风险对齐框架
→ 论文提出了AgentDoG2框架，用于评估和缓解长时任务智能体中的新兴安全风险，速度比AgentDoG1.5快近100倍。

【活动预告】
· 12月3日 EuroVis 2027 论文截稿
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-03-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 7 个 PR、提交 19 次**<br>12月2日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 6 个有人参与开发，共新增 PR 12 个、合并 7 个，提交 19 次，新增代码 277 行、删除 47 行，4 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 6 个 PR**<br>12月2日，数字基础设施维护 SIG的 OpenAtomClub 仓库新增 PR 6 个、合并 6 个、提交 18 次、新增代码 275 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

**pwn.hust.college 新增 1 个 PR**<br>12月2日，pwn.hust.college SIG的 pwn.hust.college 仓库新增 PR 1 个，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwn.hust.college)）</sub>

#### 国内动态

**Motubrain 2.0 全家桶开源**<br>12月2日，Motubrain 2.0 开源 20B 与 8B 模型权重、代码及推理工具，启动千小时真机数据开源计划。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/02/other/admin/126202/motubrain-2-0-%e5%85%a8%e5%ae%b6%e6%a1%b6%e5%bc%80%e6%ba%90%ef%bc%8c%e6%a8%a1%e5%9e%8b%e3%80%81%e6%95%b0%e6%8d%ae%e3%80%81%e4%bb%a3%e7%a0%81%e3%80%81%e8%ae%ad%e7%bb%83%e7%bb%8f%e9%aa%8c%e4%b8%80/)）</sub>

**千诀 PoliAct 登顶具身智能榜单**<br>12月2日，千诀 PoliAct 登顶长程任务榜单，跑通具身智能第三条路。<br><sub>（来源：[雷峰网](https://www.leiphone.com/category/ai/mS9o3cNHf8D5m5Tb.html)）</sub>

#### 海外动态

**Cloudflare开源Clairic模型**<br>12月1日，Cloudflare将Clairic和Clairic-flash模型转为开源权重，并宣布成为Workers AI超级智能团队。<br><sub>（来源：[Hacker News](https://blog.cloudflare.com/open-clairic/)）</sub>

**Amazon发布Ergo开源模型**<br>12月2日，Amazon Frontier Model Research发布了Ergo，这是一个面向软件工程和智能体工作流的快速且低成本的前沿开源模型。<br><sub>（来源：[Hacker News](https://www.aboutamazon.com/amazon-ergo)）</sub>

**Mistral 引入生成式 AI 内容检测**<br>12月2日，Mistral 在产品中引入生成式输出标记和检测，结合水印和元数据识别 AI 内容。<br><sub>（来源：[Mistral AI](https://mistral.ai/news/content-authenticity/)）</sub>

**亚马逊云科技发布开源模型 Amazon Ergo**<br>12月2日，亚马逊云科技发布首个开源前沿模型 Amazon Ergo，采用 1.1T MoE 架构，上下文窗口 100 万 Token。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/514404.html)）</sub>

#### 开源项目

**vLLM 支持 Amazon Ergo**<br>12月1日，vLLM 宣布对 Amazon Ergo 提供零日支持，覆盖多种硬件平台。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-01-amazon-ergo)）</sub>

**transformers v5.25.0 发布**<br>12月2日，transformers v5.25.0 版本发布，新增 Amazon Ergo 模型支持。<br><sub>（来源：[GitHub 版本发布](https://github.com/huggingface/transformers/releases/tag/v5.25.0)）</sub>

**Google DeepMind 开源 CellGemma 模型**<br>12月2日，Google DeepMind 发布 Gemma 系列新模型 CellGemma，用于预测细胞对药物的反应。<br><sub>（来源：[开源中国](https://www.oschina.net/news/504003/google-deepmind-cellgemma)）</sub>

**百度开源 Unlimited SVG 模型**<br>12月2日，百度开源 Unlimited SVG，可将任何图片重绘成可编辑的 SVG 矢量图。<br><sub>（来源：[开源中国](https://www.oschina.net/news/504000)）</sub>

**Amazon-FMR/Ergo：文本生成模型**<br>12月3日消息，Amazon-FMR/Ergo是一个文本生成模型，许可证为other。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/Amazon-FMR/Ergo)）</sub>

#### 学术前沿

**Mistral AI 推出无损水印方法 Keyrings**<br>12月2日，Mistral AI 推出 Keyrings 无损水印方法和 TextOrca 检测器，在推测解码下运行。<br><sub>（来源：[Mistral AI](https://mistral.ai/news/keyrings-textorca-watermark/)）</sub>

**Freehand：通用智能体框架**<br>12月2日，论文提出Freehand框架，仅赋予模型外壳、内存和计时器，让其自主决策，实验显示其表现更优且成本更低。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.02442)）</sub>

**Ai2 发布 MolmoWeb 2 视觉网页智能体**<br>12月2日，Ai2 发布 MolmoWeb 2，支持长程浏览任务，开源 4B 至 27B 模型权重。<br><sub>（来源：[Hugging Face 博客](https://huggingface.co/blog/allenai/molmoweb2)）</sub>

**AgentDoG2：长时任务风险对齐框架**<br>12月3日消息，论文提出了AgentDoG2框架，用于评估和缓解长时任务智能体中的新兴安全风险，速度比AgentDoG1.5快近100倍。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2611.41434)）</sub>

### 活动预告

**EuroVis 2027 论文截稿**<br>12月3日，Eurographics Conference on Visualization（EuroVis 2027，CCF-B 类，图形学与多媒体）Full papers的论文提交截止时间为北京时间12月3日 19:59，摘要截止时间为11月24日 19:59。会议将于 May 31-June 4, 2027 在 Stuttgart, Germany 举行。<br><sub>（来源：[会议官网](https://eurovis27.github.io/web/)）</sub>

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月2日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-03 01:02（北京时间）自动生成。</sub>

## 每周快讯 第 7 期 · 11.23–11.29

> 本期头条：OpenAI GPT-6展现内在蛋白质设计能力<br>
> 上周 AI 与开源要闻 **24** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W48.md) · [公众号排版版](weekly/2026-W48.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 30 个 PR、提交 43 次](https://osd.openatom.club/)<br>
✨ [homebrew-tap 一周合并 15 个 PR](https://github.com/hust-open-atom-club/homebrew-tap)<br>
✨ [TranslateProject 一周合并 6 个 PR](https://github.com/hust-open-atom-club/TranslateProject)<br>
✨ [AtomGit-Mobile4Android 一周合并 3 个 PR](https://github.com/hust-open-atom-club/AtomGit-Mobile4Android)<br>
✨ [atomgit-cli 发布 v0.7.5](https://github.com/hust-open-atom-club/atomgit-cli/releases/tag/v0.7.5)

**国内动态**<br>
✨ [智谱AI发布GLM-5.4首个循环Transformer](https://z.ai/blog/glm-5.4)<br>
✨ [蚂蚁开源Ling-3.2-air模型](https://www.ithome.com/1/031/426.htm)<br>
✨ [蚂蚁开源LingBot-Map跨任务空间记忆基模](https://www.qbitai.com/2026/11/513227.html)<br>
✨ [豆包工作接入剪映官方插件](https://zhidx.com/p/615139.html)<br>
✨ [月之暗面向科学家提供最高2万美元Kimi API额度](https://www.solidot.org/story?sid=86015)

**海外动态**<br>
✨ [Shirudo开源运行时帮助保护Linux系统](https://openai.com/index/introducing-shirudo)

**开源项目**<br>
✨ [MoRI UMBP在NVMe上运行智能体KV缓存](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)<br>
✨ [llama.cpp发布1.1.0版本](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.0)<br>
✨ [llama-cpp-rdna-boosts 优化 AMD 显卡推理](https://devnull.land/amd-specific-llama-cpp)<br>
✨ [llm.asm 实现 Qwen3-0.6B 推理](https://github.com/alesha-pro/llm.asm)

**学术前沿**<br>
✨ [OpenAI提出衡量AI进展的新指标Perplexity](https://openai.com/index/perplexity-and-intelligence)<br>
✨ [OpenAI GPT-6展现内在蛋白质设计能力](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities)<br>
✨ [Google 发布 Cogentic 研究论文](https://github.com/google-research/google-research/tree/master/cogentic_research_papers)

**产业纵横**<br>
✨ [MiniMax内部模型MIM破译密码学悬案](https://www.leiphone.com/category/yanxishe/T2xmmiMAC6WbuuCM.html)

**活动预告**<br>
✨ [EuroVis 2027 论文截稿](https://eurovis27.github.io/web/)<br>
✨ [AAMAS 2027 论文截稿](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)<br>
✨ [ICAPS 2027 论文截稿](https://icaps27.icaps-conference.org/)<br>
✨ [COLING 2027 论文截稿](https://2027.coling-iccl.org/)<br>
✨ [NAACL 2027 论文截稿](https://2027.naacl.org/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
