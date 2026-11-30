---
title: "OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?"
title_zh: OBI-Bench：大型多模态模型能否助力甲骨文研究？
authors: "Zijian Chen, tingzhu chen, Wenjun Zhang, Guangtao Zhai"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/ff7bf6014f7826da531aa50f4538ee19-Paper-Conference.pdf"
tags: ["query:oracle-bones"]
score: 10.0
evidence: 评测多模态大模型甲骨文识别与释读能力的基准
tldr: "甲骨文研究需要专家级领域知识与细致认知，而多模态大模型能否胜任尚缺乏系统评测。作者构建OBI-Bench，收集5,523张来源多样的图像，涵盖原始甲骨、拓片、残片、单字与摹本等多种形态，覆盖识别、缀合、分类、检索与释读五类核心任务。基准评测显示现有大型多模态模型在多项任务上仍与专家水平存在明显差距。该工作为甲骨文智能释读研究提供了统一、可复现的评价基础。"
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-hl5jone2oh
canonical_id: "work:541cee6a4facc7be1c7cbe3c"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/ff7bf6014f7826da531aa50f4538ee19-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/ff7bf6014f7826da531aa50f4538ee19-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 4075, \"height\": 2040}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 3894, \"height\": 1212}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-003.webp\", \"caption\": \"\", \"page\": 8, \"index\": 3, \"width\": 2893, \"height\": 2031}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-004.webp\", \"caption\": \"\", \"page\": 9, \"index\": 4, \"width\": 4810, \"height\": 1854}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-005.webp\", \"caption\": \"\", \"page\": 16, \"index\": 5, \"width\": 1904, \"height\": 973}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-006.webp\", \"caption\": \"\", \"page\": 17, \"index\": 6, \"width\": 3840, \"height\": 1536}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-007.webp\", \"caption\": \"\", \"page\": 19, \"index\": 7, \"width\": 2729, \"height\": 2049}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-008.webp\", \"caption\": \"\", \"page\": 19, \"index\": 8, \"width\": 2791, \"height\": 1078}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-009.webp\", \"caption\": \"\", \"page\": 20, \"index\": 9, \"width\": 2604, \"height\": 2383}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-010.webp\", \"caption\": \"\", \"page\": 21, \"index\": 10, \"width\": 3498, \"height\": 2185}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-011.webp\", \"caption\": \"\", \"page\": 21, \"index\": 11, \"width\": 3527, \"height\": 2412}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-012.webp\", \"caption\": \"\", \"page\": 24, \"index\": 12, \"width\": 1708, \"height\": 663}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-013.webp\", \"caption\": \"\", \"page\": 25, \"index\": 13, \"width\": 4736, \"height\": 2071}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-014.webp\", \"caption\": \"\", \"page\": 27, \"index\": 14, \"width\": 3813, \"height\": 5317}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-015.webp\", \"caption\": \"\", \"page\": 28, \"index\": 15, \"width\": 3814, \"height\": 5256}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-016.webp\", \"caption\": \"\", \"page\": 29, \"index\": 16, \"width\": 3817, \"height\": 5788}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-017.webp\", \"caption\": \"\", \"page\": 30, \"index\": 17, \"width\": 3827, \"height\": 5764}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hl5jone2oh/fig-018.webp\", \"caption\": \"\", \"page\": 31, \"index\": 18, \"width\": 3914, \"height\": 5450}]"
motivation: 多模态大模型能否胜任甲骨文研究缺乏系统评测，现有基准未覆盖完整研究流程。
method: "构建包含5,523张多源图像、覆盖识别、缀合、分类、检索与释读五类任务的OBI-Bench基准。"
result: 系统评测显示大型多模态模型在专家级甲骨文任务上仍存在明显能力差距。
conclusion: 为甲骨文智能释读建立了统一评测标准，并指明多模态模型改进的方向。
---

