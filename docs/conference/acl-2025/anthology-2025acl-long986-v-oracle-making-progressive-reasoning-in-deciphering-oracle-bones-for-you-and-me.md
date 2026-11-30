---
title: "V-Oracle: Making Progressive Reasoning in Deciphering Oracle Bones for You and Me"
title_zh: V-Oracle：让甲骨文破译中的渐进式推理惠及你我
authors: "Runqi Qiao, Qiuna Tan, Guanting Dong, MinhuiWu MinhuiWu, Jiapeng Wang, YiFan Zhang, Zhuoma GongQue, Chong Sun, Yida Xu, Yadong Xue, Ye Tian, Zhimin Bao, Lan Yang, Chen Li, Honggang Zhang"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.acl-long.986.pdf"
tags: ["query:oracle-bones"]
score: 10.0
evidence: 利用大型多模态模型释读甲骨文的框架
tldr: 甲骨文蕴含丰富上古社会信息，但文字演变历经千年使其释读十分困难。作者提出V-Oracle框架，借助大型多模态模型进行释读，依据象形造字原理将任务重构为视觉问答形式并构建多步推理链；同时设计多维数据增强以合成高质量甲骨样本，并引入多阶段甲骨对齐微调提升模型的视觉推理能力。该工作还针对甲骨文领域评测缺失构建了评测基准，为多模态模型辅助古文字释读提供了系统性方案。
source: ACL-2025-Long
selection_source: topic_research
id: anthology-2025.acl-long.986
canonical_id: "work:1245145761b7215109438226"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-002.webp\", \"caption\": \"\", \"page\": 1, \"index\": 2, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-003.webp\", \"caption\": \"\", \"page\": 1, \"index\": 3, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-004.webp\", \"caption\": \"\", \"page\": 1, \"index\": 4, \"width\": 2385, \"height\": 1183}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-005.webp\", \"caption\": \"\", \"page\": 1, \"index\": 5, \"width\": 2385, \"height\": 1183}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-006.webp\", \"caption\": \"\", \"page\": 1, \"index\": 6, \"width\": 1546, \"height\": 1501}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-007.webp\", \"caption\": \"\", \"page\": 1, \"index\": 7, \"width\": 1546, \"height\": 1501}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-008.webp\", \"caption\": \"\", \"page\": 1, \"index\": 8, \"width\": 1546, \"height\": 1501}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-009.webp\", \"caption\": \"\", \"page\": 1, \"index\": 9, \"width\": 2876, \"height\": 1200}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-010.webp\", \"caption\": \"\", \"page\": 1, \"index\": 10, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-011.webp\", \"caption\": \"\", \"page\": 1, \"index\": 11, \"width\": 1010, \"height\": 1426}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-012.webp\", \"caption\": \"\", \"page\": 1, \"index\": 12, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-013.webp\", \"caption\": \"\", \"page\": 1, \"index\": 13, \"width\": 1225, \"height\": 1611}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-014.webp\", \"caption\": \"\", \"page\": 1, \"index\": 14, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-015.webp\", \"caption\": \"\", \"page\": 1, \"index\": 15, \"width\": 1860, \"height\": 1573}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-016.webp\", \"caption\": \"\", \"page\": 1, \"index\": 16, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-017.webp\", \"caption\": \"\", \"page\": 1, \"index\": 17, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-018.webp\", \"caption\": \"\", \"page\": 1, \"index\": 18, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-019.webp\", \"caption\": \"\", \"page\": 1, \"index\": 19, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-020.webp\", \"caption\": \"\", \"page\": 1, \"index\": 20, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-021.webp\", \"caption\": \"\", \"page\": 1, \"index\": 21, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-022.webp\", \"caption\": \"\", \"page\": 1, \"index\": 22, \"width\": 558, \"height\": 559}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-023.webp\", \"caption\": \"\", \"page\": 1, \"index\": 23, \"width\": 2048, \"height\": 2048}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-024.webp\", \"caption\": \"\", \"page\": 3, \"index\": 24, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-025.webp\", \"caption\": \"\", \"page\": 3, \"index\": 25, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-026.webp\", \"caption\": \"\", \"page\": 3, \"index\": 26, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-027.webp\", \"caption\": \"\", \"page\": 3, \"index\": 27, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-028.webp\", \"caption\": \"\", \"page\": 3, \"index\": 28, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-029.webp\", \"caption\": \"\", \"page\": 3, \"index\": 29, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-030.webp\", \"caption\": \"\", \"page\": 3, \"index\": 30, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-031.webp\", \"caption\": \"\", \"page\": 3, \"index\": 31, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-032.webp\", \"caption\": \"\", \"page\": 3, \"index\": 32, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-033.webp\", \"caption\": \"\", \"page\": 3, \"index\": 33, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-034.webp\", \"caption\": \"\", \"page\": 3, \"index\": 34, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-035.webp\", \"caption\": \"\", \"page\": 3, \"index\": 35, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-036.webp\", \"caption\": \"\", \"page\": 3, \"index\": 36, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-037.webp\", \"caption\": \"\", \"page\": 3, \"index\": 37, \"width\": 441, \"height\": 515}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-038.webp\", \"caption\": \"\", \"page\": 3, \"index\": 38, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-039.webp\", \"caption\": \"\", \"page\": 4, \"index\": 39, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-040.webp\", \"caption\": \"\", \"page\": 4, \"index\": 40, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-041.webp\", \"caption\": \"\", \"page\": 4, \"index\": 41, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-042.webp\", \"caption\": \"\", \"page\": 4, \"index\": 42, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-043.webp\", \"caption\": \"\", \"page\": 4, \"index\": 43, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-044.webp\", \"caption\": \"\", \"page\": 4, \"index\": 44, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-045.webp\", \"caption\": \"\", \"page\": 4, \"index\": 45, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-046.webp\", \"caption\": \"\", \"page\": 4, \"index\": 46, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-047.webp\", \"caption\": \"\", \"page\": 4, \"index\": 47, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-048.webp\", \"caption\": \"\", \"page\": 4, \"index\": 48, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-049.webp\", \"caption\": \"\", \"page\": 4, \"index\": 49, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-050.webp\", \"caption\": \"\", \"page\": 4, \"index\": 50, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-051.webp\", \"caption\": \"\", \"page\": 4, \"index\": 51, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-052.webp\", \"caption\": \"\", \"page\": 4, \"index\": 52, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-053.webp\", \"caption\": \"\", \"page\": 4, \"index\": 53, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-054.webp\", \"caption\": \"\", \"page\": 4, \"index\": 54, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-055.webp\", \"caption\": \"\", \"page\": 4, \"index\": 55, \"width\": 475, \"height\": 362}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-056.webp\", \"caption\": \"\", \"page\": 4, \"index\": 56, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-057.webp\", \"caption\": \"\", \"page\": 4, \"index\": 57, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-058.webp\", \"caption\": \"\", \"page\": 4, \"index\": 58, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-059.webp\", \"caption\": \"\", \"page\": 4, \"index\": 59, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-060.webp\", \"caption\": \"\", \"page\": 4, \"index\": 60, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-061.webp\", \"caption\": \"\", \"page\": 4, \"index\": 61, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-062.webp\", \"caption\": \"\", \"page\": 4, \"index\": 62, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-063.webp\", \"caption\": \"\", \"page\": 4, \"index\": 63, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-064.webp\", \"caption\": \"\", \"page\": 4, \"index\": 64, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-065.webp\", \"caption\": \"\", \"page\": 4, \"index\": 65, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-066.webp\", \"caption\": \"\", \"page\": 4, \"index\": 66, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-067.webp\", \"caption\": \"\", \"page\": 4, \"index\": 67, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-068.webp\", \"caption\": \"\", \"page\": 5, \"index\": 68, \"width\": 2288, \"height\": 619}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-069.webp\", \"caption\": \"\", \"page\": 6, \"index\": 69, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-070.webp\", \"caption\": \"\", \"page\": 6, \"index\": 70, \"width\": 307, \"height\": 403}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-071.webp\", \"caption\": \"\", \"page\": 6, \"index\": 71, \"width\": 505, \"height\": 713}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-072.webp\", \"caption\": \"\", \"page\": 13, \"index\": 72, \"width\": 2242, \"height\": 619}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-073.webp\", \"caption\": \"\", \"page\": 14, \"index\": 73, \"width\": 2067, \"height\": 498}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-074.webp\", \"caption\": \"\", \"page\": 14, \"index\": 74, \"width\": 2335, \"height\": 619}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-075.webp\", \"caption\": \"\", \"page\": 22, \"index\": 75, \"width\": 2388, \"height\": 802}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-076.webp\", \"caption\": \"\", \"page\": 22, \"index\": 76, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-077.webp\", \"caption\": \"\", \"page\": 23, \"index\": 77, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-078.webp\", \"caption\": \"\", \"page\": 23, \"index\": 78, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-079.webp\", \"caption\": \"\", \"page\": 23, \"index\": 79, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-080.webp\", \"caption\": \"\", \"page\": 23, \"index\": 80, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-081.webp\", \"caption\": \"\", \"page\": 24, \"index\": 81, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-082.webp\", \"caption\": \"\", \"page\": 24, \"index\": 82, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-083.webp\", \"caption\": \"\", \"page\": 24, \"index\": 83, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-084.webp\", \"caption\": \"\", \"page\": 24, \"index\": 84, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-085.webp\", \"caption\": \"\", \"page\": 25, \"index\": 85, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-086.webp\", \"caption\": \"\", \"page\": 25, \"index\": 86, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-087.webp\", \"caption\": \"\", \"page\": 25, \"index\": 87, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-088.webp\", \"caption\": \"\", \"page\": 25, \"index\": 88, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-089.webp\", \"caption\": \"\", \"page\": 26, \"index\": 89, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-090.webp\", \"caption\": \"\", \"page\": 26, \"index\": 90, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-091.webp\", \"caption\": \"\", \"page\": 26, \"index\": 91, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-092.webp\", \"caption\": \"\", \"page\": 27, \"index\": 92, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-093.webp\", \"caption\": \"\", \"page\": 27, \"index\": 93, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-094.webp\", \"caption\": \"\", \"page\": 27, \"index\": 94, \"width\": 2388, \"height\": 827}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long986/fig-095.webp\", \"caption\": \"\", \"page\": 27, \"index\": 95, \"width\": 2388, \"height\": 827}]"
motivation: 甲骨文历经数千年字形演变，释读门槛高，缺乏系统化的多模态建模与评测手段。
method: 将释读任务重构为视觉问答并构建多步推理链，配合多维数据增强与多阶段甲骨对齐微调。
result: 框架提升了多模态模型的甲骨文视觉推理能力，并填补了该领域评测基准的空白。
conclusion: 表明大型多模态模型结合象形造字先验可有效推进甲骨文释读研究。
---

