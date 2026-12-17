# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.17（周四）

> 今日 AI 与开源要闻 **18** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-17-kuaixun.md) · [公众号排版版](daily/2026/2026-12-17-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-17.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月17日 周四
今日 AI 与开源要闻 18 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 10 个 PR、提交 18 次
2. pwn.hust.college 合并 3 个 PR
3. OpenAtomClub 合并 2 个 PR

【国内动态】
4. GPT-6.3 Astra 20分钟还原碎纸机碎片
→ GPT-6.3 Astra能将P-4级碎纸机碎片在20分钟内完整复原，还原出姓名、证件号等隐私细节。
5. 国产开源2B模型将全模态交互塞进百元开发板
→ 国产开源2B模型将全模态交互能力集成到百元开发板上，突破实时智能的算力下限。

【海外动态】
6. Deutsche Telekom利用OpenAI实现实时通话翻译
→ Deutsche Telekom使用OpenAI模型和Codex构建实时AI通话翻译功能，打破语言障碍。
7. GPT-6.3：重写论文并粉碎心智
→ GPT-6.3 在 20 分钟内重写四份文档，若遗漏部分会发生什么？
8. OpenAI用自家AI造辣椒芯片，最高碾压英伟达17倍！
→ OpenAI首颗自研芯片Jalapeño每瓦性能最高达到英伟达旗舰Vera Rubin NVL72的17倍。
9. Gemini Titanium：前沿网络安全模型
→ Gemini Titanium是Google DeepMind推出的前沿网络安全模型，具有最先进的网络防御性能。

【开源项目】
10. Scaling Kimi K3.1 Pro on AMD Instinct MI355X with Multi-Node Disaggregated Infe…
→ vLLM 多节点推理在 AMD Instinct MI355X 上将 Kimi K3.1 Pro 扩展至 63.1M tok/$ 和 335 tok/s/user。
11. How we built raven-1 to evaluate million-token agent trajectories
→ raven-1 将 70M 参数投影模型与剪枝混合专家决策模型配对，低成本评估长达 5M token 的智能体轨迹。
12. shanraisshan/claude-code-best-practice
→ from vibe coding to agentic engineering - practice makes claude perfect。
13. promptfoo/promptfoo
→ Test your prompts, agents, and RAGs. Red teaming/pentesting/vulnerability scanning for AI. Compare performance of GPT,…
14. icodehq/icode-dive
→ Open-source alternative to OpenAI Skydive: voice-first, local-first computer-use harness with agent voice for Claude Co…

【学术前沿】
15. Just-in-Time Worlds: An Agentic World Model That Grows Where You Go
→ We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must cre…
16. 360°-JEPA: Latent Prediction Is All You Need
→ Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3…
17. NexTron: Next-Generation Training Engine for Frontier Models
→ The cost of advancing frontier intelligence depends as much on software as on hardware. We present NexTron, Physion Lab…
18. CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks
→ To solve long-horizon tasks, agentic approaches often leverage a high-level planner powered by a large pretrained model…

【活动预告】
· 12月24日 COLING 2027 论文截稿
· 12月24日 NAACL 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-17-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 10 个 PR、提交 18 次**<br>12月16日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 8 个有人参与开发，共新增 PR 4 个、合并 10 个，提交 18 次，新增代码 1692 行、删除 315 行，6 位贡献者参与，其中 1 位是第一次贡献。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**pwn.hust.college 合并 3 个 PR**<br>12月16日，pwn.hust.college SIG的 pwn.hust.college 仓库新增 PR 2 个、合并 3 个、提交 6 次、新增代码 338 行，3 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/pwn.hust.college)）</sub>

**OpenAtomClub 合并 2 个 PR**<br>12月16日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 1 个、合并 2 个、提交 4 次、新增代码 9 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 国内动态

**GPT-6.3 Astra 20分钟还原碎纸机碎片**<br>12月16日，GPT-6.3 Astra能将P-4级碎纸机碎片在20分钟内完整复原，还原出姓名、证件号等隐私细节。<br><sub>（来源：[雷峰网](https://www.leiphone.com/category/yanxishe/BPJtVL91lHdiSlPp.html)）</sub>

**国产开源2B模型将全模态交互塞进百元开发板**<br>12月17日，国产开源2B模型将全模态交互能力集成到百元开发板上，突破实时智能的算力下限。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/17/other/admin/128166/chatgpt-skydive%e6%9c%88%e8%b4%b9500%e5%88%80%e5%8f%aa%e5%a4%9f%e7%94%a82-7%e5%b0%8f%e6%97%b6%ef%bc%9f%e5%9b%bd%e4%ba%a7%e5%bc%80%e6%ba%902b%e6%8a%8a%e5%85%a8%e6%a8%a1%e6%80%81%e4%ba%a4%e4%ba%92/)）</sub>

#### 海外动态

