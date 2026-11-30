---
title: CalligraphicOCR for Chinese Calligraphy Recognition
title_zh: 面向中国书法识别的CalligraphicOCR
authors: "Xiaoyi Bao, Zhongqing Wang, Jinghang Gu, Chu-Ren Huang"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.emnlp-main.245.pdf"
tags: ["query:oracle-bones"]
score: 8.0
evidence: 面向古文字图像的中文书法端到端识别
tldr: 论文针对以往书法识别局限于孤立单字、需人工切分且丢弃上下文信息的问题，构建首个端到端书法识别基准数据集，并提出结合书法图像建模的CalligraphicOCR模型。该数据集兼具书写风格带来的视觉变化与语义域偏移等挑战。实验表明模型可端到端完成书法文本识别，避免人工切分并利用上下文补充信息。该工作为古文字与书法的数字化保存和传播提供了新的数据与模型基础。
source: EMNLP-2025-Main
selection_source: topic_research
id: anthology-2025.emnlp-main.245
canonical_id: "work:ee63eff0e91dfcb285d0fe63"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 800, \"height\": 582}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 901, \"height\": 407}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 3000, \"height\": 2197}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 1228, \"height\": 1503}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-005.webp\", \"caption\": \"\", \"page\": 3, \"index\": 5, \"width\": 2264, \"height\": 1894}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-006.webp\", \"caption\": \"\", \"page\": 4, \"index\": 6, \"width\": 556, \"height\": 454}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-007.webp\", \"caption\": \"\", \"page\": 4, \"index\": 7, \"width\": 581, \"height\": 391}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-008.webp\", \"caption\": \"\", \"page\": 5, \"index\": 8, \"width\": 426, \"height\": 524}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-009.webp\", \"caption\": \"\", \"page\": 5, \"index\": 9, \"width\": 389, \"height\": 444}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-010.webp\", \"caption\": \"\", \"page\": 5, \"index\": 10, \"width\": 434, \"height\": 424}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-011.webp\", \"caption\": \"\", \"page\": 5, \"index\": 11, \"width\": 382, \"height\": 359}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-012.webp\", \"caption\": \"\", \"page\": 5, \"index\": 12, \"width\": 1085, \"height\": 942}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-013.webp\", \"caption\": \"\", \"page\": 5, \"index\": 13, \"width\": 423, \"height\": 527}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-014.webp\", \"caption\": \"\", \"page\": 5, \"index\": 14, \"width\": 397, \"height\": 526}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-015.webp\", \"caption\": \"\", \"page\": 5, \"index\": 15, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-016.webp\", \"caption\": \"\", \"page\": 5, \"index\": 16, \"width\": 280, \"height\": 774}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-017.webp\", \"caption\": \"\", \"page\": 5, \"index\": 17, \"width\": 276, \"height\": 790}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-018.webp\", \"caption\": \"\", \"page\": 5, \"index\": 18, \"width\": 526, \"height\": 582}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-019.webp\", \"caption\": \"\", \"page\": 5, \"index\": 19, \"width\": 492, \"height\": 605}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-020.webp\", \"caption\": \"\", \"page\": 5, \"index\": 20, \"width\": 1024, \"height\": 1024}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-021.webp\", \"caption\": \"\", \"page\": 5, \"index\": 21, \"width\": 741, \"height\": 946}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-022.webp\", \"caption\": \"\", \"page\": 9, \"index\": 22, \"width\": 2264, \"height\": 1894}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-023.webp\", \"caption\": \"\", \"page\": 9, \"index\": 23, \"width\": 2809, \"height\": 3877}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-024.webp\", \"caption\": \"\", \"page\": 13, \"index\": 24, \"width\": 1099, \"height\": 800}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-025.webp\", \"caption\": \"\", \"page\": 13, \"index\": 25, \"width\": 1045, \"height\": 829}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-026.webp\", \"caption\": \"\", \"page\": 13, \"index\": 26, \"width\": 271, \"height\": 1302}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-027.webp\", \"caption\": \"\", \"page\": 13, \"index\": 27, \"width\": 2617, \"height\": 3484}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main245/fig-028.webp\", \"caption\": \"\", \"page\": 13, \"index\": 28, \"width\": 1717, \"height\": 3117}]"
motivation: 书法数字化多停留在孤立单字识别，需人工切分且丢失上下文信息。
method: 构建端到端书法识别基准数据集，并提出结合书法图像与上下文建模的CalligraphicOCR。
result: 数据集在书写风格视觉变化与语义域偏移上具有挑战性，模型实现端到端识别。
conclusion: 推动书法等古文字的整体识别与文化保存传播。
---

