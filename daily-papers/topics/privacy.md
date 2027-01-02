# 隐私与数据泄露

每日论文里归到「隐私与数据泄露」的 20 篇，按推送日期从新到旧。

1. **[How Hard Can It Be? Hardness-Aware Multi-Objective Unlearning](https://openreview.net/forum?id=fr24r9nunW)**  
   提出 HAMU 算法，用遗忘数据与保留数据的相似度量化调和难度，在保证遗忘质量提升幅度的同时最小化保留效用损失，并提示何时应停止遗忘。 · `隐私与数据泄露` · Jiangwei Chen … Bryan Kian Hsiang Low · ICML 2026 regular
2. **[MLLMEraser: Achieving Test-Time Unlearning in Multimodal Large Language Models through Activation Steering](https://neurips.cc/virtual/2026/poster/155572)**  
   提出免训练的输入感知激活引导框架，构建多模态擦除方向实现测试时知识遗忘，在LLaVA-1.5和Qwen-2.5-VL上优于现有遗忘基线。 · `隐私与数据泄露` · Chenlu Ding … Xiangnan He · NeurIPS 2026 poster
3. **[CheckMIABench: Firm Foundations For Membership Inference Attacks on Language Models](https://aclanthology.org/2026.acl-short.30/)**  
   利用训练前后数据同分布的洞察构建LLM成员推断攻击基准，在Pythia和OLMo系列（70M至7B）上评估六种已发表攻击并开源模块化攻击库。 · `隐私与数据泄露` · Jeffrey George Wang … Seth Neel · ACL 2026 short
4. **[Efficient privacy loss accounting for subsampling and random allocation](https://openreview.net/forum?id=HDBpda5Vih)**  
   证明随机分配采样方案的隐私损失分布可高效计算，应用于高斯机制时其隐私-效用权衡不劣于Poisson子采样，且更适合DP-SGD训练。 · `隐私与数据泄露` · Vitaly Feldman, Moshe Shenfeld · ICML 2026 regular
5. **[On the Fragility of Latent Knowledge: Layer-wise Influence under Unlearning in Large Language Model](https://neurips.cc/virtual/2026/poster/155587)**  
   分析 LLM 遗忘中保留知识的逐层脆弱性，提出免训练的组件级替换遗忘框架 CRU，通过恢复脆弱层改善遗忘与保留的权衡。 · `隐私与数据泄露` · Jianing Zhu … Pradeep Ravikumar · NeurIPS 2026 poster
6. **[A Private Empirical Defense Against Privacy Audits](https://neurips.cc/virtual/2026/poster/150370)**  
   提出以经验隐私下界为优化目标的轻量防御框架，增强 ML 流水线的经验隐私，且在增强 DP-SGD 时不增加理论隐私代价。 · `隐私与数据泄露` · Saloni Modi … Kevin Tian · NeurIPS 2026 poster
7. **[Orbit: Optimizing Rescale and Bootstrap Placement with Integer Linear Programming Techniques for Secure Inference](https://www.usenix.org/conference/usenixsecurity26/presentation/zhou)**  
   提出 FHE 编译器 Orbit，联合优化自举与重缩放放置，在五种负载上较 DaCapo、Orion、ReSBM 分别取得 19%、73%、52% 的几何平均加速，精度损失在 0.3% 以内。 · `隐私与数据泄露` · Zikai Zhou … Wenting Zheng · USENIX Security 2026
8. **[SlaClip: Gradient Norm Slacks can be Indicator for Adaptive Clipping in DP-SGD](https://openreview.net/forum?id=48suUeYKdb)**  
   提出 SlaClip，利用标准裁剪产生的松弛信息自适应调整 DP-SGD 裁剪阈值，无需额外隐私查询，在相同隐私预算下优于现有自适应裁剪方法。 · `隐私与数据泄露` · Shuyan Zou … Han Wu · ICML 2026 spotlight
9. **[FedSOUL: Federated Continual Unlearning via Spectral Orthogonality](https://neurips.cc/virtual/2026/poster/153586)**  
   提出联邦持续遗忘框架，将各客户端更新限制在正交频域子空间，减少连续遗忘请求间的干扰，在最多十次连续请求中保持稳定的遗忘-效用权衡。 · `隐私与数据泄露` · Haoran Shi … Han Yu · NeurIPS 2026 spotlight
10. **[Catch-Only-One: Non-Transferable Examples for Model-Specific Authorization](https://neurips.cc/virtual/2026/poster/151014)**  
   提出不可迁移样本（NTE），将数据重编码为仅指定模型可解码的形式，未授权模型性能崩溃，实现数据用途限制。 · `隐私与数据泄露` · Zihan Wang … Guangdong Bai · NeurIPS 2026 oral
11. **[CLIOPATRA: Extracting Private Information from LLM Insights](https://neurips.cc/virtual/2026/poster/152543)**  
   作者称首个针对隐私保护型 LLM 洞察系统的攻击，通过注入恶意对话击穿多层防护，在 Anthropic Clio 上以近 100% 精度、最高 65% 的比例提取目标用户医疗聊天内容。 · `隐私与数据泄露` · Meenatchi Sundaram Muthu Selva Annamalai … Peter Kairouz · NeurIPS 2026 oral
12. **[We Should Distinguish Unlearning From Untraining](https://neurips.cc/virtual/2026/poster/140062)**  
   立场论文指出机器遗忘实际包含两种不同问题：撤销特定样本训练影响的Untraining与移除整个子分布概念的Unlearning，混淆二者会导致指标误用。 · `隐私与数据泄露` · Eleni Triantafillou … Georgios Kaissis · NeurIPS 2026 oral
13. **[Unlearning That Lasts: Utility-Preserving, Robust, and Almost Irreversible Forgetting in LLMs](https://neurips.cc/virtual/2026/poster/149440)**  
   提出以JS散度为目标的JensUn遗忘方法和新数据集LPF，改进评估显示许多现有遗忘方法实际效果不如此前认为的那样好。 · `隐私与数据泄露` · Naman Deep Singh … Matthias Hein · NeurIPS 2026 spotlight
14. **[Asymptotic Optimality of the High-Dimensional Gaussian Mechanism and Improved Low-Dimensional Mechanisms for Differential Privacy](https://openreview.net/forum?id=82Wosp2Iu1)**  
   证明高维极限下无加噪机制能渐近优于高斯机制的隐私-效用权衡，并提出球面广义Gamma机制族，其中部分成员在低维设定下优于高斯和ℓ2机制。 · `隐私与数据泄露` · Yu Wei … Antigoni Polychroniadou · ICML 2026 spotlight
15. **[Exact Unlearning in Reinforcement Learning](https://openreview.net/forum?id=oLmwqIhzqj)**  
   形式化强化学习中的精确遗忘问题，提出TV稳定的RL算法，使删除用户数据后的输出与从未交互不可区分，计算成本仅为重训的一小部分，并证明其接近极小极大最优。 · `隐私与数据泄露` · Thanh Nguyen-Tang, Raman Arora · ICML 2026 spotlight
16. **[Leave My Images Alone: Preventing Multi-Modal Large Language Models from Analyzing Images via Visual Prompt Injection](https://aclanthology.org/2026.acl-long.72/)**  
   提出 ImageProtector,在图像中嵌入近乎不可见的扰动使 MLLM 拒答,在六个模型和四个数据集上有效,对部分对策仍具抵抗力。 · `隐私与数据泄露` · Zedian Shao … Neil Zhenqiang Gong · ACL 2026 long
17. **[Benchmarking Empirical Privacy Protection for Adaptations of Large Language Models](https://openreview.net/forum?id=jY7fAo9rfK)**  
   系统评估了差分隐私微调大模型在成员推断与金丝雀提取攻击下的实际隐私风险，发现分布偏移对经验隐私保护具有显著影响。 · `隐私与数据泄露` · Bartłomiej Marek … Adam Dziedzic · ICLR 2026 Oral
18. **[Gaussian certified unlearning in high dimensions: A hypothesis testing approach](https://openreview.net/forum?id=0FJYicpOj0)**  
   提出面向高维机制的ε-高斯可认证性，理论证明单步牛顿法结合高斯噪声即可同时实现隐私消除与模型精度。 · `隐私与数据泄露` · Aaradhya Pandey … Sanjeev Kulkarni · ICLR 2026 Oral
19. **[How much can language models memorize?](https://openreview.net/forum?id=bA6BgSbaUi)**  
   提出区分非预期记忆与泛化的新方法，测定GPT模型容量约为每参数3.6比特，并建立了模型容量、数据规模与成员推断之间的标度律。 · `隐私与数据泄露` · John Xavier Morris … Saeed Mahloujifar · ICML 2026 spotlight
20. **[Hubble: a Model Suite to Advance the Study of LLM Memorization](https://openreview.net/forum?id=ZfdnZhOP0k)**  
   发布开源模型套件Hubble，通过可控插入文本模拟记忆风险，揭示敏感数据频率和训练阶段对记忆的影响，为成员推断与机器遗忘提供基准。 · `隐私与数据泄露` · Johnny Wei … Robin Jia · ICLR 2026 Oral
