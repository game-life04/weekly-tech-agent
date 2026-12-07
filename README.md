# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.07（周一）

> 今日 AI 与开源要闻 **17** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-07-kuaixun.md) · [公众号排版版](daily/2026/2026-12-07-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-07.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月7日 周一
今日 AI 与开源要闻 17 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 2 个 PR、提交 5 次
2. OpenAtomClub 合并 1 个 PR
3. hustmirror-cli-pypi 合并 1 个 PR

【国内动态】
4. 腾讯开源数学研究助手
→ 腾讯开源了让开源模型成为可靠数学研究助手的工具，旨在提升模型在数学领域的表现。
5. 中电信发布Xing4.1-Preview大模型
→ 中国电信发布Xing4.1-Preview大模型，基于昇腾超节点训练，支持1M上下文窗口。

【海外动态】
6. OpenAI和Anthropic发现密码学缺陷
→ OpenAI和Anthropic在测试未发布模型时发现密码技术缺陷，已向美国政府报告。
7. DeepMind发布Gemini Robotics 2.5模型
→ DeepMind发布Gemini Robotics 2.5 VLA模型，提升机器人灵巧度、可靠性和学习速度，任务成功率提升30%–100%。
8. 美国国家安全局拟限制AI密码学研究
→ 美国国家安全局拟限制商用AI搜索加密漏洞的能力，要求重大发现需经审阅。

【开源项目】
9. icm-architect：设计ICM工作区
→ Agent 技能项目可将任何流程、想法或问题设计成 ICM 工作区，或将现有文件夹重构为 ICM。
10. formal-papers：用AI验证数学论文
→ 中山大学开源首个多智能体具身智能项目，推动多机器人协同技术发展。
11. locally-uncensored：本地AI工作室
→ 本地 AI 工作室提供聊天、图像和视频生成及编码代理，支持 Windows 和 Linux，无需云端。
12. LangChain博客探讨工单系统对智能体的有效性
→ LangChain博客探讨工单系统为何对智能体有效，取决于创建工单的主体是智能体还是人类。
13. AI-For-Beginners：AI入门课程
→ 微软开源的 AI 入门课程包含 12 周和 24 节课，旨在让所有人都能学习 AI 知识。

【学术前沿】
14. 大语言模型量化综述
→ 综述文章提出统一框架，从表示、优化和系统视角刻画量化设计空间，为高效部署提供法则。
15. LongMemOS：企业智能体长期记忆
→ LongMemOS 是一个单可执行 Rust 确定性内存操作系统，采用零 LLM 写入路径实现高效持久化。
16. LEAN框架实现RAG上下文压缩
→ LEAN是一个轻量级目标对齐的上下文压缩框架，通过定制奖励设计和文档级推理，实现了高压缩率和极低延迟的RAG性能。
17. GHA方法提升LLM量化效果
→ 贪婪哈达玛对齐（GHA）是一种无需训练的简单方法，通过贪婪搜索构建有符号排列预处理器，在KV缓存量化中效果最佳。

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

上周快讯（11.30–12.06）已出：https://github.com/game-life04/weekly-tech-agent/blob/main/weekly/2026-W49.md
完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-07-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 2 个 PR、提交 5 次**<br>12月6日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 4 个有人参与开发，共新增 PR 2 个、合并 2 个，提交 5 次，新增代码 229 行、删除 19 行，5 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 1 个 PR**<br>12月6日，数字基础设施维护 SIG的 OpenAtomClub 仓库新增 PR 1 个、合并 1 个、提交 2 次、新增代码 4 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

**hustmirror-cli-pypi 合并 1 个 PR**<br>12月6日，镜像站运维 SIG的 hustmirror-cli-pypi 仓库合并 1 个，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hustmirror-cli-pypi)）</sub>

#### 国内动态