## 摘要
甲骨文（OBS）是人类文明的重要瑰宝，蕴含了关于古代社会的丰富洞见。然而，书面语言数千年的演变使其破译变得复杂。本文提出 V-Oracle，一个利用大型多模态模型（LMMs）解读甲骨文的创新框架。V-Oracle 应用象形文字构形原则，并将该任务构建为视觉问答（VQA）问题，建立多步推理链。它提出多维数据增强以合成高质量甲骨文样本，并实现多阶段甲骨文对齐调优以提升 LMMs 的视觉推理能力。此外，为弥合甲骨文领域的评估空白，我们进一步推出 Oracle-Bench，一个强调过程导向评估的综合基准，并纳入标准与分布外设置以实现现实评估。大量实验结果可证明我们的方法在提供定量分析和卓越破译能力方面的有效性。

## Abstract
Oracle Bone Script (OBS) is a vital treasure of human civilization, rich in insights from ancient societies. However, the evolution of written language over millennia complicates its decipherment. In this paper, we propose V-Oracle, an innovative framework that utilizes Large Multi-modal Models (LMMs) for interpreting OBS. V-Oracle applies principles of pictographic character formation and frames the task as a visual question-answering (VQA) problem, establishing a multi-step reasoning chain. It proposes a multi-dimensional data augmentation for synthesizing high-quality OBS samples, and also implements a multi-phase oracle alignment tuning to improve LMMs’ visual reasoning capabilities. Moreover, to bridge the evaluation gap in the OBS field, we further introduce Oracle-Bench, a comprehensive benchmark that emphasizes process-oriented assessment and incorporates both standard and out-of-distribution setups for realistic evaluation. Extensive experimental results can demonstrate the effectiveness of our method in providing quantitative analyses and superior deciphering capability.

