---
title: "BIRD: Bronze Inscription Restoration and Dating"
title_zh: BIRD：青铜器铭文复原与断代
authors: "Wenjie Hua, Hoang H Nguyen, Gangyan Ge"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.emnlp-main.1073.pdf"
tags: ["query:oracle-bones"]
score: 8.0
evidence: 基于字形感知建模的古代中国青铜铭文复原与断代
tldr: 中国早期青铜铭文往往残缺不全且年代难以判定，既缺乏规范编码的数据资源，也缺少专门的计算方法。作者构建了基于标准释文与年代标签的BIRD数据集，并提出异体字感知的掩码语言建模框架，融合领域与任务自适应预训练以及连接字形与异体字的Glyph Net。实验表明字形网络提升了铭文复原效果，字形偏置采样在断代任务上带来增益。该工作为古代汉字的计算分析与释读提供了数据与方法基础，其字形建模思路可迁移至甲骨文释读研究。
source: EMNLP-2025-Main
selection_source: topic_research
id: anthology-2025.emnlp-main.1073
canonical_id: "work:8719fe8aa722a4ee2f2291e3"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1073/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 2507, \"height\": 1425}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1073/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 3868, \"height\": 2425}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1073/fig-003.webp\", \"caption\": \"\", \"page\": 9, \"index\": 3, \"width\": 1429, \"height\": 913}]"
motivation: 中国早期青铜铭文多残缺不全且年代难判，缺乏规范编码的数据资源与专门计算方法。
method: 构建基于标准释文与年代标签的BIRD数据集，并提出融合自适应预训练与Glyph Net字形网络的异体字感知掩码语言建模。
result: 实验表明字形网络提升了铭文复原效果，字形偏置采样在断代任务上带来增益。
conclusion: 为古代汉字的计算分析与释读提供数据与方法基础，可迁移至甲骨文研究。
---

## 摘要
早期中国的青铜器铭文多为残片，且难以断代。我们提出 BIRD（Bronze Inscription Restoration and Dating，青铜器铭文复原与断代），一个基于标准学术释文和年代标签构建的全编码数据集。我们进一步提出一种异体字感知的掩码语言建模框架，该框架将领域自适应与任务自适应预训练同 Glyph Net（GN）相结合，GN 用于关联字位与异体字。实验表明，GN 提升了复原效果，而字形偏置采样在断代方面带来增益。

## Abstract
Bronze inscriptions from early China are fragmentary and difficult to date. We introduce BIRD (Bronze Inscription Restoration and Dating), a fully encoded dataset grounded in standard scholarly transcriptions and chronological labels. We further propose an allograph-aware masked language modeling framework that integrates domain- and task-adaptive pretraining with a Glyph Net (GN), which links graphemes and allographs. Experiments show that GN improves restoration, while glyph-biased sampling yields gains in dating.

---

## 论文详细总结（自动生成）

# 论文总结：BIRD——青铜器铭文复原与断代

## 1. 核心问题与整体含义
- **研究背景**：中国青铜时代铭文是早期中国重要文本来源，但作为出土材料，常存在残缺、缺字、未释读字和年代归属不确定等问题。传统复原与断代依赖古文字专家比对字形、辞例和上下文，成本高、难以规模化。
- **核心问题**：现有 AI 应用于青铜铭文多集中在计算机视觉任务，如单字识别、图像去噪；面向铭文文本的 NLP 研究仍很缺乏。作者指出两大挑战：
  - **低资源**：已发表铭文近 2 万件，但多数极短，超过一半仅 3 字及以下，有效训练数据稀疏。
  - **异体字普遍**：西周语料中 2,134 个字位包含 572 个异体字组，占 48.15%；现有编码把异体形式当作不同 token，妨碍语义等价字形的统一学习。
- **整体含义**：论文构建首个面向 NLP 的全编码青铜铭文数据集 BIRD，并提出异体字感知的掩码语言建模框架，为铭文复原与断代提供标准化数据资源和计算基线。作者明确其定位是辅助古文字研究，而非替代专家释读。

## 2. 方法论
- **总体思想**：以 Transformer 掩码语言模型为骨干，结合领域自适应预训练、任务自适应预训练和 Glyph Net 字形网络，使模型在低资源、异体字普遍的古文字场景中同时支持复原和断代。
- **数据资源 BIRD**：
  - BIRD 含约 **41k tokens**，附带 **1,078 组字位—异体字对**，并标注王朝和更细时期。
  - 数据构建包括四步：**编码、过滤、去重、校正**。
  - 字符分为三类：可识别字、残损不可读字（记为“□”）、可辨但未释读字（记为 `[UNK-xxxxx-x]`）。
  - 过滤掉极短铭文，例如 AS DABII 中 17,547 条里有 6,078 条为 1 字及以下；对重复铭文去重；依据最新古文字研究更新释文和年代。
