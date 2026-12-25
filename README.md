# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.26（周六）

> 今日 AI 与开源要闻 **15** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-26-kuaixun.md) · [公众号排版版](daily/2026/2026-12-26-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-26.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月26日 周六
今日 AI 与开源要闻 15 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 2 个 PR、提交 3 次
2. AtomGit-mobile4Harmony 合并 2 个 PR
3. OpenAtomClub 新增 2 个 PR

【国内动态】
4. 腾讯云联合MiniMax优化沙箱
→ 腾讯云与MiniMax合作，通过优化沙箱底层架构，将资源交付耗时从秒级缩短至毫秒级。

【海外动态】
5. 英伟达转型为前沿AI模型公司
→ 英伟达CEO黄仁勋表示，公司将成为前沿AI模型公司，并在存在疑问的地方租赁而非出售芯片。
6. Nvidia开源nano-code2video智能体
→ Nvidia开源代码转视频智能体，可生成可编辑的3D场景，旨在降低AI成本。

【开源项目】
7. vLLM发布v0.36.0版本
→ vLLM发布v0.36.0版本，新增Qwen4 MoE、Amazon-FMR Ergo等模型支持。
8. future-agi：评估改进LLM和AI智能体应用
→ future-agi是一个开源、端到端平台，用于评估、观察和改进LLM和AI智能体应用。
9. anthropics/courses：Anthropic教育课程
→ anthropics/courses是Anthropic的教育课程仓库。
10. FlashCUA：OpenAI Skydive 的开源替代方案
→ 卡内基梅隆大学发布开源工具 FlashCUA，能将开放模型转化为实时操作电脑的智能体。
11. ZSeven-W/op-studio：AI原生矢量设计编辑器
→ ZSeven-W/op-studio是一个开源AI原生矢量设计编辑器，支持原型和可编辑3D场景。

【学术前沿】
12. RSIBench：AI智能体能否改进自身工具
→ RSIBench基准测试评估智能体能否利用任务轨迹改进开源Pi工具，Claude Opus 5在未见任务上获得提升。
13. 3DGameAgentBench：评估动态需求下的代码智能体
→ 3DGameAgentBench基准测试通过65个浏览器3D游戏和529个用户请求评估代码智能体。
14. AAAI'27统一4D占用预测与场景推理
→ 新研究首次统一建模4D占用预测与场景推理，7B模型性能反超32B。
15. DuetQ联合优化码本与分配实现低比特量化
→ DuetQ框架通过解耦连续层重建损失与离散量化，在1B至14B参数模型上提升了困惑度和零样本任务准确率。

【活动预告】
· 1月5日 ACL 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-26-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 2 个 PR、提交 3 次**<br>12月25日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 3 个有人参与开发，共新增 PR 4 个、合并 2 个，提交 3 次，新增代码 3728 行、删除 208 行，2 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**AtomGit-mobile4Harmony 合并 2 个 PR**<br>12月25日，Agent SIG的 AtomGit-mobile4Harmony 仓库新增 PR 1 个、合并 2 个、提交 2 次、新增代码 3726 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/AtomGit-mobile4Harmony)）</sub>

**OpenAtomClub 新增 2 个 PR**<br>12月25日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 2 个，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 国内动态

**腾讯云联合MiniMax优化沙箱**<br>12月25日，腾讯云与MiniMax合作，通过优化沙箱底层架构，将资源交付耗时从秒级缩短至毫秒级。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/519501.html)）</sub>

#### 海外动态

**英伟达转型为前沿AI模型公司**<br>12月24日，英伟达CEO黄仁勋表示，公司将成为前沿AI模型公司，并在存在疑问的地方租赁而非出售芯片。<br><sub>（来源：[Hacker News](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)）</sub>

**Nvidia开源nano-code2video智能体**<br>12月26日，Nvidia开源代码转视频智能体，可生成可编辑的3D场景，旨在降低AI成本。<br><sub>（来源：[The Decoder](https://the-decoder.com/nvidias-open-source-nano-code2video-agent-turns-code-into-editable-3d-scenes/)）</sub>

#### 开源项目

**vLLM发布v0.36.0版本**<br>12月25日，vLLM发布v0.36.0版本，新增Qwen4 MoE、Amazon-FMR Ergo等模型支持。<br><sub>（来源：[GitHub 版本发布](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)）</sub>

**future-agi：评估改进LLM和AI智能体应用**<br>12月26日消息，future-agi是一个开源、端到端平台，用于评估、观察和改进LLM和AI智能体应用。<br><sub>（来源：[GitHub Trending](https://github.com/future-agi/future-agi)）</sub>

**anthropics/courses：Anthropic教育课程**<br>12月26日消息，anthropics/courses是Anthropic的教育课程仓库。<br><sub>（来源：[GitHub Trending](https://github.com/anthropics/courses)）</sub>

**FlashCUA：OpenAI Skydive 的开源替代方案**<br>12月26日，卡内基梅隆大学发布开源工具 FlashCUA，能将开放模型转化为实时操作电脑的智能体。<br><sub>（来源：[The Decoder](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/)）</sub>

**ZSeven-W/op-studio：AI原生矢量设计编辑器**<br>12月26日消息，ZSeven-W/op-studio是一个开源AI原生矢量设计编辑器，支持原型和可编辑3D场景。<br><sub>（来源：[GitHub Trending](https://github.com/ZSeven-W/op-studio)）</sub>

#### 学术前沿

**RSIBench：AI智能体能否改进自身工具**<br>12月25日，RSIBench基准测试评估智能体能否利用任务轨迹改进开源Pi工具，Claude Opus 5在未见任务上获得提升。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.41450)）</sub>

**3DGameAgentBench：评估动态需求下的代码智能体**<br>12月25日，3DGameAgentBench基准测试通过65个浏览器3D游戏和529个用户请求评估代码智能体。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.41291)）</sub>

**AAAI'27统一4D占用预测与场景推理**<br>12月25日，新研究首次统一建模4D占用预测与场景推理，7B模型性能反超32B。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/25/other/admin/129335/aaai27-7b%e6%80%a7%e8%83%bd%e5%8f%8d%e8%b6%8532b%ef%bc%81%e9%a6%96%e6%ac%a1%e7%bb%9f%e4%b8%80%ef%bc%8c%e5%bb%ba%e6%a8%a14d%e5%8d%a0%e7%94%a8%e9%a2%84%e6%b5%8b%e4%b8%8e%e5%9c%ba%e6%99%af%e6%8e%a8/)）</sub>

**DuetQ联合优化码本与分配实现低比特量化**<br>12月25日，DuetQ框架通过解耦连续层重建损失与离散量化，在1B至14B参数模型上提升了困惑度和零样本任务准确率。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.41241)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月25日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-26 07:25（北京时间）自动生成。</sub>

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
