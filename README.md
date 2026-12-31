# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.31（周四）

> 今日 AI 与开源要闻 **20** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-31-kuaixun.md) · [公众号排版版](daily/2026/2026-12-31-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-31.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月31日 周四
今日 AI 与开源要闻 20 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 7 个 PR、提交 12 次
2. OpenAtomClub 合并 3 个 PR
3. 新仓库 claude-pr-detector 合并 2 个 PR

【国内动态】
4. 突发！Gemini 4代码圣诞被盗，谷歌拉响最高警报
→ 北京时间12月29日晚22:00，谷歌摆出了两副面孔：对普通用户，官博风轻云淡地说「产品与业务继续照常运行」仿佛没啥事，转头却向美国证监会拉响公司史上头一回最高级别安全事故警报…
5. 突发，谷歌承认两款Gemini最强模型代码被盗！AI格局恐遭黑客颠覆
→ 就在今天，谷歌紧急发公告承认，自家两款大模型Gemini 4 Carbon和Gemini 4 Hydrogen，竟被人黑进系统直接拷走了代码副本。

【海外动态】
6. Marlin-4B 模型
→ Marlin-4B 模型在 115T/s 下击败 Mistral 24B 和 Gemma 12B。
7. The latest AI news we announced in December 2026
→ Here are Google’s latest AI updates from December 2026。
8. Anthropic 是一家糟糕的公司
→ Anthropic 在圣诞节后因小公司升级账户而暂停其服务。
9. Datasette video advent calendar retrospective
→ From December 1st to 25th I published a short daily video illustrating one of the features that we added to the Dataset…
10. 2026 Interconnects year in review
→ Four years writing every week about AI.
11. LLMs 工作原理直观指南
→ 通过直观的视觉指南解释大语言模型如何预测下一个词。

【开源项目】
12. 谷歌承认云端测试环境被入侵，两款 Gemini 模型代码在圣诞期间被窃
→ 谷歌今天发布官方公告，称 12 月 24 日和 25 日，旗下一个托管 Gemini 模型的独立云端测试环境被入侵。攻击者利用一处涉及员工身份凭证的漏洞，取得两款模型的代码副本：Gemini 4 Hydrogen 与 Gemini 4 C…
13. QwenLM/qwen-code v0.35.0
→ 次版本更新。
14. shinyobjectz/raea
→ 在本地 GPU 上渲染视频、3D 和游戏的 TypeScript 引擎。
15. xorbitsai/inference v5.2.0
→ 次版本更新。
16. SandAI-org/MAGI-2
→ MAGI-2 的开源权重音频视频生成模型推理代码。

【学术前沿】
17. YiMu: Direct Your Avatar in Real Time with Versatile Control
→ Interactive video generation requires models to respond to a sequence of control signals while maintaining temporal coh…
18. When Agents Can Rewrite Model Weights
→ Recent gains on maths benchmarks suggest that agents might improve a model's reasoning by editing its weights without g…
19. HyperCLOVA X OMNI: Orchestrating Helpful and Reliable Agents for Real-World Ser…
→ We present HyperCLOVA X OMNI, a multimodal model built to work as an agent on real-world services. It takes text, image…
20. Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop a…
→ We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward d…

【活动预告】
· 1月5日 ACL 2027 论文截稿
· 1月11日 ICME 2027 论文截稿
· 1月12日 IJCAI 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-31-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 7 个 PR、提交 12 次**<br>12月30日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 128 个仓库中有 4 个有人参与开发，共新增 PR 5 个、合并 7 个，提交 12 次，新增代码 3932 行、删除 219 行，4 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 3 个 PR**<br>12月30日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 1 个、合并 3 个、提交 4 次、新增代码 3 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

**新仓库 claude-pr-detector 合并 2 个 PR**<br>12月30日，Agent SIG的 claude-pr-detector 仓库于12月30日新建（Advisory GitHub Action for Claude Code and Anthropic model disclosures and style signals in pull re…），当天新增 PR 2 个、合并 2 个、提交 7 次、新增代码 2487 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/claude-pr-detector)）</sub>

#### 国内动态