- **DAPT 与 TAPT**：
  - **DAPT**：在先秦传世与出土文献上做领域自适应预训练，语料覆盖 40 部作品、11 类，共 **2.09M tokens**；训练时冻结底部六层 Transformer，训练 10 个 epoch。
  - **TAPT**：在 BIRD 铭文数据上继续自适应预训练，解冻全部层。
- **Glyph Net（GN）**：
  - 将字位与异体字配对并聚类；通过传递闭包得到字形家族，新字形对齐到家族中心。
  - **GN 感知掩码与替换**：掩码采样偏向字形 token，鼓励同家族内替换，促进家族级学习。
- **损失函数**：
  - 基础 MLM 损失：  
    \(L_{MLM}=-\sum_i \log P(y_i|X_i;\theta)\)。
  - GN 正则项：对掩码位置，鼓励模型在正确字形家族成员上的概率质量，  
    \(L_{GN}=-\frac{1}{|M|}\sum_{i\in M}\frac{1}{|T(G_i)|}\sum_{t\in T(G_i)}\log \hat p_i(t)\)。
  - 总损失：\(L=(1-\alpha)L_{MLM}+\alpha L_{GN}\)，其中 \(\alpha\) 在训练中逐步调度。
- **短文本掩码策略**：由于铭文中位长度仅 4 字，标准 BERT 掩码可能抹掉全部上下文；论文采用 **stride-based masking**，每第 \(s\) 个非边界字符掩码，保证长度不超过 \(s\) 的序列最多只丢一个 token。stride 通过 WandB 贝叶斯搜索按骨干模型调参。
- **下游任务**：
  - **复原**：单位置预测，评价 Exact@K 与 Family@K；Family@K 允许同字位异体字视为正确。
  - **断代**：在编码器表示上接线性头，预测王朝级和时期级标签；并计算分层指标，先验证王朝，再在预测王朝内验证时期。

## 3. 实验设计
- **数据集/场景**：
  - 主要使用作者构建的 **BIRD** 数据集进行任务自适应预训练、复原和断代。
  - DAPT 使用先秦语料，共 2.09M tokens。
  - 复原实验采用 **零样本留出字形形式**：测试字形形式未在训练中出现，模拟真实复原条件。
  - 断代任务包括王朝级四分类：商、西周、春秋、战国；时期级为早、中、晚。
- **Benchmark 与指标**：
  - 复原：Exact@1/5/10、Family@1/5/10。
  - 断代：王朝级准确率与 macro-F1、分层王朝指标、分层时期指标；随机基线为王朝 25.00%、时期 8.33%。
  - 另做 Hu Ding 案例研究、表示聚类分析和消融实验。
- **对比方法**：
  - 复原基线：BiLSTM；预训练骨干包括 mBERT、XLM-RoBERTa Base、XLM-RoBERTa Large、SikuRoBERTa。
  - 断代基线：SVM、mBERT、XLM-Base、XLM-Large、SikuRoBERTa，以及随机基线。
  - SikuRoBERTa 为古文领域预训练模型，参数约 109M；mBERT 约 110M，XLM-Base 约 278M，XLM-Large 约 550M，BiLSTM 约 20M。
- **主要实验设置**：
  - 复原主表比较 5 个模型在 6 个指标上的表现。
  - 断代主表比较 6 类模型/基线在王朝级和分层指标上的表现。
  - 消融覆盖 4 个骨干模型 × 多种适配策略，包括 baseline、DAPT-only、TAPT-Bias、TAPT-GN、TAPT-GN-Bias、TAPT-from-DAPT、TAPT-only 等。
  - 表示分析使用 IntraCos 和 Nearest-InterCos 衡量异体字簇内聚合与簇间分离。
  - 案例研究将 Hu Ding 从 BIRD 中移除以防泄漏，再用 SikuRoBERTa 贪婪解码复原。

## 4. 资源与算力
- 论文**未明确报告 GPU 型号、数量、训练总时长或能耗数据**。
- 仅能间接看到：
  - 模型规模从 BiLSTM 约 20M、SikuRoBERTa 约 109M、mBERT 约 110M，到 XLM-Base 约 278M、XLM-Large 约 550M。
  - 超参数搜索使用 Weights & Biases；不同模型学习率约 5e-5 至 1.2e-4，训练 40–60 epochs，batch size 32，mlm_prob 0.2。
  - 伦理声明称实验使用相对小规模模型，计算成本有限，但没有量化。
- 因此，若需复现算力预算，论文信息不足。

