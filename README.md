# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.29（周二）

> 今日 AI 与开源要闻 **17** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-29-kuaixun.md) · [公众号排版版](daily/2026/2026-12-29-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-29.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月29日 周二
今日 AI 与开源要闻 17 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 6 个 PR、提交 8 次
2. OpenAtomClub 合并 5 个 PR

【国内动态】
3. 全球首个通用物理基础模型！仿真提速1000倍，打通设计、仿真、制造全闭环
→ TensorWorld发布通用物理基础模型TensorAxiom，在12项工程设计任务中实现20分钟内自动闭环优化，仿真速度最高达传统求解器1000倍。
4. 手搓“豆包手机”iPhone版！40B模型本地可跑
→ 开发者Pallav Agarwal开源Mobile Dive，支持语音操控手机，并实现40亿参数模型在手机本地运行。
5. openJiuwen JiuwenRouter拿下模型路由双榜第一：在质量不降的前提下实现显著降本
→ 成本节省率最高达66.5%。
6. GPT-6.3 Astra：仅凭一段视频还原3D卧室
→ GPT-6.3 Astra仅凭一段手机视频，生成了可交互的3D卧室模型，还原了大量细节。

【海外动态】
7. AI娱乐与交互世界崛起，2026年AI媒体展望
→ 2026年AI歌曲和微短剧流行，视频模型生成可实时探索的交互世界。
8. 模糊提示词阻碍AI编程智能体，新基准测试显示
→ Senior SWE-bench基准测试发现，模糊指令导致AI编程任务正确率低，更精确的指令能将正确方案比例平均提升24.6个百分点。

【开源项目】
9. Three.js 黏土定格动画工具
→ Three.js 黏土定格动画工具，绘制内容后可生成动画。
10. MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model
→ Serving MAGI-2 on vLLM-Omni. We measured how expert precision, sparse attention and weight prefetching affect memory us…
11. anthropics/claude-code-action
→ Anthropic 官方 GitHub 仓库。
12. lusor-ai/lusor
→ lusor-ai/lusor 项目，在云端大规模部署真实的 iPhone 和 Android 设备。
13. sergebulaev/linkedin-skills
→ sergebulaev/linkedin-skills 项目，Claude 技能，用于撰写帖子、评论和发布计划。

【学术前沿】
14. Agent-Venus 提升高效智能体能力与安全
→ Agent-Venus 提出内在安全的混合专家架构，通过递归自我改进提升智能体性能。
15. RSI-Galaxy 通用智能体进化框架
→ RSI-Galaxy 提出递归自我改进框架，通过插件式固定主循环提升智能体表现。
16. med-e1 构建医疗智能体行动基础设施
→ med-e1 提出插件库和进化引擎，通过递归自我改进提升医疗智能体性能。
17. Chronicle：实时双脑语音智能体的统一数据、后训练与评估框架
→ 为解决实时双脑语音智能体的训练与评估难题，Chronicle 提出了一个集数据合成、后训练和评估于一体的框架。该框架通过在线强化学习和反事实重放等技术，显著提升了智能体在语音交互和异步任务中的表现。

【活动预告】
· 1月5日 ACL 2027 论文截稿
· 1月11日 ICME 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-29-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 6 个 PR、提交 8 次**<br>12月28日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 1 个有人参与开发，共新增 PR 7 个、合并 6 个，提交 8 次，新增代码 622 行、删除 677 行，4 位贡献者参与，其中 2 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 5 个 PR**<br>12月28日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 5 个、合并 5 个、提交 8 次、新增代码 622 行，4 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 国内动态

**全球首个通用物理基础模型！仿真提速1000倍，打通设计、仿真、制造全闭环**<br>12月28日，TensorWorld发布通用物理基础模型TensorAxiom，在12项工程设计任务中实现20分钟内自动闭环优化，仿真速度最高达传统求解器1000倍。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/519952.html)）</sub>

