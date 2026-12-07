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
5. 中电信发布基于昇腾的Xing4.1-Preview大模型
→ Xing4.1-Preview是千亿参数MoE大模型，基于昇腾超节点训练，支持1M上下文窗口。

【海外动态】
6. OpenAI和Anthropic发现密码学缺陷
→ OpenAI和Anthropic在测试未发布模型时发现密码技术缺陷，已向美国政府报告。
7. DeepMind推出Gemini Robotics 2.5
→ Gemini Robotics 2.5 VLA模型提升机器人灵巧度、可靠性和学习速度，任务成功率提升30%–100%。
8. 美国国家安全局拟限制AI密码学研究
→ 美国国家安全局拟限制商用AI搜索加密漏洞的能力，要求重大发现需经审阅。

【开源项目】
9. icm-architect：设计ICM工作区
→ Agent 技能项目可将任何流程、想法或问题设计成 ICM 工作区，或将现有文件夹重构为 ICM。
10. formal-papers：用AI验证数学论文
→ 中山大学开源首个多智能体具身智能项目，推动多机器人协同技术发展。
11. locally-uncensored：本地AI工作室
→ 本地 AI 工作室提供聊天、图像和视频生成及编码代理，支持 Windows 和 Linux，无需云端。
12. The unreasonable effectiveness of ticketing systems for agents
→ Harrison Chase探讨工单系统为何对智能体有效，取决于人类或智能体创建工单。
13. AI-For-Beginners：AI入门课程
→ 微软开源的 AI 入门课程包含 12 周和 24 节课，旨在让所有人都能学习 AI 知识。

【学术前沿】
14. 大语言模型量化综述
→ 综述文章提出统一框架，从表示、优化和系统视角刻画量化设计空间，为高效部署提供法则。
15. LongMemOS：企业智能体长期记忆
→ LongMemOS 是一个单可执行 Rust 确定性内存操作系统，采用零 LLM 写入路径实现高效持久化。
16. LEAN：通过目标对齐训练实现高级上下文压缩的轻量级证据提取
→ 检索增强生成（RAG）的上下文压缩需要在保留证据、减少上下文和最小化延迟之间取得平衡。LEAN是一个轻量级目标对齐的上下文压缩框架，通过定制奖励设计和文档级推理，在监督预热和目标对齐强化学习下，实现了高压缩率和极低延迟的RAG性能。
17. Less Random, More Incoherent：LLM量化的贪婪哈达玛对齐
→ 现有哈达玛预处理方法通常依赖随机符号翻转，未利用目标数据分布信息。本文提出贪婪哈达玛对齐（GHA），一种无需训练的简单方法，通过贪婪搜索构建有符号排列预处理器。GHA在KV缓存量化中效果最佳，在隐藏状态量化中有中等增益，且推理计算开销极小。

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