## 5. 实验数量与充分性
- **实验数量**：
  - 主复原实验：5 个模型 × 6 个指标。
  - 主断代实验：随机、SVM、4 个预训练模型，覆盖王朝级与分层指标。
  - 消融实验：4 个骨干模型 × 约 7 种适配策略，分别报告复原、表示分析和断代结果，规模较大。
  - 另有 Hu Ding 单件铭文案例、未释读字预测案例和错误分析。
- **充分性**：
  - 对一篇资源/方法论文而言，实验覆盖较完整：有主任务、跨骨干消融、表示分析、案例研究和错误分析。
  - 但整体只围绕 **单一 BIRD 数据集**，缺少外部青铜铭文语料或跨数据集验证；也没有多次随机运行的标准差、显著性检验或专家盲评。
  - 案例研究仅一件器物，结论外推需谨慎。
- **客观性与公平性**：
  - 优点：使用零样本留出字形、随机基线、多个强/弱基线、分层指标和消融，较系统地隔离 DAPT/TAPT/GN/Bias 的贡献。
  - 局限：不同骨干的预训练语料、参数规模和领域适配程度不同，SikuRoBERTa 的优势部分来自古文领域预训练，不能简单理解为架构优越；超参数按模型分别搜索，预算是否完全一致未说明。
  - 断代数据存在类别不平衡，论文报告 macro-F1 有所缓解，但准确率仍可能受多数类影响。

## 6. 主要结论与发现
- **复原**：
  - SikuRoBERTa 在 6 个指标中 5 个最佳，Exact@1 为 **48.50%**，Family@10 为 **72.86%**。
  - 相比 BiLSTM，Exact@1 提升约 **+9.5 个百分点**，

并在 Family@K 上体现异体字归一带来的收益；论文将这一优势主要归因于古文领域预训练与 BIRD 任务自适应的叠加，而非单纯模型规模。消融中，DAPT 单独已能改善复原，TAPT 进一步适配铭文分布；GN 对 Family@K 和异体字表示聚类的作用更明显，Bias 项对短文本和类别不平衡场景有辅助作用，完整组合通常最佳。在零样本留出字形设置下，模型仍能借助上下文和字形家族信息给出候选，说明异体字感知目标有助于缓解未登录字形问题。

- **断代**：领域预训练模型整体优于 SVM 和随机基线；王朝级任务相对可行，时期级更困难，错误多集中于相邻王朝/时期边界及短铭文。分层指标表明，先判王朝再判时期的策略能降低跨王朝混淆，但时期标签的细粒度和样本不均衡仍是主要瓶颈。DAPT/TAPT/GN 对断代有增益，但通常小于复原任务，说明断代更依赖年代特征和足够长的文本线索。
- **表示分析**：GN 使同一字位下异体字的表示更聚合（IntraCos 提高），同时保持不同字位间的可区分性；这为 Family@K 提升提供了表示层面的解释。
- **案例与错误分析**：Hu Ding 案例中，作者将其从 BIRD 移除以防泄漏，模型可借助上下文恢复部分关键缺字，但仍受残损程度和上下文长度限制；未释读字预测可给出候选字形家族，适合作为专家复核线索。主要错误源包括严重残损、极短铭文、罕见字形/异体字家族覆盖不足、释文与年代标签本身存在争议。
- **总体结论**：BIRD 与异体字感知 MLM 为青铜铭文复原和断代提供了首个可复现的 NLP 基线；模型应定位为古文字专家的辅助工具，输出候选而非最终释读。

## 7. 论文价值与局限
- **价值**：
  - 数据层面：首个面向 NLP 的全编码青铜铭文数据集，明确区分可读、残损和未释读字符，并保留字位—异体字关系与年代标签。
  - 方法层面：将 DAPT、TAPT、Glyph Net 和短文本掩码结合，针对低资源、异体字普遍和铭文极短三个领域特性设计。
  - 评测层面：复原任务同时报告 Exact@K 与 Family@K，断代任务报告王朝级、时期级和分层指标，较贴合古文字研究实际。
- **局限**：
  - 仅基于 BIRD 单一数据集，缺少外部语料或跨数据集验证；案例研究仅一件器物，外推有限。
  - 未报告多次随机运行的标准差、显著性检验或专家盲评；断代标签和异体字家族构建依赖既有释读，可能继承编纂偏差。
  - 断代类别不平衡、短文本比例高，准确率与 macro-F1 需结合解读；不同骨干的预训练语料和参数规模差异使比较并非完全受控。
  - 算力与能耗未量化，复现预算信息不足。
- **未来方向**：扩展到更多青铜铭文和出土文献、融合铭文图像与文本的多模态模型、引入专家在环评估、报告多次运行稳定性，并改进残损严重和极短铭文的建模。

（完）
