# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.14（周一）

> 今日 AI 与开源要闻 **18** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-14-kuaixun.md) · [公众号排版版](daily/2026/2026-12-14-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-14.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月14日 周一
今日 AI 与开源要闻 18 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 5 个 PR、提交 8 次
2. pwn.hust.college 合并 3 个 PR
3. dsh-plugin-pwnhustcollege 合并 1 个 PR

【国内动态】
4. GPT-6.3 Astra流量爆表，OpenAI紧急调算力
→ GPT-6.3 Astra使用量激增，OpenAI紧急调配算力应对。
5. Think Tasks, Not Tokens：重新思考Agent时代的云计算
→ Marc Brooker分享AI编程Agent对开发者产出的跃升效应。
6. AI大模型周榜：GPT-6.3 Astra登顶前端榜，MiniMax M4首秀杀入第13名
→ Arena平台更新榜单，GPT-6.3 Astra首秀登顶前端开发榜，MiniMax M4位列第13。

【海外动态】
7. Nvidia Nanolize：用AI代理重构代码库
→ Nvidia Research has introduced Nanolize, a method that uses AI agents to rebuild open-source projects with 45 to 59 per…
8. GPT-6.3 Astra：视频与3D建模能力惊艳
→ OpenAI新模型GPT-6.3 Astra在视频和3D建模方面表现卓越。
9. Claude用户最大诉求是AI安全
→ Anthropic调查了49万用户，了解AI对其生活的影响及需求。

【开源项目】
10. Exploit-Garbage/Plumb
→ Autonomous multi-agent 0-day vulnerability research system for closed-source, self-hosted software — real deployment, l…
11. hejingzhouai/geminidock
→ GeminiDock：把 macOS 本机 Gemini.app（任务模式）变成纯后台、零弹窗的 CLI 与 MCP 子代理，供 Antigravity / Codex / Claude Code / Cursor 直接调用 | Turn…
12. VectifyAI/PageIndex
→ 📑 PageIndex: Document Index for Vectorless, Reasoning-based RAG。
13. Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend
→ vLLM在Atlas 950 SuperPoD上评估DeepSeek-V4.1-Flash的解码性能。
14. karpathy/nn-zero-to-hero
→ Neural Networks: Zero to Hero。

【学术前沿】
15. LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence
→ We introduce LingSante-3.1-flash, an open-weight mixture-of-experts model with 560B total parameters and 25B activated…
16. Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation
→ Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio recor…
17. Agentic Video Motion Editing with Point Tracks
→ Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should…
18. AuscultSafe: Learning When Not to Answer in Medical Audio-Language Models
→ As audio-language models move from classification toward open-ended clinical text generation, reliability becomes centr…

【活动预告】
· 12月15日 ICAPS 2027 论文截稿
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿

上周快讯（12.07–12.13）已出：https://github.com/game-life04/weekly-tech-agent/blob/main/weekly/2026-W50.md
完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-14-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 5 个 PR、提交 8 次**<br>12月13日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 5 个有人参与开发，共新增 PR 2 个、合并 5 个，提交 8 次，新增代码 12 行、删除 2 行，3 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**pwn.hust.college 合并 3 个 PR**<br>12月13日，pwn.hust.college SIG的 pwn.hust.college 仓库合并 3 个、提交 6 次、新增代码 12 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwn.hust.college)）</sub>

**dsh-plugin-pwnhustcollege 合并 1 个 PR**<br>12月13日，Agent SIG的 dsh-plugin-pwnhustcollege 仓库合并 1 个、提交 1 次，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/dsh-plugin-pwnhustcollege)）</sub>

#### 国内动态

**GPT-6.3 Astra流量爆表，OpenAI紧急调算力**<br>12月14日，GPT-6.3 Astra使用量激增，OpenAI紧急调配算力应对。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/14/other/admin/127810/gpt-6-3-astra%e6%b5%81%e9%87%8f%e7%88%86%e8%a1%a8%ef%bc%81openai%e7%b4%a7%e6%80%a5%e8%b0%83%e7%ae%97%e5%8a%9b/)）</sub>

