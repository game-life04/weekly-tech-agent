# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.22（周二）

> 今日 AI 与开源要闻 **15** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-22-kuaixun.md) · [公众号排版版](daily/2026/2026-12-22-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-22.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月22日 周二
今日 AI 与开源要闻 15 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 5 个 PR、提交 4 次
2. AtomGit-Mobile4Android 合并 2 个 PR
3. pwn.hust.college 合并 1 个 PR

【海外动态】
4. Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6
→ Anthropic 推出两款更智能的模型，Opus 5.6 在复杂编程和 3D 设计方面表现更强，Sonnet 5.6 提升了日常报告和代码修复的质量。
5. OpenAI 推出 Voyager 计划
→ OpenAI 新的 Voyager 计划为公司和研究机构提供 AI 能力飞跃，以解决长期问题和实现不可能的结果。
6. Anthropic 开源 Rattle 语言
→ Anthropic 开源 Rattle 语言，旨在通过数学证明确保 AI 生成的代码从源码到处理器字节都严格正确。

【开源项目】
7. NOCA：桌面浏览器终端工作流代理
→ NVIDIA 开放计算机代理 NOCA 是一个用于桌面、浏览器和终端工作流的计算机使用代理和 CLI。
8. garak：LLM 漏洞扫描器
→ garak 是一个 LLM 漏洞扫描器，用于检测大语言模型的安全漏洞。
9. jcode：高性能编码代理框架
→ jcode 是一个用 Rust 编写的高性能编码代理框架，专为重型多代理开发工作流设计。
10. omega：自主 AI 代理框架
→ omega 是下一代开源框架，用于长期运行、自我改进的自主 AI 代理和代理团队。
11. agent-governance-toolkit：AI 代理治理工具包
→ AI Agent Governance Toolkit 提供策略执行、零信任身份、执行沙箱和可靠性工程功能。

【学术前沿】
12. GPT-Ada 帮助物理学家解决长期问题
→ 物理学家利用 GPT-Ada 模型加速宇宙建模，并更接近实时模拟标准模型。
13. Web2LongTraj：长时序智能体轨迹数据集
→ Web2LongTraj 通过挖掘自然网页语料构建了源 grounded 的智能体轨迹，生成了超过 10.6B 的 token。
14. Recurva：递归自改进算法
→ Recurva 提出了一种算法无关的嵌套循环协议来实现显式递归自改进，通过模块化层分离可见反馈和密封评估。
15. 递归任务演化：终端智能体任务构建
→ 递归任务演化利用模型在现有任务上的尝试来决定构建下一个任务，在 Terminal-Bench 2.1 上提升了 pass@1。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿
· 12月31日 ICME 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-22-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 5 个 PR、提交 4 次**<br>12月21日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 2 个有人参与开发，共新增 PR 7 个、合并 5 个，提交 4 次，新增代码 1333 行、删除 159 行，2 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**AtomGit-Mobile4Android 合并 2 个 PR**<br>12月21日，Agent SIG的 AtomGit-Mobile4Android 仓库新增 PR 2 个、合并 2 个、提交 2 次、新增代码 1164 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/AtomGit-Mobile4Android)）</sub>

**pwn.hust.college 合并 1 个 PR**<br>12月21日，pwn.hust.college SIG的 pwn.hust.college 仓库新增 PR 1 个、合并 1 个、提交 2 次、新增代码 169 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwn.hust.college)）</sub>

#### 海外动态

**Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6**<br>12月21日，Anthropic 推出两款更智能的模型，Opus 5.6 在复杂编程和 3D 设计方面表现更强，Sonnet 5.6 提升了日常报告和代码修复的质量。<br><sub>（来源：[Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)）</sub>

**OpenAI 推出 Voyager 计划**<br>12月21日，OpenAI 新的 Voyager 计划为公司和研究机构提供 AI 能力飞跃，以解决长期问题和实现不可能的结果。<br><sub>（来源：[OpenAI](https://openai.com/index/voyager)）</sub>

**Anthropic 开源 Rattle 语言**<br>12月21日，Anthropic 开源 Rattle 语言，旨在通过数学证明确保 AI 生成的代码从源码到处理器字节都严格正确。<br><sub>（来源：[InfoQ 中文](https://www.infoq.cn/article/JEybc1fjWUhsmVKiNw7Z?utm_source=rss&utm_medium=article)）</sub>

#### 开源项目

**NOCA：桌面浏览器终端工作流代理**<br>12月21日，NVIDIA 开放计算机代理 NOCA 是一个用于桌面、浏览器和终端工作流的计算机使用代理和 CLI。<br><sub>（来源：[GitHub Trending](https://github.com/NVIDIA/NOCA)）</sub>

**garak：LLM 漏洞扫描器**<br>12月22日消息，garak 是一个 LLM 漏洞扫描器，用于检测大语言模型的安全漏洞。<br><sub>（来源：[GitHub Trending](https://github.com/NVIDIA/garak)）</sub>

**jcode：高性能编码代理框架**<br>12月22日消息，jcode 是一个用 Rust 编写的高性能编码代理框架，专为重型多代理开发工作流设计。<br><sub>（来源：[GitHub Trending](https://github.com/1jehuang/jcode)）</sub>

**omega：自主 AI 代理框架**<br>12月22日消息，omega 是下一代开源框架，用于长期运行、自我改进的自主 AI 代理和代理团队。<br><sub>（来源：[GitHub 新项目](https://github.com/future-agi/omega)）</sub>

**agent-governance-toolkit：AI 代理治理工具包**<br>12月22日消息，AI Agent Governance Toolkit 提供策略执行、零信任身份、执行沙箱和可靠性工程功能。<br><sub>（来源：[GitHub Trending](https://github.com/microsoft/agent-governance-toolkit)）</sub>

#### 学术前沿

**GPT-Ada 帮助物理学家解决长期问题**<br>12月21日，物理学家利用 GPT-Ada 模型加速宇宙建模，并更接近实时模拟标准模型。<br><sub>（来源：[OpenAI](https://openai.com/index/gpt-ada-physics)）</sub>

**Web2LongTraj：长时序智能体轨迹数据集**<br>12月22日消息，Web2LongTraj 通过挖掘自然网页语料构建了源 grounded 的智能体轨迹，生成了超过 10.6B 的 token。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.29491)）</sub>

**Recurva：递归自改进算法**<br>12月22日消息，Recurva 提出了一种算法无关的嵌套循环协议来实现显式递归自改进，通过模块化层分离可见反馈和密封评估。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.29132)）</sub>

**递归任务演化：终端智能体任务构建**<br>12月22日消息，递归任务演化利用模型在现有任务上的尝试来决定构建下一个任务，在 Terminal-Bench 2.1 上提升了 pass\@1。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.10994)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

**ICME 2027 论文截稿**<br>12月31日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间12月31日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月21日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-22 09:24（北京时间）自动生成。</sub>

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
