# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 11.30（周一）

> 今日 AI 与开源要闻 **12** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-11-30-kuaixun.md) · [公众号排版版](daily/2026/2026-11-30-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-11-30.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】11月30日 周一
今日 AI 与开源要闻 12 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 3 个 PR、提交 3 次
2. pwnhustcollege_skill 合并 2 个 PR
3. Robustone 新增 1 个 PR

【开源项目】
4. gguf-radar：检查 LLM 模型文件中隐藏的恶意软件
→ 检查 LLM 模型文件中隐藏的恶意软件和中毒聊天模板，并构建干净的 GGUF 文件。
5. clipy：AI 原生屏幕录制工具
→ 支持录制屏幕并说话，方便分享和 AI 代理使用。
6. Kandinsky-ImageSR-2.0：图像编辑模型
→ 图像编辑模型，许可证 mit。
7. Termexo v0.18.1 与 Fleet v0.1.1 发布
→ Termexo 发布新版本，支持桌面悬浮监控和多机编排，提供跨平台安装包。
8. XXL-AI v1.8.0 发布
→ XXL-AI 增强了可观测性，新增会话信息面板和长期记忆强化功能。

【学术前沿】
9. Anthropic 利用 Claude 拆解 270 位大数
→ Anthropic 利用 Claude 和集群闲置算力，成功将一个 270 位的大数拆解为两个质数。
10. TrojanMaxxing：利用权重空间编程实现 VLM 后门
→ 通过将后门问题重构为权重空间编程任务，提出了一种新的 VLM 后门策略。
11. DRBench Pro：面向专业深度研究智能体的知识基准
→ 通过构建本地知识树和生成基于证据的评分标准，从知识覆盖结构的角度评估智能体。
12. Let the Fixer Decide：训练代码定位器
→ 利用冻结的修复者对定位进行评分，通过加权监督微调训练定位器。

【活动预告】
· 12月3日 EuroVis 2027 论文截稿
· 12月12日 AAMAS 2027 论文截稿

上周快讯（11.23–11.29）已出：https://github.com/game-life04/weekly-tech-agent/blob/main/weekly/2026-W48.md
完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-11-30-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 3 个 PR、提交 3 次**<br>11月29日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 122 个仓库中有 2 个有人参与开发，共新增 PR 4 个、合并 3 个，提交 3 次，新增代码 394 行、删除 33 行，2 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**pwnhustcollege\_skill 合并 2 个 PR**<br>11月29日，pwn.hust.college SIG的 pwnhustcollege\_skill 仓库新增 PR 2 个、合并 2 个、提交 2 次、新增代码 392 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwnhustcollege_skill)）</sub>

**Robustone 新增 1 个 PR**<br>11月29日，R² SIG的 Robustone 仓库新增 PR 1 个，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/Robustone)）</sub>

#### 开源项目

**gguf-radar：检查 LLM 模型文件中隐藏的恶意软件**<br>11月30日消息，检查 LLM 模型文件中隐藏的恶意软件和中毒聊天模板，并构建干净的 GGUF 文件。<br><sub>（来源：[GitHub 新项目](https://github.com/Root0ne/gguf-radar)）</sub>

**clipy：AI 原生屏幕录制工具**<br>11月30日消息，支持录制屏幕并说话，方便分享和 AI 代理使用。<br><sub>（来源：[GitHub 新项目](https://github.com/clipy-recorder/clipy)）</sub>

**Kandinsky-ImageSR-2.0：图像编辑模型**<br>11月30日消息，图像编辑模型，许可证 mit。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)）</sub>

**Termexo v0.18.1 与 Fleet v0.1.1 发布**<br>11月30日，Termexo 发布新版本，支持桌面悬浮监控和多机编排，提供跨平台安装包。<br><sub>（来源：[开源中国](https://www.oschina.net/news/503887)）</sub>

**XXL-AI v1.8.0 发布**<br>11月30日，XXL-AI 增强了可观测性，新增会话信息面板和长期记忆强化功能。<br><sub>（来源：[开源中国](https://www.oschina.net/news/503886)）</sub>

#### 学术前沿

**Anthropic 利用 Claude 拆解 270 位大数**<br>11月30日，Anthropic 利用 Claude 和集群闲置算力，成功将一个 270 位的大数拆解为两个质数。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/11/30/other/admin/125881/rsa%e4%b9%8b%e7%88%b6%e5%bc%9f%e5%ad%90%e5%b8%a6claude%e5%87%ba%e6%89%8b%ef%bc%81%e6%8d%a1%e6%9c%ba%e6%88%bf%e9%97%b2%e7%bd%ae%e7%ae%97%e5%8a%9b%ef%bc%8c10%e5%a4%a9%e6%8b%86%e5%bc%80270%e4%bd%8d/)）</sub>

**TrojanMaxxing：利用权重空间编程实现 VLM 后门**<br>11月30日，通过将后门问题重构为权重空间编程任务，提出了一种新的 VLM 后门策略。<br><sub>（来源：[Hacker News](https://arxiv.org/abs/2611.27425)）</sub>

**DRBench Pro：面向专业深度研究智能体的知识基准**<br>11月30日消息，通过构建本地知识树和生成基于证据的评分标准，从知识覆盖结构的角度评估智能体。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2611.34852)）</sub>

**Let the Fixer Decide：训练代码定位器**<br>11月30日消息，利用冻结的修复者对定位进行评分，通过加权监督微调训练定位器。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2611.12164)）</sub>

### 活动预告

**EuroVis 2027 论文截稿**<br>12月3日，Eurographics Conference on Visualization（EuroVis 2027，CCF-B 类，图形学与多媒体）Full papers的论文提交截止时间为北京时间12月3日 19:59，摘要截止时间为11月24日 19:59。会议将于 May 31-June 4, 2027 在 Stuttgart, Germany 举行。<br><sub>（来源：[会议官网](https://eurovis27.github.io/web/)）</sub>

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为11月29日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-11-30 09:19（北京时间）自动生成。</sub>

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
