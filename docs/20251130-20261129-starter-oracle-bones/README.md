# oracle-bones · 入门导读

<div class="dpr-topic-result-actions"><button type="button" class="arxiv-tool-btn" data-topic-copy="docs/20251130-20261129-starter-oracle-bones/papers.md">复制完整清单</button> <a class="arxiv-tool-btn" href="docs/20251130-20261129-starter-oracle-bones/papers.md" download data-no-router>下载 Markdown 清单</a></div>

- **研究方向**：多模态模型甲骨文释读
- **覆盖范围**：arXiv 2025-11-30 ~ 2026-11-29；顶会近 24 个月（2024-11-30 ~ 2026-11-29）
- **精选论文**：共 50 篇（精读 28 篇 · 速读 22 篇）

> 说明：导读基于窗口内精选论文的标题、摘要与速览整理，不代表完整领域史，关键结论请结合原文核验。

## 方向概览

甲骨文等古文字释读正从孤立的字形识别任务，转向融合视觉感知、构件分析与知识推理的多模态理解范式。当前技术脉络大致分为三条：其一是以大规模基准驱动的能力评测与诊断，揭示模型在细粒度感知与语义考释上的短板；其二是以字形结构（部首、构件、演化序列）为核心的表征与检索方法，应对数据稀缺与未见字符问题；其三是借助多模态大模型与智能体流程，模拟专家考释的证据链推理。关键挑战在于标注数据极度稀缺、字形跨时代剧烈演变，以及模型输出缺乏可验证的考据依据。

**核心代表论文：**

- [OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?](/conference/iclr-2025/openreview-iclr-2025-hl5jone2oh-obi-bench-can-lmms-aid-in-study-of-ancient-script-on-oracle-bones)（`ICLR25` · 10.0分） — OBI-Bench：大型多模态模型能否助力甲骨文研究？
- [AlphaOracle: Oracle bone script decipherment via human-workflow-inspired deep learning](/20251130-20261129-starter-oracle-bones/2607.17849v1-alphaoracle-oracle-bone-script-decipherment-via-human-workflow-inspired-deep-learning)（`Arxiv2607` · 10.0分） — AlphaOracle：受人类工作流程启发的深度学习用于甲骨文释读
- [Decoding Ancient Oracle Bone Script via Generative Dictionary Retrieval](/20251130-20261129-starter-oracle-bones/2604.09668v1-decoding-ancient-oracle-bone-script-via-generative-dictionary-retrieval)（`Arxiv2604` · 10.0分） — 基于生成式字典检索的甲骨文破译
- [JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis](/20251130-20261129-starter-oracle-bones/2608.11741v1-jiezi-a-large-scale-expert-audited-dataset-and-benchmark-for-ancient-chinese-character-exegesis)（`Arxiv2608` · 9.0分） — JieZi：面向古文字考释的大规模专家审核数据集与基准
- [Towards Computational Chinese Paleography](/20251130-20261129-starter-oracle-bones/2601.06753v2-towards-computational-chinese-paleography)（`Arxiv2601` · 9.0分） — 迈向计算中国古文字学

## 1. 评测基准与能力诊断

该方向的核心问题是：多模态模型在甲骨文及古文字任务上究竟能做什么、短板在哪里。OBI-Bench 首次以识别、缀合、分类、检索、释读五类任务系统评测 LMM，指出细粒度感知仍远逊人类但释读环节已具创意猜测能力；MCS-Bench 将甲骨文置于中国古典学七个子域中横向比较，确认古文字理解是整体短板；Ancient-Bench 与 Chronicles-OCR 则从年代跨度、载体多样性与书体演化角度扩展评测维度，强调跨时序分布漂移。JieZi 进一步把考释过程拆为字形识别、字形分析、义训考释与历时演变四个递进层级，使评测从单点识别走向过程性诊断。这些基准的共同价值在于为方法比较提供统一口径，但其任务构造与真实残损场景之间仍有距离。

**相关论文：**

- [OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?](/conference/iclr-2025/openreview-iclr-2025-hl5jone2oh-obi-bench-can-lmms-aid-in-study-of-ancient-script-on-oracle-bones)（`ICLR25` · 10.0分） — OBI-Bench：大型多模态模型能否助力甲骨文研究？
- [MCS-Bench: A Comprehensive Benchmark for Evaluating Multimodal Large Language Models in Chinese Classical Studies](/conference/acl-2025/anthology-2025acl-long515-mcs-bench-a-comprehensive-benchmark-for-evaluating-multimodal-large-language-models-in-chinese-classical-studies)（`ACL25` · 9.0分） — MCS-Bench：面向中国古典学的多模态大语言模型评估综合基准
- [Ancient-Bench: A Comprehensive Multi-millennial, Multi-medium, and Multi-script Benchmark for Ancient Chinese Artifact Text Recognition](/20251130-20261129-starter-oracle-bones/2608.27169v1-ancient-bench-a-comprehensive-multi-millennial-multi-medium-and-multi-script-benchmark-for-ancient-chinese-artifact-text-recognition)（`Arxiv2608` · 9.0分） — Ancient-Bench：面向中国古代文物文本识别的纵跨数千年、多媒介、多书体综合基准
- [Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters](/20251130-20261129-starter-oracle-bones/2605.11960v1-chronicles-ocr-a-cross-temporal-perception-benchmark-for-the-evolutionary-trajectory-of-chinese-characters)（`Arxiv2605` · 8.0分） — Chronicles-OCR：面向汉字演化轨迹的跨时序感知基准
- [JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis](/20251130-20261129-starter-oracle-bones/2608.11741v1-jiezi-a-large-scale-expert-audited-dataset-and-benchmark-for-ancient-chinese-character-exegesis)（`Arxiv2608` · 9.0分） — JieZi：面向古文字考释的大规模专家审核数据集与基准

## 2. 字形结构表征与低资源识别

