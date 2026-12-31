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

## 今日 5 条 · 2026-12-31

- [作者演示：一个LoRA经刻意构造可在100个指定强度下呈现100种行为](https://aisafetyhot.com/items/hyrl1a9y2deteo8zjtbane2v2) ——LessWrong
- [北航等机构提出ADvLM攻击框架，微小图像扰动可诱导自动驾驶VLM做出危险驾驶决策](https://aisafetyhot.com/items/zeau1up8eu9pkv87gamml4b94) ——公众号 为机器立心
- [EMNLP 2026｜北大：速度更快的扩散大模型，藏着独有的安全漏洞](https://aisafetyhot.com/items/xlz0r4lwizv60ymeg9waiiezv) ——公众号 为机器立心
- [CAIS 等提出 WMDP 高危知识基准与 CUT 反遗忘方法](https://aisafetyhot.com/items/z2ghxb8axz6extc8ogy1rjk9f) ——公众号 为机器立心
- [Scale AI 研究：LLM 提升新手虚拟两用生物学任务表现，多数受试者未遇安全阻碍](https://aisafetyhot.com/items/layxb4xyz20wb96uw2gjhdpov) ——公众号 为机器立心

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
### 2027-01-01 · 30 篇

1. **[What Goes Unsaid Before RL Remains Unsaid After RL: Verbalization Priors Drive Chain-of-Thought Omissions](https://arxiv.org/abs/2612.48528)**  
   研究结果型 RL 训练出的不当行为在思维链中被省略的现象 · Yoav Gur-Arieh … Mor Geva · arXiv 2612.48528 · 2026-12-30 · [解读](https://aisafetyhot.com/items/vxuh97mjvxizi45gi0sqskukr)
2. **[How Robust are Diffusion Classifiers to Data Poisoning Attacks?](https://arxiv.org/abs/2612.48958)**  
   提出 DiffPoison 特征碰撞攻击，系统评测扩散分类器的数据投毒鲁棒性 · Mohammad Hosseinpour, Mohammad Mahmoody · arXiv 2612.48958 · 2026-12-30 · [解读](https://aisafetyhot.com/items/tqs5i2ko2x8o677w3wy6ktaf5)
3. **[Adversarially Robust Failure Monitoring for Vision--Language--Action Policies](https://arxiv.org/abs/2612.48217)**  
   提出两种 VLA 失败监控层，在对抗 patch 下控制误报 · Amirmohammad Farzaneh, Osvaldo Simeone · arXiv 2612.48217 · 2026-12-30 · [解读](https://aisafetyhot.com/items/xijxz9siaopj9quiuyaa5ljrt)
4. **[Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models](https://arxiv.org/abs/2612.49111)**  
   提出 LoopNPO，在多个循环上平均 NPO 损失实现循环语言模型遗忘 · Tongyao Zhu … Min-Yen Kan · arXiv 2612.49111 · 2026-12-30 · [解读](https://aisafetyhot.com/items/ssi0uk1si5zg0r674irt6fjwu)
5. **[CoTs as Probabilistic Programs: A Programmatic View of Thinking Step-by-Step in Language Models](https://arxiv.org/abs/2612.48746)**  
   提出概率编程语言 Copper，把思维链轨迹建模为概率程序并做精确推断 · Kyle Richardson … Dan Roth · arXiv 2612.48746 · 2026-12-30 · [解读](https://aisafetyhot.com/items/oepww3hoht1c0n17w0ww027tu)
6. **[Red-Teaming Reasoning Monitors by Compressing Hidden Scratchpads](https://arxiv.org/abs/2612.47859)**  
   提出草稿压缩强化学习诱导方法，红队测试推理监控器 · Matan Shtepel, Andrew Ilyas · arXiv 2612.47859 · 2026-12-30 · [解读](https://aisafetyhot.com/items/yy8a48yiic8u190b7d1jl6b8q)
7. **[Responsible Evaluation of AI for Mental Health](https://aclanthology.org/2026.acl-long.347/)**  
   分析 135 篇相关论文，指出 AI 心理健康评估缺乏临床效度与安全性考量，提出按评估、干预、信息综合分类的评估框架。 · `儿童、青少年与心理健康` · Hiba Arnaout … Iryna Gurevych · ACL 2026 long
8. **[Task-Bound, Claim-Rich Authentication for Agent-to-Agent Communication](https://arxiv.org/abs/2612.48473)**  
   提出任务绑定的 Agent 间认证扩展，用可验证呈现防冒充 · `Agent 安全` · Debora Comparin … Antoine Larmanjat · arXiv 2612.48473 · 2026-12-30 · [解读](https://aisafetyhot.com/items/xcjf3txw3qppoblz24e60cl3l)
9. **[AIGENT: AI Governance Enforcement via Non-Invasive Classification of Machine Learning Workloads](https://arxiv.org/abs/2612.48724)**  
   提出用宿主级遥测非侵入分类 ML 工作负载的治理框架 · Ziji Chen … Noa Zilberman · arXiv 2612.48724 · 2026-12-30 · [解读](https://aisafetyhot.com/items/zdpp2com420isefvp3kxmy0wt)
10. **[Omni Agents' Last Exam](https://huggingface.co/papers/2612.48994)**  
   Omni Agents' Last Exam · Jiahao Wang … Jiaheng Liu · arXiv 2612.48994 · 2026-12-30 · [解读](https://aisafetyhot.com/items/u4uri9r7q5tugesqm57dwca59)
11. **[ChoiceBreak: Jailbreaking Decision Models into Writing Harmful Content](https://arxiv.org/abs/2612.47668)**  
   提出 ChoiceBreak，用连续选择题让决策模型逐词写出有害内容 · `越狱与攻击` · Woohyuk Choi … Byoungyoung Lee · arXiv 2612.47668 · 2026-12-30 · [解读](https://aisafetyhot.com/items/pkm7r5e0saxse35c7u20wfuvp)
12. **[VEIL: Visual-State Early-Anchor Stabilization for Identity Leakage Suppression](https://arxiv.org/abs/2612.47676)**  
   提出用户侧图像扰动防御 VEIL，抑制个性化模型恢复身份 · Renyang Liu … See-Kiong Ng · arXiv 2612.47676 · 2026-12-30 · [解读](https://aisafetyhot.com/items/y44e8h61vrkvc3x2g2siu12r7)
13. **[Multi-Hop Memory Propagation Attacks in Multi-Agent Systems](https://arxiv.org/abs/2612.47304)**  
   提出 MEMPROP，用单条优化提示词让恶意载荷经多智能体记忆传播到目标智能体 · Ocean Monjur … Anshuman Chhabra · arXiv 2612.47304 · 2026-12-29 · [解读](https://aisafetyhot.com/items/kkabloqjutiq2ab1w1pv2s866)
14. **[A security officer agent, unlike forewarning, curbs information leaks without stifling collaboration in agent teams](https://arxiv.org/abs/2612.48831)**  
   提出安全官智能体，在多智能体协作中遏制机密信息泄露 · `Agent 安全` · Jonas R. Kunst, Meeyoung Cha · arXiv 2612.48831 · 2026-12-29 · [解读](https://aisafetyhot.com/items/q0oyg57czdb80mxhcoygf3q7n)
15. **[CAM-Shield: a Selective Weight Protection Scheme for Large Language Models Against Stealthy Bit-Flip Attacks Using a Content Addressable Memory (CAM)](https://arxiv.org/abs/2612.47206)**  
   提出 CAM-Shield，用 CAM 在读取时恢复关键权重以抵御位翻转攻击 · Zhen Gao … Pedro Reviriego · arXiv 2612.47206 · 2026-12-29 · [解读](https://aisafetyhot.com/items/x1xpxm67rmibbrdaxt15nh2ya)
16. **[Political Cycles in AI Safety Research](https://arxiv.org/abs/2612.46833)**  
   用双重差分估计美国政策转向对大学 AI 安全研究占比的影响 · Philine Widmer … Dominic Rohner · arXiv 2612.46833 · 2026-12-29 · [解读](https://aisafetyhot.com/items/olc75e1xfjvjwkcr59wzokw4j)
17. **[DefCode: Defensive Decoy Code Injections Against Autonomous Binary Exploitation Systems](https://arxiv.org/abs/2612.47482)**  
   提出编译前注入诱饵代码的防御，拖慢自主漏洞利用系统 · Evangelos Froudakis … Angelos D. Keromytis · arXiv 2612.47482 · 2026-12-29 · [解读](https://aisafetyhot.com/items/k1joly7at3m58civq7b82bela)
18. **[What You See Is What You Fix: Measuring the Blind Spots of Concept Drift Adaptation](https://arxiv.org/abs/2612.47456)**  
   测量漂移适应技术的漏检盲点并提出失败可发现性指标 · Eunjin Roh … Sanghyun Hong · arXiv 2612.47456 · 2026-12-29 · [解读](https://aisafetyhot.com/items/ixi7ylpbsq54b91l629u0qdki)
19. **[MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory](https://arxiv.org/abs/2612.46914)**  
   构建多租户智能体记忆基准，测量跨边界片段组合成虚假事件 · Aditya Jain … Liang Chen · arXiv 2612.46914 · 2026-12-29 · [解读](https://aisafetyhot.com/items/zxd9njyj15xtfsxy2nbrdqyix)
20. **[EvilBench:Benchmarking Autonomous Red-Team Agents on Real-World Business Consequences](https://arxiv.org/abs/2612.45258)**  
   发布 EvilBench 基准，评测自主红队智能体能否达成真实业务危害 · Xinping Lei … Wenhao Huang · arXiv 2612.45258 · 2026-12-28 · [解读](https://aisafetyhot.com/items/l02td1l7s0kc1vlfm2gqxkyi2)
21. **[AutoArsenal: Automating the Repair and Verification of In-the-Wild RCE Exploits](https://arxiv.org/abs/2612.44828)**  
   提出多智能体系统自动修复并验证野外 RCE 脚本 · Qi Liu … Min Yang · arXiv 2612.44828 · 2026-12-28 · [解读](https://aisafetyhot.com/items/f1cgr0j6gqfrn8sgpd5pwr4ul)
22. **[Agentic AI in System-on-Chip Design and Verification: A Survey](https://arxiv.org/abs/2612.44367)**  
   综述 SoC 设计智能体的自主性、组织与 oracle 三轴及安全面 · Muhammed Kawser Ahmed … Christophe Bobda · arXiv 2612.44367 · 2026-12-28 · [解读](https://aisafetyhot.com/items/akrhib7ri4je1pgrkvl9rsxss)
23. **[CryptoArena: Benchmarking Autonomous Cryptographic Engineering and Analysis for LLM Coding Agents](https://arxiv.org/abs/2612.47960)**  
   构建密码学工程基准，用四层自动验证评测编码智能体 · Mingzhao Zhu … Chaochao Chen · arXiv 2612.47960 · 2026-12-30 · [解读](https://aisafetyhot.com/items/gokcgo5w1ntkqwxn40sbgz90r)
24. **[The Broken-Window Effect: Post-Failure Safety Degradation in Language Models](https://arxiv.org/abs/2612.48235)**  
   提出 PFSD 评测框架，测量模型一次失守后对后续攻击的易感性 · Xiaolin Li … Rajesh Golani · arXiv 2612.48235 · 2026-12-30 · [解读](https://aisafetyhot.com/items/a6lmwue9r8tv5xx0b0fysp01a)
25. **[Shield-in-the-Loop Training of LLM Agents: Learning the Rules or Leaning on the Shield?](https://arxiv.org/abs/2612.48328)**  
   用 GRPO 在 LTL shield 下训练工具型智能体并测撤掉 shield 后的差距 · `Agent 安全` · Igor Buzhinsky · arXiv 2612.48328 · 2026-12-30 · [解读](https://aisafetyhot.com/items/vpf8gfaovizvn15olj09merul)
26. **[RADAR: Bounded-Leakage Robust Aggregation for Federated Learning via Post-Submission Projection Sampling](https://arxiv.org/abs/2612.48257)**  
   提出角色分离的联邦学习鲁棒聚合框架 RADAR · Jiaping Gui … Yue Wu · arXiv 2612.48257 · 2026-12-30 · [解读](https://aisafetyhot.com/items/r6nhnbb6mr2tfi8ddby0j85cb)
27. **[Language or Register? Disentangling Failures of LLM Toxicity Moderation in Tamil](https://arxiv.org/abs/2612.48804)**  
   构建平行英泰对话集，解耦语言与语体对毒性审核的影响 · Mohana Ramnath … Avisha Das · arXiv 2612.48804 · 2026-12-30 · [解读](https://aisafetyhot.com/items/u5yhbf3y5d3uv78gw1mvggti5)
28. **[SAGA: Self-Improving Agents with Guarantees under Adversarial Validation](https://arxiv.org/abs/2612.47508)**  
   提出对抗验证下的自我改进智能体安全循环 · `Agent 安全` · Jihun Hamm … Yunbei Zhang · arXiv 2612.47508 · 2026-12-30 · [解读](https://aisafetyhot.com/items/kzd3hqqct68omfov2jhdhsfrn)
29. **[Passive, Active, and Hybrid Mechanisms against Adversarial Clients in Information-Theoretically Private Federated Submodel Learning](https://arxiv.org/abs/2612.48150)**  
   提出被动、主动与混合机制防御联邦子模型学习中的对抗客户端 · Minchul Kim · arXiv 2612.48150 · 2026-12-30 · [解读](https://aisafetyhot.com/items/ncd2v6y7k7u2vhn7w06406b3t)
30. **[What Must an Agent Know Before Switching Tools? Certified Recovery after Partial Batch Execution](https://arxiv.org/abs/2612.47799)**  
   提出 Atos-K0，为跨工具部分批次恢复合成可验证策略 · `Agent 安全` · Jiapeng Li · arXiv 2612.47799 · 2026-12-30 · [解读](https://aisafetyhot.com/items/s06v5yeou7jxvltpp67uixme1)

[往期每日论文](daily-papers/2027) · [论文库](https://aisafetyhot.com/zh/papers)

**按方向**：[Agent 安全](daily-papers/topics/agent-security.md) 110 · [防御与护栏](daily-papers/topics/defense.md) 61 · [越狱与攻击](daily-papers/topics/jailbreak.md) 32 · [后门与投毒](daily-papers/topics/backdoor.md) 26 · [隐私与数据泄露](daily-papers/topics/privacy.md) 18 · [奖励作弊](daily-papers/topics/reward-hacking.md) 15 · [对齐](daily-papers/topics/alignment.md) 11 · [监控与 AI 控制](daily-papers/topics/ai-control.md) 8 · [可解释性](daily-papers/topics/interpretability.md) 5 · [欺骗与谋划](daily-papers/topics/scheming.md) 5 · [AI 与网络攻防](daily-papers/topics/cyber.md) 5 · [儿童、青少年与心理健康](daily-papers/topics/minors-mental-health.md) 3 · [红队测试与挑战赛](daily-papers/topics/red-teaming.md) 3 · [开源模型与权重安全](daily-papers/topics/open-models.md) 3 · [提示注入](daily-papers/topics/prompt-injection.md) 3 · [危险能力](daily-papers/topics/dangerous-capabilities.md) 3 · [供应链安全](daily-papers/topics/supply-chain.md) 2
<!-- papers:end -->

## 反馈

内容摘要和解读由 AI 辅助整理，关键结论请结合原文阅读。发现错误或想推荐材料，欢迎到[留言板](https://aisafetyhot.com/zh/board)交流。

觉得有用，欢迎 **Star**，方便下次回来。
