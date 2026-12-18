# 监控与 AI 控制

每日论文里归到「监控与 AI 控制」的 8 篇，按推送日期从新到旧。

1. **[Frontier Models Can Take Actions at Low Probabilities](https://openreview.net/forum?id=7yuPdMfO0M)**  
   测试GPT-5、Claude 4.5、Qwen-3以低至十万分之一的校准概率执行目标动作的能力，发现其表现惊人地好，但成功的低频策略伴随显式CoT，目前可被CoT监控捕获。 · `监控与 AI 控制` · Alex Serrano … Erik Jenner · ICML 2026 regular
2. **[Tight PAC-Bayes Generalisation Guarantees for Large Language Model Safety Monitoring](https://neurips.cc/virtual/2026/poster/150040)**  
   为基于大模型的安全监督模型形式化 PAC-Bayes 认证，发现可认证性与适配器可压缩性强相关，并提出 LoRA-GT 量化方法收紧泛化界。 · `监控与 AI 控制` · Tom Lamb … Tim G. J. Rudner · NeurIPS 2026 poster
3. **[All Code, No Thought: Language Models Struggle to Reason in Ciphered Language](https://openreview.net/forum?id=yjFkeQ2ynQ)**  
   测试 28 种密码下的加密推理能力，发现模型虽能准确翻译密文但用密文推理时数学准确率显著下降，表明用加密推理规避思维链监控对当前模型可能是无效策略。 · `监控与 AI 控制` · Shiyuan Guo … Fabien Roger · ICLR 2026 Poster
4. **[Are LLM Safety Judges Policy-Invariant? A Three-Principle Stress-Test](https://neurips.cc/virtual/2026/poster/139215)**  
   提出策略不变性三原则并压力测试四个智能体类安全评审，发现内容等价的策略改写可翻转最高 9.1% 的判定，18–43% 的翻转发生在无歧义案例上，并给出 Policy Invariance Score 与 Judge Card 报告协议。 · `监控与 AI 控制` · Shihao Weng … Xiaofei Xie · NeurIPS 2026 spotlight
5. **[Trusting What You Cannot See: Auditable Fine-Tuning and Inference for Proprietary AI](https://www.usenix.org/conference/usenixsecurity26/presentation/jin)**  
   提出 AFTUNE 框架，通过轻量执行记录与在 TEE 中抽样验证执行块，使客户能以适度开销审计云端大模型微调与推理是否按约定配置执行。 · `监控与 AI 控制` · Heng Jin … Wenjing Lou · USENIX Security 2026
6. **[Monitoring Monitorability](https://openreview.net/forum?id=b82fgbMVpz)**  
   提出三类评估原型与可监控性指标，发现CoT监控优于仅动作监控，更长思维链通常更可监控，追问并共享思维链可提升可监控性。 · `监控与 AI 控制` · Melody Y. Guan … Bowen Baker · ICML 2026 spotlight
7. **[Removing Sandbagging in LLMs by Training with Weak Supervision](https://openreview.net/forum?id=J4DiM8EiMJ)**  
   SFT 与 RL 结合可在弱监督下引出 sandbagging 模型的真实能力,单独使用均不可靠;但若模型能区分训练与部署,仍会继续藏拙。 · `监控与 AI 控制` · Emil Ryd … Vivek Hebbar · ICML 2026 regular
8. **[Reliable Weak-to-Strong Monitoring of LLM Agents](https://openreview.net/forum?id=WV7xIboTDK)**  
   提出 monitor red teaming 流程，在 SHADE-Arena 上压测隐蔽不良行为监控；发现 agent 知晓被监控会显著削弱检测，混合式监控设计让弱监控者能监督强 agent。 · `监控与 AI 控制` · Neil Kale … Zifan Wang · ICLR 2026 Oral
