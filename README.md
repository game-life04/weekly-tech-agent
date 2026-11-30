# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.01（周二）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-01-kuaixun.md) · [公众号排版版](daily/2026/2026-12-01-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-01.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月1日 周二
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 8 个 PR、提交 16 次
2. pwnhustcollege_skill 合并 8 个 PR
3. pwn.hust.college 新增 1 个 PR

【国内动态】
4. 小米开源 Xiaomi-Lens-0 多模态模型
→ 小米开源 4B 多模态模型 Xiaomi-Lens-0，支持指代定位、推理分割等六类视觉任务。

【海外动态】
5. Mistral 发布 Clipstral 多模态嵌入模型
→ Mistral 推出 Clipstral 模型，统一处理图像、视频和多语言文本，支持快速灵活部署。
6. IBM 发布 Granite Docling V2 模型
→ IBM 发布 Granite Docling V2，两个紧凑型开放模型可将页面转换为完整结构化文档。

【开源项目】
7. gemma-3-local-ai-win64 本地运行 Gemma 3
→ chunkbuffer 推出 Windows 本地推理运行器，支持 CUDA 12.8 和 FP8 格式。
8. oobabooga-webui 本地运行 Oobabooga
→ mays69426 提供 Windows 本地推理运行器，支持 CUDA 12.8 和 FP8 格式。
9. twenty 开源 AI 替代 Salesforce
→ The open alternative to Salesforce, designed for AI.
10. appwrite 开源云平台
→ appwrite 提供包含认证、数据库和存储等功能的云平台。

【学术前沿】
11. ZenAttention 优化长视频生成
→ ZenAttention 在量化 KV 缓存上直接计算 4 位注意力，提升推理速度。
12. Maco-RL 扩展智能体能力
→ Maco-RL 通过混合任务强化学习提升 Qwen3.5-27B 模型的性能。
13. 更知情的教师，更不可靠的监督：检索增强生成的实证分析
→ 有策略蒸馏训练学生模型时，教师提供金标准答案反而可能降低监督质量。研究发现，教师选择正确响应更频繁，但可能分配不兼容的信用。匹配答案序列的监督微调能显著缩小梯度一致性差距，表明监督序列在连接教师知识与学生学习中起关键作用。
14. 多适配器LLM服务系统如何评估？62篇多LoRA服务论文的实证研究
→ 多LoRA服务已成为共享加速器上的系统问题。本文对62篇论文中的系统评估方法进行了实证研究，发现不同论文中“vLLM”基线定义不一，吞吐量增益差异巨大。研究还指出缺乏公开的带有适配器标识符的语言模型服务请求轨迹。

【活动预告】
· 12月3日 EuroVis 2027 论文截稿
· 12月12日 AAMAS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-01-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 8 个 PR、提交 16 次**<br>11月30日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 122 个仓库中有 3 个有人参与开发，共新增 PR 10 个、合并 8 个，提交 16 次，新增代码 292 行、删除 118 行，3 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**pwnhustcollege\_skill 合并 8 个 PR**<br>11月30日，pwn.hust.college SIG的 pwnhustcollege\_skill 仓库新增 PR 8 个、合并 8 个、提交 16 次、新增代码 292 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwnhustcollege_skill)）</sub>

**pwn.hust.college 新增 1 个 PR**<br>11月30日，pwn.hust.college SIG的 pwn.hust.college 仓库新增 PR 1 个，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwn.hust.college)）</sub>

#### 国内动态

**小米开源 Xiaomi-Lens-0 多模态模型**<br>11月30日，小米开源 4B 多模态模型 Xiaomi-Lens-0，支持指代定位、推理分割等六类视觉任务。<br><sub>（来源：[智东西](https://zhidx.com/p/615566.html)）</sub>

#### 海外动态

**Mistral 发布 Clipstral 多模态嵌入模型**<br>11月30日，Mistral 推出 Clipstral 模型，统一处理图像、视频和多语言文本，支持快速灵活部署。<br><sub>（来源：[Mistral AI](https://mistral.ai/news/mistral-multimodal-embed/)）</sub>

**IBM 发布 Granite Docling V2 模型**<br>11月30日，IBM 发布 Granite Docling V2，两个紧凑型开放模型可将页面转换为完整结构化文档。<br><sub>（来源：[Hugging Face 博客](https://huggingface.co/blog/ibm-granite/granite-docling-v2-compact-vision-language-models)）</sub>

#### 开源项目

**gemma-3-local-ai-win64 本地运行 Gemma 3**<br>12月1日消息，chunkbuffer 推出 Windows 本地推理运行器，支持 CUDA 12.8 和 FP8 格式。<br><sub>（来源：[GitHub 新项目](https://github.com/chunkbuffer/gemma-3-local-ai-win64)）</sub>

**oobabooga-webui 本地运行 Oobabooga**<br>12月1日消息，mays69426 提供 Windows 本地推理运行器，支持 CUDA 12.8 和 FP8 格式。<br><sub>（来源：[GitHub 新项目](https://github.com/mays69426/oobabooga-webui)）</sub>

**twenty 开源 AI 替代 Salesforce**<br>12月1日消息，The open alternative to Salesforce, designed for AI.<br><sub>（来源：[GitHub Trending](https://github.com/twentyhq/twenty)）</sub>

**appwrite 开源云平台**<br>12月1日消息，appwrite 提供包含认证、数据库和存储等功能的云平台。<br><sub>（来源：[GitHub Trending](https://github.com/appwrite/appwrite)）</sub>

#### 学术前沿

**ZenAttention 优化长视频生成**<br>12月1日消息，ZenAttention 在量化 KV 缓存上直接计算 4 位注意力，提升推理速度。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2611.35314)）</sub>

**Maco-RL 扩展智能体能力**<br>12月1日消息，Maco-RL 通过混合任务强化学习提升 Qwen3.5-27B 模型的性能。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2611.34703)）</sub>

**更知情的教师，更不可靠的监督：检索增强生成的实证分析**<br>12月1日消息，有策略蒸馏训练学生模型时，教师提供金标准答案反而可能降低监督质量。研究发现，教师选择正确响应更频繁，但可能分配不兼容的信用。匹配答案序列的监督微调能显著缩小梯度一致性差距，表明监督序列在连接教师知识与学生学习中起关键作用。<br><sub>（来源：[arXiv · 长上下文与检索](https://arxiv.org/abs/2611.36826)）</sub>

**多适配器LLM服务系统如何评估？62篇多LoRA服务论文的实证研究**<br>12月1日消息，多LoRA服务已成为共享加速器上的系统问题。本文对62篇论文中的系统评估方法进行了实证研究，发现不同论文中“vLLM”基线定义不一，吞吐量增益差异巨大。研究还指出缺乏公开的带有适配器标识符的语言模型服务请求轨迹。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2611.35270)）</sub>

### 活动预告

**EuroVis 2027 论文截稿**<br>12月3日，Eurographics Conference on Visualization（EuroVis 2027，CCF-B 类，图形学与多媒体）Full papers的论文提交截止时间为北京时间12月3日 19:59，摘要截止时间为11月24日 19:59。会议将于 May 31-June 4, 2027 在 Stuttgart, Germany 举行。<br><sub>（来源：[会议官网](https://eurovis27.github.io/web/)）</sub>

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为11月30日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-01 00:56（北京时间）自动生成。</sub>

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
