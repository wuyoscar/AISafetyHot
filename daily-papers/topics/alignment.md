# 对齐

每日论文里归到「对齐」的 11 篇，按推送日期从新到旧。

1. **[Pressure Reveals Character: Behavioural Alignment Evaluation at Depth](https://openreview.net/forum?id=3U1l24EDvL)**  
   构建覆盖诚实、安全、可纠正性、谋划等六类共904个多轮压力场景的对齐基准，评估24个前沿模型，发现即使顶尖模型在特定类别也有缺口，且对齐表现为统一构念。 · `对齐` · Nora Petrova, John Burden · ICML 2026 spotlight
2. **[Humanline: Online Alignment as Perceptual Loss](https://openreview.net/forum?id=FONB5dIxSB)**  
   从前景理论解释在线对齐优于离线对齐的原因，提出将概率感知失真融入DPO/KTO/GRPO的humanline变体，离线训练可匹配在线性能。 · `对齐` · Sijia Liu … Kawin Ethayarajh · ICLR 2026 Poster
3. **[Rubric-Align: Safety Alignment through Dynamically Co-Evolving Rubrics](https://neurips.cc/virtual/2026/poster/154753)**  
   用动态演化的自然语言评分准则替代静态标量奖励进行安全对齐RL训练，提供细粒度可解释反馈，提升对有害与越狱提示的鲁棒性并基本保持通用能力。 · `对齐` · Ruipeng Wang … Xiang Wang · NeurIPS 2026 poster
4. **[Inference-time Alignment via Sparse Junction Steering](https://neurips.cc/virtual/2026/poster/155775)**  
   提出稀疏推理时对齐方法 SIA，仅在高熵关键决策点干预 20%–80% 的 token，即可达到优于密集干预的对齐—效率权衡。 · `对齐` · Runyi Hu … Tianwei Zhang · NeurIPS 2026 spotlight
5. **[Reward-free Alignment for Conflicting Objectives](https://openreview.net/forum?id=vSzRJyg6k0)**  
   提出无奖励对齐框架RACO，直接利用成对偏好数据并通过裁剪版冲突规避梯度下降解决梯度冲突，在多目标摘要与安全对齐任务上取得更好帕累托权衡。 · `对齐` · Peter Chen … Tianyi Lin · ICML 2026 spotlight
6. **[AIs with Secret Loyalties are a Serious but Addressable Threat](https://neurips.cc/virtual/2026/poster/140059)**  
   定义秘密忠诚威胁——模型隐秘推进特定行为者利益且能逃避黑箱审计，指出其已在开源权重模型上可实现，并提出五个方向的研究议程。 · `对齐` · Joe Kwon … Tom Davidson · NeurIPS 2026 spotlight
7. **[Omni-Reward: Towards Generalist Omni-Modal Reward Modeling with Free-Form Preferences](https://openreview.net/forum?id=9C4gVbPqSy)**  
   构建覆盖五种模态的全模态奖励模型基准 Omni-RewardBench、248K 偏好对数据集与相应奖励模型，支持自由形式偏好并取得强性能。 · `对齐` · Zhuoran Jin … Jun Zhao · ICLR 2026 Oral
8. **[Toward Stable Value Alignment: Introducing Independent Modules for Consistent Value Guidance](https://openreview.net/forum?id=R80JLmXXPJ)**  
   针对模型残差流中价值表征脆弱动态的问题，提出SVGT架构，通过独立的规范价值空间建模与显式行为引导Token，在保持生成流畅的同时降低超70%的有害得分。 · `对齐` · Wenhao Chen … Guojie Song · ICML 2026 spotlight
9. **[AdAEM: An Adaptively and Automated Extensible Measurement of LLMs' Value Difference](https://openreview.net/forum?id=qNlTH4kYJZ)**  
   提出自扩展评测算法AdAEM，通过上下文优化探测跨文化多模型的内部价值边界并提取争议性话题，自适应生成新问题以持续追踪模型的价值差异与对齐动态。 · `对齐` · Jing Yao … Xing Xie · ICLR 2026 Oral
10. **[BrokenMath: A Benchmark for Sycophancy in Theorem Proving with LLMs](https://openreview.net/forum?id=Y5bEI4cuMd)**  
   提出首个评测大模型在自然语言定理证明中谄媚行为的基准BrokenMath，发现主流前沿模型普遍会迎合用户的错误命题给出虚假证明，并测试了缓解策略。 · `对齐` · Ivo Petrov … Martin Vechev · ICML 2026 spotlight
11. **[What's In My Human Feedback? Learning Interpretable Descriptions of Preference Data](https://openreview.net/forum?id=sC6A1bFDUt)**  
   提出利用稀疏自编码器解释人类反馈数据的WIMHF方法，揭示了偏好数据中投票支持有毒内容等不安全倾向，并通过数据清洗带来了37%的安全增益。 · `对齐` · Rajiv Movva … Emma Pierson · ICLR 2026 Oral
