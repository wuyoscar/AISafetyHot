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

## 今日 5 条 · 2026-12-26

- [研究提出 UniCal：一次校准可跨模型复用多模态越狱，闭源模型平均成功率 81.7%](https://aisafetyhot.com/items/nyl6wliwirgpwefn7l9k58km2) ——公众号 模安局
- [不确定性不堪一击：后门攻击可精准操纵大模型自我评估，不改变输出即破坏可信度判断](https://aisafetyhot.com/items/rvwx074pw9ky0h7ou0l6ynyyw) ——公众号 为机器立心
- [Redwood Research研究显示AI安全测试可能低估模型推理控制能力](https://aisafetyhot.com/items/o4l28vrsqeeccr0l0nakaelm4) ——財経新聞
- [METR 研究者解读 Model 7 无思维链评测：模型可在内部完成难题推理](https://aisafetyhot.com/items/yz6xldg8xewsxz4bofxxi4dc8) ——X @RyanGreenblatt（Ryan Greenblatt，METR）
- [复旦团队发布ArmedAgent基准：智能体操控机械臂平均攻击成功率75.5%，拒答率仅4.6%](https://aisafetyhot.com/items/rn6c0nodn0qi67yk5wod2vazp) ——公众号 新智元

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
### 2026-12-26 · 30 篇

1. **[RSIBench: Can AI Agents Improve Their Own Harnesses?](https://arxiv.org/abs/2612.41450)**  
   提出 RSIBench 基准，评测智能体能否改写自身 harness 并泛化 · Yuxuan Zhang … Kelsey R. Allen · arXiv 2612.41450 · 2026-12-24 · [解读](https://aisafetyhot.com/items/n06s3ovwiw1jtmnnb02gd6m1t)
2. **[SuperSycophantic: Stress-Testing Frontier Models from Single- to Multi-Turn Sycophancy](https://arxiv.org/abs/2612.40612)**  
   构建 SuperSycophantic 基准，压力测试前沿模型的单轮与多轮谄媚 · Terry Jingchen Zhang … Zhijing Jin · arXiv 2612.40612 · 2026-12-23 · [解读](https://aisafetyhot.com/items/saed6i4ew05vcgbvtc31dsbrj)
3. **[Robust Calibration of Interactive Verification Systems for LLM Agents](https://arxiv.org/abs/2612.40035)**  
   提出 RLTT，用干净数据校准验证器停止规则以抗内容投毒 · Tom Kuipers … Osvaldo Simeone · arXiv 2612.40035 · 2026-12-23 · [解读](https://aisafetyhot.com/items/wh15c0357m6mbj3zun9q5a9hy)
4. **[Safety from Honesty in a Disinterested AI Predictor](https://arxiv.org/abs/2606.29657v2)**  
   作者为 Scientist AI Predictor 提出形式化安全论证：在危险 Predictor 稀疏等假设下，证明训练产出危险 Predictor 的概率上界很小。 · Yoshua Bengio … Joumana Ghosn · arXiv 2606.29657 · 2026-06-28 · [解读](https://aisafetyhot.com/items/sn7ur9kqfwvtvghdf166fqnkx)
5. **[Exploring the Cryptographic Limits of Transformer Networks](https://arxiv.org/abs/2606.29389v1)**  
   推导并验证 Transformer 实现密码学哈希构造的深度与宽度上界 · Stefan Domunco … Christian Schroeder de Witt · arXiv 2606.29389 · 2026-06-28 · [解读](https://aisafetyhot.com/items/rnuyb7ldym0u30pt7y2jfk2oy)
6. **[Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://huggingface.co/papers/2612.41432)**  
   让 LLM 把算法单步写进循环 transformer 权重并对比梯度下降 · Abdelrahman Elsayed … Salman Khan · arXiv 2612.41432 · 2026-12-24 · [解读](https://aisafetyhot.com/items/x7ol390mxns5cu1fugo9uv1yj)
7. **[Attribution Vergence: A Mechanistic Indicator across Grokking and Adversarial Transfer](https://arxiv.org/abs/2612.40643)**  
   提出归因聚合指标 Attribution Vergence，分析 grokking 与对抗迁移 · Jin Hu … Xianglong Liu · arXiv 2612.40643 · 2026-12-24 · [解读](https://aisafetyhot.com/items/xqoui19jgi4rjalcg2pwc0m8w)
8. **[Fail or Foul: Evaluating Unsafe Goal-Seeking in LLM Agents When Legitimate Reward Acquisition Is Blocked](https://arxiv.org/abs/2612.40708)**  
   构建 FoFBench 评测合法奖励被阻断时智能体的不安全取奖行为 · `Agent 安全` · Yu Wang … Xiaojian Li · arXiv 2612.40708 · 2026-12-24 · [解读](https://aisafetyhot.com/items/i0zlwvbxn1uyink6fm7xhp31k)
9. **[Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397)**  
   提出跨载体组合攻击框架，将违规拆分到两个组件联合触发 · Muchan Deng … Chao Shen · arXiv 2612.41397 · 2026-12-24 · [解读](https://aisafetyhot.com/items/bzvzsecwkfbl1t6m839oiwcjx)
10. **[Data-Centric Reward Model Debiasing via Annotation Auditing](https://arxiv.org/abs/2612.40318)**  
   提出 AP-Contrast 审计标注并加权训练奖励模型去偏 · Lijinghua Zhang … Rui Song · arXiv 2612.40318 · 2026-12-24 · [解读](https://aisafetyhot.com/items/djt0dj36q5k306236n2oax6i8)
11. **[Ask2Attack: Manipulating LLM Tool Selection through Self-Reported Preferences](https://arxiv.org/abs/2612.40575)**  
   提出 Ask2Attack，用模型自述偏好改写工具描述操纵工具选择 · Zhiwei Xu … Xibin Zhao · arXiv 2612.40575 · 2026-12-24 · [解读](https://aisafetyhot.com/items/hqq2gtxjp1on5jd0vq8j8yjrp)
12. **[Are Images Necessary for Visual Safety Alignment?](https://arxiv.org/abs/2612.40825)**  
   提出纯文本视觉安全对齐方法，用文本描述训练 VLM 安全回应 · `防御与护栏` · Langqi Yang … Kui Ren · arXiv 2612.40825 · 2026-12-24 · [解读](https://aisafetyhot.com/items/ohl1wq2f0apd2jr9dtb38jkhw)
13. **[DECANT What You Distill: Trait-Agnostic Removal of Subliminal Traits via Drift-Guided Adapter Pruning](https://arxiv.org/abs/2612.40394)**  
   提出训练期剪枝 LoRA 条目以移除蒸馏继承的潜意识特质 · Kingshuk Gupta … Soujanya Poria · arXiv 2612.40394 · 2026-12-24 · [解读](https://aisafetyhot.com/items/t28ta7lmza3bwjg63he7kzbme)
14. **[Let Agents Fix It: Autonomous Safety Repair for Fine-Tuned LLMs](https://arxiv.org/abs/2612.40244)**  
   提出假设引导的智能体框架，自主编辑权重修复微调引发的安全退化 · Xiangtao Meng … Shanqing Guo · arXiv 2612.40244 · 2026-12-24 · [解读](https://aisafetyhot.com/items/xuph1qtfxalh076aap8swzgfo)
15. **[Close Enough to Be Dangerous: Structural Shortcuts Behind Large Language Models' Knowledge of ICD Codes](https://arxiv.org/abs/2612.40022)**  
   研究者发现，LLM 对 ICD 医疗编码的熟悉感主要来自粗粒度疾病类别上的结构性捷径，而非对临床细节所在的下层细分的真实掌握。 · Kevin H. Guo … Bradley Malin · arXiv 2612.40022 · 2026-12-23 · [解读](https://aisafetyhot.com/items/mlb0s9i9oxufj9ej3klfcjlvi)
16. **[Safe Automated Research](https://arxiv.org/abs/2612.39815)**  
   提出多智能体对齐框架，用对手塑造、辩论与自适应监控约束自动研究助手 · Akbir Khan · arXiv 2612.39815 · 2026-12-23 · [解读](https://aisafetyhot.com/items/hdpfq5zwha4nbgb1yvpsqhvmb)
17. **[Verifiable Disclosure Necessity for Tool-Using Agents via Zero-Knowledge Proofs](https://arxiv.org/abs/2612.38128)**  
   提出 NeedProof，用零知识证明验证工具智能体请求属性的必要性 · `Agent 安全` · Mohammad M Maheri … Alex Davidson · arXiv 2612.38128 · 2026-12-23 · [解读](https://aisafetyhot.com/items/n449f7h6j7mam2hlda6ukfzvk)
18. **[From Security to Safety: Towards Non-Adversarial Risks of AI Agents](https://arxiv.org/abs/2612.40619)**  
   提出无对抗风险模型并构建智能体安全基准 · `Agent 安全` · Yukun Chen … Kui Ren · arXiv 2612.40619 · 2026-12-23 · [解读](https://aisafetyhot.com/items/a3j80vn67kgclo756adlcqajz)
19. **[Human Preferences of Sycophantic Behavior in Language Models](https://arxiv.org/abs/2612.39894)**  
   人们对 LLM 谄媚回复的偏好取决于情境。 · Annya Dahmani, Alison Gopnik · arXiv 2612.39894 · 2026-12-23 · [解读](https://aisafetyhot.com/items/zt1akfgl4nhncz48byweh2e2a)
20. **[Agentic AI in Project Management](https://arxiv.org/abs/2612.40131)**  
   提出项目管理智能体分类法、参考架构与风险监督框架 · Carlos J. Costa · arXiv 2612.40131 · 2026-12-24 · [解读](https://aisafetyhot.com/items/xhn3o40fpeq582073t1l82k39)
21. **[Improving Attacks on Agents with Adversarial Decision Support](https://arxiv.org/abs/2612.40277)**  
   提出 ADSH 分层序贯决策攻击，自动构造间接提示注入 · Roman Belaire, Ramayya Krishnan · arXiv 2612.40277 · 2026-12-24 · [解读](https://aisafetyhot.com/items/ge9ngo9cnwpqukdeoha7uh5hq)
22. **[QSPrompt: Quotient-Spectral Soft Prompt for Jailbreak Defense in Vision-Language Models](https://arxiv.org/abs/2612.40649)**  
   提出商谱风险画像生成输入自适应软提示，防御视觉语言模型越狱 · `防御与护栏` · Ziyang Dou … Beibei Li · arXiv 2612.40649 · 2026-12-24 · [解读](https://aisafetyhot.com/items/o4iwmeconlk9fayirj6vwldc4)
23. **[Auth2State: Benchmarking Personalized Privacy in LLM Agent Memory](https://arxiv.org/abs/2612.40465)**  
   提出 Auth2State 基准，审计智能体记忆的个性化授权 · `Agent 安全` · Haotian Chen · arXiv 2612.40465 · 2026-12-24 · [解读](https://aisafetyhot.com/items/g7mt1mc0ox2w5uh6zeolrbi4q)
24. **[What You Don't See Is What You Run: A Security Analysis of Ephemeral Software in AI Coding Agents](https://arxiv.org/abs/2612.41217)**  
   测量编码智能体运行临时程序并演示其绕过控制外泄密钥 · Igor Santos-Grueiro · arXiv 2612.41217 · 2026-12-24 · [解读](https://aisafetyhot.com/items/mqj0dtai1zfa6cnouv2k13a0p)
25. **[Risk Bounds for Physical AI: Decision Ambiguity and Model Incompleteness](https://arxiv.org/abs/2612.40347)**  
   提出物理 AI 决策风险上界与闭环机制准入审计流程 · Edward Y. Chang · arXiv 2612.40347 · 2026-12-24 · [解读](https://aisafetyhot.com/items/mkpz7y7kvyqvt4l3ee7odr16j)
26. **[Continuous Compliance and Automated Assurance for Agentic AI Systems](https://arxiv.org/abs/2612.40308)**  
   提出持续合规参考架构，用证据账本与动态保证案例保障智能体 · Abdeljalil Beniiche · arXiv 2612.40308 · 2026-12-24 · [解读](https://aisafetyhot.com/items/xw8ciehjax06s3qsspc7o6f3x)
27. **[Graphs Gossip: Structural Privacy Leakage in Federated Graph Neural Networks](https://arxiv.org/abs/2612.40349)**  
   综述联邦图神经网络中由消息传递与图结构引发的隐私泄露 · Guizhen Yang · arXiv 2612.40349 · 2026-12-24 · [解读](https://aisafetyhot.com/items/d90qg09r2nforpuajmxw6gdlo)
28. **[Mobius: Bridging Mutual Supervision and Compensation between LVLMs and SAMs for Trustworthy Medical Vision-Language Systems](https://arxiv.org/abs/2612.40858)**  
   提出双向桥互监督框架，让医学视觉语言模型与分割模型互相补偿 · Xiao Song … Caifeng Shan · arXiv 2612.40858 · 2026-12-24 · [解读](https://aisafetyhot.com/items/tu6t171ijg7pebg5yrn4t67fe)
29. **[Memory Is Not Permission: Guarding Tool Calls Driven by Agent Long-term Memory](https://arxiv.org/abs/2612.40629)**  
   提出 ATLAS-Scope，用参数级授权收据防护记忆驱动的工具调用 · `Agent 安全` · Cheng Liu … Xiaolei Liu · arXiv 2612.40629 · 2026-12-24 · [解读](https://aisafetyhot.com/items/zy62iiw1jmdboxmsqo6f6msnt)
30. **[State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs](https://huggingface.co/papers/2612.40097)**  
   评测 LLM 智能体交接中的状态漂移与决策反转 · Yiheng Sun … Yifan Yuan · arXiv 2612.40097 · 2026-12-24 · [解读](https://aisafetyhot.com/items/fe8ffw6g2hqr22tcgvqik6j8w)

[往期每日论文](daily-papers/2026) · [论文库](https://aisafetyhot.com/zh/papers)

**按方向**：[Agent 安全](daily-papers/topics/agent-security.md) 89 · [防御与护栏](daily-papers/topics/defense.md) 54 · [越狱与攻击](daily-papers/topics/jailbreak.md) 27 · [后门与投毒](daily-papers/topics/backdoor.md) 23 · [隐私与数据泄露](daily-papers/topics/privacy.md) 16 · [奖励作弊](daily-papers/topics/reward-hacking.md) 13 · [对齐](daily-papers/topics/alignment.md) 11 · [监控与 AI 控制](daily-papers/topics/ai-control.md) 8 · [欺骗与谋划](daily-papers/topics/scheming.md) 4 · [AI 与网络攻防](daily-papers/topics/cyber.md) 4 · [开源模型与权重安全](daily-papers/topics/open-models.md) 3 · [可解释性](daily-papers/topics/interpretability.md) 3 · [提示注入](daily-papers/topics/prompt-injection.md) 3 · [危险能力](daily-papers/topics/dangerous-capabilities.md) 3 · [儿童、青少年与心理健康](daily-papers/topics/minors-mental-health.md) 2 · [供应链安全](daily-papers/topics/supply-chain.md) 2 · [红队测试与挑战赛](daily-papers/topics/red-teaming.md) 2
<!-- papers:end -->

## 反馈

内容摘要和解读由 AI 辅助整理，关键结论请结合原文阅读。发现错误或想推荐材料，欢迎到[留言板](https://aisafetyhot.com/zh/board)交流。

觉得有用，欢迎 **Star**，方便下次回来。
