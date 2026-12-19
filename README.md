# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.19（周六）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-19-kuaixun.md) · [公众号排版版](daily/2026/2026-12-19-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-19.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月19日 周六
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 6 个 PR、提交 8 次
2. AtomGit-mobile4Harmony 合并 4 个 PR
3. OpenAtomClub 合并 2 个 PR

【海外动态】
4. Anthropic 发布 FlashProve 研究原型
→ Anthropic 发布了 FlashProve 开源研究原型，新增更快证明器、更长上下文和架构隐藏等功能。
5. OpenAI 推出 GPT-Live-1.2 全双工视频功能
→ OpenAI 为 ChatGPT 和 API 增加了全双工视频功能，可实时查看用户分享的内容。

【开源项目】
6. Go开源工具替代OpenAI Skydive
→ 一款约30 MB的Go语言工具，支持实时语音和点击标注，兼容多种大模型。
7. vLLM Ascend 优化 MoE 集群异步负载均衡
→ vLLM Ascend 通过 STAIR 调度、HIXL 原生传输和 ACL 图融合等技术，解决 MoE 负载不均衡问题。
8. Dify：协作工作区
→ Dify是一个协作工作区，支持构建智能体工作流和RAG管道，支持多种模型。
9. LangChain 发布 raven-1 评估模型
→ LangChain 发布了 raven-1 模型，用于评估智能体轨迹，成本仅为 Opus 5.5 的 1/450。
10. gemini-skills：Gemini技能
→ gemini-skills为Gemini API、SDK和模型/代理交互提供技能支持。

【学术前沿】
11. ARC-AGI-3D：3D环境任务执行基准
→ ARC-AGI-3D基准包含12个场景和48个任务，用于评估智能体在3D环境中执行抽象目标任务的能力。
12. ESPA：万亿参数模型个人助手
→ ESPA通过分块输入令牌和跨内存层级分布模型权重，实现了在消费级设备上高效运行大模型。
13. DuplexKV：全双工语音模型KV缓存淘汰
→ DuplexKV分析了全双工语音模型中KV缓存的内容和淘汰策略，以优化内存使用。
14. Google Research 分享 Gemini 数学研究里程碑
→ Google Research 分享了 Gemini 在数论、博弈论等多个数学领域的研究里程碑，助力解决开放性问题。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿
· 12月31日 ICME 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-19-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 6 个 PR、提交 8 次**<br>12月18日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 3 个有人参与开发，共新增 PR 5 个、合并 6 个，提交 8 次，新增代码 2988 行、删除 291 行，3 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**AtomGit-mobile4Harmony 合并 4 个 PR**<br>12月18日，Agent SIG的 AtomGit-mobile4Harmony 仓库新增 PR 2 个、合并 4 个、提交 3 次、新增代码 2511 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/AtomGit-mobile4Harmony)）</sub>

**OpenAtomClub 合并 2 个 PR**<br>12月18日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 2 个、合并 2 个、提交 4 次、新增代码 58 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 海外动态

