# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.06（周日）

> 今日 AI 与开源要闻 **10** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-06-kuaixun.md) · [公众号排版版](daily/2026/2026-12-06-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-06.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月6日 周日
今日 AI 与开源要闻 10 条，3 分钟速读

【俱乐部动态】
1. 俱乐部新建 dsh-plugin-weoa-cli 仓库

【开源项目】
2. Weavon 发布 3.13 版本
→ Weavon 发布 3.13 版本，是一个安全的 Rust 实现的 Pandoc 替代品，支持 129 种格式。
3. awesome-design-md：品牌设计系统分析集合
→ awesome-design-md 是一个收集热门品牌设计系统 DESIGN.md 文件的分析集合，可帮助编码代理生成匹配的 UI。
4. microsoft/FreeHand：模型决策代理框架
→ microsoft/FreeHand 是一个模型决策代理框架，通过简短提示和 bash 工具，在多种设置中击败了 Codex 等竞品。
5. MIT 免费 AI API 项目
→ MIT Institute of AI 发布免费 AI API 项目，提供 Claude、GPT、GLM 等顶级模型。
6. XorbitsAI推理引擎 发布 5.0.0 版本
→ XorbitsAI推理引擎发布5.0.0版本，内置Xinference AI助手，支持在控制台使用自然语言交互。

【学术前沿】
7. Looped Transformer：共享 Token 潜在变量
→ Looped Transformer 提出共享 Token 潜在变量，实现约 12× 的 KV 缓存压缩和 28.4% 的训练 FLOPs 减少。
8. DriveSink：视觉 Token 压缩框架
→ DriveSink 是面向驾驶 MLLMs 的视觉 Token 压缩框架，通过注意力汇补偿提升推理效率。
9. Ontology-RAG：零 LLM 索引主体-文档本体与接收者类型虚拟集遍历
→ 多跳检索增强生成面临成本-精度困境。Ontology-RAG 基于 OntologyWorld 和接收者类型 Outline VirtualSet 代数，无需离线 LLM 调用构建规范化本体，通过 Light Mode 和 Heavy Mode 实现多跳推理，在 3,000 个查询上达到 86.48% 的 Recall@5。
10. CurveK：批量推测解码的吞吐量曲线估计
→ 推测解码的效率取决于选择合适的草稿长度 k。CurveK 将动态草稿长度选择建模为估计批量吞吐量曲线并选择其峰值，从验证器已返回的接受 Token 深度估计曲线，无需额外训练或修改验证过程，在 8B 和 70B 模型上提升吞吐量。

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-06-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**俱乐部新建 dsh-plugin-weoa-cli 仓库**<br>12月4日，俱乐部在 GitHub 上新建 dsh-plugin-weoa-cli 仓库，仓库简介：DeepSeek Harness plugin: read-only WeChat Official Account access through weoa-cli (status, whoami,…。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/dsh-plugin-weoa-cli)）</sub>

#### 开源项目

**Weavon 发布 3.13 版本**<br>12月5日，Weavon 发布 3.13 版本，是一个安全的 Rust 实现的 Pandoc 替代品，支持 129 种格式。<br><sub>（来源：[Hacker News](https://github.com/weavon/weavon)）</sub>

**awesome-design-md：品牌设计系统分析集合**<br>12月6日消息，awesome-design-md 是一个收集热门品牌设计系统 DESIGN.md 文件的分析集合，可帮助编码代理生成匹配的 UI。<br><sub>（来源：[GitHub Trending](https://github.com/VoltAgent/awesome-design-md)）</sub>

**microsoft/FreeHand：模型决策代理框架**<br>12月6日消息，microsoft/FreeHand 是一个模型决策代理框架，通过简短提示和 bash 工具，在多种设置中击败了 Codex 等竞品。<br><sub>（来源：[GitHub 新项目](https://github.com/microsoft/FreeHand)）</sub>

**MIT 免费 AI API 项目**<br>12月6日消息，MIT Institute of AI 发布免费 AI API 项目，提供 Claude、GPT、GLM 等顶级模型。<br><sub>（来源：[GitHub 新项目](https://github.com/rinbayconra1977/mit-institute-free-ai-api)）</sub>

**XorbitsAI推理引擎 发布 5.0.0 版本**<br>12月6日，XorbitsAI推理引擎发布5.0.0版本，内置Xinference AI助手，支持在控制台使用自然语言交互。<br><sub>（来源：[GitHub 版本发布](https://github.com/xorbitsai/inference/releases/tag/v5.0.0)）</sub>

#### 学术前沿

**Looped Transformer：共享 Token 潜在变量**<br>12月6日消息，Looped Transformer 提出共享 Token 潜在变量，实现约 12× 的 KV 缓存压缩和 28.4% 的训练 FLOPs 减少。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2611.39694)）</sub>

**DriveSink：视觉 Token 压缩框架**<br>12月6日消息，DriveSink 是面向驾驶 MLLMs 的视觉 Token 压缩框架，通过注意力汇补偿提升推理效率。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.05634)）</sub>

**Ontology-RAG：零 LLM 索引主体-文档本体与接收者类型虚拟集遍历**<br>12月6日消息，多跳检索增强生成面临成本-精度困境。Ontology-RAG 基于 OntologyWorld 和接收者类型 Outline VirtualSet 代数，无需离线 LLM 调用构建规范化本体，通过 Light Mode 和 Heavy Mode 实现多跳推理，在 3,000 个查询上达到 86.48% 的 Recall\@5。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2612.05414)）</sub>

**CurveK：批量推测解码的吞吐量曲线估计**<br>12月6日消息，推测解码的效率取决于选择合适的草稿长度 k。CurveK 将动态草稿长度选择建模为估计批量吞吐量曲线并选择其峰值，从验证器已返回的接受 Token 深度估计曲线，无需额外训练或修改验证过程，在 8B 和 70B 模型上提升吞吐量。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.05252)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月4日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-06 08:57（北京时间）自动生成。</sub>

## 每周快讯 第 7 期 · 11.23–11.29

> 本期头条：OpenAI GPT-6展现内在蛋白质设计能力<br>
> 上周 AI 与开源要闻 **24** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W48.md) · [公众号排版版](weekly/2026-W48.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 30 个 PR、提交 43 次](https://osd.openatom.club/)<br>
✨ [homebrew-tap 一周合并 15 个 PR](https://github.com/hust-open-atom-club/homebrew-tap)<br>
✨ [TranslateProject 一周合并 6 个 PR](https://github.com/hust-open-atom-club/TranslateProject)<br>
✨ [AtomGit-Mobile4Android 一周合并 3 个 PR](https://github.com/hust-open-atom-club/AtomGit-Mobile4Android)<br>
✨ [atomgit-cli 发布 v0.7.5](https://github.com/hust-open-atom-club/atomgit-cli/releases/tag/v0.7.5)

**国内动态**<br>
✨ [智谱AI发布GLM-5.4首个循环Transformer](https://z.ai/blog/glm-5.4)<br>
✨ [蚂蚁开源Ling-3.2-air模型](https://www.ithome.com/1/031/426.htm)<br>
✨ [蚂蚁开源LingBot-Map跨任务空间记忆基模](https://www.qbitai.com/2026/11/513227.html)<br>
✨ [豆包工作接入剪映官方插件](https://zhidx.com/p/615139.html)<br>
✨ [月之暗面向科学家提供最高2万美元Kimi API额度](https://www.solidot.org/story?sid=86015)

**海外动态**<br>
✨ [Shirudo开源运行时帮助保护Linux系统](https://openai.com/index/introducing-shirudo)

**开源项目**<br>
✨ [MoRI UMBP在NVMe上运行智能体KV缓存](https://vllm.ai/blog/2026-11-23-skip-the-dram-tier)<br>
✨ [llama.cpp发布1.1.0版本](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.0)<br>
✨ [llama-cpp-rdna-boosts 优化 AMD 显卡推理](https://devnull.land/amd-specific-llama-cpp)<br>
✨ [llm.asm 实现 Qwen3-0.6B 推理](https://github.com/alesha-pro/llm.asm)

**学术前沿**<br>
✨ [OpenAI提出衡量AI进展的新指标Perplexity](https://openai.com/index/perplexity-and-intelligence)<br>
✨ [OpenAI GPT-6展现内在蛋白质设计能力](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities)<br>
✨ [Google 发布 Cogentic 研究论文](https://github.com/google-research/google-research/tree/master/cogentic_research_papers)

**产业纵横**<br>
✨ [MiniMax内部模型MIM破译密码学悬案](https://www.leiphone.com/category/yanxishe/T2xmmiMAC6WbuuCM.html)

**活动预告**<br>
✨ [EuroVis 2027 论文截稿](https://eurovis27.github.io/web/)<br>
✨ [AAMAS 2027 论文截稿](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)<br>
✨ [ICAPS 2027 论文截稿](https://icaps27.icaps-conference.org/)<br>
✨ [COLING 2027 论文截稿](https://2027.coling-iccl.org/)<br>
✨ [NAACL 2027 论文截稿](https://2027.naacl.org/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