## 摘要
书法拥有千年历史，是中华文化的代表性符号之一。越来越多的研究工作试图通过识别书法上下文来实现书法数字化，以便更好地保存与传播。然而，以往工作局限于孤立的单字识别，不仅需要不切实际的人工切分字符，而且舍弃了可作为补充的丰富上下文信息。为此，我们构建了首个端到端书法识别基准数据集；该数据集具有挑战性，既源于不同书写风格等视觉变化，也源于语义域偏移等文本理解方面的困难。我们进一步提出CalligraphicOCR（COCR），其配备书法图像增强和基于动作的校正器，针对该设定中的挑战性根源。实验证明了我们所提模型优于前沿基线，凸显了引入这一新设定的必要性，从而为保护和传播本就稀缺的资源奠定了坚实基础。

## Abstract
With thousand years of history, calligraphy serve as one of the representative symbols of Chinese culture. Increasing works try to digitize calligraphy by recognizing the context of calligraphy for better preservation and propagation. However, previous works stick to isolated single character recognition, not only requires unpractical manual splitting into characters, but also abandon the enriched context information that could be supplementary. To this end, we construct the pioneering end-to-end calligraphy recognition benchmark dataset, this dataset is challenging due to both the visual variations such as different writing styles and the textual understanding such as the domain shift in semantics. We further propose CalligraphicOCR (COCR) equipped with calligraphic image augmentation and action-based corrector targeted at the challenging root of this setting. Experiments demonstrate the advantage of our proposed model over cutting-edge baselines, underscoring the necessity of introducing this new setting, thereby facilitating a solid precondition for protecting and propagating the already scarce resources.

---

## 论文详细总结（自动生成）

# 《CalligraphicOCR for Chinese Calligraphy Recognition》论文总结

## 1. 核心问题与整体含义（研究动机与背景）

- **研究背景**：中国书法历史悠久（从丝帛、竹简到纸张、碑刻），承载着深厚的文化认同价值。然而，书法数字化程度极低，处于“低资源”状态，亟需通过识别与建模加以保存和传播。
- **现有工作的核心缺陷**：
  - 已有书法识别工作（基于 CNN、Transformer 或汉字笔画特性）几乎都停留在**孤立单字识别**层面。
  - 这些方法需要**人工切分**书法作品为单字，成本高昂且不切实际。
  - 单字识别**丢弃了上下文语义信息**，而语义信息对识别同样重要。
- **论文提出的新任务**：**端到端书法识别（End-to-End Calligraphy Recognition）**——输入为完整书法图像（不含任何文本），输出为可读、已断句的文本序列；印章、落款、题跋等不计入目标。
- **整体含义**：该工作为书法（及更广义古文字）数字化提供首个端到端基准与建模范式，推动传统文化符号的保存与传播。

## 2. 方法论

### 2.1 核心思想
- 基于通用 VLM 工作流（视觉编码器 + LLM 解码器），针对本任务的两大挑战（**视觉变化**与**语义域偏移**），在**输入端**加入书法图像增强、在**输出端**加入基于动作的校正器，形成 **CalligraphicOCR（COCR）** 框架。

### 2.2 关键技术细节

**（a）书法图像增强（Calligraphic Image Augmentation）**——针对视觉挑战，分三步流水线式逼近真实书法图像：

- **字体增强（Font Augmentation）**：使用两组字体集——工整字体（宋体、楷体）与书法字体（米芾、黄庭坚、正风）；每张训练图分别用一种工整字体和一种书法字体重新渲染，以提升对多样书写风格的泛化。
- **随机换行（Random Wrap）**：去除全部标点，保持字序，随机决定下一字符同行或另起一列（向左），模拟书法中无标点、随机换行的书写习惯，迫使模型进行语义级断句。
- **噪声注入（Noise Injection）**：注入三类噪声——① 篆体印章（随机位置）；② 由 LLM 生成、使用不同字体的题跋（annotations）；③ 由 LLM 生成、使用相同字体的落款（inscriptions），提升模型对非目标文本的鲁棒性。

