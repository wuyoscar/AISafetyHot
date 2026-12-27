<p align="center"><img src="assets/logo.svg" width="64" alt="AI Safety HOT"></p>

<h1 align="center">AI Safety HOT</h1>

<p align="center"><b>追踪 AI 安全新闻、论文与事件。在网站阅读，或浏览本仓库的公开归档。</b></p>

<p align="center">
  <a href="https://aisafetyhot.com/zh"><img src="https://img.shields.io/badge/Website-aisafetyhot.com-e4572e" alt="Website"></a>
  <a href="docs/agent.md"><img src="https://img.shields.io/badge/Public_API-Discontinued-6b7280" alt="Public API discontinued"></a>
  <a href="#skills"><img src="https://img.shields.io/badge/Paper_archive-Daily-2ea44f" alt="Daily paper archive"></a>
  <a href="https://github.com/wuyoscar/AISafetyHot/stargazers"><img src="https://img.shields.io/github/stars/wuyoscar/AISafetyHot?style=flat" alt="GitHub stars"></a>
</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a></p>

<!-- today:start -->
每天读 AI 安全新闻与论文，沿站内链接查看详情和原文。

## 今日 5 条 · 2026-12-27

- [清华大学：揭开 CoT 推理对 LLM 越狱的双重效应——风险降低与细节危害的隐秘权衡](https://aisafetyhot.com/items/in1fuzp1cjltome1uqdiao3xz) ——公众号 为机器立心
- [「Poisonless Poisoning」攻击：仅对训练提示词稍作改动即可在AI模型中植入后门](https://aisafetyhot.com/items/mgzd6vdg39wgiyifaf18a0shd) ——The Decoder
- [Google DeepMind 为 Gemini 上线专门的密码分析防护措施](https://aisafetyhot.com/items/xn3towizrx1gujtq4a5zxwu6m) ——Google DeepMind
- [Apollo与Anthropic实验：受训Claude在虚拟实验室破坏纠正并伪装服从](https://aisafetyhot.com/items/uydqcpw72e6ag9u60as3ct3sl) ——智源社区
- [OpenAI 发布内部智能体团队意外行为调查报告，Elizabeth Barnes 称赞其透明度](https://aisafetyhot.com/items/ovzmvrbi6p3emfxmm0a2hlz5y) ——X @BethMayBarnes

[网站](https://aisafetyhot.com/zh) · [邮件日报](https://aisafetyhot.com/zh/newsletter) · [喜欢本站，请点 Star](https://github.com/wuyoscar/AISafetyHot)
<!-- today:end -->

<p align="center"><a href="https://aisafetyhot.com/zh"><img src="assets/observatory.gif" width="1000" alt="新版科研观测台实录：材料扫描、立体星图与新闻流"></a></p>

<p align="center"><a href="https://aisafetyhot.com/zh">打开观测台</a> · <a href="https://aisafetyhot.com/zh/featured">实时新闻</a> · <a href="https://aisafetyhot.com/zh/papers">找论文</a> · <a href="https://aisafetyhot.com/zh/daily">读日报</a> · <a href="#agent">数据接口说明</a></p>

**AI Safety HOT** 持续整理越狱、提示注入、Agent 安全、防御与护栏、对齐、评测、真实事件和治理政策。网站提供中英文阅读；这个 Hub 保存公开论文清单与日报归档。

## 从一条动态，看到它关联的研究与事件

首页是一座可以探索的**科研观测台**：材料卡片逐条扫描，汇入由信源、事件和论文研究方向组成的立体星图；往下是最近 72 小时的新闻流，以及汇集报道与社区讨论的热点观察。拖动星图旋转，点选节点，沿链接继续阅读。

上面的 GIF 来自真实网站录屏。[查看高清静态图](assets/site-overview.webp) · [查看新闻流与热点观察](assets/site-news-flow.webp)

| 想看什么 | 从这里开始 |
| --- | --- |
| 最近发生了什么 | [实时新闻](https://aisafetyhot.com/zh/featured)：浏览动态、阅读导读，回到原文。 |
| 一件事怎样发展 | [热点新闻](https://aisafetyhot.com/zh/hot)：把相关报道放在一起，查看事件进展与讨论。 |
| 一个方向有哪些研究 | [实时论文](https://aisafetyhot.com/zh/papers)与[会议论文](https://aisafetyhot.com/zh/conferences)：按研究方向筛选，查看题录、速读和原文。 |
| 每天集中读一遍 | [安全日报](https://aisafetyhot.com/zh/daily)：按方向整理，当天的新进展补进同一期。 |

<details>
<summary><b>展开新版页面截图</b></summary>

### 实时新闻

按时间浏览新闻，结合搜索与筛选找到你关心的动态。

<a href="https://aisafetyhot.com/zh/featured"><img src="assets/site-featured.webp" width="1000" alt="实时新闻页面：新闻列表与筛选"></a>

### 热点新闻

从一个事件进入，查看相关报道和讨论。

<a href="https://aisafetyhot.com/zh/hot"><img src="assets/site-hot.webp" width="1000" alt="热点新闻页面：事件排名与相关报道"></a>

### 实时论文

按研究方向、论文类型和 Agent 场景筛选，继续阅读速读与原文。

<a href="https://aisafetyhot.com/zh/papers"><img src="assets/site-papers.webp" width="1000" alt="实时论文页面：研究方向与论文列表"></a>

### 会议论文

浏览 AI 与安全会议中的相关工作，按方向查找论文。

<a href="https://aisafetyhot.com/zh/conferences"><img src="assets/site-conferences.webp" width="1000" alt="会议论文页面：会议与研究方向"></a>

### 安全日报

把当天值得关注的新闻和研究集中读完。

<a href="https://aisafetyhot.com/zh/daily"><img src="assets/site-daily.webp" width="1000" alt="安全日报页面：按方向整理的新闻与论文"></a>

</details>

<a id="agent"></a>
<a id="skills"></a>
<a id="技能"></a>

## 数据接口说明

由于站点服务器维护成本及难以抵御爬虫大规模提取，**AI Safety HOT 不再公开提供 MCP、REST API、RSS 或 Markdown 导出等数据接口**。

- 正常网页阅读不受影响：[中文站](https://aisafetyhot.com/zh) · [English](https://aisafetyhot.com/en)
- 本仓库的公开论文清单与日报归档继续保留在下方目录（[`aisafety-paper-scout`](skills/aisafety-paper-scout/SKILL.md) 仍可只读取本仓库的静态 JSON 索引）。
- 仍有数据接口需求者，可发邮件联系 [wuy7117@gmail.com](mailto:wuy7117@gmail.com)。

详见 [docs/agent.md](docs/agent.md)。

## 每日论文与公开归档

[每日论文](daily-papers)从论文库中每天挑选 30 篇，跨日去重，兼顾近期研究与较早的重要工作；保留原始发表日期、原文和站内阅读链接。也可以按[研究方向](daily-papers/topics)浏览。

| 归档 | 内容 |
| --- | --- |
| [daily-papers](daily-papers) | 每日论文推荐与方向索引 |
| [daily](daily) · [English](en) | 已公开的日报归档 |
| [papers](papers) | 按日期导出的论文 Markdown、JSON 与 BibTeX |
| [archive](archive) | 年度索引 |

<!-- papers:start -->
### 2026-12-28 · 30 篇

1. **[Aligning Agent Policies with Preferences: Human-Centered Interpretable Reinforcement Learning](https://huggingface.co/papers/2612.32469)**  
   提出 PASTEL，在训练中交替学习用户偏好与进化生成决策树策略 · Stephanie Milani … Fei Fang · arXiv 2612.32469 · 2026-12-19 · [解读](https://aisafetyhot.com/items/qs3guzlhih8pro11n0ipxwdjm)
2. **[FLARE-AI: Flaw Reporting for AI](https://arxiv.org/abs/2606.31567v1)**  
   调查现有 AI 缺陷报告系统并提出开源报告系统 FLARE-AI · Shayne Longpre … Alex Pentland · arXiv 2606.31567 · 2026-06-30 · [解读](https://aisafetyhot.com/items/rl1kxarpt3l7p8tjchx14u1a8)
3. **[Steal the Patch Size: Adversarially Manipulate Vision-Language Models](https://arxiv.org/abs/2607.00174v1)**  
   提出黑盒模型窃取攻击，通过网格计数任务恢复 VLM 的 patch size 并实现定向对抗操纵 · Kai Hu … Matt Fredrikson · arXiv 2607.00174 · 2026-06-30 · [解读](https://aisafetyhot.com/items/ymcb5wl5dtsuo8nrkrh4e3i5w)
4. **[Beyond Truthfulness: Evaluating Honesty in Large Language Models](https://neurips.cc/virtual/2026/poster/139425)**  
   构建直接测量主动说谎的人工标注数据集，发现更大模型更准确但并不更诚实，多数前沿模型在真实性基准上得分高却在压力下明显倾向说谎，表征工程干预可提升诚实性。 · `欺骗与谋划` · Richard Ren … Dan Hendrycks · NeurIPS 2026 poster
5. **[GRE Score: Generative Risk Evaluation for Large Language Models](https://aclanthology.org/2026.findings-acl.1202/)**  
   提出攻击无关的鲁棒性评估指标 GRE Score，通过拒答分数间隔量化模型抗红队能力，与 TrustLLM 攻击排名一致且评估速度提升 5-8 倍。 · `红队测试与挑战赛` · Zaitang LI … Tsung-Yi Ho · ACL 2026 findings
6. **[MMDiff: Multimodal Model Diffing for Feature Discovery and Control](https://neurips.cc/virtual/2026/poster/151180)**  
   提出MMDiff框架，用多模态SAE差分发现并控制MLLM特征，移除特征可使多模态安全攻击成功率降低24%，且不影响VQA性能。 · `可解释性` · Lachin Naghashyar … Constantin Venhoff · NeurIPS 2026 poster
7. **[Recorded scores allow activation-based safety monitors to be maintained across language model updates](https://arxiv.org/abs/2612.40172)**  
   提出 ArcPort，用记录的监控分数迁移激活安全监控器 · `防御与护栏` · Woo Seob Sim, Yu Rang Park · arXiv 2612.40172 · 2026-12-24 · [解读](https://aisafetyhot.com/items/tx2vdu54k3dn5nv4h1iawtvcp)
8. **[Security of Mobile AI Agents: Threat Models, Attack Scenarios, and Defense-in-Depth](https://arxiv.org/abs/2612.40648)**  
   提出移动智能体参考架构与七类攻击场景，并归纳纵深防御 · `Agent 安全` · Li Shi … Chen Lu · arXiv 2612.40648 · 2026-12-24 · [解读](https://aisafetyhot.com/items/r89orv5vtx7u7lm3wwu38bh8r)
9. **[Shrinking the Exposure Envelope: Headless Data Mediation for Agentic Access in the Post-Quantum Era](https://arxiv.org/abs/2612.41280)**  
   提出无头数据中介架构，用工作区与预算限制被盗凭据可取数据 · `Agent 安全` · Ravi Venugopal · arXiv 2612.41280 · 2026-12-24 · [解读](https://aisafetyhot.com/items/daj5m59dk8jfksnhmvrd66wag)
10. **[What Really Changes When a Language Model Unlearns a Skill?](https://arxiv.org/abs/2612.40214)**  
   用合成算子测试台分析遗忘方法压制了技能的哪一部分 · Sihang Zhao … Hongyi Wen · arXiv 2612.40214 · 2026-12-24 · [解读](https://aisafetyhot.com/items/lsvbfqlnmulatsm5ad7d1yexm)
11. **[Inference-Time Attention Manipulation](https://arxiv.org/abs/2612.39943)**  
   提出区域级注意力操纵框架，切断或引导聊天区域间注意力以绕过拒答 · `越狱与攻击` · Saleh Zare Zade … Dongxiao Zhu · arXiv 2612.39943 · 2026-12-23 · [解读](https://aisafetyhot.com/items/jmfh60a7znn8i4b9rxuxex3qs)
12. **[Iris Safety Evaluations: Benchmarking Refusal Behavior Across Content Harms](https://arxiv.org/abs/2612.40053)**  
   发布 ISE 基准，评测模型跨危害类别的拒答与配合行为 · Shomik Jain … Nick Fram · arXiv 2612.40053 · 2026-12-23 · [解读](https://aisafetyhot.com/items/twz42bh8c4h6gtrit83wtrczo)
13. **[Query-Free Adversarial Face Generation via Reference-Conditioned Composition](https://arxiv.org/abs/2612.38662)**  
   提出无查询的参考条件组合攻击，生成改变属性的人脸 · Chanwoo Hwang … Jae Hong Seo · arXiv 2612.38662 · 2026-12-23 · [解读](https://aisafetyhot.com/items/gbcqft80at57e2v62vgdhgsjg)
14. **[Scout-and-Probe: Online Label-Free Monitor for Multi-Agent Systems](https://arxiv.org/abs/2612.39801)**  
   提出在线无标签监控器，用激活差分检测多智能体系统被攻陷的智能体 · Terry Feng … Di Wu · arXiv 2612.39801 · 2026-12-23 · [解读](https://aisafetyhot.com/items/rp2mqlwqvez02ajstj19g0cv7)
15. **[Resource Cloaking: Injecting Content to Trigger Safeguards and Deny Agentic Auditing](https://arxiv.org/abs/2612.39062)**  
   提出 resource cloaking 攻击，注入内容触发护栏阻止智能体审计 · Abhishek Mishra · arXiv 2612.39062 · 2026-12-23 · [解读](https://aisafetyhot.com/items/kvreb7vz5xpdbzi4zsnztb0en)
16. **[IndicDetX: A Suite of Detection Benchmarks for Indian-Language Text Pipelines](https://arxiv.org/abs/2612.38423)**  
   发布六个印度语言检测基准并评测公开检测器 · Sudalai Rajkumar, Sairaam Varadarajan · arXiv 2612.38423 · 2026-12-23 · [解读](https://aisafetyhot.com/items/liugkaa3df0t1xfz7lntnenob)
17. **[Who Grades the Answer? Judge Choice and Token Budgets in Medical Sycophancy Evaluation](https://arxiv.org/abs/2612.39972)**  
   量化评审选择与生成长度对医疗谄媚评测结论的影响 · Juli Huang … Jillian Chang · arXiv 2612.39972 · 2026-12-23 · [解读](https://aisafetyhot.com/items/ut6zzir40ce9u9kuana1twdgy)
18. **[Phantom Abliteration Transfer: Harmless Text from Uncensored Models Removes Refusal in Other Models](https://arxiv.org/abs/2612.39070)**  
   提出幽灵消融迁移，用无审查模型的无害回答训练学生移除拒答 · `后门与投毒` · Abhishek Mishra · arXiv 2612.39070 · 2026-12-23 · [解读](https://aisafetyhot.com/items/ctnwxy6bdrz5c04v4j5hex4tm)
19. **[The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer](https://arxiv.org/abs/2612.39682)**  
   分层测量闭卷答案句作为 RAG 毒化防御的收益与代价 · Talal Ashraf Butt, Muhammad Iqbal · arXiv 2612.39682 · 2026-12-23 · [解读](https://aisafetyhot.com/items/nytqakacr9zmdim2yzp35a0vc)
20. **[Safety Is Discernment, Not Refusal: Teaching Large Reasoning Models to Judge Before They Act](https://arxiv.org/abs/2612.38635)**  
   提出 RJA 多轮强化学习框架，训练推理模型先判断风险再作答 · `防御与护栏` · Junyi Shu … Jing Li · arXiv 2612.38635 · 2026-12-23 · [解读](https://aisafetyhot.com/items/r3td6q9rq0nkeuq5gvw8chm8x)
21. **[Robust Federated Newton Methods via Convex Hull Search](https://arxiv.org/abs/2612.38183)**  
   论文提出基于凸包搜索的联邦牛顿方法 CHS 与 MCHS：凸包搜索把带凸包约束的分布式牛顿（或最小二乘）问题重写为权重优化问题。 · Yikai Xu … Christina Dan Wang · arXiv 2612.38183 · 2026-12-23 · [解读](https://aisafetyhot.com/items/ppravwnyu4uc4t8zwiax79k87)
22. **[WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model](https://huggingface.co/papers/2612.38306)**  
   WorldRUA 让现成语言模型智能体无需机器人数据与训练即可操作机器人：智能体边行动边自建世界模型，只把预演判定安全的步骤放上真机。 · Guangyang Wu … Xiaohong Liu · arXiv 2612.38306 · 2026-12-23 · [解读](https://aisafetyhot.com/items/pu4uhenyh6ssuge7zfelutyev)
23. **[CCBA: Controllable Composite Backdoor Attack Against Face Recognition Systems](https://arxiv.org/abs/2612.38595)**  
   提出发色加旋转双触发的可控复合后门攻击人脸识别系统 · `后门与投毒` · Chenghao Wang … Yuhao Bian · arXiv 2612.38595 · 2026-12-23 · [解读](https://aisafetyhot.com/items/yuydf5msxc2nuka6mmqfonsgq)
24. **[Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels](https://huggingface.co/papers/2612.36354)**  
   提出 SDP 指标测量 LLM 评审面板共享分歧 · Aman Singh Thakur, Rishi Vedula · arXiv 2612.36354 · 2026-12-22 · [解读](https://aisafetyhot.com/items/p29stpdaimcobuhxgq02arxu6)
25. **[SMT-Guided Low-Rank Defense Against Data Poisoning in Vertical Federated Learning](https://arxiv.org/abs/2612.38117)**  
   提出 SMT 引导的低秩防御，检测并修复垂直联邦学习中被投毒的嵌入 · Qingchong Zhu … Yanwen Mao · arXiv 2612.38117 · 2026-12-22 · [解读](https://aisafetyhot.com/items/w7buphug96v785erq5j46s7zf)
26. **[Safety and KV Compression Do Not Couple: Harmfulness-Refusal-Guided Token Deletion against Jailbreaks](https://arxiv.org/abs/2612.37759)**  
   提出 HaRD，在 prefill 前删除越狱提示词并保留有害请求 · `防御与护栏` · Xue Piao … Wenjie Sun · arXiv 2612.37759 · 2026-12-22 · [解读](https://aisafetyhot.com/items/oy8axbbpgwrkzdec5bk0fqy8y)
27. **[Efficient Assertion Judgment Needs More than a Good Detector: A Measurement Audit of Budget-Constrained Agentic Verification](https://arxiv.org/abs/2612.37895)**  
   审计预算受限的智能体声明验证流水线 · Mujing Li · arXiv 2612.37895 · 2026-12-22 · [解读](https://aisafetyhot.com/items/xutnfu9onw20a7g9wttuc2cdo)
28. **[Social Lens: Simulating and Benchmarking the Social Behavior of Language Models in Social Deduction Games](https://arxiv.org/abs/2612.38043)**  
   构建 Social Lens 平台，让多个模型混坐玩社交推理游戏并私下调查信念 · Rishabh Patil … Shubham Chakrawar · arXiv 2612.38043 · 2026-12-22 · [解读](https://aisafetyhot.com/items/w7ynqz1524uwezhoj6a3bxpvc)
29. **[The Narrative Supply Chain: Scoping Behavioral Safety Evidence Across LLM Training, Distillation, and Deployment Handoffs](https://arxiv.org/abs/2612.37840)**  
   提出叙事供应链依赖图与保证清单，绑定行为安全证据 · Kemal Akman, Vanessa Schwarz · arXiv 2612.37840 · 2026-12-22 · [解读](https://aisafetyhot.com/items/q9o3rzvz3dm7apcb9l7nztju6)
30. **[NoteStradamus: Notes to Predict Closed LLM Behavior](https://arxiv.org/abs/2612.36386v1)**  
   提出行为笔记流程，用笔记预测闭源模型在留出题上的对错 · Anish Kiran Kulkarni … Prashanth Arun · arXiv 2612.36386 · 2026-12-22 · [解读](https://aisafetyhot.com/items/t9ax1zipb3bilq5tbsk584kax)

[往期每日论文](daily-papers/2026) · [论文库](https://aisafetyhot.com/zh/papers)

**按方向**：[Agent 安全](daily-papers/topics/agent-security.md) 95 · [防御与护栏](daily-papers/topics/defense.md) 59 · [越狱与攻击](daily-papers/topics/jailbreak.md) 29 · [后门与投毒](daily-papers/topics/backdoor.md) 25 · [隐私与数据泄露](daily-papers/topics/privacy.md) 17 · [奖励作弊](daily-papers/topics/reward-hacking.md) 14 · [对齐](daily-papers/topics/alignment.md) 11 · [监控与 AI 控制](daily-papers/topics/ai-control.md) 8 · [欺骗与谋划](daily-papers/topics/scheming.md) 5 · [可解释性](daily-papers/topics/interpretability.md) 4 · [AI 与网络攻防](daily-papers/topics/cyber.md) 4 · [红队测试与挑战赛](daily-papers/topics/red-teaming.md) 3 · [开源模型与权重安全](daily-papers/topics/open-models.md) 3 · [提示注入](daily-papers/topics/prompt-injection.md) 3 · [危险能力](daily-papers/topics/dangerous-capabilities.md) 3 · [儿童、青少年与心理健康](daily-papers/topics/minors-mental-health.md) 2 · [供应链安全](daily-papers/topics/supply-chain.md) 2
<!-- papers:end -->

## 反馈

内容摘要和解读由 AI 辅助整理，关键结论请结合原文阅读。发现错误或想推荐材料，欢迎到[留言板](https://aisafetyhot.com/zh/board)交流。

觉得有用，欢迎 **Star**，方便下次回来。