## 摘要
我们提出 OBI-Bench，一个整体性基准，旨在系统评估大型多模态模型（LMMs）在需要专家级领域知识和审慎认知的甲骨文（OBI）全流程处理任务上的表现。OBI-Bench 包含 5,523 张精心收集、来源多样的图像，涵盖五个关键领域问题：识别、缀合、分类、检索和释读。这些图像跨越数百年的考古发现与一线学者多年的研究，涵盖从出土到整合过程中的多阶段字形外观，例如原始甲骨、墨拓、甲骨碎片、裁剪出的单个字符以及手工摹写字符。与现有基准不同，OBI-Bench 聚焦于结合甲骨文特定知识的高级视觉感知与推理，挑战 LMMs 完成类似专家所面对的任务。对 6 个专有 LMMs 和 17 个开源 LMMs 的评估凸显了 OBI-Bench 带来的重大挑战与要求。即使是 GPT-4o、Gemini 1.5 Pro 和 Qwen-VL-Max 的最新版本，在一些细粒度感知任务上仍远不及普通公众水平的人类。然而，它们在释读任务上的表现与未经训练的人类相当，表明其在提供新的解释视角和生成创造性猜测方面具有显著能力。我们希望 OBI-Bench 能促进社区面向古代语言研究开发领域特定的多模态基础模型，并进一步深入发掘和增强 LMMs 这些尚未开发的潜力。

## Abstract
We introduce OBI-Bench, a holistic benchmark crafted to systematically evaluate large multi-modal models (LMMs) on whole-process oracle bone inscriptions (OBI) processing tasks demanding expert-level domain knowledge and deliberate cognition. OBI-Bench includes 5,523 meticulously collected diverse-sourced images, covering five key domain problems: recognition, rejoining, classification, retrieval, and deciphering. These images span centuries of archaeological findings and years of research by front-line scholars, comprising multi-stage font appearances from excavation to synthesis, such as original oracle bone, inked rubbings, oracle bone fragments, cropped single characters, and handprinted characters. Unlike existing benchmarks, OBI-Bench focuses on advanced visual perception and reasoning with OBI-specific knowledge, challenging LMMs to perform tasks akin to those faced by experts. The evaluation of 6 proprietary LMMs as well as 17 open-source LMMs highlights the substantial challenges and demands posed by OBI-Bench. Even the latest versions of GPT-4o, Gemini 1.5 Pro, and Qwen-VL-Max are still far from public-level humans in some fine-grained perception tasks. However, they perform at a level comparable to untrained humans in deciphering tasks, indicating remarkable capabilities in offering new interpretative perspectives and generating creative guesses. We hope OBI-Bench can facilitate the community to develop domain-specific multi-modal foundation models towards ancient language research and delve deeper to discover and enhance these untapped potentials of LMMs.

---

## 论文详细总结（自动生成）

# OBI-Bench 论文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：甲骨文（OBI）是公元前 1400–1100 年晚商时期占卜与祭祀的记录，也是最早的汉字书写系统证据（UNESCO, 2017）。从出土到释读，甲骨文研究长期面临五类核心难题：
  - **识别**：甲骨埋藏数千年后易侵蚀、碎裂，需从散乱残片或拓片中定位字符，以支持数字化存档。
  - **缀合**：将破碎甲骨拼接复原，是后续研究的前提，但传统流程耗时且高度专业化。
  - **分类**：甲骨字形风格多变，真实拓片含断笔、裂边、纺锤形噪声等干扰，难以准确归类。
  - **检索**：构建大规模甲骨数据库的核心环节，难点在于区分字符的类间与类内差异。
  - **释读**：已出土甲骨中过半仍未破译；传统方法依赖历史语言学与考古语境，且许多字形含义随文化变迁已无法与现代汉字一一对应，同时缺乏完整语料库与甲骨文编码体系。
- **核心问题**：大型多模态模型（LMMs）具备强大的视觉感知、理解与推理能力，但其在细粒度感知与高层认知（即甲骨文这类需要专家知识的任务）上的能力尚不明确。论文提出关键问题：**LMMs 能否助力甲骨文研究？**
- **整体含义**：现有 LMM 基准（如 MMBench、SEED-Bench、MMMU 等）面向通用能力或通用场景，缺乏针对甲骨文全流程任务的系统评测。OBI-Bench 是首个面向甲骨文全流程的综合基准，旨在厘清 LMMs 的能力边界、优势与局限，推动面向古代语言研究的领域特定多模态基础模型发展。

## 2. 方法论

