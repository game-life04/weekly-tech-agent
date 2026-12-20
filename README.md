# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.21（周一）

> 今日 AI 与开源要闻 **16** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-21-kuaixun.md) · [公众号排版版](daily/2026/2026-12-21-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-21.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月21日 周一
今日 AI 与开源要闻 16 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 5 个 PR、提交 6 次
2. OpenAtomClub 合并 2 个 PR
3. Open-Source-Dashboard 合并 2 个 PR

【国内动态】
4. 面壁智能谈端侧智能落地
→ 面壁智能联席首席科学家姚远认为端侧智能已进入规模化落地前夜。
5. 华为盘古开源昇腾算子库
→ 华为盘古开源昇腾算子库，重写 Indexer、SFA 和 mHC 算子，最高加速 3.5 倍。

【海外动态】
6. MITNC-1.0 许可证
→ mitnc 项目发布了一种除 Anthropic 外任何人可用的 MIT 风格许可条款。
7. MITNC 许可证限制 Anthropic
→ 开源社区推出 MITNC 许可证，限制 Anthropic 及其关联方使用相关成果。

【开源项目】
8. LocalAI 发布 5.3.0 版本
→ LocalAI 5.3.0 发布，优化 llama.cpp 后端，支持更快的提示读取和更多场景下的草稿功能。
9. blender-anything 项目
→ blender-anything 项目提供在 Blender 中以真实尺寸重建手机拍摄地点的功能。
10. explainer-video 项目
→ explainer-video 项目使用 Three.js 和 Canvas 代码复刻了 100 多个 YouTube 风格的视觉风格。
11. livekit/agents 框架
→ livekit/agents 是一个用于构建实时语音 AI 智能体的框架。
12. knolo-core 框架
→ knolo-core 是一个用于共享知识的开源 AI 智能体框架。

【学术前沿】
13. OpenAI 宣称解决千禧年数学难题
→ OpenAI 称已解决困扰数学界数十年的难题，若验证成功将再次颠覆数学领域。
14. FEAL 论文
→ FEAL 论文提出了首个智能体实验室考试，用于评估智能体进行实验室实验的可靠性与安全性。
15. Chao Phraya ASR：泰语与伊善语语音识别
→ We describe Chao Phraya ASR, a 618M-parameter speech recogniser for Thai. It is obtained by fine-tuning Pathumma ASR RN…
16. Duplex-Qwen3-4B：边说边听的半双工语言模型
→ Duplex-Qwen3-4B基于Qwen3-4B构建，通过分离输出头在80毫秒时钟下运行，实现了边说边听的对话能力。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿
· 12月31日 ICME 2027 论文截稿

上周快讯（12.14–12.20）已出：https://github.com/game-life04/weekly-tech-agent/blob/main/weekly/2026-W51.md
完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-21-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 5 个 PR、提交 6 次**<br>12月20日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 6 个有人参与开发，共新增 PR 13 个、合并 5 个，提交 6 次，新增代码 397 行、删除 5 行，4 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 2 个 PR**<br>12月20日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 2 个、合并 2 个、提交 4 次、新增代码 58 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

**Open-Source-Dashboard 合并 2 个 PR**<br>12月20日，HUST OS Infra SIG的 Open-Source-Dashboard 仓库合并 2 个、提交 1 次，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/Open-Source-Dashboard)）</sub>

#### 国内动态

**面壁智能谈端侧智能落地**<br>12月20日，面壁智能联席首席科学家姚远认为端侧智能已进入规模化落地前夜。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/518200.html)）</sub>

**华为盘古开源昇腾算子库**<br>12月20日，华为盘古开源昇腾算子库，重写 Indexer、SFA 和 mHC 算子，最高加速 3.5 倍。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/518186.html)）</sub>

#### 海外动态

**MITNC-1.0 许可证**<br>12月20日，mitnc 项目发布了一种除 Anthropic 外任何人可用的 MIT 风格许可条款。<br><sub>（来源：[Hacker News](https://github.com/the-shop/mitnc)）</sub>

**MITNC 许可证限制 Anthropic**<br>12月20日，开源社区推出 MITNC 许可证，限制 Anthropic 及其关联方使用相关成果。<br><sub>（来源：[36氪](https://36kr.com/newsflashes/4120226075627525?f=rss)）</sub>

#### 开源项目

**LocalAI 发布 5.3.0 版本**<br>12月19日，LocalAI 5.3.0 发布，优化 llama.cpp 后端，支持更快的提示读取和更多场景下的草稿功能。<br><sub>（来源：[GitHub 版本发布](https://github.com/mudler/LocalAI/releases/tag/v5.3.0)）</sub>

**blender-anything 项目**<br>12月21日消息，blender-anything 项目提供在 Blender 中以真实尺寸重建手机拍摄地点的功能。<br><sub>（来源：[GitHub 新项目](https://github.com/TiElixir/blender-anything)）</sub>

**explainer-video 项目**<br>12月21日消息，explainer-video 项目使用 Three.js 和 Canvas 代码复刻了 100 多个 YouTube 风格的视觉风格。<br><sub>（来源：[GitHub 新项目](https://github.com/doorlessai/explainer-video)）</sub>

**livekit/agents 框架**<br>12月21日消息，livekit/agents 是一个用于构建实时语音 AI 智能体的框架。<br><sub>（来源：[GitHub Trending](https://github.com/livekit/agents)）</sub>

**knolo-core 框架**<br>12月21日消息，knolo-core 是一个用于共享知识的开源 AI 智能体框架。<br><sub>（来源：[GitHub Trending](https://github.com/HiveForensics-AI/knolo-core)）</sub>

#### 学术前沿

**OpenAI 宣称解决千禧年数学难题**<br>12月20日，OpenAI 称已解决困扰数学界数十年的难题，若验证成功将再次颠覆数学领域。<br><sub>（来源：[The Verge](https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem)）</sub>

**FEAL 论文**<br>12月21日消息，FEAL 论文提出了首个智能体实验室考试，用于评估智能体进行实验室实验的可靠性与安全性。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.25628)）</sub>

**Chao Phraya ASR：泰语与伊善语语音识别**<br>12月21日消息，We describe Chao Phraya ASR, a 618M-parameter speech recogniser for Thai. It is obtained by fine-tuning Pathumma ASR RN…<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.28904)）</sub>

**Duplex-Qwen3-4B：边说边听的半双工语言模型**<br>12月21日消息，Duplex-Qwen3-4B基于Qwen3-4B构建，通过分离输出头在80毫秒时钟下运行，实现了边说边听的对话能力。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.28729)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

**ICME 2027 论文截稿**<br>12月31日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间12月31日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月20日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-21 06:22（北京时间）自动生成。</sub>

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
