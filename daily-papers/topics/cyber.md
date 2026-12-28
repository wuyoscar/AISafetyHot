# AI 与网络攻防

每日论文里归到「AI 与网络攻防」的 5 篇，按推送日期从新到旧。

1. **[Out of Distribution, Out of Luck: How Well Can LLMs Trained on Vulnerability Datasets Detect Top 25 CWE Weaknesses?](https://conf.researchr.org/details/icse-2026/icse-2026-research-track/302/Out-of-Distribution-Out-of-Luck-How-Well-Can-LLMs-Trained-on-Vulnerability-Datasets)**  
   构建人工整理的 BenchVul 测试集与高质量训练集 TitanVul，发现模型分布内准确率不能预测真实世界分布外表现，TitanVul 训练模型 OOD 准确率达0.881。 · `AI 与网络攻防` · Yikun Li … David Lo · ICSE 2026
2. **[SoK: The Pitfalls of Deep Reinforcement Learning for Cybersecurity](https://www.usenix.org/conference/usenixsecurity26/presentation/mcfadden)**  
   系统化分析66篇DRL4Sec论文，归纳出11个方法学陷阱（平均每篇超5个），并在自主网络防御、对抗性恶意软件生成和Web安全测试环境中验证其实际影响。 · `AI 与网络攻防` · Shae McFadden … Fabio Pierazzi · USENIX Security 2026
3. **[CtxFuzz: Context-Aware Directed Fuzzing via Runtime Fuzzer-Agent Cooperation](https://conf.researchr.org/details/ase-2026/ase-2026-research-track/35/CtxFuzz-Context-Aware-Directed-Fuzzing-via-Runtime-Fuzzer-Agent-Cooperation)**  
   提出CtxFuzz，让LLM智能体与覆盖率引导模糊测试器迭代交换触发缺陷的上下文，在AIxCC决赛62个漏洞中触发61个（其中29个现有定向模糊测试器无法触发），并发现2个零日漏洞。 · `AI 与网络攻防` · Jiho Kim … Taesoo Kim · ASE 2026
4. **[Is "Knowing It's Malicious'' Enough? Evaluating LLMs for Fine-Grained Malware Behavior Auditing](https://conf.researchr.org/details/issta-2026/issta-2026-research-papers/96/Is-Knowing-It-s-Malicious-Enough-Evaluating-LLMs-for-Fine-Grained-Malware-Behavio)**  
   提出 MalEval 框架评测 7 个主流 LLM 的恶意软件审计推理保真度，发现模型依赖表面线索、难以组合分散事实成攻击链且对上下文表述敏感。 · `AI 与网络攻防` · Xinran Zheng … Lorenzo Cavallaro · ISSTA 2026
5. **[Agentic Predicates Reasoning for Directed Fuzzing](https://conf.researchr.org/details/icse-2026/icse-2026-research-track/61/Agentic-Predicates-Reasoning-for-Directed-Fuzzing)**  
   提出用智能体合成语义谓词引导定向fuzzing的框架，使八个主流fuzzer发现真实漏洞平均提速50.4倍，含六个未修补bug。 · `AI 与网络攻防` · Jie Zhu … Kexin Pei · ICSE 2026