---

## 论文详细总结（自动生成）

# V-Oracle 论文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：甲骨文（Oracle Bone Script, OBS）是中国最古老的象形文字体系之一，记录商代社会、农业、贸易、宗教与政治等信息，具有极高的历史与文化遗产价值。
- **核心问题**：甲骨文历经数千年字形演变，现代字形与甲骨文字形差异显著；约 4500 个已知甲骨文字中仅约 2200 个被成功释读，传统人工释读门槛高、效率有限。
- **现有 AI 研究的不足**：
  - 多数工作集中于甲骨文检测、识别、分类、检索等子任务，较少建模完整释读过程。
  - 部分端到端方法直接建立“甲骨文图像—现代汉字”的映射，忽视象形造字原则与中间语义环节。
  - 甲骨文领域缺乏系统化、过程导向、包含分布外（OOD）场景的多模态评测基准。
- **论文整体含义**：作者主张大型多模态模型（LMMs）应遵循古文字构形逻辑，先理解甲骨文偏旁及其象形含义，再逐步推断现代汉字；据此提出 **V-Oracle** 框架与 **Oracle-Bench** 基准，将甲骨文释读重构为视觉问答（VQA）与多步推理任务。

## 2. 方法论：核心思想与关键技术

### 2.1 核心思想

- 将甲骨文释读形式化为 VQA 问题：给定甲骨文图像 \(X\)，模型需要理解其象形偏旁 \(R\)、象形含义 \(E\)，并推断对应的现代汉字 \(Y\)。
- 建立释读逻辑链：  
  \[
  X \rightarrow R \rightarrow E \rightarrow Y
  \]
  即“甲骨文字形 → 可分解偏旁 → 象形语义 → 现代汉字”。