**突发！Gemini 4代码圣诞被盗，谷歌拉响最高警报**<br>12月31日，北京时间12月29日晚22:00，谷歌摆出了两副面孔：对普通用户，官博风轻云淡地说「产品与业务继续照常运行」仿佛没啥事，转头却向美国证监会拉响公司史上头一回最高级别安全事故警报…<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/31/other/admin/130550/%e7%aa%81%e5%8f%91%ef%bc%81gemini-4%e4%bb%a3%e7%a0%81%e5%9c%a3%e8%af%9e%e8%a2%ab%e7%9b%97%ef%bc%8c%e8%b0%b7%e6%ad%8c%e6%8b%89%e5%93%8d%e6%9c%80%e9%ab%98%e8%ad%a6%e6%8a%a5/)）</sub>

**突发，谷歌承认两款Gemini最强模型代码被盗！AI格局恐遭黑客颠覆**<br>12月31日，就在今天，谷歌紧急发公告承认，自家两款大模型Gemini 4 Carbon和Gemini 4 Hydrogen，竟被人黑进系统直接拷走了代码副本。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/31/other/admin/130539/%e7%aa%81%e5%8f%91%ef%bc%8c%e8%b0%b7%e6%ad%8c%e6%89%bf%e8%ae%a4%e4%b8%a4%e6%ac%begemini%e6%9c%80%e5%bc%ba%e6%a8%a1%e5%9e%8b%e4%bb%a3%e7%a0%81%e8%a2%ab%e7%9b%97%ef%bc%81ai%e6%a0%bc%e5%b1%80%e6%81%90/)）</sub>

#### 海外动态