**Deutsche Telekom利用OpenAI实现实时通话翻译**<br>12月16日，Deutsche Telekom使用OpenAI模型和Codex构建实时AI通话翻译功能，打破语言障碍。<br><sub>（来源：[OpenAI](https://openai.com/business/customer-stories/deutsche-telekom-iaw)）</sub>

**GPT-6.3：重写论文并粉碎心智**<br>12月16日，GPT-6.3 在 20 分钟内重写四份文档，若遗漏部分会发生什么？<br><sub>（来源：[Latent Space](https://latent.space/p/ainews-template-substack-style-bd107cc9b44bc123/)）</sub>

**OpenAI用自家AI造辣椒芯片，最高碾压英伟达17倍！**<br>12月17日，OpenAI首颗自研芯片Jalapeño每瓦性能最高达到英伟达旗舰Vera Rubin NVL72的17倍。<br><sub>（来源：[新智元](https://aiera.com.cn/2026/12/17/other/admin/128194/openai%e7%94%a8%e8%87%aa%e5%ae%b6ai%e9%80%a0%e8%be%a3%e6%a4%92%e8%8a%af%e7%89%87%ef%bc%8c%e6%9c%80%e9%ab%98%e7%a2%be%e5%8e%8b%e8%8b%b1%e4%bc%9f%e8%be%be17%e5%80%8d%ef%bc%81/)）</sub>

**Gemini Titanium：前沿网络安全模型**<br>12月17日，Gemini Titanium是Google DeepMind推出的前沿网络安全模型，具有最先进的网络防御性能。<br><sub>（来源：[Google DeepMind](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/)）</sub>

#### 开源项目

**Scaling Kimi K3.1 Pro on AMD Instinct MI355X with Multi-Node Disaggregated Infe…**<br>12月16日，vLLM 多节点推理在 AMD Instinct MI355X 上将 Kimi K3.1 Pro 扩展至 63.1M tok/<span>$</span> 和 335 tok/s/user。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x)）</sub>

**How we built raven-1 to evaluate million-token agent trajectories**<br>12月17日，raven-1 将 70M 参数投影模型与剪枝混合专家决策模型配对，低成本评估长达 5M token 的智能体轨迹。<br><sub>（来源：[LangChain 博客](https://www.langchain.com/blog/how-we-built-raven-1-million-token-trajectories)）</sub>

**shanraisshan/claude-code-best-practice**<br>12月17日消息，from vibe coding to agentic engineering - practice makes claude perfect。<br><sub>（来源：[GitHub Trending](https://github.com/shanraisshan/claude-code-best-practice)）</sub>

**promptfoo/promptfoo**<br>12月17日消息，Test your prompts, agents, and RAGs. Red teaming/pentesting/vulnerability scanning for AI. Compare performance of GPT,…<br><sub>（来源：[GitHub Trending](https://github.com/promptfoo/promptfoo)）</sub>

**icodehq/icode-dive**<br>12月17日消息，Open-source alternative to OpenAI Skydive: voice-first, local-first computer-use harness with agent voice for Claude Co…<br><sub>（来源：[GitHub 新项目](https://github.com/icodehq/icode-dive)）</sub>

#### 学术前沿

**Just-in-Time Worlds: An Agentic World Model That Grows Where You Go**<br>12月15日，We aim for a world that is not authored in advance but grows wherever the user goes. Such a just-in-time world must cre…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.22951)）</sub>

**360°-JEPA: Latent Prediction Is All You Need**<br>12月17日消息，Can plain pretrained visual encoders master 360^circ panoramic geometry through latent prediction alone? On a sphere, 3…<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.22573)）</sub>

**NexTron: Next-Generation Training Engine for Frontier Models**<br>12月17日消息，The cost of advancing frontier intelligence depends as much on software as on hardware. We present NexTron, Physion Lab…<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.20313)）</sub>

**CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks**<br>12月17日消息，To solve long-horizon tasks, agentic approaches often leverage a high-level planner powered by a large pretrained model…<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.18192)）</sub>

### 活动预告

**COLING 2027 论文截稿**<br>12月24日，International Conference on Computational Linguistics（COLING 2027，CCF-B 类，人工智能）Commitment deadline for long research p…的论文提交截止时间为北京时间12月24日 19:59。会议将于 May 9-14 (in-person) and 6-7 (virtual),… 在 Macau SAR, China / Online 举行。<br><sub>（来源：[会议官网](https://2027.coling-iccl.org/)）</sub>

**NAACL 2027 论文截稿**<br>12月24日，The Annual Conference of the North American Chapter of the Association for Computational Linguistics（NAACL 2027，CCF-B 类，人工智能）NAACL commitment after ARR meta-reviews…的论文提交截止时间为北京时间12月24日 19:59。会议将于 June 1-5, 2027 在 San Francisco, California, USA 举行。<br><sub>（来源：[会议官网](https://2027.naacl.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月16日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-17 08:56（北京时间）自动生成。</sub>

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