- 强调模型不应只做“字形—汉字”的直接映射，而应学习象形造字原则与中间推理过程。

### 2.2 渐进式任务组合

- 将 \(X, R, E, Y\) 视为节点，构建有向无环图（DAG），自动生成多种输入—输出组合。
- 支持四类任务形式：
  - 单输入—单输出；
  - 单输入—多输出，例如输入 \(X\)，输出 \((R,E,Y)\)；
  - 多输入—单输出；
  - 多输入—多输出。
- 据论文描述，可自动生成 50 余种任务类型，以增强模型对释读链中不同节点关系的理解。

### 2.3 多维数据增强

为缓解甲骨文领域数据稀缺，作者设计四类增强：

- **角色扮演层**：模拟游客、考古学家、教师、艺术家、学生、爱好者等不同角色提问与回答。
- **语义层**：通过扩展问题、改变题型、增加复杂度、提供提示、增加指令遵循难度等方式重写 QA。
- **推理层**：要求模型给出中间推理步骤，例如：
  - 为什么甲骨文字形可分解为这些偏旁；
  - 为什么字形与偏旁对应某象形含义；
  - 为什么结合偏旁与象形含义可推出某现代汉字。
- **语境层**：从整体场景与偏旁元素两个角度重写象形解释，还原古人观察和记录现实场景的构形过程。

### 2.4 多阶段甲骨对齐微调

作者将训练分为三个阶段：