**（b）基于动作的校正器（Action-based Corrector）**——针对语义挑战，利用上下文纠错：

- 定义四种编辑动作（基于 Levenshtein 距离）：
  - `Insertion(A)`：插入字符 A
  - `Deletion(A)`：删除字符 A
  - `Substitution(A,B)`：将 A 替换为 B
  - `Equal(A)`：保留字符 A
- **动作序列生成**：以 VLM 输出的可能含错句子为输入，微调一个生成式 LLM（Qwen2.5-7B），输出与正确标签间最小编辑动作序列（动态规划计算 Levenshtein 距离）。
- **编辑动作对齐（Edit Action Alignment）**：将动作序列 A 与文本序列 T 逐一对齐，按序应用动作更新校正文本 T′；若动作无效（参数不匹配），则从该位置起保留原始未校正字符，避免偏移累积。形式化地：
  - 有效动作条件：若 `aᵢ ∈ {Equal, Deletion, Substitution}` 且 `aᵢ.p = cⱼ`，或 `aᵢ ∉ {Equal, Deletion, Substitution}`，则动作有效；
  - 遇无效动作时：`T′ ← T′[1:j−1] + T[j:m]`，即保留已校正前缀并拼接原始后缀。
- 该设计使模型从“纯视觉识别”升级为“视觉 + 上下文语义”的联合校正。

### 2.3 训练配置
- 视觉语言模型：InternVL2.5-8B，LoRA 微调 LLM adapter，训练 30 个 epoch。
- 校正器：LoRA 微调的 Qwen2.5-7B。
- 所有中文字符（训练图像与文本）均使用**繁体**形式。

## 3. 实验设计

### 3.1 数据集 / 场景
- 构建 **CCR（Chinese Calligraphy Recognition）** 数据集：
  - **Train / Dev**：从 2,727 篇经典中文文学作品采样，分别 2,500 / 227 条，用宋体渲染为 1024×1024 图像（传统竖排、自右向左书写顺序）。
  - **Test**：200 幅真实书法作品，由母语者从“书法空间”采集；约束：每幅 20–200 字、仅完整单图、朝代限于魏至明。
  - 统计：测试集含 91 位作者、10 个朝代，平均每作者约 2 幅作品；每样本平均约 15 个标点（需模型自行恢复）。
- **难度分层**：按 PaddleOCR 输出与真值的平均最小编辑距离，将测试集分为 neat（53 幅）、medium（89 幅）、scribble（58 幅）三档。
- **标准字体补充实验**：另采 300 幅标准印刷字体图像，验证模型在常规 OCR 场景的泛化能力。

### 3.2 Benchmark 与对比方法
- **人类基线**：10 名母语者，每人标注 20 幅。
- **传统 OCR**：PaddleOCR、EasyOCR、EffOCR。
- **VLM 驱动 OCR（off-the-shelf）**：GPT-4o、Deepseek-VL2。
- **VLM 驱动 OCR（LoRA 微调）**：GOT-OCR2.0、Vary、LLaVA-1.5-7B、Qwen2-VL-7B、Qwen2.5-VL-7B、InternLM-XComposer、InternVL2.5-8B。
- **评价指标**：F1、CER（字符错误率）、BLEU。

## 4. 资源与算力

- 文中明确说明：实验在 **4 块 NVIDIA A6000 GPU** 上进行。
- **训练时长、总 GPU 小时数、显存占用等未明确给出**；仅给出 InternVL2.5-8B 的 LoRA 训练 30 个 epoch、Qwen2.5-7B 校正器 LoRA 微调的配置信息。总体算力细节披露有限。

## 5. 实验数量与充分性

- **实验组数概览**：
  1. 主实验：与 3 类共 12 个基线 + 人类基线对比（表 2）。
  2. 消融实验：Basic、字体增强、随机换行、噪声注入、全部增强、校正动作、动作对齐、完整模型（表 3）。
  3. 字体类型影响：5 种单字体 + 2 种混合字体组合（表 4）。
  4. 书写整洁度分层分析：neat / medium / scribble 三档（图 7）。
  5. 标准字体泛化实验：300 幅标准字体图像上对比 10 个基线（附录 A，表 6）。
  6. 字形（简/繁）影响实验：4 种输入-输出字形组合（附录 B，表 7）。
  7. 案例研究：正文 2 例 + 附录 5 例（表 5、表 8）。