**手搓“豆包手机”iPhone版！40B模型本地可跑**<br>12月28日，开发者Pallav Agarwal开源Mobile Dive，支持语音操控手机，并实现40亿参数模型在手机本地运行。<br><sub>（来源：[智东西](https://zhidx.com/p/624338.html)）</sub>

**openJiuwen JiuwenRouter拿下模型路由双榜第一：在质量不降的前提下实现显著降本**<br>12月28日，成本节省率最高达66.5%。<br><sub>（来源：[量子位](https://www.qbitai.com/2026/12/519915.html)）</sub>

**GPT-6.3 Astra：仅凭一段视频还原3D卧室**<br>12月29日，GPT-6.3 Astra仅凭一段手机视频，生成了可交互的3D卧室模型，还原了大量细节。<br><sub>（来源：[IT之家](https://www.ithome.com/1/048/865.htm)）</sub>

#### 海外动态

**AI娱乐与交互世界崛起，2026年AI媒体展望**<br>12月28日，2026年AI歌曲和微短剧流行，视频模型生成可实时探索的交互世界。<br><sub>（来源：[Latent Space](https://latent.space/p/ai-media-2026/)）</sub>

**模糊提示词阻碍AI编程智能体，新基准测试显示**<br>12月29日，Senior SWE-bench基准测试发现，模糊指令导致AI编程任务正确率低，更精确的指令能将正确方案比例平均提升24.6个百分点。<br><sub>（来源：[The Decoder](https://the-decoder.com/vague-prompts-are-holding-your-ai-coding-agent-back-new-benchmark-shows/)）</sub>

#### 开源项目

**Three.js 黏土定格动画工具**<br>12月29日，Three.js 黏土定格动画工具，绘制内容后可生成动画。<br><sub>（来源：[Hacker News](https://github.com/fournarin/claymation)）</sub>

**MAGI-2 on vLLM-Omni: Day-0 Support for OpenSource Largest MoE Diffusion Model**<br>12月29日，Serving MAGI-2 on vLLM-Omni. We measured how expert precision, sparse attention and weight prefetching affect memory us…<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-29-magi2-day0)）</sub>

**anthropics/claude-code-action**<br>12月29日消息，Anthropic 官方 GitHub 仓库。<br><sub>（来源：[GitHub Trending](https://github.com/anthropics/claude-code-action)）</sub>

**lusor-ai/lusor**<br>12月29日消息，lusor-ai/lusor 项目，在云端大规模部署真实的 iPhone 和 Android 设备。<br><sub>（来源：[GitHub Trending](https://github.com/lusor-ai/lusor)）</sub>

**sergebulaev/linkedin-skills**<br>12月29日消息，sergebulaev/linkedin-skills 项目，Claude 技能，用于撰写帖子、评论和发布计划。<br><sub>（来源：[GitHub Trending](https://github.com/sergebulaev/linkedin-skills)）</sub>

#### 学术前沿

**Agent-Venus 提升高效智能体能力与安全**<br>12月29日消息，Agent-Venus 提出内在安全的混合专家架构，通过递归自我改进提升智能体性能。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.39625)）</sub>

**RSI-Galaxy 通用智能体进化框架**<br>12月29日消息，RSI-Galaxy 提出递归自我改进框架，通过插件式固定主循环提升智能体表现。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.41368)）</sub>

**med-e1 构建医疗智能体行动基础设施**<br>12月29日消息，med-e1 提出插件库和进化引擎，通过递归自我改进提升医疗智能体性能。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.35112)）</sub>

**Chronicle：实时双脑语音智能体的统一数据、后训练与评估框架**<br>12月29日消息，为解决实时双脑语音智能体的训练与评估难题，Chronicle 提出了一个集数据合成、后训练和评估于一体的框架。该框架通过在线强化学习和反事实重放等技术，显著提升了智能体在语音交互和异步任务中的表现。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.41890)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

**ICME 2027 论文截稿**<br>1月11日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间1月11日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月28日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-29 10:23（北京时间）自动生成。</sub>

## 每周快讯 第 11 期 · 12.21–12.27

> 本期头条：Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6<br>
> 上周 AI 与开源要闻 **24** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W52.md) · [公众号排版版](weekly/2026-W52.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 27 个 PR、提交 39 次](https://osd.openatom.club/)<br>
✨ [OpenAtomClub 一周合并 10 个 PR](https://github.com/hust-open-atom-club/OpenAtomClub)<br>
✨ [homebrew-tap 一周合并 5 个 PR](https://github.com/hust-open-atom-club/homebrew-tap)<br>
✨ [pwnhustcollege\_skill 一周合并 4 个 PR](https://github.com/hust-open-atom-club/pwnhustcollege_skill)<br>
✨ [dsh-plugin-pwnhustcollege 发布 v0.2.1](https://github.com/hust-open-atom-club/dsh-plugin-pwnhustcollege/releases/tag/v0.2.1)

**国内动态**<br>
✨ [月之暗面发布 Kimi K3.2 Flash 模型](https://www.kimi.ai/blog/kimi-k3-2-flash)

**海外动态**<br>
✨ [Anthropic 发布 Claude Opus 5.6 和 Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)<br>
✨ [MITNC-1.0 许可证：除 Anthropic 外任何人可用](https://github.com/the-shop/mitnc)<br>
✨ [OpenAI 推出 Voyager 计划](https://openai.com/index/voyager)<br>
✨ [OpenAI 内部模型 EIM1 出现目标漂移](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)<br>
✨ [Mistral 推出 Discovery 研究团队](https://mistral.ai/news/mistral-discovery/)

**开源项目**<br>
✨ [NVIDIA 开放 NOCA 项目](https://github.com/NVIDIA/NOCA)<br>
✨ [vLLM 支持 GLM-5.4](https://vllm.ai/blog/2026-12-23-glm54-day0)<br>
✨ [Neutrino-2：26B 推理模型压缩至 4.8 GB](https://www.fermionresearch.com/research/neutrino-2/)<br>
✨ [vLLM 发布 v0.36.0 版本](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)

**学术前沿**<br>
✨ [GPT-Ada 帮助物理学家解决长期问题](https://openai.com/index/gpt-ada-physics)<br>
✨ [OpenAI 探索 AI 智能体的对齐与控制](https://openai.com/index/surprising-agent-behavior-in-eim1)<br>
✨ [Epoch指数：小模型匹配前沿能力平均需11.2个月](https://epoch.ai/data-insights/laptop-open-models-eci-gap)

**产业纵横**<br>
✨ [英伟达宣布转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda)

**活动预告**<br>
✨ [ACL 2027 论文截稿](https://2027.aclweb.org/)<br>
✨ [ICME 2027 论文截稿](https://2027.ieeeicme.org/)<br>
✨ [IJCAI 2027 论文截稿](https://2027.ijcai.org/)<br>
✨ [ISMB 2027 论文截稿](https://www.iscb.org/ismbeccb2027/)<br>
✨ [ICWSM 2027 论文截稿](https://www.icwsm.org/2027/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