### 核心思想
- 围绕甲骨文研究的五大实际任务（识别、缀合、分类、检索、释读），构建 **5,523 个 (图像 I, 问题 Q, 答案 A) 三元组**，形成甲骨文领域首个视觉问答（VQA）测试基准。
- 确立两条评估原则：
  - **任务导向感知**：LMM 应像甲骨文专家一样准确完成五类任务（如识别任务中框出每个字符位置，释读任务中给出合理解释）。
  - **从出土到合成的跨度**：LMM 应能处理五种甲骨文形态（原始甲骨、墨拓、甲骨碎片、裁剪单字、手工摹写），并对同一任务内的外观或结构变体具备适应性。

### 两个评估维度（象限）
- **轴 1：粗粒度感知 → 细粒度感知**。粗粒度关注甲骨文的基本形态、主题或整体结构（区别于其他符号）；细粒度涉及细微特征、数量、空间位置，并反映高层认知能力（领域专业知识与跨学科推理）。
- **轴 2：出土 → 合成**。覆盖从原始甲骨、人工拓片、图像裁剪，到手写或生成模型合成的伪甲骨字符等不同处理阶段。

### 四种问题类型
- **What 问题**：全局粗粒度感知（如“图中是什么？”）或开放式释读（如“该甲骨文字的含义是什么？”），考察综合视觉理解与知识整合。
- **Yes-or-No 问题**：二值判断，降低答案歧义，贴近任务目标。
- **How 问题**：在 Yes-or-No 基础上进一步量化（如“图中有多少个甲骨文字？”“这两个字符属于同一类的概率是多少？”），获得定量预测。
- **Where 问题**：仅用于识别任务，要求以 `[xmin, ymin, xmax, ymax]` 格式返回每个字符的边界框，考察像素级定位能力。

### 数据构建与专家参与
- 从 11 个来源数据集采样 5,523 张图像（见第 3 节）。
- 由于缺乏公开的真实甲骨识别数据集与缀合数据集，论文自建两个数据集：
  - **O2BR**：800 张原始甲骨图像、4,211 个字符级边界框；图像来自中央研究院历史语言研究所开放博物馆（CC 许可），由 2 名有甲骨研究背景的研究生筛选，2 名领域专家用 LabelImg 标注，1 名资深甲骨学者校对裁决。
  - **OBI-rejoin**：200 个完整甲骨（原始与墨拓两种形态）、483 个可缀合碎片；来源为中国社会科学院先秦史研究室官网，3 名领域专家与 1 名资深学者参与，通过人工“撕开”完整图版模拟真实断裂，并进行双重检查。
- 3 名领域专家与 1 名资深甲骨学者参与 O2BR、OBI-rejoin 的标注及所有源数据集的采样过程。

### 评估指标
- **识别**：What 用句向量余弦相似度（Sentence-Transformers + all-MiniLM-L6-v2，384 维）；Yes-or-No 用准确率；How 用平均相对误差（MRE）：
  $$\text{MRE}=\frac{1}{N}\sum_{i=1}^{N}\frac{|C_i^{truth}-C_i^{pred}|}{C_i^{truth}}$$
  Where 用平均交并比（mIoU）。
- **缀合**：Yes-or-No 与 How 两种查询，报告 Acc@1/Acc@5/Acc@10。
- **分类**：Yes-or-No（Acc@1、Acc@5）与 How（概率输出）两种查询形式。
- **检索**：Yes-or-No 场景用 mAP@|Yes|（|Yes| 为回答“Yes”的数量）；How 场景用 Recall@1/3/10 与 mAP@5。
- **释读**：将模型生成的英文解释与专家标注的黄金描述做 BERTScore 计算（上下文嵌入 + 余弦相似度匹配）。

## 3. 实验设计

### 数据集与场景（11 个来源）
| 任务 | 数据集 | 类型 | 采样量 | 平均分辨率 |
|---|---|---|---|---|
| 识别 | YinQiWenYuandetection | 墨拓碎片 | 2,000 | 435×538 |
| 识别 | O2BR（自建） | 原始甲骨碎片 | 800 | 1529×1192 |
| 缀合 | OBI-rejoin（自建） | 混合碎片 | 483 | 265×313 |
| 分类 | HWOBC | 手写摹本 | 500 | 400×400 |
| 分类 | Oracle-50K | 手写摹本 | 500 | 50×50 |
| 分类 | OBI125 | 裁剪单字 | 500 | 77×135 |
| 检索 | OBC306 | 裁剪单字 | 500 | 68×111 |
| 检索 | OBI-IJDH | 裁剪单字 | 100 | 60×91 |
| 释读 | EVOBC | 手写摹本 | 50 | 207×212 |
| 释读 | OBI Component 20 | 手写摹本 | 50 | 66×64 |
| 释读 | HUST-OBS | 手写摹本 | 40 | 112×172 |