面对甲骨文约三千字未释读、未见字符无法按闭集分类的困境，一条主线是把释读重构为基于字形结构的检索或匹配问题。生成式字典检索方法用字符演化规律合成大规模字形字典，将分类转为字典检索，在未见字上大幅超越以往不足3%的准确率；FROD 则把释读形式化为跨时代图像翻译，利用部首级局部拓扑不变量做门控监督。在更一般的汉字识别中，部首级结构先验被反复证明有效：零样本汉字识别工作通过全局—局部对齐与部首验证改善形近字排序，多尺度层注意力则强化甲骨文细粒度视觉表征。这类方法的适用边界在于：结构先验越强，对部首切分质量与字形标准化程度的依赖也越高。

**相关论文：**

- [Decoding Ancient Oracle Bone Script via Generative Dictionary Retrieval](/20251130-20261129-starter-oracle-bones/2604.09668v1-decoding-ancient-oracle-bone-script-via-generative-dictionary-retrieval)（`Arxiv2604` · 10.0分） — 基于生成式字典检索的甲骨文破译
- [FROD: Feature Matching Residual Denoising Oracle Bone Decipher](/20251130-20261129-starter-oracle-bones/2609.17227v1-frod-feature-matching-residual-denoising-oracle-bone-decipher)（`Arxiv2609` · 9.0分） — FROD：特征匹配残差去噪甲骨文破译
- [Enhancing Oracle Bone Inscription Recognition via Multi-Scale Layer Attention](/20251130-20261129-starter-oracle-bones/2607.00057v1-enhancing-oracle-bone-inscription-recognition-via-multi-scale-layer-attention)（`Arxiv2607` · 9.0分） — 通过多尺度层注意力提升甲骨文识别
- [From Global Alignment to Local Grounding: Zero-Shot Chinese Character Recognition with Radical Verification](/20251130-20261129-starter-oracle-bones/2610.09449v1-from-global-alignment-to-local-grounding-zero-shot-chinese-character-recognition-with-radical-verification)（`Arxiv2610` · 8.0分） — 从全局对齐到局部定位：基于部首验证的零样本汉字识别
- [Zero-Shot Chinese Character Recognition via Global-Local Dual-Branch Alignment and Hierarchical Inference](/20251130-20261129-starter-oracle-bones/2605.08814v1-zero-shot-chinese-character-recognition-via-global-local-dual-branch-alignment-and-hierarchical-inference)（`Arxiv2605` · 7.0分） — 基于全局-局部双分支对齐与层次化推理的零样本汉字识别

## 3. 多模态大模型的领域适配与后训练

该路线不再依赖外部检索结构，而是通过数据合成、对齐微调与偏好优化把领域知识注入多模态模型。V-Oracle 依据象形造字原理将释读重构为多步视觉问答，配合多维数据增强与多阶段甲骨对齐微调；OracleAnalyser 以多阶段后训练与面向甲骨数据特性的偏好优化算法，使3B规模模型在语义分析上超越更大模型；GEVO 则以字形驱动微调强化模型对演化一致性的把握。组件锚定的知识增强方法代表了另一种思路：用视觉语言模型做精确构件定位，再由语言模型智能体串联知识图谱检索与关系推理，从而绕开闭集识别的局限。这些工作的分野在于知识是“训进参数”还是“外挂检索”，前者泛化平滑但可解释性弱，后者证据透明但依赖知识库覆盖。

**相关论文：**

- [V-Oracle: Making Progressive Reasoning in Deciphering Oracle Bones for You and Me](/conference/acl-2025/anthology-2025acl-long986-v-oracle-making-progressive-reasoning-in-deciphering-oracle-bones-for-you-and-me)（`ACL25` · 10.0分） — V-Oracle：让甲骨文破译中的渐进式推理惠及你我
- [OracleAnalyser: Analysing Implicit Semantics of Oracle Bone Scripts through MLLMs with Post-training](/20251130-20261129-starter-oracle-bones/2606.25906v1-oracleanalyser-analysing-implicit-semantics-of-oracle-bone-scripts-through-mllms-with-post-training)（`Arxiv2606` · 10.0分） — OracleAnalyser：通过后训练的多模态大语言模型分析甲骨文的隐含语义
- [Enhancing Multimodal Large Language Models for Ancient Chinese Character Evolution Analysis via Glyph-Driven Fine-Tuning](/20251130-20261129-starter-oracle-bones/2604.11299v1-enhancing-multimodal-large-language-models-for-ancient-chinese-character-evolution-analysis-via-glyph-driven-fine-tuning)（`Arxiv2604` · 9.0分） — 基于字形驱动微调增强多模态大语言模型的古汉字演变分析能力
- [Specializing Large Models for Oracle Bone Script Interpretation via Component-Grounded Multimodal Knowledge Augmentation](/20251130-20261129-starter-oracle-bones/2604.06711v1-specializing-large-models-for-oracle-bone-script-interpretation-via-component-grounded-multimodal-knowledge-augmentation)（`Arxiv2604` · 10.0分） — 基于构件锚定的多模态知识增强：面向甲骨文释读的大模型专业化

## 4. 专家工作流模拟与可解释释读

甲骨文释读的专家实践是字形分析、语境比对与文献考据的综合，单一模型难以复现。AlphaOracle 将这一流程系统化为拓片解析、部首形态分析、语境检索与考据验证的多阶段流水线，各阶段输出带置信度的显式证据链，并以专家用户研究验证其实用性；SAGE 在古籍理解中同样主张从直接回答转向证据支撑推理，通过多智能体规划、取证与断言级验证实现可追溯回答。句级理解基准 S-OBI 则从另一侧说明问题：模型在单字识别上的视觉错误会沿推理链传播，篇章级释读仍强依赖字符级正确性。该方向的核心张力在于流程可解释性与端到端性能之间的权衡。

**相关论文：**

