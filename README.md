# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.20（周日）

> 今日 AI 与开源要闻 **15** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-20-kuaixun.md) · [公众号排版版](daily/2026/2026-12-20-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-20.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月20日 周日
今日 AI 与开源要闻 15 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 3 个 PR、提交 5 次
2. hust-mirrors 合并 2 个 PR
3. AtomGit-Mobile4Android 合并 1 个 PR

【海外动态】
4. OpenAI 介绍 ChatGPT 智能界面构建技术
→ OpenAI 介绍了 ChatGPT 智能界面的构建技术，包括新的响应格式、服务器端编译器和客户端运行时。
5. Anthropic 提供 1 亿美元验证 AI 生成的生物学猜想
→ Anthropic 的 Claude AI 智能体生成了数万个新生物学假说，并提供最高 1 亿美元资金支持独立研究人员验证。
6. Google DeepMind发布Gemini Helium模型
→ Google DeepMind推出Gemini Helium模型，旨在低延迟和低成本下提供更强的性能，帮助用户更快完成复杂编码和多步骤工作流。

【开源项目】
7. chonk.cpp优化MoE模型推理
→ chonk.cpp通过CUDA扩展优化了MoE模型推理，在RTX 3090上实现了高吞吐量，支持稀疏混合专家模型。
8. cinetic生成电影级launch影片
→ cinetic是一个通过代码生成电影级launch影片和动态设计的工具，由你的编码代理导演。
9. bob为AI代理构建3D引擎
→ bob是一个专为AI代理构建的3D建模和光线追踪引擎，速度比Blender快497倍。
10. anarlog提供本地优先AI笔记本
→ anarlog是一个本地优先的开源AI笔记本，支持BYOK和原生Rust/GPUI，用于私人会议。
11. opentv提供可remix短视频模板
→ opentv提供了200+个可remix的短视频和动态漫画模板，支持本地低成本模型，专为Claude Code等编码代理设计。

【学术前沿】
12. Apple 研究纯语音语言模型的缩放规律
→ 研究纯语音语言模型的缩放规律，探索其在计算资源上的表现与文本语言模型的对比。
13. ArtRL在线自适应重写任务
→ ArtRL提出在线自适应重写任务的范式，通过动态调整训练任务难度，在Terminal-Bench 2.1上显著提升了模型性能。
14. SWE-Quant评测量化金融任务
→ SWE-Quant构建了包含200个真实任务的基准，评测发现即使是最强的前沿模型也仅能解决不到60%的任务。
15. Omni-PsyBench 评测多会话咨询能力
→ Omni-PsyBench构建了中文多会话认知行为疗法基准，评测发现前沿模型共情得分高但CBT技能得分低。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿
· 12月31日 ICME 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-20-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 3 个 PR、提交 5 次**<br>12月19日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 4 个有人参与开发，共新增 PR 2 个、合并 3 个，提交 5 次，新增代码 3472 行、删除 1342 行，5 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**hust-mirrors 合并 2 个 PR**<br>12月19日，HUST OS Infra SIG的 hust-mirrors 仓库新增 PR 1 个、合并 2 个、提交 2 次、新增代码 238 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hust-mirrors)）</sub>

**AtomGit-Mobile4Android 合并 1 个 PR**<br>12月19日，Agent SIG的 AtomGit-Mobile4Android 仓库合并 1 个、提交 1 次、新增代码 956 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/AtomGit-Mobile4Android)）</sub>

#### 海外动态

**OpenAI 介绍 ChatGPT 智能界面构建技术**<br>12月18日，OpenAI 介绍了 ChatGPT 智能界面的构建技术，包括新的响应格式、服务器端编译器和客户端运行时。<br><sub>（来源：[OpenAI](https://openai.com/index/how-we-built-intelligent-ui)）</sub>

**Anthropic 提供 1 亿美元验证 AI 生成的生物学猜想**<br>12月18日，Anthropic 的 Claude AI 智能体生成了数万个新生物学假说，并提供最高 1 亿美元资金支持独立研究人员验证。<br><sub>（来源：[Solidot](https://www.solidot.org/story?sid=86206)）</sub>

**Google DeepMind发布Gemini Helium模型**<br>12月19日，Google DeepMind推出Gemini Helium模型，旨在低延迟和低成本下提供更强的性能，帮助用户更快完成复杂编码和多步骤工作流。<br><sub>（来源：[Hacker News](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)）</sub>

#### 开源项目

**chonk.cpp优化MoE模型推理**<br>12月19日，chonk.cpp通过CUDA扩展优化了MoE模型推理，在RTX 3090上实现了高吞吐量，支持稀疏混合专家模型。<br><sub>（来源：[Hacker News](https://github.com/V3sr/chonk.cpp)）</sub>

**cinetic生成电影级launch影片**<br>12月20日消息，cinetic是一个通过代码生成电影级launch影片和动态设计的工具，由你的编码代理导演。<br><sub>（来源：[GitHub Trending](https://github.com/Leonxlnx/cinetic)）</sub>

**bob为AI代理构建3D引擎**<br>12月20日消息，bob是一个专为AI代理构建的3D建模和光线追踪引擎，速度比Blender快497倍。<br><sub>（来源：[GitHub 新项目](https://github.com/Bndrwe/bob)）</sub>

**anarlog提供本地优先AI笔记本**<br>12月20日消息，anarlog是一个本地优先的开源AI笔记本，支持BYOK和原生Rust/GPUI，用于私人会议。<br><sub>（来源：[GitHub Trending](https://github.com/fastrepl/anarlog)）</sub>

**opentv提供可remix短视频模板**<br>12月20日消息，opentv提供了200+个可remix的短视频和动态漫画模板，支持本地低成本模型，专为Claude Code等编码代理设计。<br><sub>（来源：[GitHub 新项目](https://github.com/nexu-io/opentv)）</sub>

#### 学术前沿

**Apple 研究纯语音语言模型的缩放规律**<br>12月18日，研究纯语音语言模型的缩放规律，探索其在计算资源上的表现与文本语言模型的对比。<br><sub>（来源：[Apple 机器学习研究](https://machinelearning.apple.com/research/scaling-laws-speech-models)）</sub>

**ArtRL在线自适应重写任务**<br>12月20日消息，ArtRL提出在线自适应重写任务的范式，通过动态调整训练任务难度，在Terminal-Bench 2.1上显著提升了模型性能。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.21970)）</sub>

**SWE-Quant评测量化金融任务**<br>12月20日消息，SWE-Quant构建了包含200个真实任务的基准，评测发现即使是最强的前沿模型也仅能解决不到60%的任务。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.21946)）</sub>

**Omni-PsyBench 评测多会话咨询能力**<br>12月20日消息，Omni-PsyBench构建了中文多会话认知行为疗法基准，评测发现前沿模型共情得分高但CBT技能得分低。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.28948)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

**ICME 2027 论文截稿**<br>12月31日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间12月31日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月19日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-20 06:07（北京时间）自动生成。</sub>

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