1. **LLM 预对齐**
   - 使用合成文本数据 \(D_t\) 对 LLM  backbone 进行监督微调。
   - 目标为最大化给定提示下正确输出的对数似然：
     \[
     \mathcal{L}(\theta)=\sum_{x\in D_t}\log P_\theta(y_n\mid \text{prompt}(x))
     \]
   - 目的是在高质量多模态甲骨数据稀缺时，先注入甲骨文知识与推理格式。

2. **视觉对齐**
   - 采用由粗到细的策略：
     - **粗粒度视觉对齐**：用多模态数据 \(D_m\) 对视觉编码器进行监督微调，建立初步视觉感知。
     - **细粒度视觉对齐**：提出 oracle step-wise DPO，区分相似偏旁和相似字形。
   - 将 \(X \rightarrow R\)、\(R \rightarrow E\) 等步骤中的采样错误作为负例，正确步骤作为正例，构造偏好优化。
   - DPO 损失可概括为：
     \[
     \mathcal{L}_{DPO}=-\log\sigma\left(\beta\left[\log\frac{\pi(y^+|x;s_{win})}{\pi(y^-|x;s_{lose})}-\log\frac{\pi_{ref}(y^+|x;s_{win})}{\pi_{ref}(y^-|x;s_{lose})}\right]\right)
     \]
   - 同时使用第一阶段预对齐 LLM 作为教师模型，通过 KL 散度对齐 logits，稳定推理：
     \[
     \mathcal{L}_{KL}=D_{KL}(l\parallel v)
     \]
   - 总损失为：
     \[
     \mathcal{L}=\alpha\mathcal{L}_{DPO}+(1-\alpha)\mathcal{L}_{KL}
     \]
   - 该阶段冻结 LLM 参数，仅微调视觉编码器。

3. **跨模态对齐**
   - 联合训练视觉编码器与 LLM backbone。
   - 仅保留多模态数据 \(D_m\)，任务格式为输入甲骨文图像 \(X\)，输出 \(\{R,E,Y\}\)。
   - 目的是让模型将甲骨文释读视为一般多模态推理任务，并避免其他任务格式干扰。

### 2.5 模型架构

- LLM：Qwen2-7B。
- 视觉编码器：SigLIP-so400m-patch14-384。
- 投影层：两层 MLP，参考 LLaVA 框架进行视觉—语言对齐。

## 3. 实验设计

### 3.1 数据集与基准

- 论文提出 **Oracle-Bench**，用于评估 LMMs 的甲骨文释读能力。
- 规模与构成：
  - 共 **2,834** 个样本；
  - 覆盖 **6 个领域、13 个子领域**；
  - 覆盖 **3 类造字原则**：象形、指事、会意；
  - 每个样本包含专家级象形解释。
- 任务类型：
  - **OBS Interpretation**：给定甲骨文 \(X\)，识别其象形含义 \(E\)；
  - **OBS Decipherment**：给定甲骨文 \(X\)，识别对应现代汉字 \(Y\)。
- 评测设置：
  - **Standard**：测试集现代汉字可与训练集相同，但甲骨文图像不同；
  - **OOD**：甲骨文图像、象形解释和对应现代汉字均与训练数据不重叠，用于检验泛化能力。
- 题目形式：四选一多项选择题，每道题含一个正确选项和三个随机选项。

### 3.2 对比模型

- 闭源 LMMs：GPT-4o、GPT-4V。
- 开源 LMMs：InternVL2.5 系列、Qwen2.5-VL 系列、Qwen2-VL 系列、GLM-4V-9B、LongVA、MiniCPM-V 2.6、DeepSeek-VL-7B、Phi-3.5-vision-instruct 等。
- 主表与附录共评估了十余个至约二十个不同规模的开源/闭源多模态模型，并与 V-Oracle（Qwen2-7B）比较。

### 3.3 主要实验类型

- **主实验结果**：在 Oracle-Bench 的 Decipherment 与 Interpretation 两项任务上比较各模型总体准确率及 6 个领域表现。
- **造字原则分析**：比较模型在象形、指事、会意三类字上的表现。
- **消融实验**：
  - 去掉细粒度视觉对齐；
  - 去掉粗粒度与细粒度视觉对齐；
  - 去掉跨模态对齐；
  - 去掉视觉与跨模态对齐；
  - 去掉多维数据增强。
