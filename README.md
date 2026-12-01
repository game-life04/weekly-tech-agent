# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.02（周三）

> 今日 AI 与开源要闻 **16** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-02-kuaixun.md) · [公众号排版版](daily/2026/2026-12-02-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-02.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月2日 周三
今日 AI 与开源要闻 16 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 10 个 PR、提交 11 次
2. OpenAtomClub 合并 3 个 PR
3. intro2oss 合并 2 个 PR

【海外动态】
4. People must remain in control of the future
→ OpenAI proposes a starting point for shared AI safety standards to help ensure people remain in control as AI becomes m…
5. Voxtral Transcribe 3: Under the hood.
→ Voxtral Transcribe 3 achieves state-of-the-art transcription and diarization with support for more than 50 languages. I…
6. Forgotten, or just hidden? Stress testing how AI models unlearn
→ When AI “forgets,” is the information really gone? Standard tests can suggest an AI model has successfully forgotten sp…
7. Accurate scientific data curation and citation verification with Google Antigra…
→ New Scientific Literature customizations to turn papers into datasets and verified manuscripts.

【开源项目】
8. opendatalab/MinerU mineru-4.3.0-released
→ 次版本更新。
9. Inferact and Red Hat AI bring speculative decoding to Kimi K3.1 Pro and Muse Sp…
→ Inferact and Red Hat AI release DSpark and DFlash2 draft models for Kimi K3.1 Pro and Muse Spark Open, with evaluation…
10. baidu/Unlimited-SVG
→ 图文理解模型，许可证 mit。
11. seleniumartifact/t2i-fp8
→ T2I, T2I Windows x64 Portable, T2I Local AI WebUI FP8 CUDA Download, T2i Fp8。
12. mocasus/unprompted
→ Universal anti-slop web design skill, rules, reference tokens, and automated UI linter for AI coding agents。

【学术前沿】
13. ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression
→ Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before fu…
14. Skill-Venus: Towards Agent-Oriented Skill Search
→ As large language model (LLM) agents increasingly rely on external skills to solve complex tasks, effectively retrievin…
15. AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?
→ As Large Language Models (LLMs) advance in programming, complex game generation has emerged as a challenging testbed fo…
16. LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?
→ Looped Mixture-of-Experts (MoE) architectures revisit layer parameters across depths. This design increases effective d…

【活动预告】
· 12月3日 EuroVis 2027 论文截稿
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-02-kuaixun.md
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 10 个 PR、提交 11 次**<br>12月1日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 7 个有人参与开发，共新增 PR 6 个、合并 10 个，提交 11 次，新增代码 4358 行、删除 158 行，7 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 3 个 PR**<br>12月1日，数字基础设施维护 SIG的 OpenAtomClub 仓库新增 PR 3 个、合并 3 个、提交 8 次、新增代码 1521 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

**intro2oss 合并 2 个 PR**<br>12月1日，数字基础设施维护 SIG的 intro2oss 仓库合并 2 个，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/intro2oss)）</sub>

#### 海外动态

**People must remain in control of the future**<br>11月30日，OpenAI proposes a starting point for shared AI safety standards to help ensure people remain in control as AI becomes m…<br><sub>（来源：[OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future)）</sub>

**Voxtral Transcribe 3: Under the hood.**<br>12月1日，Voxtral Transcribe 3 achieves state-of-the-art transcription and diarization with support for more than 50 languages. I…<br><sub>（来源：[Mistral AI](https://mistral.ai/news/voxtral-transcribe-3-tech-deep-dive/)）</sub>

**Forgotten, or just hidden? Stress testing how AI models unlearn**<br>12月1日，When AI “forgets,” is the information really gone? Standard tests can suggest an AI model has successfully forgotten sp…<br><sub>（来源：[Microsoft Research](https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/)）</sub>

**Accurate scientific data curation and citation verification with Google Antigra…**<br>12月2日，New Scientific Literature customizations to turn papers into datasets and verified manuscripts.<br><sub>（来源：[Google DeepMind](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)）</sub>

#### 开源项目

**opendatalab/MinerU mineru-4.3.0-released**<br>12月1日，次版本更新。<br><sub>（来源：[GitHub 版本发布](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.3.0-released)）</sub>

**Inferact and Red Hat AI bring speculative decoding to Kimi K3.1 Pro and Muse Sp…**<br>12月1日，Inferact and Red Hat AI release DSpark and DFlash2 draft models for Kimi K3.1 Pro and Muse Spark Open, with evaluation…<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding)）</sub>

**baidu/Unlimited-SVG**<br>12月2日消息，图文理解模型，许可证 mit。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/baidu/Unlimited-SVG)）</sub>

**seleniumartifact/t2i-fp8**<br>12月2日消息，T2I, T2I Windows x64 Portable, T2I Local AI WebUI FP8 CUDA Download, T2i Fp8。<br><sub>（来源：[GitHub 新项目](https://github.com/seleniumartifact/t2i-fp8)）</sub>

**mocasus/unprompted**<br>12月2日消息，Universal anti-slop web design skill, rules, reference tokens, and automated UI linter for AI coding agents。<br><sub>（来源：[GitHub 新项目](https://github.com/mocasus/unprompted)）</sub>

#### 学术前沿

**ReSQue: Representative Surrogate Query for Streaming Video KV Cache Compression**<br>11月30日，Streaming video understanding requires multimodal large language models (MLLMs) to compress growing KV caches before fu…<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2611.41446)）</sub>

**Skill-Venus: Towards Agent-Oriented Skill Search**<br>12月2日消息，As large language model (LLM) agents increasingly rely on external skills to solve complex tasks, effectively retrievin…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2611.38132)）</sub>

**AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?**<br>12月2日消息，As Large Language Models (LLMs) advance in programming, complex game generation has emerged as a challenging testbed fo…<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2611.38800)）</sub>

**LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?**<br>12月2日消息，Looped Mixture-of-Experts (MoE) architectures revisit layer parameters across depths. This design increases effective d…<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2611.34821)）</sub>

### 活动预告

**EuroVis 2027 论文截稿**<br>12月3日，Eurographics Conference on Visualization（EuroVis 2027，CCF-B 类，图形学与多媒体）Full papers的论文提交截止时间为北京时间12月3日 19:59，摘要截止时间为11月24日 19:59。会议将于 May 31-June 4, 2027 在 Stuttgart, Germany 举行。<br><sub>（来源：[会议官网](https://eurovis27.github.io/web/)）</sub>

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>俱乐部动态的统计日期为12月1日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-02 01:23（北京时间）自动生成。</sub>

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