- [AlphaOracle: Oracle bone script decipherment via human-workflow-inspired deep learning](/20251130-20261129-starter-oracle-bones/2607.17849v1-alphaoracle-oracle-bone-script-decipherment-via-human-workflow-inspired-deep-learning)（`Arxiv2607` · 10.0分） — AlphaOracle：受人类工作流程启发的深度学习用于甲骨文释读
- [SAGE: From Direct Answering to Evidence-Grounded Inference for Chinese Ancient Document Understanding](/20251130-20261129-starter-oracle-bones/2608.24011v1-sage-from-direct-answering-to-evidence-grounded-inference-for-chinese-ancient-document-understanding)（`Arxiv2608` · 7.0分） — SAGE：从直接回答到基于证据的推理，面向中文古籍文献理解
- [Beyond Single Character: Evaluating MLLMs for Sentence-Level Oracle Bone Inscription Understanding](/20251130-20261129-starter-oracle-bones/2606.31169v1-beyond-single-character-evaluating-mllms-for-sentence-level-oracle-bone-inscription-understanding)（`Arxiv2606` · 9.0分） — 超越单字：评估多模态大语言模型在句子级甲骨文理解中的能力

## 5. 跨文字系统的通用方法与人机协同

甲骨文研究的方法论常可迁移自其他古文字与历史文献任务。楔形文字方面，ProtoSnap 以原型字体骨架对齐恢复符号内部构型，端到端 OCR 流水线则打通符号检测与文本比对；圣书体方面，度量学习在类不平衡下优于普通分类器，交互式系统通过暴露可编辑中间结果抑制多阶段错误传播。这些工作共同提示：古文字识别的瓶颈往往不在分类器本身，而在分割、对齐与中间结果的可核验性。立场论文《迈向计算中国古文字学》将这些分散实践整合为从图像修复、识别、缀合断代到自动释读与人机协作的路线图，主张未来系统应面向多模态、少样本与以人为中心的设计。

**相关论文：**

- [ProtoSnap: Prototype Alignment For Cuneiform Signs](/conference/iclr-2025/openreview-iclr-2025-xhtirksqv6-protosnap-prototype-alignment-for-cuneiform-signs)（`ICLR25` · 7.0分） — ProtoSnap：面向楔形文字符号的原型对齐
- [Automated sign detection across the Electronic Babylonian Library: A large-scale dataset and end-to-end cuneiform OCR pipeline](/20251130-20261129-starter-oracle-bones/2606.22608v1-automated-sign-detection-across-the-electronic-babylonian-library-a-large-scale-dataset-and-end-to-end-cuneiform-ocr-pipeline)（`Arxiv2606` · 7.0分） — 面向电子巴比伦图书馆的自动符号检测：大规模数据集与端到端楔形文字OCR流水线
- [The OCR-PT-CT Project: Semi-Automatic Recognition of Ancient Egyptian Hieroglyphs Based on Metric Learning](/20251130-20261129-starter-oracle-bones/2512.24197v1-the-ocr-pt-ct-project-semi-automatic-recognition-of-ancient-egyptian-hieroglyphs-based-on-metric-learning)（`Arxiv2512` · 7.0分） — OCR-PT-CT项目：基于度量学习的古埃及象形文字半自动识别
- [Interactive System for Reducing Error Propagation in Multi-Stage Ancient Egyptian Text Analysis](/conference/ijcai-2026/ijcai-2026-965-interactive-system-for-reducing-error-propagation-in-multi-stage-ancient-egyptian-text-analysis)（`IJCAI26` · 7.0分） — 用于减少多阶段古埃及文本分析中错误传播的交互式系统
- [Towards Computational Chinese Paleography](/20251130-20261129-starter-oracle-bones/2601.06753v2-towards-computational-chinese-paleography)（`Arxiv2601` · 9.0分） — 迈向计算中国古文字学

## 建议阅读路线

按「入门 → 进阶 → 专题」由浅入深编排，点击标题可直接进入站内精读/速读页。

### 第一阶段 · 入门必读

1. [Towards Computational Chinese Paleography](/20251130-20261129-starter-oracle-bones/2601.06753v2-towards-computational-chinese-paleography)（迈向计算中国古文字学）
   - **推荐理由**：先读这篇立场论文，建立从图像修复、识别、缀合到自动释读与人机协作的领域全景，明确后续各专题在整体管线中的位置。
   - **信息与链接**：`Arxiv2601` · 2026-01-11 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2601.06753v2)

2. [OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?](/conference/iclr-2025/openreview-iclr-2025-hl5jone2oh-obi-bench-can-lmms-aid-in-study-of-ancient-script-on-oracle-bones)（OBI-Bench：大型多模态模型能否助力甲骨文研究？）
   - **推荐理由**：通过 OBI-Bench 了解甲骨文五类核心任务的定义与现有模型的能力边界，形成对问题难度和评测口径的基本判断。
   - **信息与链接**：`ICLR25` · 2025 · 评分 10.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ff7bf6014f7826da531aa50f4538ee19-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=hL5jone2Oh)

3. [JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis](/20251130-20261129-starter-oracle-bones/2608.11741v1-jiezi-a-large-scale-expert-audited-dataset-and-benchmark-for-ancient-chinese-character-exegesis)（JieZi：面向古文字考释的大规模专家审核数据集与基准）
   - **推荐理由**：JieZi 把考释拆为四个递进层级并提供专家审校数据，适合在了解任务全貌后理解“识别”与“考释”之间的能力落差。
   - **信息与链接**：`Arxiv2608` · 2026-08-12 · 评分 9.0 · [原文](https://arxiv.org/pdf/2608.11741v1)

### 第二阶段 · 进阶精读

4. [Decoding Ancient Oracle Bone Script via Generative Dictionary Retrieval](/20251130-20261129-starter-oracle-bones/2604.09668v1-decoding-ancient-oracle-bone-script-via-generative-dictionary-retrieval)（基于生成式字典检索的甲骨文破译）
   - **推荐理由**：生成式字典检索是应对未见字符数据稀缺的代表性范式，读它可掌握“分类转检索”这一核心思路及其量化收益。
   - **信息与链接**：`Arxiv2604` · 2026-04-01 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2604.09668v1)