**Think Tasks, Not Tokens：重新思考Agent时代的云计算**<br>12月14日，Marc Brooker分享AI编程Agent对开发者产出的跃升效应。<br><sub>（来源：[InfoQ 中文](https://www.infoq.cn/article/lfD7RfLSYeh12eFzVFb1?utm_source=rss&utm_medium=article)）</sub>

**AI大模型周榜：GPT-6.3 Astra登顶前端榜，MiniMax M4首秀杀入第13名**<br>12月14日，Arena平台更新榜单，GPT-6.3 Astra首秀登顶前端开发榜，MiniMax M4位列第13。<br><sub>（来源：[IT之家](https://www.ithome.com/1/041/580.htm)）</sub>

#### 海外动态

**Nvidia Nanolize：用AI代理重构代码库**<br>12月13日，Nvidia Research has introduced Nanolize, a method that uses AI agents to rebuild open-source projects with 45 to 59 per…<br><sub>（来源：[The Decoder](https://the-decoder.com/nvidias-nanolize-uses-ai-agents-to-rebuild-bloated-codebases-from-scratch/)）</sub>

**GPT-6.3 Astra：视频与3D建模能力惊艳**<br>12月14日，OpenAI新模型GPT-6.3 Astra在视频和3D建模方面表现卓越。<br><sub>（来源：[Simon Willison](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)）</sub>

**Claude用户最大诉求是AI安全**<br>12月14日，Anthropic调查了49万用户，了解AI对其生活的影响及需求。<br><sub>（来源：[TechCrunch](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/)）</sub>

#### 开源项目

**Exploit-Garbage/Plumb**<br>12月14日消息，Autonomous multi-agent 0-day vulnerability research system for closed-source, self-hosted software — real deployment, l…<br><sub>（来源：[GitHub 新项目](https://github.com/Exploit-Garbage/Plumb)）</sub>

**hejingzhouai/geminidock**<br>12月14日消息，GeminiDock：把 macOS 本机 Gemini.app（任务模式）变成纯后台、零弹窗的 CLI 与 MCP 子代理，供 Antigravity / Codex / Claude Code / Cursor 直接调用 \| Turn…<br><sub>（来源：[GitHub 新项目](https://github.com/hejingzhouai/geminidock)）</sub>

**VectifyAI/PageIndex**<br>12月14日消息，📑 PageIndex: Document Index for Vectorless, Reasoning-based RAG。<br><sub>（来源：[GitHub Trending](https://github.com/VectifyAI/PageIndex)）</sub>

**Serving DeepSeek-V4.1-Flash on Atlas 950 SuperPoD with vLLM Ascend**<br>12月14日，vLLM在Atlas 950 SuperPoD上评估DeepSeek-V4.1-Flash的解码性能。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash)）</sub>

**karpathy/nn-zero-to-hero**<br>12月14日消息，Neural Networks: Zero to Hero。<br><sub>（来源：[GitHub Trending](https://github.com/karpathy/nn-zero-to-hero)）</sub>

#### 学术前沿

**LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence**<br>12月14日消息，We introduce LingSante-3.1-flash, an open-weight mixture-of-experts model with 560B total parameters and 25B activated…<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.16318)）</sub>

**Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation**<br>12月14日消息，Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio recor…<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.15631)）</sub>

**Agentic Video Motion Editing with Point Tracks**<br>12月14日消息，Many video edits change what happens rather than how things look: a pass should reach another player, or a ball should…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.17336)）</sub>

**AuscultSafe: Learning When Not to Answer in Medical Audio-Language Models**<br>12月14日消息，As audio-language models move from classification toward open-ended clinical text generation, reliability becomes centr…<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.18411)）</sub>

### 活动预告

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月13日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-14 16:35（北京时间）自动生成。</sub>

## 每周快讯 第 9 期 · 12.07–12.13

> 本期头条：GPT‑6.3 Astra 模型发布<br>
> 上周 AI 与开源要闻 **28** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W50.md) · [公众号排版版](weekly/2026-W50.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 72 个 PR、提交 61 次](https://osd.openatom.club/)<br>
✨ [hustsync.rs 一周合并 47 个 PR](https://github.com/hust-open-atom-club/hustsync.rs)<br>
✨ [Open-Source-Dashboard 一周合并 6 个 PR](https://github.com/hust-open-atom-club/Open-Source-Dashboard)<br>
✨ [AtomGit-Mobile4Android 一周合并 5 个 PR](https://github.com/hust-open-atom-club/AtomGit-Mobile4Android)

**国内动态**<br>
✨ [美国国家安全局拟限制AI密码学研究，谷歌等暂停相关研究](https://www.ithome.com/1/037/798.htm)<br>
✨ [中山大学开源多智能体具身智能项目](https://aiera.com.cn/2026/12/07/other/admin/126983/%e4%b8%96%e7%95%8c%e9%a6%96%e4%b8%aa%ef%bc%81%e4%b8%ad%e5%b1%b1%e5%a4%a7%e5%ad%a6%e5%bc%80%e6%ba%90%ef%bc%8c%e5%a4%9a%e6%99%ba%e8%83%bd%e4%bd%93%e5%85%b7%e8%ba%ab%e6%99%ba%e8%83%bd%e8%bf%88%e5%85%a5/)<br>
✨ [突发！OpenAI、Anthropic紧急声明，内部AI或威胁全网安全，两家急锁模型](https://aiera.com.cn/2026/12/07/other/admin/127013/%e7%aa%81%e5%8f%91%ef%bc%81openai%e3%80%81anthropic%e7%b4%a7%e6%80%a5%e5%a3%b0%e6%98%8e%ef%bc%8c%e5%86%85%e9%83%a8ai%e6%88%96%e5%a8%81%e8%83%81%e5%85%a8%e7%bd%91%e5%ae%89%e5%85%a8%ef%bc%8c%e4%b8%a4/)<br>
✨ [Kimi K3.1 Pro 在新网络靶场表现媲美 Claude Mythos 5](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)<br>
✨ [智源、北大联合发布 StreamDLM：首个基于扩散语言的实时流式视频理解模型](https://www.leiphone.com/category/industrynews/KQJfVNKO4tbigD84.html)<br>
✨ [3个月36篇！港中文等18校综述：视频模型集体变「生成式渲染器」](https://aiera.com.cn/2026/12/11/other/admin/127567/3%e4%b8%aa%e6%9c%8836%e7%af%87%ef%bc%81%e6%b8%af%e4%b8%ad%e6%96%87%e7%ad%8918%e6%a0%a1%e7%bb%bc%e8%bf%b0%ef%bc%9a%e8%a7%86%e9%a2%91%e6%a8%a1%e5%9e%8b%e9%9b%86%e4%bd%93%e5%8f%98%e3%80%8c%e7%94%9f/)

**海外动态**<br>
✨ [Qwen-SVG：统一多模态语义表示](https://github.com/QwenLM/Qwen-SVG)<br>
✨ [OpenAI 向旧金山住房加速基金投资](https://openai.com/index/investing-in-san-francisco-housing)<br>
✨ [OpenAI 致敬人权捍卫者](https://openai.com/index/honoring-human-rights-defenders)<br>
✨ [Easing power grid congestion](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)<br>
✨ [你的儿子是开源 AI 黑客吗？](https://trustmebrocertificateauthority.com/doc/cs/security/2026-12-10-treginaldgibbons-isyoursonanopensourceaihacker.html)<br>
✨ [GPT‑6.3 Astra 模型发布](https://openai.com/index/introducing-gpt-6-3-astra)

**开源项目**<br>
✨ [RinDig/icm-architect](https://github.com/RinDig/icm-architect)<br>
✨ [vLLM Sleep Now Gives the Trainer the Whole GPU, Leaving Just 3 MiB](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu)<br>
✨ [langgenius/dify 1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0)<br>
✨ [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron)

**学术前沿**<br>
✨ [LoopMax：循环Transformer的激进推测解码](https://arxiv.org/abs/2612.11533)<br>
✨ [3AGameFactory-GameBench：评估LLM游戏开发能力的基准](https://arxiv.org/abs/2612.01413)<br>
✨ [Coding2Anything：代码即生成接口](https://arxiv.org/abs/2612.11844)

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