### 各任务实验设置
- **识别**：两种图像来源（原始甲骨 O2BR、墨拓 YinQiWenYuandetection）× 四种查询（What / Yes-or-No / How / Where）。
- **缀合**：两种查询（Yes-or-No 绝对判断、How 概率输出），因并非所有 LMM 原生支持多图输入，缩减了评估模型数量。
- **分类**：三个数据集 × 两种查询；另设类别数 {10, 20, 30, 50, 100} 的混合来源变规模实验（选取 InternVL2-8B/40B/76B、GPT-4V）。
- **检索**：OBC306 与 OBI-IJDH，每个测试集一半图像作为干扰项，多轮查询。
- **释读**：四个场景——(1) 按字频分三层（Tier-1: F≥500；Tier-2: 100≤F≤500；Tier-3: 10≤F≤100），共 40 字；(2) 象形字 28 个；(3) 会意字 22 个；(4) 10 个不同部首及其各 5 个结构变体。
- **人类基线**：5 名无古汉语背景的中国大学生代表“公众水平”，参与识别与释读任务；采用 5 轮平均策略缓解 LMM 输出波动。

### 对比方法
- **6 个专有 LMMs**：Gemini 1.5 Pro、Gemini 1.5 Flash、GPT-4V、GPT-4o (0806)、Qwen-VL-Max (0809)、GLM-4V。
- **17 个开源 LMMs**：xGen-MM (4B)、mPLUG-Owl3 (Qwen2-7B)、MiniCPM-V 2.6、Moondream2、InternVL2-Llama3-76B、InternVL2-40B、InternVL2-8B、GLM-4V-9B、CogVLM2-Llama3-19B、LLaVA-NeXT (Qwen1.5-72B / Llama3-8B)、IDEFICS-2-8B、DeepSeek-VL、InternLM-XComposer2-VL、LLaVA-v1.5 (13B / 7B)、Qwen-VL。
- 全部在 **zero-shot** 设置下评估。

### 额外分析实验
- **提示工程消融**：角色设定（Role）与案例指令（Case）对释读的影响（Gemini 1.5 Pro、GPT-4o、Qwen-VL-Max、GLM-4V）。
- **图像质量分析**：用 NIMA 与 CNNIQA 两个 IQA 指标比较 HWOBC、Oracle-50k、OBI125 的图像质量，解释分类性能差异。
- **判断偏差分析**：构建 1,000 张 OBI 与非 OBI 各半的混合测试集，重新评估 Yes-or-No 准确率。
- **文化偏差分析**：按第一作者所属机构将模型分为中国（12 个）与美国（11 个）两组，比较平均排名。
- **定性分析**：对 5 个真实未释读甲骨字符展示 7 个代表性 LMM 的释读结果。

## 4. 资源与算力

- **论文未明确说明**所使用的 GPU 型号、数量、训练时长或推理算力规模。
- 该工作本质上是**评估型基准**，不涉及模型训练；但即便对于推理评估，文中也未报告硬件配置、推理总时长或 API 调用成本等资源信息。
- 可间接获知的人力投入：O2BR 与 OBI-rejoin 标注各耗时约一周以上；主观实验 5 名被试平均每人投入 14.8 小时，整体历时超过一周。

## 5. 实验数量与充分性

### 实验规模
- **5 大任务**，共覆盖 **11 个数据集**、**23 个 LMMs**、**4 种问题类型**，总计约 **5,523 个 VQA 样本**。
- 分任务看：
  - 识别：2 数据集 × 4 查询 = 8 组主实验，另有判断偏差混合集实验（表 10）。
  - 缀合：2 种查询 × 3 个 Acc@k 指标。
  - 分类：3 数据集 × 2 查询 + 5 种类别数的变规模实验（图 3）。
  - 检索：2 数据集 × 2 查询 × 多指标。
  - 释读：4 个场景（字频、象形、会意、部首）× 23 模型 + 提示工程消融（4 模型 × 3 设置）。
  - 另有图像质量分析、文化偏差排名分析、定性案例对比。