**中电信发布基于昇腾的Xing4.1-Preview大模型**<br>12月7日，Xing4.1-Preview是千亿参数MoE大模型，基于昇腾超节点训练，支持1M上下文窗口。<br><sub>（来源：[IT之家](https://www.ithome.com/1/037/804.htm)）</sub>

#### 海外动态

**OpenAI和Anthropic发现密码学缺陷**<br>12月6日，OpenAI和Anthropic在测试未发布模型时发现密码技术缺陷，已向美国政府报告。<br><sub>（来源：[智东西](https://zhidx.com/p/617698.html)）</sub>

**DeepMind推出Gemini Robotics 2.5**<br>12月6日，Gemini Robotics 2.5 VLA模型提升机器人灵巧度、可靠性和学习速度，任务成功率提升30%–100%。<br><sub>（来源：[InfoQ 中文](https://www.infoq.cn/article/BDDoiabRmViHsqQMrfYD?utm_source=rss&utm_medium=article)）</sub>

**美国国家安全局拟限制AI密码学研究**<br>12月7日，美国国家安全局拟限制商用AI搜索加密漏洞的能力，要求重大发现需经审阅。<br><sub>（来源：[IT之家](https://www.ithome.com/1/037/798.htm)）</sub>

#### 开源项目

**icm-architect：设计ICM工作区**<br>12月7日消息，Agent 技能项目可将任何流程、想法或问题设计成 ICM 工作区，或将现有文件夹重构为 ICM。<br><sub>（来源：[GitHub Trending](https://github.com/RinDig/icm-architect)）</sub>

**formal-papers：用AI验证数学论文**<br>12月7日，中山大学开源首个多智能体具身智能项目，推动多机器人协同技术发展。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/07/other/admin/126983/%e4%b8%96%e7%95%8c%e9%a6%96%e4%b8%aa%ef%bc%81%e4%b8%ad%e5%b1%b1%e5%a4%a7%e5%ad%a6%e5%bc%80%e6%ba%90%ef%bc%8c%e5%a4%9a%e6%99%ba%e8%83%bd%e4%bd%93%e5%85%b7%e8%ba%ab%e6%99%ba%e8%83%bd%e8%bf%88%e5%85%a5/)）</sub>

**locally-uncensored：本地AI工作室**<br>12月7日消息，本地 AI 工作室提供聊天、图像和视频生成及编码代理，支持 Windows 和 Linux，无需云端。<br><sub>（来源：[GitHub Trending](https://github.com/PurpleDoubleD/locally-uncensored)）</sub>

**The unreasonable effectiveness of ticketing systems for agents**<br>12月7日，Harrison Chase探讨工单系统为何对智能体有效，取决于人类或智能体创建工单。<br><sub>（来源：[LangChain 博客](https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents)）</sub>

**AI-For-Beginners：AI入门课程**<br>12月7日消息，微软开源的 AI 入门课程包含 12 周和 24 节课，旨在让所有人都能学习 AI 知识。<br><sub>（来源：[GitHub Trending](https://github.com/microsoft/AI-For-Beginners)）</sub>

#### 学术前沿

**大语言模型量化综述**<br>12月7日消息，综述文章提出统一框架，从表示、优化和系统视角刻画量化设计空间，为高效部署提供法则。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.04985)）</sub>

**LongMemOS：企业智能体长期记忆**<br>12月7日消息，LongMemOS 是一个单可执行 Rust 确定性内存操作系统，采用零 LLM 写入路径实现高效持久化。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.04831)）</sub>

**LEAN：通过目标对齐训练实现高级上下文压缩的轻量级证据提取**<br>12月7日消息，检索增强生成（RAG）的上下文压缩需要在保留证据、减少上下文和最小化延迟之间取得平衡。LEAN是一个轻量级目标对齐的上下文压缩框架，通过定制奖励设计和文档级推理，在监督预热和目标对齐强化学习下，实现了高压缩率和极低延迟的RAG性能。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.03679)）</sub>

**Less Random, More Incoherent：LLM量化的贪婪哈达玛对齐**<br>12月7日消息，现有哈达玛预处理方法通常依赖随机符号翻转，未利用目标数据分布信息。本文提出贪婪哈达玛对齐（GHA），一种无需训练的简单方法，通过贪婪搜索构建有符号排列预处理器。GHA在KV缓存量化中效果最佳，在隐藏状态量化中有中等增益，且推理计算开销极小。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.01389)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月6日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-07 09:12（北京时间）自动生成。</sub>

## 每周快讯 第 8 期 · 11.30–12.06

> 本期头条：WireGuard 项目关注 AI 对密码学的影响<br>
> 上周 AI 与开源要闻 **30** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W49.md) · [公众号排版版](weekly/2026-W49.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 88 个 PR、提交 125 次](https://osd.openatom.club/)<br>
✨ [OpenAtomClub 一周合并 19 个 PR](https://github.com/hust-open-atom-club/OpenAtomClub)<br>
✨ [dsh-plugin-atomgit-cli 一周合并 14 个 PR](https://github.com/hust-open-atom-club/dsh-plugin-atomgit-cli)<br>
✨ [pwnhustcollege\_skill 一周合并 9 个 PR](https://github.com/hust-open-atom-club/pwnhustcollege_skill)<br>
✨ [俱乐部新建 dsh-plugin-pwnhustcollege 仓库](https://github.com/hust-open-atom-club/dsh-plugin-pwnhustcollege)

**政策动向**<br>
✨ [图表：拟服务超2万家 人工智能赋能中小企业全国行启动](https://www.gov.cn/zhengce/jiedu/tujie/202612/content_7087892.htm)

**国内动态**<br>
✨ [小米开源 4B 多模态模型](https://zhidx.com/p/615566.html)<br>
✨ [o1之父劝学生辍学：等毕业就来不及了](https://www.qbitai.com/2026/11/513767.html)<br>
✨ [Motubrain 2.0 全家桶开源](https://aiera.com.cn/2026/12/02/other/admin/126202/motubrain-2-0-%e5%85%a8%e5%ae%b6%e6%a1%b6%e5%bc%80%e6%ba%90%ef%bc%8c%e6%a8%a1%e5%9e%8b%e3%80%81%e6%95%b0%e6%8d%ae%e3%80%81%e4%bb%a3%e7%a0%81%e3%80%81%e8%ae%ad%e7%bb%83%e7%bb%8f%e9%aa%8c%e4%b8%80/)<br>
✨ [75.7%！清华系具身大脑公司拿下 LADDER-Lite 最高公开成绩](https://www.leiphone.com/category/ai/mS9o3cNHf8D5m5Tb.html)<br>
✨ [刚刚，「云计算一哥」首个开源大模型发布！有美版DeepSeek那味儿了](https://www.qbitai.com/2026/12/514404.html)<br>
✨ [AI巨头联合声明：找到加密算法漏洞](http://www.geekpark.net/news/374941)

**海外动态**<br>
✨ [Anthropic 关于格密码的发现：初步评估](https://cirg.org/statements/1/)<br>
✨ [Amazon Ergo：面向软件工程的开源模型](https://www.aboutamazon.com/amazon-ergo)<br>
✨ [WireGuard 项目关注 AI 对密码学的影响](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)<br>
✨ [Anthropic 和 OpenAI 应公开内部模型](https://www.dwarkesh.com/p/no-internal-external-gap)<br>
✨ [我们如何衡量对齐](https://openai.com/index/how-we-measure-alignment)<br>
✨ [AI是否重新发现了NSA自2015年就知晓的加密攻击？](https://an.dywa.ng/ecc.html)

**开源项目**<br>
✨ [opendatalab/MinerU mineru-4.3.0-released](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.3.0-released)<br>
✨ [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)<br>
✨ [wrong-nebula/forma](https://github.com/wrong-nebula/forma)<br>
✨ [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)

**学术前沿**<br>
✨ [Freehand：通用智能体框架](https://arxiv.org/abs/2612.02442)<br>
✨ [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)<br>
✨ [智能体几何感知](https://arxiv.org/abs/2612.06322)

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