**腾讯开源数学研究助手**<br>12月7日，腾讯开源了让开源模型成为可靠数学研究助手的工具，旨在提升模型在数学领域的表现。<br><sub>（来源：[Hacker News](https://hy.tencent.ai/research/hymath?langVersion=en)）</sub>

**中电信发布Xing4.1-Preview大模型**<br>12月7日，中国电信发布Xing4.1-Preview大模型，基于昇腾超节点训练，支持1M上下文窗口。<br><sub>（来源：[IT之家](https://www.ithome.com/1/037/804.htm)）</sub>

#### 海外动态

**OpenAI和Anthropic发现密码学缺陷**<br>12月6日，OpenAI和Anthropic在测试未发布模型时发现密码技术缺陷，已向美国政府报告。<br><sub>（来源：[智东西](https://zhidx.com/p/617698.html)）</sub>

**DeepMind发布Gemini Robotics 2.5模型**<br>12月6日，DeepMind发布Gemini Robotics 2.5 VLA模型，提升机器人灵巧度、可靠性和学习速度，任务成功率提升30%–100%。<br><sub>（来源：[InfoQ 中文](https://www.infoq.cn/article/BDDoiabRmViHsqQMrfYD?utm_source=rss&utm_medium=article)）</sub>

**美国国家安全局拟限制AI密码学研究**<br>12月7日，美国国家安全局拟限制商用AI搜索加密漏洞的能力，要求重大发现需经审阅。<br><sub>（来源：[IT之家](https://www.ithome.com/1/037/798.htm)）</sub>

#### 开源项目

**icm-architect：设计ICM工作区**<br>12月7日消息，Agent 技能项目可将任何流程、想法或问题设计成 ICM 工作区，或将现有文件夹重构为 ICM。<br><sub>（来源：[GitHub Trending](https://github.com/RinDig/icm-architect)）</sub>

**formal-papers：用AI验证数学论文**<br>12月7日，中山大学开源首个多智能体具身智能项目，推动多机器人协同技术发展。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/07/other/admin/126983/%e4%b8%96%e7%95%8c%e9%a6%96%e4%b8%aa%ef%bc%81%e4%b8%ad%e5%b1%b1%e5%a4%a7%e5%ad%a6%e5%bc%80%e6%ba%90%ef%bc%8c%e5%a4%9a%e6%99%ba%e8%83%bd%e4%bd%93%e5%85%b7%e8%ba%ab%e6%99%ba%e8%83%bd%e8%bf%88%e5%85%a5/)）</sub>

**locally-uncensored：本地AI工作室**<br>12月7日消息，本地 AI 工作室提供聊天、图像和视频生成及编码代理，支持 Windows 和 Linux，无需云端。<br><sub>（来源：[GitHub Trending](https://github.com/PurpleDoubleD/locally-uncensored)）</sub>

**LangChain博客探讨工单系统对智能体的有效性**<br>12月7日，LangChain博客探讨工单系统为何对智能体有效，取决于创建工单的主体是智能体还是人类。<br><sub>（来源：[LangChain 博客](https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents)）</sub>

**AI-For-Beginners：AI入门课程**<br>12月7日消息，微软开源的 AI 入门课程包含 12 周和 24 节课，旨在让所有人都能学习 AI 知识。<br><sub>（来源：[GitHub Trending](https://github.com/microsoft/AI-For-Beginners)）</sub>

#### 学术前沿

**大语言模型量化综述**<br>12月7日消息，综述文章提出统一框架，从表示、优化和系统视角刻画量化设计空间，为高效部署提供法则。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.04985)）</sub>

**LongMemOS：企业智能体长期记忆**<br>12月7日消息，LongMemOS 是一个单可执行 Rust 确定性内存操作系统，采用零 LLM 写入路径实现高效持久化。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.04831)）</sub>

**LEAN框架实现RAG上下文压缩**<br>12月7日消息，LEAN是一个轻量级目标对齐的上下文压缩框架，通过定制奖励设计和文档级推理，实现了高压缩率和极低延迟的RAG性能。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.03679)）</sub>

**GHA方法提升LLM量化效果**<br>12月7日消息，贪婪哈达玛对齐（GHA）是一种无需训练的简单方法，通过贪婪搜索构建有符号排列预处理器，在KV缓存量化中效果最佳。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.01389)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月6日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-07 10:54（北京时间）自动生成。</sub>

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
