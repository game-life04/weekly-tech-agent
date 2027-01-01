# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 01.01（周五）

> 今日 AI 与开源要闻 **13** 条，3 分钟速读。<br>
> [单独打开](daily/2027/2027-01-01-kuaixun.md) · [公众号排版版](daily/2027/2027-01-01-kuaixun.html) · [完整日报（含热度和原题）](daily/2027/2027-01-01.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】1月1日 周五
今日 AI 与开源要闻 13 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 2 个 PR、提交 5 次
2. claude-pr-detector 合并 1 个 PR
3. wechat-office-account-cli 合并 1 个 PR

【海外动态】
4. SpaceXSI 发布 Grok 5 模型
→ SpaceXSI 推出 Grok 5 模型测试版，在工程基准测试中超越所有公开模型。

【开源项目】
5. llama.cpp 发布 v1.3.0 版本
→ llama.cpp 发布 v1.3.0 版本，新增多种模型支持和性能优化。
6. River-1-Base 发布 2.66T 参数开源模型
→ River-1-Base 是一个 2.66T 参数的开源基础模型，激活 52.8B 参数，原生支持 1M 上下文。
7. voicedive：语音驱动 Mac 的开源工具
→ voicedive 是开源版 OpenAI SkyDive，支持语音驱动 Mac、各类 AI Agent 与微信、飞书等软件。
8. MiniCPM-o-5_5：Apache-2.0 许可证多模态模型
→ openbmb 发布 MiniCPM-o-5_5 多模态模型，许可证为 Apache-2.0。
9. speech-to-speech：使用开源模型构建语音代理
→ huggingface 推出 speech-to-speech 项目，旨在使用开源模型构建语音代理。

【学术前沿】
10. Youtu-VL-GUI：面向高性能计算机使用的GUI智能体
→ Youtu-VL-GUI智能体通过屏幕截图、鼠标和键盘控制桌面系统，并利用强化学习和前缀树分配信用，在GUI控制下在多个桌面平台上表现出竞争力。
11. SkyCUA：面向实时计算机使用智能体
→ SkyCUA框架通过学习直接动作预测和蒸馏慢速教师模型的隐藏状态，实现了快速策略的推理，在桌面、网页和移动网页任务中显著减少了推理时间。
12. WoRV-0：利用模拟演示实现原生机器人控制
→ WoRV-0 是一个 9B 视觉语言模型，通过在模拟环境中训练，在 RoboMME 基准测试上达到 92.1% 零样本成功率。
13. PinForge-QuasiQuant：GPU原生KV缓存压缩
→ PinForge-QuasiQuant方案通过减去通道均值和量化技术，实现了高效的KV缓存压缩，在4K到16K token范围内显著减少内存占用并提升推理速度。

【活动预告】
· 1月5日 ACL 2027 论文截稿
· 1月11日 ICME 2027 论文截稿
· 1月12日 IJCAI 2027 论文截稿

完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2027/2027-01-01-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 2 个 PR、提交 5 次**<br>12月31日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 128 个仓库中有 5 个有人参与开发，共新增 PR 17 个、合并 2 个，提交 5 次，新增代码 31 行、删除 8 行，4 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**claude-pr-detector 合并 1 个 PR**<br>12月31日，Agent SIG的 claude-pr-detector 仓库新增 PR 1 个、合并 1 个、提交 3 次、新增代码 29 行，1 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/claude-pr-detector)）</sub>

**wechat-office-account-cli 合并 1 个 PR**<br>12月31日，HUST OS Infra SIG的 wechat-office-account-cli 仓库合并 1 个、提交 1 次，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/wechat-office-account-cli)）</sub>

#### 海外动态

**SpaceXSI 发布 Grok 5 模型**<br>1月1日，SpaceXSI 推出 Grok 5 模型测试版，在工程基准测试中超越所有公开模型。<br><sub>（来源：[Simon Willison](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)）</sub>

#### 开源项目

**llama.cpp 发布 v1.3.0 版本**<br>12月31日，llama.cpp 发布 v1.3.0 版本，新增多种模型支持和性能优化。<br><sub>（来源：[GitHub 版本发布](https://github.com/ggml-org/llama.cpp/releases/tag/v1.3.0)）</sub>

**River-1-Base 发布 2.66T 参数开源模型**<br>1月1日，River-1-Base 是一个 2.66T 参数的开源基础模型，激活 52.8B 参数，原生支持 1M 上下文。<br><sub>（来源：[Hacker News](https://river.ai/river-1-base)）</sub>

**voicedive：语音驱动 Mac 的开源工具**<br>1月1日消息，voicedive 是开源版 OpenAI SkyDive，支持语音驱动 Mac、各类 AI Agent 与微信、飞书等软件。<br><sub>（来源：[GitHub 新项目](https://github.com/KinGao294/voicedive)）</sub>

**MiniCPM-o-5\_5：Apache-2.0 许可证多模态模型**<br>1月1日消息，openbmb 发布 MiniCPM-o-5\_5 多模态模型，许可证为 Apache-2.0。<br><sub>（来源：[Hugging Face 热门模型](https://huggingface.co/openbmb/MiniCPM-o-5_5)）</sub>

**speech-to-speech：使用开源模型构建语音代理**<br>1月1日消息，huggingface 推出 speech-to-speech 项目，旨在使用开源模型构建语音代理。<br><sub>（来源：[GitHub Trending](https://github.com/huggingface/speech-to-speech)）</sub>

#### 学术前沿

**Youtu-VL-GUI：面向高性能计算机使用的GUI智能体**<br>12月30日，Youtu-VL-GUI智能体通过屏幕截图、鼠标和键盘控制桌面系统，并利用强化学习和前缀树分配信用，在GUI控制下在多个桌面平台上表现出竞争力。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.48633)）</sub>

**SkyCUA：面向实时计算机使用智能体**<br>12月31日，SkyCUA框架通过学习直接动作预测和蒸馏慢速教师模型的隐藏状态，实现了快速策略的推理，在桌面、网页和移动网页任务中显著减少了推理时间。<br><sub>（来源：[arXiv · 智能体](https://arxiv.org/abs/2612.48821)）</sub>

**WoRV-0：利用模拟演示实现原生机器人控制**<br>1月1日消息，WoRV-0 是一个 9B 视觉语言模型，通过在模拟环境中训练，在 RoboMME 基准测试上达到 92.1% 零样本成功率。<br><sub>（来源：[Hugging Face 热门论文](https://arxiv.org/abs/2612.47164)）</sub>

**PinForge-QuasiQuant：GPU原生KV缓存压缩**<br>1月1日消息，PinForge-QuasiQuant方案通过减去通道均值和量化技术，实现了高效的KV缓存压缩，在4K到16K token范围内显著减少内存占用并提升推理速度。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.42842)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

**ICME 2027 论文截稿**<br>1月11日，The IEEE International Conference on Multimedia &amp; Expo（ICME 2027，CCF-B 类，图形学与多媒体）论文提交截止时间为北京时间1月11日 19:59。会议将于 July 13-17, 2027 在 Xiamen, China 举行。<br><sub>（来源：[会议官网](https://2027.ieeeicme.org/)）</sub>

**IJCAI 2027 论文截稿**<br>1月12日，International Joint Conference on Artificial Intelligence（IJCAI 2027，CCF-B 类，人工智能）Separate satellite event: August 15-17,…的论文提交截止时间为北京时间1月12日 19:59，摘要截止时间为1月5日 19:59。会议将于 August 7-13, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.ijcai.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月31日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2027-01-01 08:32（北京时间）自动生成。</sub>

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