### 充分性与公平性评估
- **优点**：
  - 任务覆盖全面，从感知到认知、从出土到合成，维度设计较为系统。
  - 同时纳入专有与开源模型，模型版本较新（截至 2024 年 8 月），并标注具体版本号（如 GPT-4o ver. 0806），可复现性较好。
  - 引入人类基线，使模型表现有参照系。
  - 采用 5 轮平均策略缓解输出随机性；对 Yes-or-No 的答案偏好偏差做了专门检验（表 10），体现对评测偏差的警觉。
  - 提示工程消融、图像质量分析等补充实验增强了解释力。
- **不足**：
  - 部分任务样本量偏小：释读任务仅 140 个字符，缀合仅 483 个碎片，自建数据集规模有限，统计显著性存疑。
  - 缀合任务因多图输入支持问题缩减了评估模型数量，模型间可比性受影响。
  - 人类基线仅 5 名无古汉语背景学生，且仅覆盖识别与释读两任务，不能代表专家水平，也不能覆盖全部任务。
  - 释读的黄金描述与 What 类问题的参考答案涉及主观判断，BERTScore 与句向量相似度对“创造性但不同表述”的答案可能不公平。
  - 未报告多次运行的方差或置信区间。

## 6. 主要结论与发现

- **识别**：
  - 粗粒度 What 查询中 GPT-4o 表现最佳（O2BR 0.6114，YinQiWen 0.3734），专有模型平均比开源模型高约 12.4%；同系列模型随语言主干参数量增大而提升。
  - Yes-or-No 查询下多数模型接近 100% 正确，但 GLM-4V 系列仅约 34.34%，疑为答案偏好偏差；在 OBI/非 OBI 混合集上 GLM-4V 提升明显。
  - 计数（How）任务中 GLM-4V 与 InternVL2-Llama3-76B 分别在各自组内最佳，但多个模型出现 >50 或重复的异常值，导致 MRE 偏大。
  - 定位（Where）任务所有模型一致表现很差；Gemini 1.5 Pro 凭借坐标返回功能显著领先（仍比 GPT-4V/4o 高两个数量级），但整体远不可用于字符级定位，与人类差距巨大。
- **缀合**：
  - GPT-4o 与 InternVL2-Llama3-76B 分别为专有/开源组最佳；专有模型在 How（概率）查询下明显优于 Yes-or-No（绝对）查询。
  - GPT-4o 与 Gemini 1.5 Pro 的 Acc@10 超过 76%（平均 77.57%），说明 LMM 可用于缩小候选碎片范围。
  - 开源模型整体远不可用（Acc@1/5/10 平均仅 3.85%/11.39%/18.65%），且不同指标下排名波动大。
  - 参数量大致与性能正相关，同规模下新模型更优。
- **分类**：
  - HWOBC 与 Oracle-50k 上的准确率明显高于 OBI125（GPT-4o 在 Yes-or-No 下分别高 16.4% 与 19.2%），归因于图像质量（NIMA/CNNIQA 验证手写摹本更清晰）。
  - Yes-or-No 与 How 查询间存在显著性能差异，说明答案形式与任务特定指标设计的重要性。
  - Gemini 1.5 系列在 Acc@1/Acc@5 上接近甚至达到约 90%/100%，证明 LMM 可用于甲骨文图像的初步分类。
  - 类别数增加时准确率下降；大参数量模型（InternVL2-76B、GPT-4V）退化更缓、鲁棒性更好。
- **检索**：
  - 多数专有模型能较好检索相关甲骨内容（GLM-4V 除外，Recall@1 平均落后其他五者 40.48%）。
  - OBI-IJDH 上扩展到 10 个候选时，所有专有模型及超 63.6% 开源模型可完美召回；OBC306 上性能骤降，归因于裁剪拓片的断笔、裂边、纺锤形及密集白区等失真，说明需图像增强预处理。
  - 大参数量模型与 How 查询表现更优。
