# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.14（周一）

> 今日 AI 与开源要闻 **12** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-14-kuaixun.md) · [公众号排版版](daily/2026/2026-12-14-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-14.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月14日 周一
今日 AI 与开源要闻 12 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 5 个 PR、提交 8 次
2. pwn.hust.college 合并 3 个 PR
3. dsh-plugin-pwnhustcollege 合并 1 个 PR

【开源项目】
4. pirateface_cli 发布 BitTorrent 标准规范
→ 该项目为开源模型P2P分享提供瑞士军刀，确保不同工具从同一模型文件夹生成相同的种子文件。
5. Exploit-Garbage/Plumb：自主多智能体漏洞研究系统
→ Exploit-Garbage/Plumb是一个针对闭源软件的自主多智能体0-day漏洞研究系统，支持实时部署和RCE验证。
6. hejingzhouai/geminidock
→ hejingzhouai/geminidock把macOS本机Gemini.app（任务模式）变成纯后台、零弹窗的CLI与MCP子代理。
7. VectifyAI/PageIndex：无向量文档索引
→ VectifyAI/PageIndex是一个基于推理的文档索引工具，旨在实现无向量的文档检索。
8. Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend
→ vLLM在Atlas 950 SuperPoD上评估DeepSeek-V4.1-Flash的解码性能。

【学术前沿】
9. LingSante-3.1-flash：医疗智能前沿探索
→ LingSante-3.1-flash是一个包含560B总参数的混合专家模型，旨在强化医疗推理能力。
10. Qwen-SVG：基于纯代码表示的统一多模态生成
→ Qwen-SVG利用可执行代码作为视觉、语言和音频的共享表示，以统一多模态生成任务。
11. 基于点轨迹的智能体视频运动编辑
→ 该研究提出了一种基于文本驱动的视频运动编辑框架，通过编码代理测量运动轨迹并生成目标轨迹。
12. AuscultSafe：医疗音频语言模型学会何时不回答
→ AuscultSafe框架通过结合输入异常、音频锚定和输出不确定性信号来估计响应级别的正确性，提高医疗听诊场景下音频语言模型的可靠性。

【活动预告】
· 12月15日 ICAPS 2027 论文截稿
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿

上周快讯（12.07–12.13）已出：https://github.com/game-life04/weekly-tech-agent/blob/main/weekly/2026-W50.md
完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-14-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 5 个 PR、提交 8 次**<br>12月13日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 5 个有人参与开发，共新增 PR 2 个、合并 5 个，提交 8 次，新增代码 12 行、删除 2 行，3 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**pwn.hust.college 合并 3 个 PR**<br>12月13日，pwn.hust.college SIG的 pwn.hust.college 仓库合并 3 个、提交 6 次、新增代码 12 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwn.hust.college)）</sub>

**dsh-plugin-pwnhustcollege 合并 1 个 PR**<br>12月13日，Agent SIG的 dsh-plugin-pwnhustcollege 仓库合并 1 个、提交 1 次，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/dsh-plugin-pwnhustcollege)）</sub>

#### 开源项目

**pirateface\_cli 发布 BitTorrent 标准规范**<br>12月13日，该项目为开源模型P2P分享提供瑞士军刀，确保不同工具从同一模型文件夹生成相同的种子文件。<br><sub>（来源：[Hacker News](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md)）</sub>

**Exploit-Garbage/Plumb：自主多智能体漏洞研究系统**<br>12月14日消息，Exploit-Garbage/Plumb是一个针对闭源软件的自主多智能体0-day漏洞研究系统，支持实时部署和RCE验证。<br><sub>（来源：[GitHub 新项目](https://github.com/Exploit-Garbage/Plumb)）</sub>

**hejingzhouai/geminidock**<br>12月14日消息，hejingzhouai/geminidock把macOS本机Gemini.app（任务模式）变成纯后台、零弹窗的CLI与MCP子代理。<br><sub>（来源：[GitHub 新项目](https://github.com/hejingzhouai/geminidock)）</sub>

**VectifyAI/PageIndex：无向量文档索引**<br>12月14日消息，VectifyAI/PageIndex是一个基于推理的文档索引工具，旨在实现无向量的文档检索。<br><sub>（来源：[GitHub Trending](https://github.com/VectifyAI/PageIndex)）</sub>

**Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend**<br>12月14日，vLLM在Atlas 950 SuperPoD上评估DeepSeek-V4.1-Flash的解码性能。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash)）</sub>

#### 学术前沿

**LingSante-3.1-flash：医疗智能前沿探索**<br>12月14日消息，LingSante-3.1-flash是一个包含560B总参数的混合专家模型，旨在强化医疗推理能力。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.16318)）</sub>

**Qwen-SVG：基于纯代码表示的统一多模态生成**<br>12月14日消息，Qwen-SVG利用可执行代码作为视觉、语言和音频的共享表示，以统一多模态生成任务。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.15631)）</sub>

**基于点轨迹的智能体视频运动编辑**<br>12月14日消息，该研究提出了一种基于文本驱动的视频运动编辑框架，通过编码代理测量运动轨迹并生成目标轨迹。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.17336)）</sub>

**AuscultSafe：医疗音频语言模型学会何时不回答**<br>12月14日消息，AuscultSafe框架通过结合输入异常、音频锚定和输出不确定性信号来估计响应级别的正确性，提高医疗听诊场景下音频语言模型的可靠性。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.18411)）</sub>

### 活动预告

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月13日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-14 17:45（北京时间）自动生成。</sub>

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