- **Standard 与 OOD 对比**：分析模型在分布内与分布外场景下的性能差距。
- **过程导向分析**：将样本划分为“两者均正确”“解释不足”“释读不足”“两者均错”，分析解释与释读之间的关系。
- **案例研究**：展示成功案例（如“光”）与失败案例（如“山”被误判为“丘”），并比较 OOD 场景下 V-Oracle 与开源模型的推理方式。
- **细粒度类别分析**：附录给出 13 个二级知识节点上的详细表现。

## 4. 资源与算力

- 论文明确说明所有实验在 **8 张 NVIDIA A800-SXM4-80GB GPU** 上进行。
- 训练细节：
  - LLM 预对齐：使用 216K 甲骨文语料，学习率 \(2\times10^{-6}\)，训练 3 个 epoch，batch size 为 32。
  - 视觉对齐：使用 SigLIP 视觉编码器，分辨率 384×384；粗粒度和细粒度两个步骤分别使用 87K 与 80K 视觉问题，各训练 1 个 epoch，batch size 为 8。
  - 跨模态对齐：使用 30K 带推理路径的 OBS QA 对，全参数微调 1 个 epoch，batch size 为 8。
  - 优化器为 AdamW，warm-up 比例 0.03，采用余弦学习率衰减。
- 论文未明确给出总 GPU 小时数、总训练时长或能耗信息。

## 5. 实验数量与充分性

- **实验数量**：
  - 主实验覆盖十余个 LMMs，并在两个任务、多个领域和造字原则上报告结果。
  - 消融实验覆盖 5 种主要去除设置，并同时在 Standard 与 OOD 下评估。
  - 另有过程导向分析、OOD 案例分析、成功/失败案例展示、13 个子领域详细分析。
  - 整体实验组数较多，覆盖主结果、消融、泛化、过程分析和案例研究。
- **充分性**：
  - 从任务维度看，实验设计较完整：既评估最终释读准确率，也评估中间解释能力；既报告标准场景，也报告 OOD 场景。
  - 消融实验能够支撑三阶段对齐与数据增强的有效性。
  - 过程导向分析有助于解释“解释能力”和“释读能力”的关系。
- **客观性与公平性**：
  - 所有模型统一为多项选择格式，并用正则匹配预测结果，评测协议相对统一。
  - 但不同模型使用各自默认或指定推理参数，闭源模型通过 API 评测，开源模型在本地集群评测，仍可能存在推理配置差异。
  - Oracle-Bench 为作者自建基准，虽使用权威来源和专家注释，但基准本身与 V-Oracle 训练数据同源程度、数据划分细节可能影响公平性判断。
  - 与 OBSD 等方法未能直接复现对比，作者仅作间接比较，削弱了与已有端到端方法的直接可比性。

## 6. 主要结论与发现

- **V-Oracle 显著优于现有 LMMs**：
  - V-Oracle（Qwen2-7B）在 Oracle-Bench 上取得最佳总体表现。
  - 在 Decipherment 任务上准确率为 **81.65%**，在 Interpretation 任务上为 **87.58%**。
  - 仅 7B 参数即超过部分 72B/78B 规模模型，显示领域对齐与推理链设计的效率优势。
- **现有先进 LMMs 在甲骨文领域仍较弱**：
  - GPT-4o、GPT-4V 及最佳开源模型在两项任务上多数低于 50%。
  - 说明甲骨文释读对现有通用多模态模型仍是高难度专业任务。
- **解释任务普遍易于释读任务**：
  - 模型在 OBS Interpretation 上通常优于 OBS Decipherment。
  - 原因在于解释任务推理链较短，且候选答案本身提供更多语义监督信息。
- **象形字较易，会意字较难**：
  - 多数模型在象形字上表现最好，指事字次之，会意字最具挑战。
  - 会意字需要整合多个象形元素并理解抽象组合意义。
