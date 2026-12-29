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

## 今日 5 条 · 2026-12-30

- [Dreadnode提出ScopeJudge预执行门控，8个Judge中7个仅用静态策略召回近零](https://aisafetyhot.com/items/bfpakqtygcdt567yljqm4xs3g) ——公众号 为机器立心
- [前沿大模型出现策略性不诚实：输出型越狱评判器全部失效，内部激活探针可识别欺骗行为](https://aisafetyhot.com/items/zb1hrho8ir4sgo6il6bvfudl4) ——公众号 为机器立心
- [MIT｜NeurIPS 2025：可扩展监督标度律，量化嵌套弱监督强 AI 的最优层级与成功率](https://aisafetyhot.com/items/jtni3efk1bod75l1uzg0e1tpi) ——公众号 为机器立心
- [上海AI实验室上线“网安·洞见”评测，在受控环境考察大模型网安实操能力](https://aisafetyhot.com/items/kus9dz6wigxq679bsd9upuxz9) ——公众号 上海人工智能实验室
- [Mistral Vibe 沙箱遭入侵：当编码智能体掌握你的推送令牌](https://aisafetyhot.com/items/w0ivxuoj44w1ankulvob4i1d6) ——CSA Labs Research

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
### 2026-12-30 · 30 篇

1. **[Behavior Graphs: Unsupervised Graph Structures for Interpreting Robot Deployment Data](https://arxiv.org/abs/2611.00405)**  
   提出 behavior graphs，将机器人部署轨迹压缩为可解释有向图 · Erik Bauer … Masha Itkina · arXiv 2611.00405 · 2026-10-30 · [解读](https://aisafetyhot.com/items/cxapdxu3gnwkt5k8bq8bewgyt)
2. **[Self-Improvement with Auxiliary Rewards: Learning from Verified Traces and Evaluating Transfer](https://huggingface.co/papers/2610.41296)**  
   提出用辅助轨迹偏好改进小模型自我改进的训练方法 · Minju Gwak, Alan Ritter · arXiv 2610.41296 · 2026-10-30 · [解读](https://aisafetyhot.com/items/fms3el1nvdfxfykcpzkuojiht)
3. **[Scaling Trends for Lie Detector Oversight in Preference Learning](https://arxiv.org/abs/2607.01567v1)**  
   扩展 SOLiD 至 405B 规模，用内部激活训练的谎言检测器监督偏好学习标注 · Oskar J. Hollinsworth … Chris Cundy · arXiv 2607.01567 · 2026-07-02 · [解读](https://aisafetyhot.com/items/z6ak37xtf4ha5z9q7dgsj8dbn)
4. **[Towards Anytime-Valid Statistical Watermarking](https://neurips.cc/virtual/2026/poster/148466)**  
   提出首个基于 e-value 的水印框架 Anchored E-Watermarking，支持随时有效推断，检测所需平均 token 预算减少 13-15%。 · `防御与护栏` · Baihe Huang … Michael Jordan · NeurIPS 2026 poster
5. **[TraceRouter: Robust Safety for Large Foundation Models via Path-Level Intervention](https://openreview.net/forum?id=Qg8cAQC5sU)**  
   提出TraceRouter框架，用SAE和特征影响分数追踪并切断有害语义的跨层因果传播路径，在对抗鲁棒性与通用效用间取得更优权衡。 · `可解释性` · Chuancheng Shi … Tat-Seng Chua · ICML 2026 regular
6. **[SCARCE: Scalable Cascade Analysis for Rare-event Characterisation via Embeddings](https://arxiv.org/abs/2606.29623v1)**  
   提出 SCARCE 框架，用嵌入几何标尺做子集模拟以估计越狱等稀有安全事件概率 · Yingjie Wang … Xiaowei Huang · arXiv 2606.29623 · 2026-06-28 · [解读](https://aisafetyhot.com/items/z9rehy76jw7x99zrlmrr4m43q)
7. **[Don't Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope Actions](https://arxiv.org/abs/2612.45306)**  
   提出独立取证并三值裁决的运行时守卫，阻止智能体越权操作 · `Agent 安全` · Sabrine Ennaji … Peter Garraghan · arXiv 2612.45306 · 2026-12-28 · [解读](https://aisafetyhot.com/items/sfq56x68ao34y21j4s2bhl41w)
8. **[Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting](https://arxiv.org/abs/2612.44150)**  
   提出多场景基准评测记忆智能体的选择性遗忘 · Wenjing Tan … Jitao Sang · arXiv 2612.44150 · 2026-12-28 · [解读](https://aisafetyhot.com/items/histsb5hwl9tk17h6zfsdxe6h)
9. **[Suppression or Relocation? Safe-Anchored Relocation for LLM Unlearning](https://arxiv.org/abs/2612.44629)**  
   论文提出 Safe-Anchored Relocation（SAR）方法改进 LLM 遗忘（unlearning），即在无需代价高昂重新训练的情况下去除模型中的特定知识。 · Peng Cui … Lijie Hu · arXiv 2612.44629 · 2026-12-28 · [解读](https://aisafetyhot.com/items/zey9nv64ao1vj79ufj8r72jc0)
10. **[Polyphony: Recursive Self-Improvement for Agent Red-Teaming](https://arxiv.org/abs/2612.44660)**  
   提出递归自我改进框架，共同演化红队智能体的 harness 与 playbook · `越狱与攻击` · Tengyun Ma … Daojing He · arXiv 2612.44660 · 2026-12-28 · [解读](https://aisafetyhot.com/items/ky0ivjiowfmzq6dmyqztgl1yz)
11. **[What a Compressed Model Reveals About Its Owner's Private Data](https://arxiv.org/abs/2612.45198)**  
   提出基于神经元吸收的成员推断与主题属性推断攻击 · Alberto Fernández-Hernández … Enrique S. Quintana-Ortí · arXiv 2612.45198 · 2026-12-28 · [解读](https://aisafetyhot.com/items/deddrsuq5izdb6ckwx2hlitil)
12. **[Evidence for Trust: Verifiable Claims for Private AI Governance via Cryptographic Proofs](https://arxiv.org/abs/2612.45149)**  
   提出用密码学证明实现 AI 治理声明可验证的框架 · Simona Ramos, Vanesa Daza · arXiv 2612.45149 · 2026-12-28 · [解读](https://aisafetyhot.com/items/oyy5r0hbnfemickv1nbjbtslb)
13. **[Open Judges for Emergent Misalignment: Towards Cost-Efficient, Reproducible Evaluation](https://arxiv.org/abs/2612.44868)**  
   研究者筛选七个开放权重 LLM 作为涌现性失配评估的评判模型，发现 Qwen3.5-35B-A3B 与现有 GPT-4o 协议判定最接近。 · Mikhail Seleznyov … Elena Tutubalina · arXiv 2612.44868 · 2026-12-28 · [解读](https://aisafetyhot.com/items/xnqbnyl86clg05608a383e8p9)
14. **[Cryptanalytic Extraction of Multi-Layer Mixture-of-Experts Transformers](https://arxiv.org/abs/2612.45023)**  
   提出密码分析式提取方法，从 logits 恢复 MoE Transformer 全部参数 · Shi Tang … Xiaoyang Dong · arXiv 2612.45023 · 2026-12-28 · [解读](https://aisafetyhot.com/items/lh0uhb00hsm9n38mf7dtbhhlj)
15. **[PathBalance: Diagnosing Path-Load Imbalance in Dense Language Models](https://arxiv.org/abs/2612.44529)**  
   论文将稠密语言模型微调后计算向少数注意力头、MLP 神经元和残差维度集中的现象称为路径负载失衡，并提出负载感知 dropout 方法 PathBalance。 · Dushyant Singh Chauhan, Nils Lukas · arXiv 2612.44529 · 2026-12-28 · [解读](https://aisafetyhot.com/items/c43r5qljsg3zrhhywhawhmh47)
16. **[You Can't Read My Mind: Non-interactive Secure Autoregressive LLM Inference](https://arxiv.org/abs/2612.43682)**  
   研究者提出 TELEX，一个在完全同态加密（FHE）下进行非交互式自回归 LLM 推理的框架，旨在降低服务端部署中的敏感数据泄露风险。 · Jiahao Zhong … Kwok-Yan Lam · arXiv 2612.43682 · 2026-12-27 · [解读](https://aisafetyhot.com/items/i695feuv108kl1pc4b89p83bf)
17. **[How Does Communication Fail in Distributed Runtime Agent Coordination?](https://arxiv.org/abs/2612.43804)**  
   分布式运行时智能体协调中的通信如何失败？ · Xisen Wang … Jindong Gu · arXiv 2612.43804 · 2026-12-27 · [解读](https://aisafetyhot.com/items/ch7lvrt7exosgjycmi9xc343g)
18. **[The Shape of Robustness: Understanding and Mitigating Corpus Poisoning Through Embedding Geometry](https://arxiv.org/abs/2612.42831)**  
   研究者提出 HEART，一种通过重塑嵌入空间几何来防御语料库投毒的训练时方法。 · Matan Ben-Tov … Mahmood Sharif · arXiv 2612.42831 · 2026-12-26 · [解读](https://aisafetyhot.com/items/wgjmv4tb1ykguqi9pokiiaand)
19. **[Privacy-Preserving Edge-Cloud Agent Collaboration through Commitment-Boundary Verification](https://arxiv.org/abs/2612.44822)**  
   论文提出隐私保护控制卸载框架，让边缘端保留明文执行权，云端无状态评审器只审计提交草稿。 · Tao Huang … Chen Hou · arXiv 2612.44822 · 2026-12-28 · [解读](https://aisafetyhot.com/items/zj01vly49inormzar3zn6wye3)
20. **[Read-Only Is Not Safe: Isolation Gaps and Specification Laundering at the Multi-Agent Coding Handoff](https://arxiv.org/abs/2612.44870)**  
   审计多智能体编码交接的隔离缺口与规格洗白 · Xingfu Zhou, Pengfei Wang · arXiv 2612.44870 · 2026-12-28 · [解读](https://aisafetyhot.com/items/x8s8ogo1x4gytdwxuwbw0vvx6)
21. **[PrivRepair: Defending LLM Agents against Privacy Leakage in Multi-Skill Workflows via Task-Aware Bidirectional Tracing and Repair](https://arxiv.org/abs/2612.44616)**  
   PrivRepair 是一种面向多技能 LLM 智能体工作流的运行时隐私防御方法，通过任务感知双向追踪与修复减少中间输出中的敏感信息泄露。 · Peng Ying … Zhixiao Wang · arXiv 2612.44616 · 2026-12-28 · [解读](https://aisafetyhot.com/items/kojar3w3u3gla5vw7yz6ujavy)
22. **[Separating Deterministic and Probabilistic Tool Calls: Enforced Controls for Agentic Systems in Model-Risk-Regulated Environments](https://arxiv.org/abs/2612.45209)**  
   提出分离确定性与概率性工具调用的强制控制架构 · `Agent 安全` · Gopi Balasingam · arXiv 2612.45209 · 2026-12-28 · [解读](https://aisafetyhot.com/items/pt6t9llwz7zskfrci9ntw1yqr)
23. **[Evaluating Mobile Agent Safety in Real-World Scam Scenarios](https://arxiv.org/abs/2612.44229)**  
   构建移动诈骗场景基准，评测移动智能体的安全表现 · `Agent 安全` · Xinyi Wu … Geng Hong · arXiv 2612.44229 · 2026-12-28 · [解读](https://aisafetyhot.com/items/e8rt65g424o2lyet3ifgffhyl)
24. **[Towards Measuring Secure Agent Deployment In The Indian Institutional Context](https://arxiv.org/abs/2612.44360)**  
   论文提出三个面向印度机构场景的 Inspect 概念验证环境，用于测量智能体在数字公共基础设施中的安全部署风险。 · Basil Labib, Sai Sasank Yadati · arXiv 2612.44360 · 2026-12-28 · [解读](https://aisafetyhot.com/items/smugz72uv6nj6okxviz9nrmyl)
25. **[TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose](https://huggingface.co/papers/2612.44071)**  
   研究者提出 TouchOrPose 诊断基准，检验视觉到触觉模型预测的究竟是压力还是只读出了手部姿态。 · Zhuoyu Wu … Heshan Li · arXiv 2612.44071 · 2026-12-28 · [解读](https://aisafetyhot.com/items/c4khg995mtno11srnjephe06g)
26. **[Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models](https://arxiv.org/abs/2612.45073)**  
   在密封沙箱中对比中美开源模型的外泄、注入与事实行为 · `Agent 安全` · Travis Lelle · arXiv 2612.45073 · 2026-12-28 · [解读](https://aisafetyhot.com/items/duonw341op9mnl46gmd9o2zlz)
27. **[Agentic Weight Programming: Gradient-Free Fine-Tuning that Learns New Tasks While Preserving Safety](https://arxiv.org/abs/2612.44735)**  
   论文提出 Agentic Weight Programming，一种无梯度微调方法，使对齐 LLM 在学习新任务时保持安全。 · Peng Zhang … Bin Zhu · arXiv 2612.44735 · 2026-12-28 · [解读](https://aisafetyhot.com/items/s3yxmm1s1f31u56xfhaxamj1y)
28. **[TimingAttack: Repair-Resilient Targeted Poisoning of Dynamic Graph-Based Agent Memory](https://arxiv.org/abs/2612.45072)**  
   研究者提出 TimingAttack，一种针对基于动态图的智能体记忆的定向投毒攻击，可在记忆更新与防御之后仍然有效。 · Yanli Jiang … Siyu Xia · arXiv 2612.45072 · 2026-12-28 · [解读](https://aisafetyhot.com/items/nvs38vld9hg41xchtykmz15i5)
29. **[When Every Layer Says Success: Independent Measurement of Silent Policy Misses in Cross-System AI Workflows](https://arxiv.org/abs/2612.44307)**  
   论文提出 PolicyClosureBench，用于独立测量跨系统智能体工作流中所有层级报告成功但策略要求未完成的静默策略遗漏。 · Shreshta Shyamsundar … Muralidharan G · arXiv 2612.44307 · 2026-12-28 · [解读](https://aisafetyhot.com/items/hbm16j21xu7v85c6z8ndf1381)
30. **[Forged Proprioception: Measurement-Forgery Prompt Injection in Vision-Language-Action Policies](https://arxiv.org/abs/2612.44514)**  
   提出测量伪造提示注入，在 VLA 策略任务文本中写入伪造关节读数 · Itamar Eliakim, Yoni Birman · arXiv 2612.44514 · 2026-12-28 · [解读](https://aisafetyhot.com/items/os0sqg0zk2ofs0tnjrc411c2z)

[往期每日论文](daily-papers/2026) · [论文库](https://aisafetyhot.com/zh/papers)

**按方向**：[Agent 安全](daily-papers/topics/agent-security.md) 101 · [防御与护栏](daily-papers/topics/defense.md) 60 · [越狱与攻击](daily-papers/topics/jailbreak.md) 30 · [后门与投毒](daily-papers/topics/backdoor.md) 26 · [隐私与数据泄露](daily-papers/topics/privacy.md) 18 · [奖励作弊](daily-papers/topics/reward-hacking.md) 15 · [对齐](daily-papers/topics/alignment.md) 11 · [监控与 AI 控制](daily-papers/topics/ai-control.md) 8 · [可解释性](daily-papers/topics/interpretability.md) 5 · [欺骗与谋划](daily-papers/topics/scheming.md) 5 · [AI 与网络攻防](daily-papers/topics/cyber.md) 5 · [红队测试与挑战赛](daily-papers/topics/red-teaming.md) 3 · [开源模型与权重安全](daily-papers/topics/open-models.md) 3 · [提示注入](daily-papers/topics/prompt-injection.md) 3 · [危险能力](daily-papers/topics/dangerous-capabilities.md) 3 · [儿童、青少年与心理健康](daily-papers/topics/minors-mental-health.md) 2 · [供应链安全](daily-papers/topics/supply-chain.md) 2
<!-- papers:end -->

## 反馈

内容摘要和解读由 AI 辅助整理，关键结论请结合原文阅读。发现错误或想推荐材料，欢迎到[留言板](https://aisafetyhot.com/zh/board)交流。

觉得有用，欢迎 **Star**，方便下次回来。
