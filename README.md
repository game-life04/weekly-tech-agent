# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.16（周三）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-16-kuaixun.md) · [公众号排版版](daily/2026/2026-12-16-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-16.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月16日 周三
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 6 个 PR、提交 11 次
2. pwn.hust.college 合并 4 个 PR
3. AtomGit-mobile4Harmony 合并 1 个 PR

【国内动态】
4. DeepSeek-v4.1-Flash-1214 权重发布
→ DeepSeek-v4.1-Flash-1214 是一个 763B 参数的图像-文本到文本模型，性能与更大规模的开源模型相当。

【海外动态】
5. Google DeepMind 推出 Lyria 4 音乐模型
→ Google DeepMind 发布 Lyria 4，提供人声分离编辑和工作室级音频，支持与音乐人协作。

【开源项目】
6. OpenAI 推出 Skydive 语音操控功能
→ OpenAI 为 Mac 版 ChatGPT 推出 Skydive，用户可通过语音指令实时操控电脑，反应速度快 17 倍。
7. walidboulanouar/freefall
→ freefall 是 macOS 上可与任意模型配合使用的语音+屏幕智能体，是 OpenAI Skydive 的开源替代方案。
8. ideogram-ai/Ideogram-4.6-dev-Comfy
→ 图像编辑模型，许可证 other。
9. unsloth/Qwen4-35B-A3B-GGUF
→ 图文理解模型。
10. openai/codex
→ Coding agent that runs in your terminal。

【学术前沿】
11. OpenPhysics-Bench：测量物理前沿的自主AI研究
→ 本文提出OpenPhysics-Bench基准，包含50个物理研究任务和41个开放问题，通过程序验证器评估AI代理的进展。实验显示AI代理在30个开放问题上取得突破，并产生35个新科学结果。
12. 基于Fisher-Hessian的混合格式量化
→ 针对大语言模型参数规模大难以部署的问题，提出FH-MFQ框架，在通道级自适应选择量化格式。实验表明该方法在LLaMA-2和LLaMA-3上优于单一格式量化，WikiText2困惑度提升1.19。
13. Orpheus-3B在塔吉克语语音合成中的微调
→ 通过微调Orpheus-3B模型实现塔吉克语语音合成，在5.79小时朗读语音上训练。在训练句子上达到15.91%词错误率，在FLEURS测试集上达到62.53%词错误率。
14. Irodori-TTS v5技术报告
→ Irodori-TTS v5是开放日语语音合成模型，支持零样本语音克隆和风格控制。在Joyo Kanji Yomi基准上达到95.1%阅读准确率，并发布MeanFlow蒸馏模型。

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-16-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 6 个 PR、提交 11 次**<br>12月15日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 4 个有人参与开发，共新增 PR 8 个、合并 6 个，提交 11 次，新增代码 695 行、删除 83 行，4 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**pwn.hust.college 合并 4 个 PR**<br>12月15日，pwn.hust.college SIG的 pwn.hust.college 仓库新增 PR 4 个、合并 4 个、提交 10 次、新增代码 518 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwn.hust.college)）</sub>

**AtomGit-mobile4Harmony 合并 1 个 PR**<br>12月15日，Agent SIG的 AtomGit-mobile4Harmony 仓库合并 1 个，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/AtomGit-mobile4Harmony)）</sub>

#### 国内动态

**DeepSeek-v4.1-Flash-1214 权重发布**<br>12月14日，DeepSeek-v4.1-Flash-1214 是一个 763B 参数的图像-文本到文本模型，性能与更大规模的开源模型相当。<br><sub>（来源：[Hacker News](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)）</sub>

#### 海外动态

**Google DeepMind 推出 Lyria 4 音乐模型**<br>12月16日，Google DeepMind 发布 Lyria 4，提供人声分离编辑和工作室级音频，支持与音乐人协作。<br><sub>（来源：[Google DeepMind](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)）</sub>

#### 开源项目

**OpenAI 推出 Skydive 语音操控功能**<br>12月15日，OpenAI 为 Mac 版 ChatGPT 推出 Skydive，用户可通过语音指令实时操控电脑，反应速度快 17 倍。<br><sub>（来源：[开源中国](https://www.oschina.net/news/504313/openai-skydive)）</sub>

**walidboulanouar/freefall**<br>12月16日消息，freefall 是 macOS 上可与任意模型配合使用的语音+屏幕智能体，是 OpenAI Skydive 的开源替代方案。<br><sub>（来源：[GitHub 新项目](https://github.com/walidboulanouar/freefall)）</sub>

**ideogram-ai/Ideogram-4.6-dev-Comfy**<br>12月16日消息，图像编辑模型，许可证 other。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)）</sub>

**unsloth/Qwen4-35B-A3B-GGUF**<br>12月16日消息，图文理解模型。<br><sub>（来源：[魔搭 ModelScope 热门模型](https://www.modelscope.cn/models/unsloth/Qwen4-35B-A3B-GGUF)）</sub>

**openai/codex**<br>12月16日消息，Coding agent that runs in your terminal。<br><sub>（来源：[GitHub Trending](https://github.com/openai/codex)）</sub>

#### 学术前沿

**OpenPhysics-Bench：测量物理前沿的自主AI研究**<br>12月16日消息，本文提出OpenPhysics-Bench基准，包含50个物理研究任务和41个开放问题，通过程序验证器评估AI代理的进展。实验显示AI代理在30个开放问题上取得突破，并产生35个新科学结果。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.18501)）</sub>

**基于Fisher-Hessian的混合格式量化**<br>12月16日消息，针对大语言模型参数规模大难以部署的问题，提出FH-MFQ框架，在通道级自适应选择量化格式。实验表明该方法在LLaMA-2和LLaMA-3上优于单一格式量化，WikiText2困惑度提升1.19。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.20546)）</sub>

**Orpheus-3B在塔吉克语语音合成中的微调**<br>12月16日消息，通过微调Orpheus-3B模型实现塔吉克语语音合成，在5.79小时朗读语音上训练。在训练句子上达到15.91%词错误率，在FLEURS测试集上达到62.53%词错误率。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.20173)）</sub>

**Irodori-TTS v5技术报告**<br>12月16日消息，Irodori-TTS v5是开放日语语音合成模型，支持零样本语音克隆和风格控制。在Joyo Kanji Yomi基准上达到95.1%阅读准确率，并发布MeanFlow蒸馏模型。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.20156)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月15日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-16 16:56（北京时间）自动生成。</sub>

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
