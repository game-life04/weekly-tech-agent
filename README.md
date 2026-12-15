# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.15（周二）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-15-kuaixun.md) · [公众号排版版](daily/2026/2026-12-15-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-15.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月15日 周二
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 27 个 PR、提交 42 次
2. Open-Source-Dashboard 合并 10 个 PR
3. OpenAtomClub 合并 7 个 PR

【国内动态】
4. DeepSeek发布V4.1-Flash-1214模型
→ DeepSeek-V4.1-Flash-1214通过工具调用显著减少等待时间，强化了自主执行长程复杂任务的能力。

【开源项目】
5. Qwen Code 发布 v0.30.0 版本
→ Qwen Code v0.30.0 更新了 Web Shell 侧边栏、Hooks 持久化禁用等功能。
6. text-to-cad：用AI设计物理产品
→ earthtojake/text-to-cad项目允许用户通过AI设计物理产品。
7. nb3-pixel-character-craft：像素角色动画工具
→ cayden970207/nb3-pixel-character-craft开源了Nano Banana 3 Agent Skill，包含多种工作室风格起始图和2-Bone IK动画。
8. Polly LangSmith 集成上线
→ Polly LangSmith 集成现已全面上线，支持调试复杂智能体追踪、编写评估器等。
9. Nanbeige4.3-3B：文本生成模型
→ Nanbeige/Nanbeige4.3-3B是文本生成模型，许可证为apache-2.0。

【学术前沿】
10. IBM 推出 Programmatic Inference 技术
→ IBM 研究的 Programmatic Inference 能检测并纠正语言模型在字数、顺序或数值上的错误。
11. DartMoQP：混合精度量化与剪枝统一框架
→ DartMoQP针对混合专家模型提出微专家粒度的统一混合精度量化和结构化剪枝框架。
12. 量化科学家：LLM服务优化量化方案
→ 量化科学家是首个全自动智能体框架，用于发现针对特定部署的量化方案并协同设计GPU内核。
13. HiDraft：层级起草KV的长上下文推测解码
→ HiDraft提出一种无训练的损失无损方法，通过层级起草KV缓存解决滑动窗口起草器无法读取远距离上下文的问题，显著提升长上下文下的解码速度。

【产业纵横】
14. Perplexity 获 Nvidia 投资估值 350 亿美元
→ Perplexity 转型企业 AI 后完成新一轮融资，估值达 350 亿美元，获得 Nvidia 大额支持。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-15-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 27 个 PR、提交 42 次**<br>12月14日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 10 个有人参与开发，共新增 PR 24 个、合并 27 个，提交 42 次，新增代码 1885 行、删除 1177 行，14 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**Open-Source-Dashboard 合并 10 个 PR**<br>12月14日，HUST OS Infra SIG的 Open-Source-Dashboard 仓库新增 PR 14 个、合并 10 个、提交 18 次、新增代码 529 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/Open-Source-Dashboard)）</sub>

**OpenAtomClub 合并 7 个 PR**<br>12月14日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 6 个、合并 7 个、提交 14 次、新增代码 882 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 国内动态

**DeepSeek发布V4.1-Flash-1214模型**<br>12月14日，DeepSeek-V4.1-Flash-1214通过工具调用显著减少等待时间，强化了自主执行长程复杂任务的能力。<br><sub>（来源：[Hacker News](https://api-docs.deepseek.com/zh-cn/updates/)）</sub>

#### 开源项目

**Qwen Code 发布 v0.30.0 版本**<br>12月14日，Qwen Code v0.30.0 更新了 Web Shell 侧边栏、Hooks 持久化禁用等功能。<br><sub>（来源：[GitHub 版本发布](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.0)）</sub>

**text-to-cad：用AI设计物理产品**<br>12月15日消息，earthtojake/text-to-cad项目允许用户通过AI设计物理产品。<br><sub>（来源：[GitHub Trending](https://github.com/earthtojake/text-to-cad)）</sub>

**nb3-pixel-character-craft：像素角色动画工具**<br>12月15日消息，cayden970207/nb3-pixel-character-craft开源了Nano Banana 3 Agent Skill，包含多种工作室风格起始图和2-Bone IK动画。<br><sub>（来源：[GitHub 新项目](https://github.com/cayden970207/nb3-pixel-character-craft)）</sub>

**Polly LangSmith 集成上线**<br>12月15日，Polly LangSmith 集成现已全面上线，支持调试复杂智能体追踪、编写评估器等。<br><sub>（来源：[LangChain 博客](https://www.langchain.com/blog/polly-langsmith-ga)）</sub>

**Nanbeige4.3-3B：文本生成模型**<br>12月15日消息，Nanbeige/Nanbeige4.3-3B是文本生成模型，许可证为apache-2.0。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)）</sub>

#### 学术前沿

**IBM 推出 Programmatic Inference 技术**<br>12月15日，IBM 研究的 Programmatic Inference 能检测并纠正语言模型在字数、顺序或数值上的错误。<br><sub>（来源：[Hugging Face 博客](https://huggingface.co/blog/ibm-research/programmatic-inference)）</sub>

**DartMoQP：混合精度量化与剪枝统一框架**<br>12月15日消息，DartMoQP针对混合专家模型提出微专家粒度的统一混合精度量化和结构化剪枝框架。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.18252)）</sub>

**量化科学家：LLM服务优化量化方案**<br>12月15日消息，量化科学家是首个全自动智能体框架，用于发现针对特定部署的量化方案并协同设计GPU内核。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.12957)）</sub>

**HiDraft：层级起草KV的长上下文推测解码**<br>12月15日消息，HiDraft提出一种无训练的损失无损方法，通过层级起草KV缓存解决滑动窗口起草器无法读取远距离上下文的问题，显著提升长上下文下的解码速度。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.14420)）</sub>

#### 产业纵横

**Perplexity 获 Nvidia 投资估值 350 亿美元**<br>12月15日，Perplexity 转型企业 AI 后完成新一轮融资，估值达 350 亿美元，获得 Nvidia 大额支持。<br><sub>（来源：[TechCrunch](https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月14日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-15 22:41（北京时间）自动生成。</sub>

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