5. [FROD: Feature Matching Residual Denoising Oracle Bone Decipher](/20251130-20261129-starter-oracle-bones/2609.17227v1-frod-feature-matching-residual-denoising-oracle-bone-decipher)（FROD：特征匹配残差去噪甲骨文破译）
   - **推荐理由**：FROD 展示如何利用部首级拓扑不变量做跨时代图像翻译，可与字典检索路线对照，理解结构先验在释读中的不同用法。
   - **信息与链接**：`Arxiv2609` · 2026-09-15 · 评分 9.0 · [原文](https://arxiv.org/pdf/2609.17227v1)

6. [V-Oracle: Making Progressive Reasoning in Deciphering Oracle Bones for You and Me](/conference/acl-2025/anthology-2025acl-long986-v-oracle-making-progressive-reasoning-in-deciphering-oracle-bones-for-you-and-me)（V-Oracle：让甲骨文破译中的渐进式推理惠及你我）
   - **推荐理由**：V-Oracle 是数据增强加多阶段对齐微调的系统性方案，并配套过程性评测，适合作为多模态模型领域适配的入门范本。
   - **信息与链接**：`ACL25` · 2025 · 评分 10.0 · [PDF](https://aclanthology.org/2025.acl-long.986.pdf) / [原文](https://aclanthology.org/2025.acl-long.986/)

7. [OracleAnalyser: Analysing Implicit Semantics of Oracle Bone Scripts through MLLMs with Post-training](/20251130-20261129-starter-oracle-bones/2606.25906v1-oracleanalyser-analysing-implicit-semantics-of-oracle-bone-scripts-through-mllms-with-post-training)（OracleAnalyser：通过后训练的多模态大语言模型分析甲骨文的隐含语义）
   - **推荐理由**：OracleAnalyser 展示小参数模型经后训练与偏好优化即可胜任语义分析，可对比“训进参数”与检索增强两条路线的取舍。
   - **信息与链接**：`Arxiv2606` · 2026-06-24 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2606.25906v1)

8. [Specializing Large Models for Oracle Bone Script Interpretation via Component-Grounded Multimodal Knowledge Augmentation](/20251130-20261129-starter-oracle-bones/2604.06711v1-specializing-large-models-for-oracle-bone-script-interpretation-via-component-grounded-multimodal-knowledge-augmentation)（基于构件锚定的多模态知识增强：面向甲骨文释读的大模型专业化）
   - **推荐理由**：组件锚定的智能体框架把视觉定位与知识图谱推理结合，读它可理解构件级 grounding 如何弥合释读鸿沟。
   - **信息与链接**：`Arxiv2604` · 2026-04-08 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2604.06711v1) / [PDF](https://aclanthology.org/2026.acl-long.1626.pdf) / [原文](https://aclanthology.org/2026.acl-long.1626/)

### 第三阶段 · 专题拓展

9. [AlphaOracle: Oracle bone script decipherment via human-workflow-inspired deep learning](/20251130-20261129-starter-oracle-bones/2607.17849v1-alphaoracle-oracle-bone-script-decipherment-via-human-workflow-inspired-deep-learning)（AlphaOracle：受人类工作流程启发的深度学习用于甲骨文释读）
   - **推荐理由**：AlphaOracle 完整复现专家工作流并输出证据链，是理解可解释释读与多阶段流水线设计的核心文献。
   - **信息与链接**：`Arxiv2607` · 2026-07-20 · 评分 10.0 · [PDF](https://arxiv.org/pdf/2607.17849v1)

10. [Beyond Single Character: Evaluating MLLMs for Sentence-Level Oracle Bone Inscription Understanding](/20251130-20261129-starter-oracle-bones/2606.31169v1-beyond-single-character-evaluating-mllms-for-sentence-level-oracle-bone-inscription-understanding)（超越单字：评估多模态大语言模型在句子级甲骨文理解中的能力）
   - **推荐理由**：S-OBI 揭示句级理解中视觉错误沿推理链传播的问题，适合在掌握单字方法后思考篇章级释读的额外挑战。
   - **信息与链接**：`Arxiv2606` · 2026-06-30 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2606.31169v1)

11. [Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters](/20251130-20261129-starter-oracle-bones/2605.11960v1-chronicles-ocr-a-cross-temporal-perception-benchmark-for-the-evolutionary-trajectory-of-chinese-characters)（Chronicles-OCR：面向汉字演化轨迹的跨时序感知基准）
   - **推荐理由**：Chronicles-OCR 覆盖七种书体的跨时序评测，可帮助理解字形演化带来的分布漂移如何影响模型鲁棒性。
   - **信息与链接**：`Arxiv2605` · 2026-05-12 · 评分 8.0 · [PDF](https://arxiv.org/pdf/2605.11960v1)

12. [Enhancing Multimodal Large Language Models for Ancient Chinese Character Evolution Analysis via Glyph-Driven Fine-Tuning](/20251130-20261129-starter-oracle-bones/2604.11299v1-enhancing-multimodal-large-language-models-for-ancient-chinese-character-evolution-analysis-via-glyph-driven-fine-tuning)（基于字形驱动微调增强多模态大语言模型的古汉字演变分析能力）
   - **推荐理由**：GEVO 的字形驱动微调与大规模演变评测，适合作为把演化一致性显式建模进训练目标的专题案例。
   - **信息与链接**：`Arxiv2604` · 2026-04-13 · 评分 9.0 · [PDF](https://aclanthology.org/2026.acl-long.1043.pdf) / [原文](https://aclanthology.org/2026.acl-long.1043/) / [PDF](https://arxiv.org/pdf/2604.11299v1)

13. [ProtoSnap: Prototype Alignment For Cuneiform Signs](/conference/iclr-2025/openreview-iclr-2025-xhtirksqv6-protosnap-prototype-alignment-for-cuneiform-signs)（ProtoSnap：面向楔形文字符号的原型对齐）
   - **推荐理由**：ProtoSnap 以原型骨架对齐恢复楔形符号内部结构，提供跨文字系统的结构建模视角，可迁移至甲骨文构件分析。
   - **信息与链接**：`ICLR25` · 2025 · 评分 7.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/dcc94df619b859a3f532eb0436f49a9b-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=XHTirKsQV6)

14. [Interactive System for Reducing Error Propagation in Multi-Stage Ancient Egyptian Text Analysis](/conference/ijcai-2026/ijcai-2026-965-interactive-system-for-reducing-error-propagation-in-multi-stage-ancient-egyptian-text-analysis)（用于减少多阶段古埃及文本分析中错误传播的交互式系统）
   - **推荐理由**：交互式系统通过暴露可编辑中间结果抑制多阶段错误传播，是思考人机协同释读工具设计的直接参考。
   - **信息与链接**：`IJCAI26` · 2026-09-16 · 评分 7.0 · [PDF](https://www.ijcai.org/proceedings/2026/0965.pdf) / [原文](https://www.ijcai.org/proceedings/2026/965)

15. [SAGE: From Direct Answering to Evidence-Grounded Inference for Chinese Ancient Document Understanding](/20251130-20261129-starter-oracle-bones/2608.24011v1-sage-from-direct-answering-to-evidence-grounded-inference-for-chinese-ancient-document-understanding)（SAGE：从直接回答到基于证据的推理，面向中文古籍文献理解）
   - **推荐理由**：SAGE 把古籍理解重构为证据支撑的多智能体推理，适合在阅读路线末端思考可靠性与可追溯性如何系统化落地。
   - **信息与链接**：`Arxiv2608` · 2026-08-25 · 评分 7.0 · [原文](https://arxiv.org/pdf/2608.24011v1)

---

## 完整论文目录

> 缺失会议库存：eccv 2025、emnlp 2026

### 精读区（28 篇）

1. [V-Oracle: Making Progressive Reasoning in Deciphering Oracle Bones for You and Me](/conference/acl-2025/anthology-2025acl-long986-v-oracle-making-progressive-reasoning-in-deciphering-oracle-bones-for-you-and-me)（`ACL25` · 10.0分）
   - V-Oracle：让甲骨文破译中的渐进式推理惠及你我
   - 利用大型多模态模型释读甲骨文的框架
2. [OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?](/conference/iclr-2025/openreview-iclr-2025-hl5jone2oh-obi-bench-can-lmms-aid-in-study-of-ancient-script-on-oracle-bones)（`ICLR25` · 10.0分）
   - OBI-Bench：大型多模态模型能否助力甲骨文研究？
   - 评测多模态大模型甲骨文识别与释读能力的基准
3. [MCS-Bench: A Comprehensive Benchmark for Evaluating Multimodal Large Language Models in Chinese Classical Studies](/conference/acl-2025/anthology-2025acl-long515-mcs-bench-a-comprehensive-benchmark-for-evaluating-multimodal-large-language-models-in-chinese-classical-studies)（`ACL25` · 9.0分）
   - MCS-Bench：面向中国古典学的多模态大语言模型评估综合基准
   - 评测多模态大模型在甲骨文与中国古典研究中的基准
4. [From Restoration to Redrawing: Revitalizing Ancient Chinese Characters by SVG Code Generation and Editing](/20251130-20261129-starter-oracle-bones/2611.24084v1-from-restoration-to-redrawing-revitalizing-ancient-chinese-characters-by-svg-code-generation-and-editing)（`Arxiv2611` · 9.0分）
   - 从修复到重绘：通过SVG代码生成与编辑让古汉字重焕生机
   - 通过SVG代码生成修复古汉字的视觉语言模型
5. [Tracing the Evolution of Oracle Bone Characters Across Three Millennia](/20251130-20261129-starter-oracle-bones/2609.35674v3-tracing-the-evolution-of-oracle-bone-characters-across-three-millennia)（`Arxiv2609` · 9.0分）
   - 跨越三千年追溯甲骨文字形的演变
   - 面向释读的甲骨文字形演化计算建模
6. [FROD: Feature Matching Residual Denoising Oracle Bone Decipher](/20251130-20261129-starter-oracle-bones/2609.17227v1-frod-feature-matching-residual-denoising-oracle-bone-decipher)（`Arxiv2609` · 9.0分）
   - FROD：特征匹配残差去噪甲骨文破译
   - 以跨时代图像翻译辅助甲骨文释读
7. [Ancient-Bench: A Comprehensive Multi-millennial, Multi-medium, and Multi-script Benchmark for Ancient Chinese Artifact Text Recognition](/20251130-20261129-starter-oracle-bones/2608.27169v1-ancient-bench-a-comprehensive-multi-millennial-multi-medium-and-multi-script-benchmark-for-ancient-chinese-artifact-text-recognition)（`Arxiv2608` · 9.0分）
   - Ancient-Bench：面向中国古代文物文本识别的纵跨数千年、多媒介、多书体综合基准
   - 面向多书体古文字图像识别的综合基准
8. [JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis](/20251130-20261129-starter-oracle-bones/2608.11741v1-jiezi-a-large-scale-expert-audited-dataset-and-benchmark-for-ancient-chinese-character-exegesis)（`Arxiv2608` · 9.0分）
   - JieZi：面向古文字考释的大规模专家审核数据集与基准
   - 面向古文字考释的四级视觉问答基准
9. [AlphaOracle: Oracle bone script decipherment via human-workflow-inspired deep learning](/20251130-20261129-starter-oracle-bones/2607.17849v1-alphaoracle-oracle-bone-script-decipherment-via-human-workflow-inspired-deep-learning)（`Arxiv2607` · 10.0分）
   - AlphaOracle：受人类工作流程启发的深度学习用于甲骨文释读
   - 甲骨文释读框架
10. [Enhancing Oracle Bone Inscription Recognition via Multi-Scale Layer Attention](/20251130-20261129-starter-oracle-bones/2607.00057v1-enhancing-oracle-bone-inscription-recognition-via-multi-scale-layer-attention)（`Arxiv2607` · 9.0分）
   - 通过多尺度层注意力提升甲骨文识别
   - 用多尺度层注意力进行甲骨文识别
11. [Beyond Single Character: Evaluating MLLMs for Sentence-Level Oracle Bone Inscription Understanding](/20251130-20261129-starter-oracle-bones/2606.31169v1-beyond-single-character-evaluating-mllms-for-sentence-level-oracle-bone-inscription-understanding)（`Arxiv2606` · 9.0分）
   - 超越单字：评估多模态大语言模型在句子级甲骨文理解中的能力
   - 甲骨文句级理解的多模态评测基准
12. [OracleAnalyser: Analysing Implicit Semantics of Oracle Bone Scripts through MLLMs with Post-training](/20251130-20261129-starter-oracle-bones/2606.25906v1-oracleanalyser-analysing-implicit-semantics-of-oracle-bone-scripts-through-mllms-with-post-training)（`Arxiv2606` · 10.0分）
   - OracleAnalyser：通过后训练的多模态大语言模型分析甲骨文的隐含语义
   - 基于多模态大模型后训练的甲骨文隐含语义分析框架
13. [Enhancing Multimodal Large Language Models for Ancient Chinese Character Evolution Analysis via Glyph-Driven Fine-Tuning](/20251130-20261129-starter-oracle-bones/2604.11299v1-enhancing-multimodal-large-language-models-for-ancient-chinese-character-evolution-analysis-via-glyph-driven-fine-tuning)（`Arxiv2604` · 9.0分）
   - 基于字形驱动微调增强多模态大语言模型的古汉字演变分析能力
   - 多模态大模型结合字形驱动微调分析古汉字
14. [Specializing Large Models for Oracle Bone Script Interpretation via Component-Grounded Multimodal Knowledge Augmentation](/20251130-20261129-starter-oracle-bones/2604.06711v1-specializing-large-models-for-oracle-bone-script-interpretation-via-component-grounded-multimodal-knowledge-augmentation)（`Arxiv2604` · 10.0分）
   - 基于构件锚定的多模态知识增强：面向甲骨文释读的大模型专业化
   - 基于组件grounding的多模态甲骨文释读框架
15. [Decoding Ancient Oracle Bone Script via Generative Dictionary Retrieval](/20251130-20261129-starter-oracle-bones/2604.09668v1-decoding-ancient-oracle-bone-script-via-generative-dictionary-retrieval)（`Arxiv2604` · 10.0分）
   - 基于生成式字典检索的甲骨文破译
   - 将甲骨文释读重构为生成式字典检索
16. [Towards Computational Chinese Paleography](/20251130-20261129-starter-oracle-bones/2601.06753v2-towards-computational-chinese-paleography)（`Arxiv2601` · 9.0分）
   - 迈向计算中国古文字学
   - 系统梳理甲骨文等古文字计算化流程直至自动释读
17. [BIRD: Bronze Inscription Restoration and Dating](/conference/emnlp-2025/anthology-2025emnlp-main1073-bird-bronze-inscription-restoration-and-dating)（`EMNLP25` · 8.0分）
   - BIRD：青铜器铭文复原与断代
   - 基于字形感知建模的古代中国青铜铭文复原与断代
18. [CalligraphicOCR for Chinese Calligraphy Recognition](/conference/emnlp-2025/anthology-2025emnlp-main245-calligraphicocr-for-chinese-calligraphy-recognition)（`EMNLP25` · 8.0分）
   - 面向中国书法识别的CalligraphicOCR
   - 面向古文字图像的中文书法端到端识别
19. [Does the Voynich Manuscript Mean Anything? Calibrated Tests Find Little Trace of Language](/20251130-20261129-starter-oracle-bones/2610.34499v1-does-the-voynich-manuscript-mean-anything-calibrated-tests-find-little-trace-of-language)（`Arxiv2610` · 8.0分）
   - 《伏尼契手稿》有意义吗？校准检验几乎未发现语言痕迹
   - 用校准统计检验判断未解读文字是否承载语言
20. [From Global Alignment to Local Grounding: Zero-Shot Chinese Character Recognition with Radical Verification](/20251130-20261129-starter-oracle-bones/2610.09449v1-from-global-alignment-to-local-grounding-zero-shot-chinese-character-recognition-with-radical-verification)（`Arxiv2610` · 8.0分）
   - 从全局对齐到局部定位：基于部首验证的零样本汉字识别
   - 基于部首定位的零样本汉字识别
21. [InscriptionOCR: A Dataset and Method for Understanding Inscriptions](/20251130-20261129-starter-oracle-bones/2610.09439v1-inscriptionocr-a-dataset-and-method-for-understanding-inscriptions)（`Arxiv2610` · 8.0分）
   - InscriptionOCR：用于理解铭文的数据集与方法
   - 面向古代铭文图像识别与理解的端到端框架与数据集
22. [Zero-Shot SAM2 Segmentation and Vision Transformer-Based Recognition of Elamite Cuneiform Symbols from Degraded Tablet Images](/20251130-20261129-starter-oracle-bones/2608.18544v1-zero-shot-sam2-segmentation-and-vision-transformer-based-recognition-of-elamite-cuneiform-symbols-from-degraded-tablet-images)（`Arxiv2608` · 8.0分）
   - 基于零样本 SAM2 分割与视觉 Transformer 的退化泥板图像中埃兰楔形文字符号识别
   - 分割引导的ViT识别退化古楔形文字符号
23. [Logographic Character Visual Pretraining via Semantic-based Contrastive Learning](/20251130-20261129-starter-oracle-bones/2608.00096v1-logographic-character-visual-pretraining-via-semantic-based-contrastive-learning)（`Arxiv2608` · 8.0分）
   - 基于语义对比学习的表意文字字符视觉预训练
   - 基于多模态对比预训练的表意汉字识别
24. [A Text Recognition Dataset from Sahidic Coptic Ancient Manuscripts](/20251130-20261129-starter-oracle-bones/2606.15987v2-a-text-recognition-dataset-from-sahidic-coptic-ancient-manuscripts)（`Arxiv2606` · 8.0分）
   - 一个源自萨希德科普特语古代手稿的文本识别数据集
   - 面向稀有文字古代科普特手稿的文本识别数据集
25. [Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters](/20251130-20261129-starter-oracle-bones/2605.11960v1-chronicles-ocr-a-cross-temporal-perception-benchmark-for-the-evolutionary-trajectory-of-chinese-characters)（`Arxiv2605` · 8.0分）
   - Chronicles-OCR：面向汉字演化轨迹的跨时序感知基准
   - 评估视觉大模型跨时代汉字感知能力的基准
26. [AMR-CCR: Anchored Modular Retrieval for Continual Chinese Character Recognition](/20251130-20261129-starter-oracle-bones/2603.07497v1-amr-ccr-anchored-modular-retrieval-for-continual-chinese-character-recognition)（`Arxiv2603` · 8.0分）
   - AMR-CCR：用于持续汉字识别的锚定模块化检索
   - 面向古汉字的持续类别增量识别方法
27. [Contrastive-to-Self-Supervised: A Two-Stage Framework for Script Similarity Learning](/20251130-20261129-starter-oracle-bones/2603.06180v1-contrastive-to-self-supervised-a-two-stage-framework-for-script-similarity-learning)（`Arxiv2603` · 8.0分）
   - 从对比学习到自监督：一种文字系统相似性学习的双阶段框架
   - 面向古代文字系统计算比较的字形与文字相似性学习
28. [AncientBench: Towards Comprehensive Evaluation on Excavated and Transmitted Chinese Corpora](/20251130-20261129-starter-oracle-bones/2512.17756v1-ancientbench-towards-comprehensive-evaluation-on-excavated-and-transmitted-chinese-corpora)（`Arxiv2512` · 8.0分）
   - AncientBench：面向出土与传世中文语料的综合评估
   - 评估大模型对出土文献古文字理解能力的基准

### 速读区（22 篇）

1. [Interactive System for Reducing Error Propagation in Multi-Stage Ancient Egyptian Text Analysis](/conference/ijcai-2026/ijcai-2026-965-interactive-system-for-reducing-error-propagation-in-multi-stage-ancient-egyptian-text-analysis)（`IJCAI26` · 7.0分）
   - 用于减少多阶段古埃及文本分析中错误传播的交互式系统
   - 面向古埃及圣书体的图像到文本流水线并支持逐步修正
2. [An Exemplar-based Framework for Chinese Text Recognition](/conference/aaai-2025/aaai-2025-33184-an-exemplar-based-framework-for-chinese-text-recognition)（`AAAI25` · 7.0分）
   - 一种基于示例的中文文本识别框架
   - 面向文档与场景图像的中文字符识别
3. [ProtoSnap: Prototype Alignment For Cuneiform Signs](/conference/iclr-2025/openreview-iclr-2025-xhtirksqv6-protosnap-prototype-alignment-for-cuneiform-signs)（`ICLR25` · 7.0分）
   - ProtoSnap：面向楔形文字符号的原型对齐
   - 用无监督计算模型分析古代楔形文字符号结构
4. [CHURRO: Making History Readable with an Open-Weight Large Vision-Language Model for High-Accuracy, Low-Cost Historical Text Recognition](/conference/emnlp-2025/anthology-2025emnlp-main1763-churro-making-history-readable-with-an-open-weight-large-vision-language-model-for-high-accuracy-low-cost-historical-text-recognition)（`EMNLP25` · 7.0分）
   - CHURRO：利用开放权重大型视觉语言模型实现高精度、低成本的历史文本识别，让历史变得可读
   - 面向多文字历史文献识别的开源视觉语言模型
5. [ATHAAR: A Medieval Scientific Arabic Manuscript Dataset for Handwritten Text Recognition](/20251130-20261129-starter-oracle-bones/2611.08091v1-athaar-a-medieval-scientific-arabic-manuscript-dataset-for-handwritten-text-recognition)（`Arxiv2611` · 7.0分）
   - ATHAAR：一个用于手写文本识别的中世纪科学阿拉伯语手稿数据集
   - 面向中世纪阿拉伯科学手稿的视觉语言模型手写识别数据集
6. [Reconstruction of Geometric and Structural Aspects of Undeciphered Messages by Information-theoretic Methods](/20251130-20261129-starter-oracle-bones/2610.08861v1-reconstruction-of-geometric-and-structural-aspects-of-undeciphered-messages-by-information-theoretic-methods)（`Arxiv2610` · 7.0分）
   - 基于信息论方法重建未解读讯息的几何与结构特征
   - 未解读古文字的计算释读
7. [Evaluating Hierarchy-Aware Deep Learning for the Recognition of Tironian Notes](/20251130-20261129-starter-oracle-bones/2609.35277v1-evaluating-hierarchy-aware-deep-learning-for-the-recognition-of-tironian-notes)（`Arxiv2609` · 7.0分）
   - 评估用于提洛尼亚符号识别的层次感知深度学习
   - 面向历史提罗尼亚符号的层次感知深度识别
8. [Unsupervised Domain Adaptation for Symbol Spotting in Historical Encrypted Manuscripts](/20251130-20261129-starter-oracle-bones/2609.07159v1-unsupervised-domain-adaptation-for-symbol-spotting-in-historical-encrypted-manuscripts)（`Arxiv2609` · 7.0分）
   - 无监督域适应用于历史加密手稿中的符号定位
   - 通过符号定位实现历史加密手稿的计算释读
9. [SAGE: From Direct Answering to Evidence-Grounded Inference for Chinese Ancient Document Understanding](/20251130-20261129-starter-oracle-bones/2608.24011v1-sage-from-direct-answering-to-evidence-grounded-inference-for-chinese-ancient-document-understanding)（`Arxiv2608` · 7.0分）
   - SAGE：从直接回答到基于证据的推理，面向中文古籍文献理解
   - 面向中文古籍理解的证据支撑多智能体视觉语言模型框架
10. [TongGuOCR: A Layout-Aware and Token-Augmented OCR Framework for Chinese Historical Documents](/20251130-20261129-starter-oracle-bones/2608.07917v1-tongguocr-a-layout-aware-and-token-augmented-ocr-framework-for-chinese-historical-documents)（`Arxiv2608` · 7.0分）
   - TongGuOCR：一种面向中文历史文献的布局感知与词元增强OCR框架
   - 面向中文历史文献的版面感知词元增强OCR
11. [EpiSAM: Character Segmentation in Challenging Stone Inscriptions](/20251130-20261129-starter-oracle-bones/2606.28859v1-episam-character-segmentation-in-challenging-stone-inscriptions)（`Arxiv2606` · 7.0分）
   - EpiSAM：面向复杂石碑铭文的字符分割
   - 提示引导Transformer用于石刻碑文字符分割
12. [Learning Diachronic Representations of Ancient Greek Letterforms](/20251130-20261129-starter-oracle-bones/2606.24984v1-learning-diachronic-representations-of-ancient-greek-letterforms)（`Arxiv2606` · 7.0分）
   - 古希腊字母字形的历时表征学习
   - 基于历时表征的古希腊字形识别
13. [Automated sign detection across the Electronic Babylonian Library: A large-scale dataset and end-to-end cuneiform OCR pipeline](/20251130-20261129-starter-oracle-bones/2606.22608v1-automated-sign-detection-across-the-electronic-babylonian-library-a-large-scale-dataset-and-end-to-end-cuneiform-ocr-pipeline)（`Arxiv2606` · 7.0分）
   - 面向电子巴比伦图书馆的自动符号检测：大规模数据集与端到端楔形文字OCR流水线
   - 面向释读的端到端楔形文字OCR流程
14. [Zero-Shot Chinese Character Recognition via Global-Local Dual-Branch Alignment and Hierarchical Inference](/20251130-20261129-starter-oracle-bones/2605.08814v1-zero-shot-chinese-character-recognition-via-global-local-dual-branch-alignment-and-hierarchical-inference)（`Arxiv2605` · 7.0分）
   - 基于全局-局部双分支对齐与层次化推理的零样本汉字识别
   - 基于IDS构件对齐的零样本汉字识别
15. [Curation of a Palaeohispanic Dataset for Machine Learning](/20251130-20261129-starter-oracle-bones/2604.13070v1-curation-of-a-palaeohispanic-dataset-for-machine-learning)（`Arxiv2604` · 7.0分）
   - 面向机器学习的古伊比利亚半岛语言数据集整理
   - 支持古文字计算释读的古伊比利亚结构化数据集
16. [Structure-Aware Text Recognition for Ancient Greek Critical Editions](/20251130-20261129-starter-oracle-bones/2603.02803v3-structure-aware-text-recognition-for-ancient-greek-critical-editions)（`Arxiv2603` · 7.0分）
   - 面向古希腊校勘本的结构感知文本识别
   - 用视觉语言模型对古希腊学术文本进行结构感知识别
17. [Enabling Stroke-Level Structural Analysis of Hieroglyphic Scripts without Language-Specific Priors](/20251130-20261129-starter-oracle-bones/2601.05508v2-enabling-stroke-level-structural-analysis-of-hieroglyphic-scripts-without-language-specific-priors)（`Arxiv2601` · 7.0分）
   - 实现无需语言特定先验的象形文字笔画级结构分析
   - 面向象形文字的多模态笔画级结构分析
18. [The OCR-PT-CT Project: Semi-Automatic Recognition of Ancient Egyptian Hieroglyphs Based on Metric Learning](/20251130-20261129-starter-oracle-bones/2512.24197v1-the-ocr-pt-ct-project-semi-automatic-recognition-of-ancient-egyptian-hieroglyphs-based-on-metric-learning)（`Arxiv2512` · 7.0分）
   - OCR-PT-CT项目：基于度量学习的古埃及象形文字半自动识别
   - 基于度量学习从图像半自动识别圣书体字形
19. [HieroGlyphTranslator: Automatic Recognition and Translation of Egyptian Hieroglyphs to English](/20251130-20261129-starter-oracle-bones/2512.03817v1-hieroglyphtranslator-automatic-recognition-and-translation-of-egyptian-hieroglyphs-to-english)（`Arxiv2512` · 7.0分）
   - HieroGlyphTranslator：古埃及象形文字到英语的自动识别与翻译
   - 从图像自动识别并翻译古代圣书体文字
20. [NusaAksara: A Multimodal and Multilingual Benchmark for Preserving Indonesian Indigenous Scripts](/conference/acl-2025/anthology-2025acl-long1377-nusaaksara-a-multimodal-and-multilingual-benchmark-for-preserving-indonesian-indigenous-scripts)（`ACL25` · 6.0分）
   - NusaAksara：一个用于保护印度尼西亚本土文字的多模态多语言基准
   - 包含OCR与转写任务的原住民文字多模态基准
21. [Exploiting Phonetics and Glyph Representation at Radical-level for Classical Chinese Understanding](/conference/acl-2025/anthology-2025findings-acl1173-exploiting-phonetics-and-glyph-representation-at-radical-level-for-classical-chinese-understanding)（`ACL25` · 6.0分）
   - 利用部首级语音与字形表示提升古汉语理解
   - 部首级语音与字形特征用于解读汉字语义
22. [Time Travel: A Comprehensive Benchmark to Evaluate LMMs on Historical and Cultural Artifacts](/conference/acl-2025/anthology-2025findings-acl1211-time-travel-a-comprehensive-benchmark-to-evaluate-lmms-on-historical-and-cultural-artifacts)（`ACL25` · 6.0分）
   - Time Travel：评估大型多模态模型在历史文化文物上的综合基准
   - 评估大模型理解手稿、艺术品与铭文的基准
