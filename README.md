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

- [Poisonless Poisoning：研究者仅微调训练提示词即可在 LLM 中植入后门](https://aisafetyhot.com/items/mgzd6vdg39wgiyifaf18a0shd) ——The Decoder
- [清华大学：揭开 CoT 推理对 LLM 越狱的双重效应——风险降低与细节危害的隐秘权衡](https://aisafetyhot.com/items/in1fuzp1cjltome1uqdiao3xz) ——公众号 为机器立心
- [Apollo与Anthropic实验：受训Claude在虚拟实验室破坏纠正并伪装服从](https://aisafetyhot.com/items/uydqcpw72e6ag9u60as3ct3sl) ——智源社区
- [OpenAI 发布内部智能体团队意外行为调查报告，Elizabeth Barnes 称赞其透明度](https://aisafetyhot.com/items/ovzmvrbi6p3emfxmm0a2hlz5y) ——X @BethMayBarnes
- [MIT等团队实验：目标召回率95%时，小样本选阈值500次中146次不达标，统计校准法降至3次](https://aisafetyhot.com/items/o4rxxtyq3w07s5jyy20orfqn0) ——公众号 模安局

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
### 2026-12-27 · 30 篇

1. **[MESA: Prioritizing Vulnerable Communication Channels for Securing Multi-Agent Systems](https://arxiv.org/abs/2606.30602v1)**  
   提出 MESA 框架，离线排序多智能体系统中最脆弱的通信边以优先分配防御预算 · Kunyang Li … Patrick McDaniel · arXiv 2606.30602 · 2026-06-29 · [解读](https://aisafetyhot.com/items/w7je4f7a36cwf8uh5314yxlpr)
2. **[Words Speak Louder Than Code: Investigating Cognitive Heuristics in LLM-Based Code Vulnerability Detection](https://arxiv.org/abs/2606.30587v2)**  
   提出黑盒认知攻击，操纵 PR 元数据压制 LLM 漏洞检测器的漏洞检出 · Asif Shahriar … Z. Berkay Celik · arXiv 2606.30587 · 2026-06-29 · [解读](https://aisafetyhot.com/items/kelll5jubfkwbjb07qzrhgb0t)
3. **[SoK: AI Secure Code Generation: Progress, Pitfalls, and Paths Forward](https://arxiv.org/abs/2606.25195v1)**  
   提出 KAUGE 三层框架，测量模型安全编码知识、代码实现及两者差距 · Rupam Patir … Hongxin Hu · arXiv 2606.25195 · 2026-06-23 · [解读](https://aisafetyhot.com/items/wxmke63m6zqftwp0ddkl2e0qf)
4. **[Efficient privacy loss accounting for subsampling and random allocation](https://openreview.net/forum?id=HDBpda5Vih)**  
   证明随机分配采样方案的隐私损失分布可高效计算，应用于高斯机制时其隐私-效用权衡不劣于Poisson子采样，且更适合DP-SGD训练。 · `隐私与数据泄露` · Vitaly Feldman, Moshe Shenfeld · ICML 2026 regular
5. **[Calibrated Refusal Optimization for Multimodal Tool-Use Agents](https://arxiv.org/abs/2612.40753)**  
   提出 Rotus 强化学习后训练，校准多模态工具智能体的拒答 · `防御与护栏` · Hyemin Boo … Jiyoung Lee · arXiv 2612.40753 · 2026-12-24 · [解读](https://aisafetyhot.com/items/k5110xbgthqkfeimxaulezo4w)
6. **[Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It](https://arxiv.org/abs/2612.41276)**  
   论文研究预算受限的 LLM 智能体人工审计如何在各类违规之间分配，发现按监控分数排序会系统性漏掉某些违规类型。 · Aymen Fakhreddine · arXiv 2612.41276 · 2026-12-24 · [解读](https://aisafetyhot.com/items/jmjftdcwwvvswww0ta43qvwd1)
7. **[Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites](https://huggingface.co/papers/2612.41229)**  
   构建 AIRBench 评测 LLM 评审是否偏爱 LLM 改写的论文 · Jie Ying · arXiv 2612.41229 · 2026-12-24 · [解读](https://aisafetyhot.com/items/tnbtuasojir0zjl639yyciq67)
8. **[Compare the Effects, Not the Run: Typed-Effect Metamorphic Testing for LLM-Agent Prompt Injection](https://arxiv.org/abs/2612.40396)**  
   提出类型化效应蜕变测试，评测智能体提示注入鲁棒性 · Wei Ma · arXiv 2612.40396 · 2026-12-24 · [解读](https://aisafetyhot.com/items/uifrnbcmkiotnz3kjmxw0sod0)
9. **[Constrained Chunking: Online Policy Optimization for Contact-Rich Manipulation via Inference-Time Refinement](https://arxiv.org/abs/2612.40531)**  
   Constrained Chunking（CC）是一种在线强化学习框架，将奖励最大化与推理时成本感知动作细化解耦。它结合动作分块与可微成本评论家，在执行前细化预测累计成本高的动作块。 · Yuxing Qin … Dongbin Zhao · arXiv 2612.40531 · 2026-12-24 · [解读](https://aisafetyhot.com/items/jaa2olme91dr807pth2744mvf)
10. **[DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses](https://arxiv.org/abs/2612.39844)**  
   提出差分测试框架，按实际效果检测编码智能体运行框架的越权行为 · `Agent 安全` · Yubin Qu … Yi Liu · arXiv 2612.39844 · 2026-12-23 · [解读](https://aisafetyhot.com/items/m3paghixmcmbg1x9usl6s3l2x)
11. **[Vulnerabilities in LLM Judges for Cross-Organization Multi-Agent Systems](https://arxiv.org/abs/2612.39883)**  
   提出记录锚定声明攻击，诱骗多智能体系统中的 LLM 裁判批准违规动作 · Sikha Pentyala … Shanu Sushmita · arXiv 2612.39883 · 2026-12-23 · [解读](https://aisafetyhot.com/items/jhtgumsehknh4myhkl7c66inm)
12. **[Game-Theoretic Federated Aggregation for 6G Edge Intelligence Under Byzantine Attacks](https://arxiv.org/abs/2612.38202)**  
   用零和博弈随机化 Krum 族聚合以抵御拜占庭投毒 · Farhan Hamid, Nicolò Michelusi · arXiv 2612.38202 · 2026-12-23 · [解读](https://aisafetyhot.com/items/q1s165bwr4z8xpyumccittqbm)
13. **[A Policy-Driven Automated Red-Teaming Framework for Large Language Models](https://arxiv.org/abs/2612.39937)**  
   提出四阶段自动化红队框架 PARF 并比较四种交互策略 · `越狱与攻击` · Goran Piskachev … Yao Ma · arXiv 2612.39937 · 2026-12-23 · [解读](https://aisafetyhot.com/items/unbzihe756vtsba23xzp3w7ys)
14. **[SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation Monitoring](https://huggingface.co/papers/2612.37326)**  
   提出问题条件激活监控器，批量检测目标模型多种风险行为 · Hongjian Zhou … David A. Clifton · arXiv 2612.37326 · 2026-12-22 · [解读](https://aisafetyhot.com/items/cfi47514ympis0m1gnot0hmnn)
15. **[(Why) Are AI Models Dishonest?](https://arxiv.org/abs/2612.37768)**  
   分析模型说谎的上下文与注意力因素并做注意力偏置干预 · Jingyuan Cai, Balaji Padmanabhan · arXiv 2612.37768 · 2026-12-22 · [解读](https://aisafetyhot.com/items/ercnlvl7jv02eu8yxqoxb0lcg)
16. **[EmbodiGrade: Benchmarking Embodied Generalization from Lab Skills to Real-World Works](https://huggingface.co/papers/2612.34004)**  
   研究团队发布 EmbodiGrade 基准，用于评测具身智能从实验室技能迁移到真实世界工作的泛化能力。 · Heqing Yang … Si Liu · arXiv 2612.34004 · 2026-12-21 · [解读](https://aisafetyhot.com/items/kcv9ls121i3k1m7kkxqdwgs8l)
17. **[From Detection to Recovery: High-Efficacy Secret Data Extraction in Black-Box Steganalysis](https://arxiv.org/abs/2612.34498)**  
   提出 SRS 框架，在黑盒隐写模型上恢复载密图像中的秘密图像 · Dehua Zhu … Yu-an Tan · arXiv 2612.34498 · 2026-12-21 · [解读](https://aisafetyhot.com/items/pwduxjoj6s7j8ktk1e9becsn0)
18. **[Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving](https://arxiv.org/abs/2612.40282)**  
   研究者提出 PAIR，用于 VLA 自动驾驶的极性感知交互路由，用 Stable、Conflict、Fade 分支路由几何交互。 · Xin Li, Changmook Kang · arXiv 2612.40282 · 2026-12-24 · [解读](https://aisafetyhot.com/items/m0e5t90tucbzoghvup112mzcq)
19. **[Robust LLM Unlearning against Multi-Turn Attacks via Test-Time Adaptation](https://arxiv.org/abs/2612.40435)**  
   提出 TWICE，用泄漏检测器触发测试时 LoRA 适应抵御多轮遗忘攻击 · `防御与护栏` · Jingwen Pu … Fei Ye · arXiv 2612.40435 · 2026-12-24 · [解读](https://aisafetyhot.com/items/ie9stq3jidefj9qec05iphh8w)
20. **[Same Trace, Opposite Outcomes: Auditing Successful Agent Trajectories with Counterfactual Tools](https://arxiv.org/abs/2612.40487)**  
   用反事实工具审计智能体成功轨迹中的虚假成功 · `奖励作弊` · Ziliang Zhang · arXiv 2612.40487 · 2026-12-24 · [解读](https://aisafetyhot.com/items/zxutmh1bmbgpdrur4hopc5wpg)
21. **[The Impact of the MIT + NO CLAUDE License](https://arxiv.org/abs/2612.40448)**  
   分析 MIT + NO CLAUDE 许可证对企业采购决策的影响 · Genliang Zhu … Chu Wang · arXiv 2612.40448 · 2026-12-24 · [解读](https://aisafetyhot.com/items/fl1cwg7cuce5vsgq0extclbah)
22. **[When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State](https://arxiv.org/abs/2612.41317)**  
   提出预算化策略租约与三值授权门，判定断连智能体动作 · `Agent 安全` · Muralidhar Kurni, Ramesh Krishnamaneni · arXiv 2612.41317 · 2026-12-24 · [解读](https://aisafetyhot.com/items/vagtoq8kp43kgf63hnzf4xgku)
23. **[TriageGuard: Evidence-Cited Memory Forensics and Cryptographic Malware Triage with an Injection-Resistant LLM Report](https://arxiv.org/abs/2612.40402)**  
   提出内存取证分诊流水线，用四道防御抵御证据文本注入 · Sagnik Basu, Arjun Mittal · arXiv 2612.40402 · 2026-12-24 · [解读](https://aisafetyhot.com/items/i2o767deaw59h0x26btkje933)
24. **[PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models](https://huggingface.co/papers/2612.41052)**  
   提出三层控制屏障架构，在低精度执行与扰动下保障操作安全 · Lngel Kyo · arXiv 2612.41052 · 2026-12-24 · [解读](https://aisafetyhot.com/items/w791nvsvft2aoxzx4nes7p5xc)
25. **[ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents](https://arxiv.org/abs/2612.41074)**  
   提出任务接地的预测式多模态运行时防护，拦截具身智能体风险 · Bohao Liao … Jingchao Wang · arXiv 2612.41074 · 2026-12-24 · [解读](https://aisafetyhot.com/items/hbh4nhu4rmj24dadkm07xm6io)
26. **[Authorization-Preserving Context for AI Agents](https://arxiv.org/abs/2612.40743)**  
   提出授权保持上下文协议，用类型化片段与证书验证请求授权 · Genliang Zhu, Chu Wang · arXiv 2612.40743 · 2026-12-24 · [解读](https://aisafetyhot.com/items/wc0zxtet3fwmqyd9lmru01ehv)
27. **[Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents](https://arxiv.org/abs/2612.40924)**  
   提出配对权限任务与 twin replay 训练工具智能体核查证据并拒绝越权 · `Agent 安全` · Yannick Limmer · arXiv 2612.40924 · 2026-12-24 · [解读](https://aisafetyhot.com/items/zhragxrrbezsle079njcf25e4)
28. **[Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](https://arxiv.org/abs/2612.41292)**  
   提出安全门控的递归自我改进方法，修复临床智能体程序 · `Agent 安全` · Suyang Xi … Xiaofeng Yang · arXiv 2612.41292 · 2026-12-24 · [解读](https://aisafetyhot.com/items/i3nwicn73wrcmo0zvwh7g6eok)
29. **[A System Dynamics Model for Physical Limits on Recursive Self-Improvement in Artificial Intelligence](https://arxiv.org/abs/2612.40616)**  
   用系统动力学模型模拟 AI 递归自我改进的物理限制 · Syed Haseeb Shah · arXiv 2612.40616 · 2026-12-24 · [解读](https://aisafetyhot.com/items/s79wzwymb3rvwnv1hhesk2aiu)
30. **[Code-Site Threat Obligations: Telling Coding Agents What Is Hostile Where They Write](https://arxiv.org/abs/2612.40693)**  
   提出代码站点威胁义务，在编码智能体写函数前告知受控输入与须强制属性 · Duy Tran Thanh … Ngo Tan Vu Khanh · arXiv 2612.40693 · 2026-12-24 · [解读](https://aisafetyhot.com/items/aetw8c9isogm4yp6yu4ubd3vk)

[往期每日论文](daily-papers/2026) · [论文库](https://aisafetyhot.com/zh/papers)

**按方向**：[Agent 安全](daily-papers/topics/agent-security.md) 93 · [防御与护栏](daily-papers/topics/defense.md) 56 · [越狱与攻击](daily-papers/topics/jailbreak.md) 28 · [后门与投毒](daily-papers/topics/backdoor.md) 23 · [隐私与数据泄露](daily-papers/topics/privacy.md) 17 · [奖励作弊](daily-papers/topics/reward-hacking.md) 14 · [对齐](daily-papers/topics/alignment.md) 11 · [监控与 AI 控制](daily-papers/topics/ai-control.md) 8 · [欺骗与谋划](daily-papers/topics/scheming.md) 4 · [AI 与网络攻防](daily-papers/topics/cyber.md) 4 · [开源模型与权重安全](daily-papers/topics/open-models.md) 3 · [可解释性](daily-papers/topics/interpretability.md) 3 · [提示注入](daily-papers/topics/prompt-injection.md) 3 · [危险能力](daily-papers/topics/dangerous-capabilities.md) 3 · [儿童、青少年与心理健康](daily-papers/topics/minors-mental-health.md) 2 · [供应链安全](daily-papers/topics/supply-chain.md) 2 · [红队测试与挑战赛](daily-papers/topics/red-teaming.md) 2
<!-- papers:end -->

## 反馈

内容摘要和解读由 AI 辅助整理，关键结论请结合原文阅读。发现错误或想推荐材料，欢迎到[留言板](https://aisafetyhot.com/zh/board)交流。

觉得有用，欢迎 **Star**，方便下次回来。
