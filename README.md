# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.18（周五）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-18-kuaixun.md) · [公众号排版版](daily/2026/2026-12-18-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-18.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月18日 周五
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 3 个 PR、提交 7 次
2. pwn.hust.college 合并 1 个 PR
3. hustmirror-cli 合并 1 个 PR

【国内动态】
4. 擎羽科技发布 36B 具身模型 Fi-1
→ 擎羽科技发布 36B 参数具身模型 Fi-1-Preview，支持跨本体零样本泛化。

【海外动态】
5. Mistral AI 发布 NemoChonks 模型
→ Mistral AI 发布 NemoChonks，包含 Mistral 5 Nano 和 Flash 两款超高效开源模型。
6. Google DeepMind 发布 Gemini Live 1
→ Google DeepMind 发布 Gemini Live 1 和 Gemini Live Duplex 1，支持实时音频和视频对话。

【开源项目】
7. llama.cpp 发布 1.2.0 版本
→ llama.cpp v1.2.0 添加 clef-2、Cohere Transcribe 2.0 等新功能。
8. SirilLM/siri-llm
→ SirilLM 项目允许用户将 Siri 的通用问答和画图功能替换为自定义的大模型。
9. lymvista/DeskDive：开源 Rust 录屏工具
→ DeskDive 是一个开源的 ~17 MB Rust 录屏替代品，支持 Linux、Windows 和 macOS，录制延迟低于 6 ms。
10. truefoundry/trueforge：开源智能体运行时层
→ trueforge 是一个开源智能体运行时层，将 LLM 转化为可工作的智能体。

【学术前沿】
11. AI 动摇了数十年的有效问题解决研究
→ NeurIPS 2026 教育专题演讲指出，AI 的训练方式与生物学、艺术和工业设计中的问题解决研究相矛盾。
12. 开源 AI 系统解决量子物理难题
→ 开源 AI 系统在三个月内解决 2800 多个开放问题，包括量子纠缠和 Fredkin 门等猜想。
13. 当前关注点何在？
→ 研究构建了 40,375 轮真实基准，测试模型预测用户关注点的能力，发现当前模型表现不佳。
14. CAMEL Framework：智能体系统与应用的扩展
→ CAMEL 框架基于可演化性、可扩展性等原则构建，提供模块化组件，在 30 多个基准上验证了有效性。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿
· 12月31日 ICME 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-18-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 3 个 PR、提交 7 次**<br>12月17日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 3 个有人参与开发，共新增 PR 2 个、合并 3 个，提交 7 次，新增代码 591 行、删除 75 行，4 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**pwn.hust.college 合并 1 个 PR**<br>12月17日，pwn.hust.college SIG的 pwn.hust.college 仓库新增 PR 1 个、合并 1 个、提交 5 次、新增代码 472 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwn.hust.college)）</sub>

**hustmirror-cli 合并 1 个 PR**<br>12月17日，HUST OS Infra SIG的 hustmirror-cli 仓库合并 1 个、提交 1 次、新增代码 117 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hustmirror-cli)）</sub>

#### 国内动态

**擎羽科技发布 36B 具身模型 Fi-1**<br>12月17日，擎羽科技发布 36B 参数具身模型 Fi-1-Preview，支持跨本体零样本泛化。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/517829.html)）</sub>

#### 海外动态

**Mistral AI 发布 NemoChonks 模型**<br>12月17日，Mistral AI 发布 NemoChonks，包含 Mistral 5 Nano 和 Flash 两款超高效开源模型。<br><sub>（来源：[Mistral AI](https://mistral.ai/news/mistral-5/)）</sub>

**Google DeepMind 发布 Gemini Live 1**<br>12月17日，Google DeepMind 发布 Gemini Live 1 和 Gemini Live Duplex 1，支持实时音频和视频对话。<br><sub>（来源：[Google DeepMind](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)）</sub>

#### 开源项目

**llama.cpp 发布 1.2.0 版本**<br>12月16日，llama.cpp v1.2.0 添加 clef-2、Cohere Transcribe 2.0 等新功能。<br><sub>（来源：[GitHub 版本发布](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0)）</sub>

**SirilLM/siri-llm**<br>12月18日消息，SirilLM 项目允许用户将 Siri 的通用问答和画图功能替换为自定义的大模型。<br><sub>（来源：[GitHub 新项目](https://github.com/SirilLM/siri-llm)）</sub>

**lymvista/DeskDive：开源 Rust 录屏工具**<br>12月18日消息，DeskDive 是一个开源的 \~17 MB Rust 录屏替代品，支持 Linux、Windows 和 macOS，录制延迟低于 6 ms。<br><sub>（来源：[GitHub 新项目](https://github.com/lymvista/DeskDive)）</sub>

**truefoundry/trueforge：开源智能体运行时层**<br>12月18日消息，trueforge 是一个开源智能体运行时层，将 LLM 转化为可工作的智能体。<br><sub>（来源：[GitHub Trending](https://github.com/truefoundry/trueforge)）</sub>

#### 学术前沿

**AI 动摇了数十年的有效问题解决研究**<br>12月17日，NeurIPS 2026 教育专题演讲指出，AI 的训练方式与生物学、艺术和工业设计中的问题解决研究相矛盾。<br><sub>（来源：[Hacker News](https://www.fast.ai/posts/2026-12-09-problem-finding/)）</sub>

**开源 AI 系统解决量子物理难题**<br>12月17日，开源 AI 系统在三个月内解决 2800 多个开放问题，包括量子纠缠和 Fredkin 门等猜想。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/517821.html)）</sub>

**当前关注点何在？**<br>12月18日消息，研究构建了 40,375 轮真实基准，测试模型预测用户关注点的能力，发现当前模型表现不佳。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.11568)）</sub>

**CAMEL Framework：智能体系统与应用的扩展**<br>12月18日消息，CAMEL 框架基于可演化性、可扩展性等原则构建，提供模块化组件，在 30 多个基准上验证了有效性。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.18082)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

**ICME 2027 论文截稿**<br>12月31日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间12月31日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月17日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-18 06:48（北京时间）自动生成。</sub>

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
