# 每周科技收集 Agent

[![Daily digest](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/daily.yml)
[![CI](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/game-life04/weekly-tech-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

每天早上整理 AI 与开源动态，参照《CCF开源快讯》的体例出一期「每日快讯」，8:30 推送到俱乐部 QQ 群；每周一再出一期「每周快讯」。全部由程序自动生成，内容就放在这个仓库里，打开就能看。

- **订阅**：[RSS 订阅源](https://raw.githubusercontent.com/game-life04/weekly-tech-agent/main/feed.xml)；或者在本仓库点 **Watch → Custom → Releases**，每周快讯出刊时 GitHub 会发邮件通知你。
- **投稿**：欢迎推荐值得一看的文章、开源项目、活动和俱乐部动态，请[提交 issue](https://github.com/game-life04/weekly-tech-agent/issues/new?template=submission.md)。
- **往期**：[每周快讯](weekly/README.md) · [每日快讯和日报](daily/README.md)

<!-- wta:latest:start -->

## 每日快讯 · 12.28（周一）

> 今日 AI 与开源要闻 **14** 条，3 分钟速读。<br>
> [单独打开](daily/2026/2026-12-28-kuaixun.md) · [公众号排版版](daily/2026/2026-12-28-kuaixun.html) · [完整日报（含热度和原题）](daily/2026/2026-12-28.md) · [往期日报](daily/README.md)

<details>
<summary>群消息文字版（点开后，点代码框右上角的按钮整段复制）</summary>

```text
【每日科技快讯】12月28日 周一
今日 AI 与开源要闻 14 条，3 分钟速读

【俱乐部动态】
1. 开放原子开源俱乐部合并 4 个 PR、提交 6 次
2. OpenAtomClub 合并 3 个 PR

【海外动态】
3. Google DeepMind 推出 Gemini 加密防护措施
→ Google DeepMind 针对利用 AI 破解加密方案的风险推出专门对策，更新了 Gemini 模型的使用政策。
4. Google 推出 Gemini 加密防护措施
→ Google 表示将添加防护措施，防止 Gemini 模型削弱密码学安全性。

【开源项目】
5. FunASR 发布 v1.5.0 版本
→ FunASR 发布 v1.5.0 版本，支持 Windows 10/11 x64 离线生成 SRT 字幕。
6. opendatalab/MinerU
→ MinerU 将 PDF 和 Office 文档转换为 LLM 可用的 markdown/JSON。
7. ML-For-Beginners：12 周经典机器学习课程
→ ML-For-Beginners 是 12 周经典机器学习课程，包含 26 课和 52 道测验。
8. agent-wechat：开源微信客户端
→ agent-wechat 是开源微信客户端，支持桌面、CLI、API 和 AI 智能体。
9. warp：GPU加速模拟框架
→ warp 是 Python 框架，用于 GPU 加速的模拟、机器学习和机器人技术。

【学术前沿】
10. OpenAI 证明强 BSD 猜想
→ OpenAI 在 GitHub 数学仓库中推送论文，宣称证明了强 BSD 猜想及更广泛的数域上阿贝尔簇的 BSD 猜想。
11. 视觉令牌剪枝评分间距研究
→ 研究视觉令牌剪枝中评分间距对保留令牌的影响，发现评分间距变化对下游性能影响大于规则切换。
12. NextDuplex：真实世界中文客服语音代理三级基准
→ NextDuplex提出三级基准，用于评估实时语音代理在复杂环境下的性能。
13. Caesura 1.3：适应哈萨克语、俄语及代码切换语音的对话式TTS
→ Caesura 1.3通过引入Cyrillic词元和语言标签，在混合文本上表现优异。

【产业纵横】
14. 英伟达 AI 芯片占全球 EUV 产能 6–9%
→ 英伟达 AI 芯片占全球 EUV 光刻产能比例从 2023 年的约 1% 上升到 2026 年的 6–9%。

【活动预告】
· 1月5日 ACL 2027 论文截稿

上周快讯（12.21–12.27）已出：https://github.com/game-life04/weekly-tech-agent/blob/main/weekly/2026-W52.md
完整版（含原文链接）：https://github.com/game-life04/weekly-tech-agent/blob/main/daily/2026/2026-12-28-kuaixun.md
标题和要点由 AI 整理，可能有误，请以原文为准。
```

</details>

### 今日快讯

#### 俱乐部动态

**开放原子开源俱乐部合并 4 个 PR、提交 6 次**<br>12月27日，据俱乐部开源仪表盘统计，开放原子开源俱乐部跟踪的 127 个仓库中有 1 个有人参与开发，共新增 PR 2 个、合并 4 个，提交 6 次，新增代码 28 行、删除 20 行，2 位贡献者参与。<br><sub>（来源：[俱乐部开源仪表盘](https://osd.openatom.club/)）</sub>

**OpenAtomClub 合并 3 个 PR**<br>12月27日，HUST OS Infra SIG的 OpenAtomClub 仓库新增 PR 1 个、合并 3 个、提交 5 次、新增代码 26 行，2 位贡献者参与。<br><sub>（来源：[GitHub](https://github.com/hust-open-atom-club/OpenAtomClub)）</sub>

#### 海外动态

**Google DeepMind 推出 Gemini 加密防护措施**<br>12月27日，Google DeepMind 针对利用 AI 破解加密方案的风险推出专门对策，更新了 Gemini 模型的使用政策。<br><sub>（来源：[Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)）</sub>

**Google 推出 Gemini 加密防护措施**<br>12月28日，Google 表示将添加防护措施，防止 Gemini 模型削弱密码学安全性。<br><sub>（来源：[TechCrunch](https://techcrunch.com/2026/12/27/google-says-its-adding-guardrails-to-prevent-gemini-from-weakening-cryptography/)）</sub>

#### 开源项目

**FunASR 发布 v1.5.0 版本**<br>12月27日，FunASR 发布 v1.5.0 版本，支持 Windows 10/11 x64 离线生成 SRT 字幕。<br><sub>（来源：[GitHub 版本发布](https://github.com/modelscope/FunASR/releases/tag/v1.5.0)）</sub>

**opendatalab/MinerU**<br>12月28日消息，MinerU 将 PDF 和 Office 文档转换为 LLM 可用的 markdown/JSON。<br><sub>（来源：[GitHub Trending](https://github.com/opendatalab/MinerU)）</sub>

**ML-For-Beginners：12 周经典机器学习课程**<br>12月28日消息，ML-For-Beginners 是 12 周经典机器学习课程，包含 26 课和 52 道测验。<br><sub>（来源：[GitHub Trending](https://github.com/microsoft/ML-For-Beginners)）</sub>

**agent-wechat：开源微信客户端**<br>12月28日消息，agent-wechat 是开源微信客户端，支持桌面、CLI、API 和 AI 智能体。<br><sub>（来源：[GitHub Trending](https://github.com/thisnick/agent-wechat)）</sub>

**warp：GPU加速模拟框架**<br>12月28日消息，warp 是 Python 框架，用于 GPU 加速的模拟、机器学习和机器人技术。<br><sub>（来源：[GitHub Trending](https://github.com/NVIDIA/warp)）</sub>

#### 学术前沿

**OpenAI 证明强 BSD 猜想**<br>12月27日，OpenAI 在 GitHub 数学仓库中推送论文，宣称证明了强 BSD 猜想及更广泛的数域上阿贝尔簇的 BSD 猜想。<br><sub>（来源：[IT之家](https://www.ithome.com/1/048/260.htm)）</sub>

**视觉令牌剪枝评分间距研究**<br>12月28日消息，研究视觉令牌剪枝中评分间距对保留令牌的影响，发现评分间距变化对下游性能影响大于规则切换。<br><sub>（来源：[arXiv · 高效推理](https://arxiv.org/abs/2612.40712)）</sub>

**NextDuplex：真实世界中文客服语音代理三级基准**<br>12月28日消息，NextDuplex提出三级基准，用于评估实时语音代理在复杂环境下的性能。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.39541)）</sub>

**Caesura 1.3：适应哈萨克语、俄语及代码切换语音的对话式TTS**<br>12月28日消息，Caesura 1.3通过引入Cyrillic词元和语言标签，在混合文本上表现优异。<br><sub>（来源：[arXiv · 语音](https://arxiv.org/abs/2612.38790)）</sub>

#### 产业纵横

**英伟达 AI 芯片占全球 EUV 产能 6–9%**<br>12月27日，英伟达 AI 芯片占全球 EUV 光刻产能比例从 2023 年的约 1% 上升到 2026 年的 6–9%。<br><sub>（来源：[Hacker News](https://epoch.ai/data-insights/nvidia-euv-capacity-share)）</sub>

### 活动预告

**ACL 2027 论文截稿**<br>1月5日，Annual Meeting of the Association for Computational Linguistics（ACL 2027，CCF-A 类，人工智能）ARR Submission的论文提交截止时间为北京时间1月5日 19:59。会议将于 August 20-22, 2027 在 Kyoto, Japan 举行。<br><sub>（来源：[会议官网](https://2027.aclweb.org/)）</sub>

<sub>标题和正文由 AI 根据原文整理（glm-4.7-flash），可能有误，请以原文为准。 俱乐部动态的统计日期为12月27日，数据来自[俱乐部开源仪表盘](https://osd.openatom.club/)。 会议截稿时间来自[CCFDDL](https://ccfddl.com/)，已换算成北京时间，请以会议官网为准。 有新闻线索欢迎[提交 Issue](https://github.com/game-life04/weekly-tech-agent/issues)。 本期由[每周科技收集 Agent](https://github.com/game-life04/weekly-tech-agent)于 2026-12-28 06:51（北京时间）自动生成。</sub>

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