- **三阶段对齐均有效**：
  - 去掉跨模态对齐或多维数据增强会导致显著性能下降。
  - 粗粒度视觉对齐提供全局视觉基础，细粒度 DPO 与 KL 对齐提升相似偏旁/字形区分能力，两者结合最佳。
- **OOD 场景仍具挑战但 V-Oracle 泛化更好**：
  - V-Oracle 在 OOD 下性能下降明显，但仍显著超过 GPT-4o、InternVL2.5-78B 等模型。
  - 案例显示 V-Oracle 能借助象形理解推断未见字符，而部分开源模型更依赖直接字形映射。
- **过程监督揭示错误来源**：
  - 多数现有模型错误来自释读过程而非完全缺乏能力。
  - 先理解象形含义再推断现代汉字的逻辑链具有合理性。

## 7. 优点

- **任务建模具有古文字学依据**：将释读拆解为字形、偏旁、象形含义、现代汉字四要素，符合象形造字与逐步释读逻辑。
- **过程导向而非仅结果导向**：Oracle-Bench 同时评估解释与释读，能区分模型是“猜对答案”还是“理解构形”。
- **数据构造系统性强**：DAG 任务组合可自动生成多类型 QA；多维数据增强覆盖角色、语义、推理和语境，提升低资源领域的数据利用率。
- **训练策略渐进合理**：LLM 预对齐、视觉对齐、跨模态对齐三阶段由文本知识到视觉感知再到联合推理，层次清晰。
- **细粒度视觉对齐有针对性**：DPO 与 KL 正则结合，针对甲骨文中相似偏旁和相似字形易混淆的问题。
- **OOD 评测具有现实意义**：更接近真实考古中遇到未释读或未见字符的场景。
- **模型效率较高**：7B 模型超过更大参数模型，说明领域数据与对齐策略可部分弥补参数规模差距。
- **案例与失败分析较透明**：展示“山/丘”等相似字形失败案例，为后续视觉区分研究提供方向。

## 8. 不足与局限

- **数据覆盖有限**：
  - 训练与评测数据主要来自网络、公开数据集和已破译甲骨文，难以覆盖全部甲骨文领域。
  - 部分古文字材料难以收集、校验，可能存在信息缺失。
  - Oracle-Bench 因“同一字多解”等问题排除了部分数据，可能引入选择偏差。
- **合成数据依赖强**：
  - 多维数据增强大量依赖 GPT-4o 等强模型生成，可能继承其偏差或幻觉。
  - 合成数据的质量与真实性虽经筛选，但仍可能与专家释读存在差距。
- **OOD 性能仍明显下降**：
  - V-Oracle 在 OOD 下 Decipherment 为 59.80%、Interpretation 为 69.35%，相较 Standard 明显降低，说明真实未释读场景仍困难。
- **视觉相似字区分不足**：
  - 失败案例显示模型可能混淆“山”和“丘”等高度相似字形。
  - 细粒度视觉对齐虽有帮助，但尚未彻底解决相似字形辨识问题。
- **与已有端到端方法缺少直接复现对比**：
  - OBSD 未公开模型权重和测试集划分，作者只能间接比较，无法完全排除评测口径差异。
- **评测形式存在猜测风险**：
  - 四选一多项选择虽便于自动评测，但随机选项和选项设计可能影响难度，且不能完全反映开放式释读能力。
- **应用限制**：
  - 当前方法主要面向已数字化、图像质量较好的甲骨文样本；真实考古场景中的残损、拓片噪声、异体字和多义性仍需进一步处理。
  - 模型输出可作为辅助释读工具，但不宜替代古文字专家的最终判断。
- **算力与训练成本报告不完整**：
  - 仅报告 GPU 型号、数量和部分超参数，未给出总训练时长、总 GPU 小时或推理成本。
- **伦理与版权方面**：
  - 作者声明遵守数据许可与版权要求，数据不涉及个人隐私；但文化遗产数据的数字化、再发布和模型生成内容的学术归因仍值得持续关注。

（完）