- **充分性评价**：
  - 实验覆盖较全面，主实验、消融、分层分析、字体分析、字形分析、泛化实验与案例研究相互支撑，逻辑闭环较好。
  - 设置了**人类基线**，使结果具备直观参照，且报告了显著性（p < 0.05）。
  - **可改进之处**：测试集仅 200 幅，规模偏小；人类基线每人仅 20 幅，且人类识别者未必利用上下文先验，与模型的可比性有限；训练集为渲染合成图像，与真实测试集存在域差距，实验未单独量化该差距的影响。

## 6. 主要结论与发现

- **任务本身极具挑战**：所有基线在 CCR 上表现明显偏低，说明端到端书法识别远难于常规 OCR。
- **VLM 驱动 OCR 优于传统 OCR**：InternVL2.5-8B 等统一生成架构能利用标签语义，表现接近人类。
- **COCR 全面领先**：F1 = 0.6715、CER = 0.5318、BLEU = 0.1326，显著优于所有基线（p < 0.05），并**大幅超过人类基线**（F1 0.5952、CER 0.6218），验证了增强 + 校正设计的有效性。
- **增强与校正各自有效**：消融显示字体增强贡献最大，随机换行与噪声注入亦有效；校正器进一步利用上下文语义纠正“语义上明显不合理”的错误。
- **字体规律**：工整字体（宋、楷）泛化优于书法字体；但“工整 + 书法”混合字体效果最佳，说明书法字体补充了 corner case。
- **整洁度规律**：越潦草的书法识别越难，但 COCR 相对最强基线的优势越大，体现字体增强对困难样本的增益。
- **字形一致性关键**：输入与输出字形一致时性能最佳，繁体-繁体组合最优；字形一致性比语言模型预训练语料的简繁偏好更重要。
- **标准字体上同样有效**：在 300 幅标准字体图像上 COCR 仍优于所有基线（F1 0.9772、CER 0.0509），说明方法并非只针对书法过拟合。

## 7. 优点

- **任务定义具有开创性**：首次提出并系统化“端到端书法识别”设定，避免人工切分，保留上下文语义，贴近真实应用。
- **数据构建严谨**：测试集来自真实书法、跨 10 朝 91 位作者、覆盖多题材多形制，并按整洁度分层量化难度；标注有明确筛选标准与伦理说明（报酬高于当地最低工资）。
- **方法针对性强**：三项图像增强分别对应三类视觉挑战（书写风格、无分割、噪声），校正器的四种编辑动作 + 对齐算法设计精巧，能有效防止错误传播。
- **实验体系完整**：主实验、消融、字体分析、分层分析、泛化实验、字形分析、案例研究齐全；包含人类基线与显著性检验。
- **结果具有说服力**：在真实书法与标准字体两类场景均超越强基线，且优于人类，说明方法兼顾专用性与泛化性。

## 8. 不足与局限

- **数据来源受限**：仅覆盖纸本/经典书法，竹简、拓片、碑文、甲骨等更广泛载体未探索；结合历史背景的建模也尚未展开。
- **单语言局限**：仅针对中文，其他语言因书法资源不足难以直接迁移，方法泛化性有限。
- **训练-测试域差距**：训练集由字体渲染合成，虽经三步增强逼近真实书法，但与真实测试图像之间仍可能存在分布差异，文中未量化该差距。
- **测试集规模偏小**：仅 200 幅、平均每作者约 2 幅，统计稳定性有限；人类基线每人仅 20 幅，样本量也较小。
- **算力与训练成本披露不足**：仅说明使用 4×A6000，缺少训练时长、总计算量等信息，可复现性打折扣。
- **校正器依赖额外 LLM**：引入 Qwen2.5-7B 增加系统复杂度与推理成本，且校正效果依赖动作序列生成的准确性；文中未报告校正器的独立误差分析。
- **噪声注入的保真度**：印章、题跋、落款由规则或 LLM 合成，与真实文物噪声的分布可能存在偏差。
- **字形选择存在权衡**：采用繁体虽保证与书法一致，但主流 LLM 预训练语料以简体为主，可能牺牲部分语义理解能力（文中亦承认需靠下游微调弥补）。

（完）
