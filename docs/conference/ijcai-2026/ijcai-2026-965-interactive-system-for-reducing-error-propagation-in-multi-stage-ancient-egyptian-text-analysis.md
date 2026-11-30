---
title: Interactive System for Reducing Error Propagation in  Multi-Stage Ancient Egyptian Text Analysis
title_zh: 用于减少多阶段古埃及文本分析中错误传播的交互式系统
authors: "Maksim Golyadkin, Innokentiy Humonen, Ilya Makarov"
date: 2026-09-16
pdf: "https://www.ijcai.org/proceedings/2026/0965.pdf"
tags: ["query:oracle-bones"]
score: 7.0
evidence: 面向古埃及圣书体的图像到文本流水线并支持逐步修正
tldr: 古埃及圣书体的图像到文本分析通常由多阶段流水线完成，中间环节的错误会逐级累积，最终转写结果难以核验和修正。作者构建了一个交互式网页工具，将完整流水线置于同一标注工作台，并公开可编辑的中间结果，用户可逐步校验与纠正，修改以图像对齐标注的形式保存。定量结果表明相较纯人工基线，该系统的分析效率与输出质量均有提升，同时还能产出数据集。该工作为古代文字图像识别与释读提供了可复用的人机协同流程框架。
source: IJCAI-2026-Accepted
selection_source: topic_research
id: ijcai-2026-965
canonical_id: "work:d725039bf5dff30ad04bc52f"
publication_date: 2026-09-16
publication_date_precision: day
publication_date_source: "https://www.ijcai.org/proceedings/2026/1"
publication_date_kind: proceedings
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-965/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 2356, \"height\": 1187}, {\"url\": \"assets/figures/ijcai-2026-accepted/ijcai-2026-965/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1420, \"height\": 268}]"
motivation: 古埃及圣书体图像到文本的多阶段流水线误差逐级累积，最终转写难以人工核验与修正。
method: 构建单一标注工作台，把完整流水线纳入其中并暴露可编辑的中间结果，用户逐步校验并保存图像对齐标注。
result: 定量结果显示相较人工基线，效率与输出质量均提升，并可同步生成数据集。
conclusion: 为古代文字图像识别与释读提供了可复用的人机协同流程框架。
---

## 摘要
我们介绍了一个网页工具，它将古埃及象形文字从图像到文本的完整流水线置于单一标注工作区内。我们的系统不只生成最终转写，还公开可编辑的中间结果，使用户能够逐步验证并纠正流水线。用户编辑以与图像对齐的标注形式存储，这同时支持文本分析和数据集创建。定量结果表明，相对于人工基线，效率和输出质量均有所提高。演示视频可在 Google Drive 获取。

## Abstract
We introduce a web tool that puts the full image-to-text pipeline for Ancient Egyptian hieroglyphs inside a single annotation workspace. Instead of only producing a final transcription, our system exposes editable intermediate results so users can validate and correct the pipeline step by step. User edits are stored as image-aligned annotations, which supports both text analysis and dataset creation. Quantitative results indicate improved efficiency and output quality relative to a manual baseline. A demonstration video is available at Google Drive.