# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.10（周四）

> 今日 AI 与开源要闻 **13** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-10-kuaixun.md) · [公众号排版版](daily/2026/2026-12-10-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-10.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月10日 周四
今日 AI 与开源要闻 13 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 32 个 PR、提交 14 次
2. hustsync.rs 合并 26 个 PR
3. Open-Source-Dashboard 合并 3 个 PR

【国内动态】
4. Kimi K3.1 Pro 在新网络靶场表现媲美 Claude Mythos 5
→ 月之暗面 Kimi K3.1 Pro 是首个达到该能力的开源权重模型，使开源模型在攻击性网络任务上与闭源前沿的差距从 6-10 个月缩短至 4-7 个月。

【开源项目】
5. huggingface/transformers v5.27.0
→ huggingface/transformers v5.27.0 发布，新增 Cohere ASR v2 语音识别模型。
6. vLLM 与 NVIDIA NIM 加速开源模型推理
→ vLLM 与 NVIDIA NIM 加速开源模型推理，提供经过验证的 GPU 配置和 Kubernetes 部署选项。
7. hindsightai/hindsight：智能体记忆学习
→ Hindsight 项目提供智能体记忆学习功能，帮助智能体从过往经验中学习。
8. SleepyToken：睡觉时消耗AI代币
→ SleepyToken在用户睡觉时消耗剩余的AI代币，将笔记中的想法转化为项目。
9. MiniCPM5-15B-A2.5B：文本生成模型
→ MiniCPM5-15B-A2.5B是一个文本生成模型，许可证为apache-2.0。

【学术前沿】
10. Weight Space Labs 发布神经网络权重基础模型 Theta
→ Weight Space Labs 发布的 Theta 模型在 50,000 个训练模型中，94% 的时间能找到同领域最近邻。经 10 步潜在空间优化，ResNet-50 图像识别准确率提升至 67.4%。
11. OpenAI 估算 AI 查询的用水量和耗电量
→ OpenAI 新研究估算回答 ChatGPT 和 Codex 查询所需的能源、水和排放量。
12. Anthropic 分析多智能体系统中的集体行动失败
→ Anthropic 研究团队分析了多智能体系统中的集体行动失败案例，并提出缓解策略。
13. 苹果提出智能体需要持续感知而非仅外部记忆
→ 苹果研究团队提出，智能体需要一种机制来维护对过往交互的持续感知。

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-10-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 32 个 PR、提交 14 次**<br>12月9日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 6 个有人参与开发，共新增 PR 7 个、合并 32 个，提交 14 次，新增代码 5707 行、删除 3162 行，6 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**hustsync.rs 合并 26 个 PR**<br>12月9日，镜像站运维 SIG的 hustsync.rs 仓库合并 26 个、提交 3 次、新增代码 3137 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hustsync.rs)）</sub>

**Open-Source-Dashboard 合并 3 个 PR**<br>12月9日，数字基础设施维护 SIG的 Open-Source-Dashboard 仓库新增 PR 6 个、合并 3 个、提交 7 次、新增代码 564 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/Open-Source-Dashboard)）</sub>

#### 国内动态

**Kimi K3.1 Pro 在新网络靶场表现媲美 Claude Mythos 5**<br>12月10日，月之暗面 Kimi K3.1 Pro 是首个达到该能力的开源权重模型，使开源模型在攻击性网络任务上与闭源前沿的差距从 6-10 个月缩短至 4-7 个月。<br><sub>（来源：[Hacker News](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)）</sub>

#### 开源项目