**Anthropic 发布 FlashProve 研究原型**<br>12月17日，Anthropic 发布了 FlashProve 开源研究原型，新增更快证明器、更长上下文和架构隐藏等功能。<br><sub>（来源：[Anthropic 研究](https://www.anthropic.com/research/progress-on-flashprove)）</sub>

**OpenAI 推出 GPT-Live-1.2 全双工视频功能**<br>12月18日，OpenAI 为 ChatGPT 和 API 增加了全双工视频功能，可实时查看用户分享的内容。<br><sub>（来源：[OpenAI](https://openai.com/index/introducing-gpt-live-1-2)）</sub>

#### 开源项目

**Go开源工具替代OpenAI Skydive**<br>12月18日，一款约30 MB的Go语言工具，支持实时语音和点击标注，兼容多种大模型。<br><sub>（来源：[Hacker News](https://github.com/web-casa/divemakeup)）</sub>

**vLLM Ascend 优化 MoE 集群异步负载均衡**<br>12月18日，vLLM Ascend 通过 STAIR 调度、HIXL 原生传输和 ACL 图融合等技术，解决 MoE 负载不均衡问题。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb)）</sub>

**Dify：协作工作区**<br>12月19日消息，Dify是一个协作工作区，支持构建智能体工作流和RAG管道，支持多种模型。<br><sub>（来源：[GitHub Trending](https://github.com/langgenius/dify)）</sub>

**LangChain 发布 raven-1 评估模型**<br>12月19日，LangChain 发布了 raven-1 模型，用于评估智能体轨迹，成本仅为 Opus 5.5 的 1/450。<br><sub>（来源：[LangChain 博客](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories)）</sub>

**gemini-skills：Gemini技能**<br>12月19日消息，gemini-skills为Gemini API、SDK和模型/代理交互提供技能支持。<br><sub>（来源：[GitHub Trending](https://github.com/google-gemini/gemini-skills)）</sub>

#### 学术前沿

**ARC-AGI-3D：3D环境任务执行基准**<br>12月17日，ARC-AGI-3D基准包含12个场景和48个任务，用于评估智能体在3D环境中执行抽象目标任务的能力。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.28817)）</sub>

**ESPA：万亿参数模型个人助手**<br>12月18日，ESPA通过分块输入令牌和跨内存层级分布模型权重，实现了在消费级设备上高效运行大模型。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.29160)）</sub>

**DuplexKV：全双工语音模型KV缓存淘汰**<br>12月18日，DuplexKV分析了全双工语音模型中KV缓存的内容和淘汰策略，以优化内存使用。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.29415)）</sub>

**Google Research 分享 Gemini 数学研究里程碑**<br>12月19日，Google Research 分享了 Gemini 在数论、博弈论等多个数学领域的研究里程碑，助力解决开放性问题。<br><sub>（来源：[Google Research](https://research.google/blog/mathematical-proof-discovery-with-gemini/)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

**ICME 2027 论文截稿**<br>12月31日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间12月31日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月18日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-19 08:55（北京时间）自动生成。</sub>

## 每周快讯 第 9 期 · 12.07–12.13

> 本期头条：OpenAI 发布 GPT‑6.3 Astra 模型<br>
> 上周 AI 与开源要闻 **24** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W50.md) · [公众号排版版](weekly/2026-W50.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 72 个 PR、提交 61 次](https://osd.openatom.club/)<br>
✨ [hustsync.rs 一周合并 47 个 PR](https://github.com/hust-open-atom-club/hustsync.rs)<br>
✨ [Open-Source-Dashboard 一周合并 6 个 PR](https://github.com/hust-open-atom-club/Open-Source-Dashboard)<br>
✨ [AtomGit-Mobile4Android 一周合并 5 个 PR](https://github.com/hust-open-atom-club/AtomGit-Mobile4Android)

**国内动态**<br>
✨ [中国电信发布Xing4.1-Preview大模型](https://www.ithome.com/1/037/804.htm)<br>
✨ [Kimi K3.1 Pro 在新网络靶场表现媲美 Claude Mythos 5](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)<br>
✨ [智源、北大发布 StreamDLM 模型](https://www.leiphone.com/category/industrynews/KQJfVNKO4tbigD84.html)

**海外动态**<br>
✨ [DeepMind 推出 Gemini Robotics 2.5 模型](https://www.infoq.cn/article/BDDoiabRmViHsqQMrfYD?utm_source=rss&utm_medium=article)<br>
✨ [Meta 发布 Muse Ember 1.1 模型](https://zhidx.com/p/618654.html)<br>
✨ [OpenAI 发布 GPT‑6.3 Astra 模型](https://openai.com/index/introducing-gpt-6-3-astra)

**开源项目**<br>
✨ [icm-architect：将流程设计成 ICM 工作区](https://github.com/RinDig/icm-architect)<br>
✨ [Qwen-SVG：统一多模态语义表示](https://github.com/QwenLM/Qwen-SVG)<br>
✨ [OpenFace：开源 AI 模型的永久归档](https://openface.co/)<br>
✨ [Dify 发布 1.21.0 版本](https://github.com/langgenius/dify/releases/tag/1.21.0)

**学术前沿**<br>
✨ [Theta：首个神经网络权重基础模型](https://weightspacelabs.ai/theta/)<br>
✨ [Coding2Anything：代码即生成接口](https://arxiv.org/abs/2612.11844)<br>
✨ [OpenAI 证明黎曼猜想扩展](https://math.mit.edu/~drew/erh/)

**产业纵横**<br>
✨ [State of AI, 2026](https://openrouter.ai/state-of-ai/2026)<br>
✨ [DeepSeek 估值 2500 亿美元](https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/)

**活动预告**<br>
✨ [ICAPS 2027 论文截稿](https://icaps27.icaps-conference.org/)<br>
✨ [COLING 2027 论文截稿](https://2027.coling-iccl.org/)<br>
✨ [NAACL 2027 论文截稿](https://2027.naacl.org/)<br>
✨ [ICME 2027 论文截稿](https://2027.ieeeicme.org/)<br>
✨ [ACL 2027 论文截稿](https://2027.aclweb.org/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