- **释读**：
  - 字频越高释读越好（Tier-1/2/3 平均 BERTScore：0.1905/0.1898/0.1791）。
  - 象形字优于会意字（0.2012 > 0.1837），揭示 LMM 的释读机制偏向在字形结构与实物间建立视觉联想。
  - 部首变体子集表现最差（0.1636），说明 LMM 难以区分组件级变体。
  - 专有模型平均比开源模型高 145.9%；GPT-4o、GPT-4V、Gemini 1.5 Pro 在部分场景接近或超过公众水平人类。
  - InternLM-XComposer2-VL 在开源模型中排名第一，甚至超过参数量数倍于它的 InternVL2 系列，推测与训练数据匹配度有关。
  - LLaVA-NeXT 与 LLaVA-v1.5 出现高度重复的无意义输出，释读表现差。
- **提示工程**：加入角色设定与案例指令后，Gemini 1.5 Pro、GPT-4o、Qwen-VL-Max、GLM-4V 的释读平均提升约 2.02%、0.40%、8.50%、5.21%。
- **文化偏差**：按模型来源国分组比较，文化差异未显著影响整体表现；中国来源模型整体仍略落后于美国来源模型。

## 7. 优点

- **首个甲骨文全流程综合基准**：覆盖识别、缀合、分类、检索、释读五大真实研究任务，而非孤立的单一任务，贴近甲骨文学者实际工作流。
- **多源、多阶段图像覆盖**：5,523 张图像横跨原始甲骨、墨拓、碎片、裁剪单字、手写摹本，涵盖从出土到人工/生成合成的完整形态谱系，评估更贴近真实场景。
- **自建两个填补空白的数据集**：O2BR（首个公开的原始甲骨字符级定位数据集）与 OBI-rejoin（首个开源的甲骨缀合数据集），对社区有独立价值。
- **专家深度参与**：3 名领域专家 + 1 名资深学者参与标注、采样与校对，并有分歧裁决机制，保证数据质量。
- **问题类型设计有层次**：What / Yes-or-No / How / Where 四种查询从粗到细，兼顾定性理解、二值判断、定量估计与像素级定位，能区分模型不同粒度的能力。
- **引入人类基线**：以公众水平人类为参照，直观揭示“模型在哪类任务上接近人、在哪类任务上远不及人”。
- **对评测偏差有自觉**：专门检验 Yes-or-No 的答案偏好偏差，采用 5 轮平均，并做提示工程、图像质量、文化偏差等补充分析，增强结论可信度与可解释性。
- **评估模型数量多且版本新**：23 个模型（6 专有 + 17 开源），标注具体版本，覆盖面与时效性较好。

## 8. 不足与局限

- **数据规模与覆盖有限**：
  - 自建 O2BR 仅 800 张、OBI-rejoin 仅 483 个碎片；释读仅 140 个字符，远少于已知已释读甲骨文字总量。
  - 各任务仅从源数据集采样部分图像，分辨率、内容类型与规模受限，基准的适用边界有限。
- **查询形式偏简单、缺乏上下文**：问题中不提供额外线索或语境；而释读等任务中上下文（角色设定、案例指令）已被证明有帮助，缺少上下文可能低估模型真实潜力。
- **参考答案的主观性**：识别任务的 What 查询与释读任务的黄金描述涉及主观判断，需依赖共识；BERTScore 与句向量相似度对语义等价但表述不同的答案可能不公平。
- **人类基线代表性不足**：仅 5 名无古汉语背景学生，且只覆盖识别与释读两任务，既不能代表专家水平，也未覆盖缀合、分类、检索任务的人类表现。
- **部分任务模型可比性受损**：缀合任务因多图输入支持问题缩减了评估模型，模型间横向比较不完整。
- **统计严谨性欠缺**：未报告多次运行的方差、置信区间或显著性检验；部分模型（如 Gemini 1.5 Flash、xGen-MM、LLaVA-NeXT、Qwen-VL）出现异常大值或重复输出，可能影响指标稳定性。
- **应用限制与风险**：
  - 当前 LMM 在细粒度定位、缀合与部首变体区分上远不可用，直接部署可能产生误导。
  - 无约束的释读输出可能生成错误信息、传播虚假文化认知（论文在伦理讨论中亦承认此风险）。
  - 开源模型与专有模型差距巨大（释读任务平均差 145.9%），开源生态尚难支撑实际应用。
- **资源信息缺失**：未报告推理所需算力、硬件配置或成本，不利于复现与能效评估。
- **图像质量干扰未被系统性解决**：OBC306、OBI125 等噪声数据上性能骤降，论文仅指出需图像增强/去噪预处理，但未在基准流程中内置相应处理。

（完）