**huggingface/transformers v5.27.0**<br>12月8日，huggingface/transformers v5.27.0 发布，新增 Cohere ASR v2 语音识别模型。<br><sub>（来源：[GitHub 版本发布](https://github.com/huggingface/transformers/releases/tag/v5.27.0)）</sub>

**vLLM 与 NVIDIA NIM 加速开源模型推理**<br>12月9日，vLLM 与 NVIDIA NIM 加速开源模型推理，提供经过验证的 GPU 配置和 Kubernetes 部署选项。<br><sub>（来源：[vLLM 博客](https://vllm.ai/blog/2026-12-09-vllm-nvidia-nim-open-model-inference)）</sub>

**hindsightai/hindsight：智能体记忆学习**<br>12月10日消息，Hindsight 项目提供智能体记忆学习功能，帮助智能体从过往经验中学习。<br><sub>（来源：[GitHub Trending](https://github.com/hindsightai/hindsight)）</sub>

**SleepyToken：睡觉时消耗AI代币**<br>12月10日消息，SleepyToken在用户睡觉时消耗剩余的AI代币，将笔记中的想法转化为项目。<br><sub>（来源：[GitHub 新项目](https://github.com/erkamyaman/sleepytoken)）</sub>

**MiniCPM5-15B-A2.5B：文本生成模型**<br>12月10日消息，MiniCPM5-15B-A2.5B是一个文本生成模型，许可证为apache-2.0。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)）</sub>

#### 学术前沿

**Weight Space Labs 发布神经网络权重基础模型 Theta**<br>12月9日，Weight Space Labs 发布的 Theta 模型在 50,000 个训练模型中，94% 的时间能找到同领域最近邻。经 10 步潜在空间优化，ResNet-50 图像识别准确率提升至 67.4%。<br><sub>（来源：[Hacker News](https://weightspacelabs.ai/theta/)）</sub>

**OpenAI 估算 AI 查询的用水量和耗电量**<br>12月9日，OpenAI 新研究估算回答 ChatGPT 和 Codex 查询所需的能源、水和排放量。<br><sub>（来源：[OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use)）</sub>

**Anthropic 分析多智能体系统中的集体行动失败**<br>12月9日，Anthropic 研究团队分析了多智能体系统中的集体行动失败案例，并提出缓解策略。<br><sub>（来源：[Anthropic 研究](https://www.anthropic.com/research/multi-agent-governance)）</sub>

**苹果提出智能体需要持续感知而非仅外部记忆**<br>12月9日，苹果研究团队提出，智能体需要一种机制来维护对过往交互的持续感知。<br><sub>（来源：[Apple 机器学习研究](https://machinelearning.apple.com/research/persistent-awareness-external-memory)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月9日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-10 17:59（北京时间）自动生成。</sub>

## 每周快讯 第 8 期 · 11.30–12.06

> 本期头条：Amazon Ergo：面向软件工程的开源模型<br>
> 上周 AI 与开源要闻 **23** 条，5 分钟速读。<br>
> [阅读全文](weekly/2026-W49.md) · [公众号排版版](weekly/2026-W49.html) · [往期快讯](weekly/README.md)

**俱乐部动态**<br>
✨ [开放原子开源俱乐部一周合并 88 个 PR、提交 125 次](https://osd.openatom.club/)<br>
✨ [OpenAtomClub 一周合并 19 个 PR](https://github.com/hust-open-atom-club/OpenAtomClub)<br>
✨ [dsh-plugin-atomgit-cli 一周合并 14 个 PR](https://github.com/hust-open-atom-club/dsh-plugin-atomgit-cli)<br>
✨ [pwnhustcollege\_skill 一周合并 9 个 PR](https://github.com/hust-open-atom-club/pwnhustcollege_skill)<br>
✨ [俱乐部新建 dsh-plugin-pwnhustcollege 仓库](https://github.com/hust-open-atom-club/dsh-plugin-pwnhustcollege)

**政策动向**<br>
✨ [工信部启动智赋万企活动](https://www.gov.cn/zhengce/jiedu/tujie/202612/content_7087892.htm)

**国内动态**<br>
✨ [Manifold AI登顶RoboDojo主榜](https://www.qbitai.com/2026/11/513753.html)<br>
✨ [千诀PoliAct登顶LADDER-Lite榜单](https://www.leiphone.com/category/ai/mS9o3cNHf8D5m5Tb.html)

**海外动态**<br>
✨ [Amazon Ergo：面向软件工程的开源模型](https://www.aboutamazon.com/amazon-ergo)<br>
✨ [亚马逊云科技发布Ergo模型](https://www.qbitai.com/2026/12/514404.html)<br>
✨ [MedGemma 2：面向健康 AI 开发者的最强开源模型](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)

**开源项目**<br>
✨ [CrowdGPT：协作训练的 AI](https://www.crowdgpt.net/)<br>
✨ [Amazon-FMR/Ergo：文本生成模型](https://huggingface.co/Amazon-FMR/Ergo)<br>
✨ [Qwen4-35B-A3B 模型发布](https://huggingface.co/Qwen/Qwen4-35B-A3B)<br>
✨ [forma：为 AI 代理构建的无头 Blender](https://github.com/wrong-nebula/forma)

**学术前沿**<br>
✨ [Anthropic 分享格密码学数学结果](https://cirg.org/statements/1/)<br>
✨ [OpenAI：我们如何衡量对齐](https://openai.com/index/how-we-measure-alignment)<br>
✨ [Anthropic与OpenAI联合声明：发现加密算法漏洞](https://www.anthropic.com/news/joint-statement-cryptography)

**活动预告**<br>
✨ [AAMAS 2027 论文截稿](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)<br>
✨ [ICAPS 2027 论文截稿](https://icaps27.icaps-conference.org/)<br>
✨ [COLING 2027 论文截稿](https://2027.coling-iccl.org/)<br>
✨ [NAACL 2027 论文截稿](https://2027.naacl.org/)<br>
✨ [ICME 2027 论文截稿](https://2027.ieeeicme.org/)

<!-- wta:latest:end -->

---

## 关于这个项目

内容由程序自动抓取、去重、打分，再由大模型分栏和改写（页面上都有标注，可能有误，请以原文为准），GitHub Actions 每天定时运行，不需要服务器。收集哪些来源、怎么工作、怎么在本地运行和加一个信息来源，见 [docs/about.md](docs/about.md)；参与贡献见 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 致谢

设计上参考了 [Horizon](https://github.com/Thysrael/Horizon)、[agents-radar](https://github.com/duanyytop/agents-radar) 和 [AIHOT](https://github.com/KKKKhazix/AIHOT)。每周快讯的体例参照 CCF 开源发展技术委员会的《CCF开源快讯》，俱乐部数据来自俱乐部的 [Open-Source-Dashboard](https://github.com/hust-open-atom-club/Open-Source-Dashboard)，会议截稿数据来自 [ccf-deadlines](https://github.com/ccfddl/ccf-deadlines)。

### 许可证

[MIT](LICENSE)
