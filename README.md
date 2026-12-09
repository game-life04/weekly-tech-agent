# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.09（周三）

> 今日 AI 与开源要闻 **15** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-09-kuaixun.md) · [公众号排版版](daily/2026/2026-12-09-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-09.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月9日 周三
今日 AI 与开源要闻 15 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 10 个 PR、提交 16 次
2. hustsync.rs 合并 8 个 PR
3. Open-Source-Dashboard 合并 1 个 PR

【国内动态】
4. Niantic Spatial 推出 Vega 3D 地图模型
→ Niantic Spatial 推出 Vega 模型，能将照片和传感器数据转化为高精度 3D 地图。

【海外动态】
5. Cohere 发布 Transcribe 2 模型
→ Cohere 发布 Transcribe 2 模型，支持实时转录，开源授权。
6. Meta 发布 Muse Ember 1.1 模型
→ Meta 发布 Muse Ember 1.1，成本降至一半，性价比反超 GPT-6 Luna。

【开源项目】
7. vLLM 发布 v0.35.0 版本
→ vLLM v0.35.0 发布，支持 Kimi K3.1 Pro 等新模型。
8. MinerU 发布 4.4.0 版本
→ MinerU 4.4.0 新增长图与长页面 PDF 自适应分页功能。
9. zword：AI代理反向工程引擎
→ zword是为AI代理构建的反向工程引擎，可在几秒钟内反编译整个二进制文件。
10. basalt：NVIDIA Blackwell推理引擎
→ basalt是针对NVIDIA Blackwell架构优化的本地推理引擎。
11. OpenCLI：让网站成为CLI
→ OpenCLI让任何网站成为命令行界面并自动化登录，支持Claude Code、Cursor等AI代理。

【学术前沿】
12. LoopMax：循环Transformer激进推测解码
→ LoopMax提出新的推测解码框架，在三个循环Transformer上平均加速9.9倍。
13. 3AGameFactory-GameBench：游戏开发基准
→ 3AGameFactory-GameBench是一个全周期游戏基准，用于评估LLM构建完整复杂游戏的能力。
14. Ai2 发布 SPECTER3 嵌入模型
→ Ai2 发布 SPECTER3 嵌入模型家族及 SPECTER-Bench 评测基准。
15. LoEI：具身智能等级框架
→ LoEI是一个六级框架，描述了具身系统如何获取和保留能力，评估持续自主改进。

【活动预告】
· 12月12日 AAMAS 2027 论文截稿
· 12月15日 ICAPS 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-09-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 10 个 PR、提交 16 次**<br>12月8日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 4 个有人参与开发，共新增 PR 4 个、合并 10 个，提交 16 次，新增代码 3269 行、删除 1003 行，6 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**hustsync.rs 合并 8 个 PR**<br>12月8日，镜像站运维 SIG的 hustsync.rs 仓库新增 PR 1 个、合并 8 个、提交 11 次、新增代码 3173 行，4 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/hustsync.rs)）</sub>

**Open-Source-Dashboard 合并 1 个 PR**<br>12月8日，数字基础设施维护 SIG的 Open-Source-Dashboard 仓库新增 PR 1 个、合并 1 个、提交 3 次、新增代码 93 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/Open-Source-Dashboard)）</sub>

#### 国内动态

**Niantic Spatial 推出 Vega 3D 地图模型**<br>12月9日，Niantic Spatial 推出 Vega 模型，能将照片和传感器数据转化为高精度 3D 地图。<br><sub>（来源：[MIT 科技评论](https://www.technologyreview.com/2026/12/08/1151617/creator-pokemon-go-ai-model-real-world/)）</sub>

#### 海外动态

**Cohere 发布 Transcribe 2 模型**<br>12月8日，Cohere 发布 Transcribe 2 模型，支持实时转录，开源授权。<br><sub>（来源：[Simon Willison](https://simonwillison.net/2026/Dec/7/transcribe-2/)）</sub>

**Meta 发布 Muse Ember 1.1 模型**<br>12月9日，Meta 发布 Muse Ember 1.1，成本降至一半，性价比反超 GPT-6 Luna。<br><sub>（来源：[智东西](https://zhidx.com/p/618654.html)）</sub>

#### 开源项目

**vLLM 发布 v0.35.0 版本**<br>12月8日，vLLM v0.35.0 发布，支持 Kimi K3.1 Pro 等新模型。<br><sub>（来源：[GitHub 版本发布](https://github.com/vllm-project/vllm/releases/tag/v0.35.0)）</sub>

**MinerU 发布 4.4.0 版本**<br>12月8日，MinerU 4.4.0 新增长图与长页面 PDF 自适应分页功能。<br><sub>（来源：[GitHub 版本发布](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.4.0-released)）</sub>

**zword：AI代理反向工程引擎**<br>12月9日消息，zword是为AI代理构建的反向工程引擎，可在几秒钟内反编译整个二进制文件。<br><sub>（来源：[GitHub 新项目](https://github.com/sai2fast/zword)）</sub>

**basalt：NVIDIA Blackwell推理引擎**<br>12月9日消息，basalt是针对NVIDIA Blackwell架构优化的本地推理引擎。<br><sub>（来源：[GitHub Trending](https://github.com/jesdga95/basalt)）</sub>

**OpenCLI：让网站成为CLI**<br>12月9日消息，OpenCLI让任何网站成为命令行界面并自动化登录，支持Claude Code、Cursor等AI代理。<br><sub>（来源：[GitHub Trending](https://github.com/jackwener/OpenCLI)）</sub>

#### 学术前沿

**LoopMax：循环Transformer激进推测解码**<br>12月8日，LoopMax提出新的推测解码框架，在三个循环Transformer上平均加速9.9倍。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.11533)）</sub>

**3AGameFactory-GameBench：游戏开发基准**<br>12月9日消息，3AGameFactory-GameBench是一个全周期游戏基准，用于评估LLM构建完整复杂游戏的能力。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.01413)）</sub>

**Ai2 发布 SPECTER3 嵌入模型**<br>12月9日，Ai2 发布 SPECTER3 嵌入模型家族及 SPECTER-Bench 评测基准。<br><sub>（来源：[Hugging Face 博客](https://huggingface.co/blog/allenai/specter3)）</sub>

**LoEI：具身智能等级框架**<br>12月9日消息，LoEI是一个六级框架，描述了具身系统如何获取和保留能力，评估持续自主改进。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.05701)）</sub>

### 活动预告

**AAMAS 2027 论文截稿**<br>12月12日，International Conference on Autonomous Agents and Multiagent Systems（AAMAS 2027，CCF-B 类，人工智能）AAAI fast track; eligible AAAI-27 Main…的论文提交截止时间为北京时间12月12日 19:59。会议将于 May 3-7, 2027 在 Hanoi, Vietnam 举行。<br><sub>（来源：[会议官网](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)）</sub>

**ICAPS 2027 论文截稿**<br>12月15日，International Conference on Automated Planning and Scheduling（ICAPS 2027，CCF-B 类，人工智能）论文提交截止时间为北京时间12月15日 19:59，摘要截止时间为12月8日 19:59。会议将于 June 30 - July 2, 2027 在 Columbia, SC, USA 举行。<br><sub>（来源：[会议官网](https://icaps27.icaps-conference.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月8日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-09 12:06（北京时间）自动生成。</sub>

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