**Marlin-4B 模型**<br>12月29日，Marlin-4B 模型在 115T/s 下击败 Mistral 24B 和 Gemma 12B。<br><sub>（来源：[Hacker News](https://github.com/simeronAI/marlin)）</sub>

**The latest AI news we announced in December 2026**<br>12月29日，Here are Google’s latest AI updates from December 2026。<br><sub>（来源：[Google AI](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)）</sub>

**Anthropic 是一家糟糕的公司**<br>12月30日，Anthropic 在圣诞节后因小公司升级账户而暂停其服务。<br><sub>（来源：[Hacker News](https://osano.ai/words/anthropic-is-evil)）</sub>

**Datasette video advent calendar retrospective**<br>12月30日，From December 1st to 25th I published a short daily video illustrating one of the features that we added to the Dataset…<br><sub>（来源：[Simon Willison](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/)）</sub>

**2026 Interconnects year in review**<br>12月30日，Four years writing every week about AI.<br><sub>（来源：[Interconnects](https://www.interconnects.ai/p/2026-interconnects-year-in-review)）</sub>

**LLMs 工作原理直观指南**<br>12月31日，通过直观的视觉指南解释大语言模型如何预测下一个词。<br><sub>（来源：[Hacker News](https://www.jonathanlhuang.com/llms/)）</sub>

#### 开源项目

**谷歌承认云端测试环境被入侵，两款 Gemini 模型代码在圣诞期间被窃**<br>12月30日，谷歌今天发布官方公告，称 12 月 24 日和 25 日，旗下一个托管 Gemini 模型的独立云端测试环境被入侵。攻击者利用一处涉及员工身份凭证的漏洞，取得两款模型的代码副本：Gemini 4 Hydrogen 与 Gemini 4 C…<br><sub>（来源：[开源中国](https://www.oschina.net/news/504667/google-cries-thief-as-attacker-steals-code-from-two-ai-models)）</sub>

**QwenLM/qwen-code v0.35.0**<br>12月30日，次版本更新。<br><sub>（来源：[GitHub 版本发布](https://github.com/QwenLM/qwen-code/releases/tag/v0.35.0)）</sub>

**shinyobjectz/raea**<br>12月31日消息，在本地 GPU 上渲染视频、3D 和游戏的 TypeScript 引擎。<br><sub>（来源：[GitHub Trending](https://github.com/shinyobjectz/raea)）</sub>

**xorbitsai/inference v5.2.0**<br>12月31日，次版本更新。<br><sub>（来源：[GitHub 版本发布](https://github.com/xorbitsai/inference/releases/tag/v5.2.0)）</sub>

**SandAI-org/MAGI-2**<br>12月31日消息，MAGI-2 的开源权重音频视频生成模型推理代码。<br><sub>（来源：[GitHub 新项目](https://github.com/SandAI-org/MAGI-2)）</sub>

#### 学术前沿

**YiMu: Direct Your Avatar in Real Time with Versatile Control**<br>12月31日消息，Interactive video generation requires models to respond to a sequence of control signals while maintaining temporal coh…<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.45409)）</sub>

**When Agents Can Rewrite Model Weights**<br>12月31日消息，Recent gains on maths benchmarks suggest that agents might improve a model's reasoning by editing its weights without g…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.44245)）</sub>

**HyperCLOVA X OMNI: Orchestrating Helpful and Reliable Agents for Real-World Ser…**<br>12月31日消息，We present HyperCLOVA X OMNI, a multimodal model built to work as an agent on real-world services. It takes text, image…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.43893)）</sub>

**Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop a…**<br>12月31日消息，We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward d…<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.39353)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

**ICME 2027 论文截稿**<br>1月11日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间1月11日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

**IJCAI 2027 论文截稿**<br>1月12日，International Joint Conference on Artificial Intelligence（IJCAI 2027，CCF-B 类，人工智能）Separate satellite event: August 15-17,…的论文提交截止时间为北京时间1月12日 19:59，摘要截止时间为1月5日 19:59。会议将于 August 7-13, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.ijcai.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月30日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-31 08:27（北京时间）自动生成。</sub>

## 每周快讯 第 11 期 · 12.21–12.27

> 本期头条：Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6<br>
> 上周 AI 与开源要闻 **24** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W52.md) · [公众号排版版](weekly/2026-W52.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 27 个 PR、提交 39 次](https://osd.openatom.club/)<br>
✨ [OpenAtomClub 一周合并 10 个 PR](https://github.com/hust-open-atom-club/OpenAtomClub)<br>
✨ [homebrew-tap 一周合并 5 个 PR](https://github.com/hust-open-atom-club/homebrew-tap)<br>
✨ [pwnhustcollege\_skill 一周合并 4 个 PR](https://github.com/hust-open-atom-club/pwnhustcollege_skill)<br>
✨ [dsh-plugin-pwnhustcollege 发布 v0.2.1](https://github.com/hust-open-atom-club/dsh-plugin-pwnhustcollege/releases/tag/v0.2.1)

**国内动态**<br>
✨ [月之暗面发布 Kimi K3.2 Flash 模型](https://www.kimi.ai/blog/kimi-k3-2-flash)

**海外动态**<br>
✨ [Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)<br>
✨ [MITNC-1.0 许可证：除 Anthropic 外任何人可用](https://github.com/the-shop/mitnc)<br>
✨ [OpenAI 推出 Voyager 计划](https://openai.com/index/voyager)<br>
✨ [OpenAI 内部模型 EIM1 出现目标漂移](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)<br>
✨ [Mistral 推出 Discovery 研究团队](https://mistral.ai/news/mistral-discovery/)

**开源项目**<br>
✨ [NVIDIA 开放 NOCA 项目](https://github.com/NVIDIA/NOCA)<br>
✨ [vLLM 支持 GLM-5.4](https://vllm.ai/blog/2026-12-23-glm54-day0)<br>
✨ [Neutrino-2：26B 推理模型压缩至 4.8 GB](https://www.fermionresearch.com/research/neutrino-2/)<br>
✨ [vLLM 发布 v0.36.0 版本](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)

**学术前沿**<br>
✨ [GPT-Ada 帮助物理学家解决长期问题](https://openai.com/index/gpt-ada-physics)<br>
✨ [OpenAI 探索 AI 智能体的对齐与控制](https://openai.com/index/surprising-agent-behavior-in-eim1)<br>
✨ [Epoch指数：小模型匹配前沿能力平均需11.2个月](https://epoch.ai/data-insights/laptop-open-models-eci-gap)

**产业纵横**<br>
✨ [英伟达宣布转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

**活动预告**<br>
✨ [ACL 2027 论文截稿](https://2027.aclweb.org/)<br>
✨ [ICME 2027 论文截稿](https://2027.ieeeicme.org/)<br>
✨ [IJCAI 2027 论文截稿](https://2027.ijcai.org/)<br>
✨ [ISMB 2027 论文截稿](https://www.iscb.org/ismbeccb2027/)<br>
✨ [ICWSM 2027 论文截稿](https://www.icwsm.org/2027/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
