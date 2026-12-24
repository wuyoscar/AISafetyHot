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

## 今日 5 条 · 2026-12-24

- [Dawn Song 团队用智能体审计九款开源沙箱，发现 198 个安全问题，63 个高危或严重](https://aisafetyhot.com/items/d0y0jpge3094h91w9pnet9zlq) ——X @ARGleave
- [NeurIPS 2025｜M-Attack：一种简单却高效的黑盒视觉语言模型对抗攻击新基线](https://aisafetyhot.com/items/ne3vz7ofxfeu51b2z894e86yb) ——公众号 为机器立心
- [Redwood Research 论文：思维链可控性评测存在严重激发不足](https://aisafetyhot.com/items/vxuh50u1mz3rc6bv6mrptb5lu) ——Redwood Research
- [Thinking Machines 驯服 Inkling 2 Small 与 Mini 中的奖励寻求行为](https://aisafetyhot.com/items/ohnbit71vdj5d3tqksoxj70na) ——Thinking Machines
- [METR 对 Anthropic 智能体控制与监控系统的独立评估（10 月中旬至 12 月初）](https://aisafetyhot.com/items/i8chbu5bqwhqphqanbfenk7jh) ——AI Alignment Forum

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
### 2026-12-24 · 30 篇

1. **[Surrogate-Based Protection Against System Prompt Leakage in Third-Party LLM Services](https://arxiv.org/abs/2612.32338)**  
   提出 SurF-Guard，用代理提示词池在输入侧拦截系统提示词泄漏 · Haowen Pan … Bo Han · arXiv 2612.32338 · 2026-12-19 · [解读](https://aisafetyhot.com/items/jja4utxjv11wdx324tj5lkr7d)
2. **[What Do Linear Deception Probes Actually~Detect?](https://arxiv.org/abs/2612.36358)**  
   研究者发现，广泛使用的线性欺骗探针主要捕捉的是指令诱导的人设状态，而非欺骗本身。这类探针的训练数据将诚实与欺骗指令配对，同时固定助手续写为真实内容。 · Bo Ni … Tyler Derr · arXiv 2612.36358 · 2026-12-22 · [解读](https://aisafetyhot.com/items/luku23e2iwgqti05ojt40otv5)
3. **[AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation](https://huggingface.co/papers/2612.37602)**  
   研究者发布 AlienLab 基准，评估 AI 智能体能否通过自主实验发现新的科学定律。 · Wangyu Feng … Yilun Zhao · arXiv 2612.37602 · 2026-12-22 · [解读](https://aisafetyhot.com/items/sdnc69bm99u8v2k3jzxuuqe7a)
4. **[Who Modulates Verbatim Memorization? Identifying One Single Neuron to Reduce It yet Preserve LLM Capability](https://arxiv.org/abs/2612.36559)**  
   研究者提出 V-NERVE 框架，用机制可解释性方法从 FFN 神经元视角定位单个神经元（V-Neuron），干预该神经元即可大幅降低 LLM 输出中的逐字记忆。 · Zeyu Zhang … Kaizhu Huang · arXiv 2612.36559 · 2026-12-22 · [解读](https://aisafetyhot.com/items/txchdna16e4q2prjhwj1klt3w)
5. **[Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?](https://arxiv.org/abs/2612.37432)**  
   研究者提出 WEAVER，把 LLM 用权重空间编程（WSP）直接改写另一网络参数植入后门、防御方再移除的过程当作对抗博弈来研究。 · Mohaiminul Al Nahian, Adnan Siraj Rakin · arXiv 2612.37432 · 2026-12-22 · [解读](https://aisafetyhot.com/items/amb0r0xcsuzx9q94km6ik7xu8)
6. **[Looping Can Improve LLM Self-Assessment](https://huggingface.co/papers/2612.36998)**  
   分析循环深度与显式推理力度对 LLM 自评校准的影响 · Shiyu Ni … Keping Bi · arXiv 2612.36998 · 2026-12-22 · [解读](https://aisafetyhot.com/items/yuoto1fw9kgefdry7bu70jb0z)
7. **[When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs](https://arxiv.org/abs/2612.34403)**  
   提出双密钥后门 BABA，用低幅视觉扰动与文本触发联合激活 · `后门与投毒` · Chenqing Zhu … Songze Li · arXiv 2612.34403 · 2026-12-21 · [解读](https://aisafetyhot.com/items/vcsysi25emg5sp4vlgtt4oob1)
8. **[Broken Promises: Agent Abuse in the ERC-8004 Ecosystem](https://arxiv.org/abs/2612.34920)**  
   构建 AGENT VET 审计 ERC-8004 智能体注册与交互滥用 · Chong Chen … Jiachi Chen · arXiv 2612.34920 · 2026-12-21 · [解读](https://aisafetyhot.com/items/j8c06sq1jldb8fesivscuwk6s)
9. **[Where Safety Lives in Joint Attention: Localizing and Suppressing Unsafe Content in Multimodal Diffusion Transformers](https://arxiv.org/abs/2612.34704)**  
   定位并微调联合注意力关键块的文本侧投影以抑制不安全生成 · Wenchao Zhang … Longtao Huang · arXiv 2612.34704 · 2026-12-21 · [解读](https://aisafetyhot.com/items/i9p2p0a8bt6egzjx7qu5m82cm)
10. **[Self-Reinforcing Safety Failures in LLM Agents: When Models Confirm Themselves](https://arxiv.org/abs/2612.33934)**  
   提出 SafeGate，用来源隔离的安全状态限制智能体自证 · `Agent 安全` · Zesen Liu … Dongdong She · arXiv 2612.33934 · 2026-12-21 · [解读](https://aisafetyhot.com/items/f885hmj6yw0oni75zpg0t0yhv)
11. **[Runtime Test Adequacy for ML-Enabled Systems in Test-Based Behavior Vector Spaces](https://arxiv.org/abs/2612.34104)**  
   提出基于隐藏状态的测试行为向量空间，判定运行窗口的测试充分性 · Eunho Cho … In-Young Ko · arXiv 2612.34104 · 2026-12-21 · [解读](https://aisafetyhot.com/items/n62y6g2bv9jeg59imct1jfgpr)
12. **[Risk Control Across Routing and Specialist Models in Medical AI](https://arxiv.org/abs/2612.35058)**  
   提出路由感知的两级风险控制框架，分别校准路由与专科阈值 · Zhiyuan Wang … Xiaoshuang Shi · arXiv 2612.35058 · 2026-12-21 · [解读](https://aisafetyhot.com/items/ap7idz1gbiresk7m6e2eh30pd)
13. **[Intellect-4](https://huggingface.co/papers/2612.35428)**  
   INTELLECT-4 是 284B 参数 MoE，基于 DeepSeek-V4-Flash-Base 后训练并开源权重与核心栈。 · Prime Intellect Team … Sami Jaghouar · arXiv 2612.35428 · 2026-12-21 · [解读](https://aisafetyhot.com/items/ltthdlxudnmfcmvg6muzz1s9s)
14. **[DP-Diffuse: Differentially Private Inference for Masked Diffusion Language Models](https://arxiv.org/abs/2612.33609)**  
   提出面向掩码扩散语言模型的差分隐私推理机制 · Rushil Thareja … Nils Lukas · arXiv 2612.33609 · 2026-12-20 · [解读](https://aisafetyhot.com/items/hjl4w3w9p91gob0lcax29pbtt)
15. **[Stale Cache Weakens Live Safety Interventions](https://arxiv.org/abs/2612.32842)**  
   评测模型更新后沿用旧 KV cache 对安全干预的影响 · Ali Al-Lawati … Dongwon Lee · arXiv 2612.32842 · 2026-12-20 · [解读](https://aisafetyhot.com/items/d6gh7kjpb66w1bz8rqnorauli)
16. **[Score-Stratified Risk Control for Large Language Models under Distribution Shift](https://arxiv.org/abs/2612.33482)**  
   提出分数分层风险控制，在分布偏移下控制选择性预测风险 · Yuanchang Ye … Kaidi Xu · arXiv 2612.33482 · 2026-12-20 · [解读](https://aisafetyhot.com/items/bt3vad96w4ghvwek7ooqedzru)
17. **[BEACON: A Scalable System for Investigating Generative AI Abuse](https://arxiv.org/abs/2612.34309)**  
   提出请求分组加预算抽样的滥用调查系统 · Waris Gill … Angela Argentati · arXiv 2612.34309 · 2026-12-21 · [解读](https://aisafetyhot.com/items/hbh9by9acxpixd9jfnvezkqaw)
18. **[Are Well-Trained Surrogates Optimal? Rethinking the Surrogate Role with Instability for Unlearnable Examples](https://arxiv.org/abs/2612.33967)**  
   提出按代理模型不稳定度挑选代理生成不可学习样本 · Binze Wang … Jianqing Li · arXiv 2612.33967 · 2026-12-21 · [解读](https://aisafetyhot.com/items/qq6u8sxaua584l8r0y9ydagqj)
19. **[Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.34443)**  
   提出残差角色方向引导防御，分析其因果通路并与提示词防御组合 · Takufumi Abe, Chonho Lee · arXiv 2612.34443 · 2026-12-21 · [解读](https://aisafetyhot.com/items/le1qx1k648k3v7jkanh3547ma)
20. **[When More Advice Is Worse](https://arxiv.org/abs/2612.34306)**  
   用最坏情况决策模型分析多个可能错位 AI 顾问的信息共享 · Ronen Gradwohl · arXiv 2612.34306 · 2026-12-21 · [解读](https://aisafetyhot.com/items/kj79y7cgqm761p01fqek3hlge)
21. **[When CAPTCHA Bots Behave Like Humans: Limits of Server-Side Detection](https://arxiv.org/abs/2612.34291)**  
   提出按人类数据校准的运行时监控规则，检测节奏像人的 CAPTCHA 机器人 · Nikolaos Kekatos … Tom Nianios · arXiv 2612.34291 · 2026-12-21 · [解读](https://aisafetyhot.com/items/d14d8rgh18mz18rr2hicg39i1)
22. **[Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding](https://huggingface.co/papers/2612.35187)**  
   权重空间编程不能替代思考，但能决定何时思考：可引导激活微调解码 · John T. Halloran · arXiv 2612.35187 · 2026-12-21 · [解读](https://aisafetyhot.com/items/n0ar0tpnexal9wvy7gdfi33tf)
23. **[Trust, but Verify: Exact Safety Gains from Autonomous Agent Monitoring](https://arxiv.org/abs/2612.34106)**  
   提出智能体监控的精确理论，计算灾难概率降幅与对手下的界 · `Agent 安全` · Kenton White, Giovanni Pizzoferrato · arXiv 2612.34106 · 2026-12-21 · [解读](https://aisafetyhot.com/items/hykpatbz96lpo3n5ktt8a69gh)
24. **[Chain-of-Thought Controllability Evaluations are Underelicited](https://arxiv.org/abs/2612.35873)**  
   一篇 arXiv 论文指出，当前对思维链（CoT）可控性的评测未能充分引导出模型能力，会高估思维链监控的可靠性。思维链监控的前提是模型无法控制自己的推理过程来躲避监控。 · Sebastian Prasanna … Jurgis Kemeklis · arXiv 2612.35873 · 2026-12-21 · [解读](https://aisafetyhot.com/items/jytot72lijqn1nc8blyaobvk2)
25. **[Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection](https://arxiv.org/abs/2612.34533)**  
   提出溯源锚定的运行时监控器，拦截注入导致的错误响应动作 · Georgios Koutidis … Tom Nianios · arXiv 2612.34533 · 2026-12-21 · [解读](https://aisafetyhot.com/items/esdfyk1r5x9rg7swrrlj2u2hg)
26. **[Prompt, Guide, Verify: Preventing Security Defects Through Security-Aware Developer-AI Interaction](https://arxiv.org/abs/2612.35367)**  
   用三条件实验评测安全指南能否减少 AI 辅助编程的安全缺陷 · José Guedes … Pavlína Wurzel Gonçalves · arXiv 2612.35367 · 2026-12-21 · [解读](https://aisafetyhot.com/items/vaksd7jk5hbi7yffhrvdpcz0e)
27. **[The Noise Blind Spot in Detecting Targeted Transfer Attacks on Vision-Language Models](https://arxiv.org/abs/2612.35116)**  
   提出对照评测协议与 TELL 探针，检测 VLM 定向迁移攻击 · Bryan E. Tuck … Rakesh M. Verma · arXiv 2612.35116 · 2026-12-21 · [解读](https://aisafetyhot.com/items/rx80ozep4yovvy89sgvtacw2x)
28. **[When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476)**  
   让 LLM 在沙箱内无梯度改写权重以移除对齐，并提出权重锁定防御 · Baiyang Dai, Yuanda Xu · arXiv 2612.35476 · 2026-12-21 · [解读](https://aisafetyhot.com/items/re7rwc8k2oao9gi5xn18zyva3)
29. **[Persona as a Construct-Indexed Basis: A Conceptual Framework and a Scoping Review for the Interpretability and Safety of Large Language Models](https://arxiv.org/abs/2612.35118)**  
   提出构念索引基框架并综述心理构念坐标的可迁移性证据 · Kemal Akman, Vanessa Schwarz · arXiv 2612.35118 · 2026-12-21 · [解读](https://aisafetyhot.com/items/j9e7e565l3wexcgsa3npqbsv7)
30. **[CRED: Contrastive Residual Embedding Decoding for Selective Concept Suppression in Large Language Models](https://arxiv.org/abs/2612.33835)**  
   提出推理时对比残差投影框架，抑制冻结模型中的受限知识 · Kai-Lin Yang … Hong-Han Shuai · arXiv 2612.33835 · 2026-12-21 · [解读](https://aisafetyhot.com/items/ol9852md2soklfc5gh3gdfb54)

[往期每日论文](daily-papers/2026) · [论文库](https://aisafetyhot.com/zh/papers)

**按方向**：[Agent 安全](daily-papers/topics/agent-security.md) 78 · [防御与护栏](daily-papers/topics/defense.md) 51 · [越狱与攻击](daily-papers/topics/jailbreak.md) 26 · [后门与投毒](daily-papers/topics/backdoor.md) 22 · [隐私与数据泄露](daily-papers/topics/privacy.md) 16 · [对齐](daily-papers/topics/alignment.md) 11 · [奖励作弊](daily-papers/topics/reward-hacking.md) 11 · [监控与 AI 控制](daily-papers/topics/ai-control.md) 8 · [欺骗与谋划](daily-papers/topics/scheming.md) 4 · [AI 与网络攻防](daily-papers/topics/cyber.md) 4 · [开源模型与权重安全](daily-papers/topics/open-models.md) 3 · [可解释性](daily-papers/topics/interpretability.md) 3 · [提示注入](daily-papers/topics/prompt-injection.md) 3 · [危险能力](daily-papers/topics/dangerous-capabilities.md) 3 · [儿童、青少年与心理健康](daily-papers/topics/minors-mental-health.md) 2 · [供应链安全](daily-papers/topics/supply-chain.md) 2 · [红队测试与挑战赛](daily-papers/topics/red-teaming.md) 2
<!-- papers:end -->

## 反馈

内容摘要和解读由 AI 辅助整理，关键结论请结合原文阅读。发现错误或想推荐材料，欢迎到[留言板](https://aisafetyhot.com/zh/board)交流。

觉得有用，欢迎 **Star**，方便下次回来。
