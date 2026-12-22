# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.23（周三）

> 今日 AI 与开源要闻 **17** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-23-kuaixun.md) · [公众号排版版](daily/2026/2026-12-23-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-23.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月23日 周三
今日 AI 与开源要闻 17 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 7 个 PR、提交 12 次
2. pwnhustcollege_skill 合并 4 个 PR
3. OpenAtomClub 合并 2 个 PR

【国内动态】
4. 月之暗面发布K3.2 Flash模型
→ 月之暗面推出K3.2 Flash模型，支持1M上下文和原生图像视频输入，擅长编码、推理和智能体任务。
5. APUS AI 开源决策模型 Reflex 4
→ APUS AI 开源决策模型 Reflex 4，在实时坦克对战和长上下文评测中击败 OpenAI 和谷歌模型。

【海外动态】
6. Claude 5.6 Sonnet 和 Opus 发布，价格不变
→ Anthropic 发布了 Claude 5.6 Sonnet 和 Opus 模型，能力大幅提升，假日使用限制为 2 倍。
7. Mistral 推出科学研究团队 Mistral Discovery
→ Mistral 推出新的研究团队 Mistral Discovery，专注于开放模型、数据集和工具的开发。
8. ChatGPT for Financial Services 升级 GPT-6.3 Astra
→ OpenAI 推出面向金融服务的 ChatGPT 新版本，增强金融推理和搜索能力。

【开源项目】
9. vLLM 利用 Amazon Ergo 激活特性优化解码
→ vLLM 利用 Amazon Ergo 的 ReLU² 激活特性，优化解码速度，提升 16% 性能。
10. Skills：AI编码代理技能库
→ Skills为设计师和开发者提供使用Codex、Claude、Cursor等AI编码代理的技能。
11. pretrain-index：Markdown优先知识库
→ pretrain-index是一个Markdown优先的预训练知识库，包含354个规格、1,450条边和1,104个实时验证来源。
12. LangSmith 提供构建公司级编码代理指南
→ LangSmith 提供构建公司级编码代理的指南，支持代码沙箱和人工审批。
13. PaperDraw：论文图表绘制框架
→ PaperDraw是一个用于绘制研究论文图表和表格的框架，由Claude Code和Codex等代理操作。

【学术前沿】
14. 自管理智能体团队实现集体智能
→ 论文提出自管理智能体团队（SMAT），每个成员拥有平等权限管理团队，实验表明其成本更低且性能更优。
15. LinTree实现常量成本长上下文推理
→ LinTree将长输入压缩为固定256个token的前缀，在128K上下文下能以极快速度维持高精度。
16. StrideKV加速批量长上下文解码
→ StrideKV通过周期性重用检索缓存，在保持准确性的同时显著减少了同步批量解码的解码时间。
17. CyberPlayground：仓库级智能体漏洞发现基准
→ 论文提出CyberPlayground基准，包含178个审计任务和501个合成漏洞，覆盖90个真实开源项目，用于分析智能体审计行为。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿
· 12月31日 ICME 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-23-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 7 个 PR、提交 12 次**<br>12月22日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 4 个有人参与开发，共新增 PR 4 个、合并 7 个，提交 12 次，新增代码 170 行、删除 31 行，4 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**pwnhustcollege\_skill 合并 4 个 PR**<br>12月22日，pwn.hust.college SIG的 pwnhustcollege\_skill 仓库合并 4 个、提交 4 次，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwnhustcollege_skill)）</sub>

**OpenAtomClub 合并 2 个 PR**<br>12月22日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 2 个、合并 2 个、提交 5 次、新增代码 128 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 国内动态

**月之暗面发布K3.2 Flash模型**<br>12月22日，月之暗面推出K3.2 Flash模型，支持1M上下文和原生图像视频输入，擅长编码、推理和智能体任务。<br><sub>（来源：[Hacker News](https://www.kimi.ai/blog/kimi-k3-2-flash)）</sub>

**APUS AI 开源决策模型 Reflex 4**<br>12月22日，APUS AI 开源决策模型 Reflex 4，在实时坦克对战和长上下文评测中击败 OpenAI 和谷歌模型。<br><sub>（来源：[智东西](https://zhidx.com/p/622896.html)）</sub>

#### 海外动态

**Claude 5.6 Sonnet 和 Opus 发布，价格不变**<br>12月22日，Anthropic 发布了 Claude 5.6 Sonnet 和 Opus 模型，能力大幅提升，假日使用限制为 2 倍。<br><sub>（来源：[Simon Willison](https://simonwillison.net/2026/Dec/21/claude-5-6/)）</sub>

**Mistral 推出科学研究团队 Mistral Discovery**<br>12月22日，Mistral 推出新的研究团队 Mistral Discovery，专注于开放模型、数据集和工具的开发。<br><sub>（来源：[Mistral AI](https://mistral.ai/news/mistral-discovery/)）</sub>

**ChatGPT for Financial Services 升级 GPT-6.3 Astra**<br>12月23日，OpenAI 推出面向金融服务的 ChatGPT 新版本，增强金融推理和搜索能力。<br><sub>（来源：[OpenAI](https://openai.com/index/chatgpt-financial-services-updates)）</sub>

#### 开源项目

**vLLM 利用 Amazon Ergo 激活特性优化解码**<br>12月22日，vLLM 利用 Amazon Ergo 的 ReLU² 激活特性，优化解码速度，提升 16% 性能。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-22-ergo-activation-sparsity)）</sub>

**Skills：AI编码代理技能库**<br>12月23日消息，Skills为设计师和开发者提供使用Codex、Claude、Cursor等AI编码代理的技能。<br><sub>（来源：[GitHub Trending](https://github.com/MengTo/Skills)）</sub>

**pretrain-index：Markdown优先知识库**<br>12月23日消息，pretrain-index是一个Markdown优先的预训练知识库，包含354个规格、1,450条边和1,104个实时验证来源。<br><sub>（来源：[GitHub 新项目](https://github.com/Sudhendra/pretrain-index)）</sub>

**LangSmith 提供构建公司级编码代理指南**<br>12月23日，LangSmith 提供构建公司级编码代理的指南，支持代码沙箱和人工审批。<br><sub>（来源：[LangChain 博客](https://www.langchain.com/blog/how-to-build-a-company-coding-agent)）</sub>

**PaperDraw：论文图表绘制框架**<br>12月23日消息，PaperDraw是一个用于绘制研究论文图表和表格的框架，由Claude Code和Codex等代理操作。<br><sub>（来源：[GitHub 新项目](https://github.com/xzx34/PaperDraw)）</sub>

#### 学术前沿

**自管理智能体团队实现集体智能**<br>12月21日，论文提出自管理智能体团队（SMAT），每个成员拥有平等权限管理团队，实验表明其成本更低且性能更优。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.34628)）</sub>

**LinTree实现常量成本长上下文推理**<br>12月21日，LinTree将长输入压缩为固定256个token的前缀，在128K上下文下能以极快速度维持高精度。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.34279)）</sub>

**StrideKV加速批量长上下文解码**<br>12月22日，StrideKV通过周期性重用检索缓存，在保持准确性的同时显著减少了同步批量解码的解码时间。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.35527)）</sub>

**CyberPlayground：仓库级智能体漏洞发现基准**<br>12月23日消息，论文提出CyberPlayground基准，包含178个审计任务和501个合成漏洞，覆盖90个真实开源项目，用于分析智能体审计行为。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.18102)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

**ICME 2027 论文截稿**<br>12月31日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间12月31日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月22日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-23 07:49（北京时间）自动生成。</sub>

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
