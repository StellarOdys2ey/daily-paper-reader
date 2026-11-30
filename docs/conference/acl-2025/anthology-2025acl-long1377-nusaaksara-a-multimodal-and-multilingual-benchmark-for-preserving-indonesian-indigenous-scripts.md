---
title: "NusaAksara: A Multimodal and Multilingual Benchmark for Preserving Indonesian Indigenous Scripts"
title_zh: NusaAksara：一个用于保护印度尼西亚本土文字的多模态多语言基准
authors: "Muhammad Farid Adilazuarda, Musa Izzanardi Wijanarko, Lucky Susanto, Khumaisa Nur’aini, Derry Tanti Wijaya, Alham Fikri Aji"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.acl-long.1377.pdf"
tags: ["query:oracle-bones"]
score: 6.0
evidence: 包含OCR与转写任务的原住民文字多模态基准
tldr: 印尼语种研究多依赖罗马化文本，原文字符在自然语言处理中长期缺位。作者构建NusaAksara多模态多语言基准，覆盖7种语言、8种文字，任务包括图像分割、光学字符识别、转写、翻译与语种识别，数据由专家严格构建，并纳入未获Unicode支持的Lampung文。研究对大模型与视觉语言模型进行了系统评测。该基准为低资源原文字符的图像识别与保护提供了公开评测平台。
source: ACL-2025-Long
selection_source: topic_research
id: anthology-2025.acl-long.1377
canonical_id: "work:339a0598d5b7b89d51286b05"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1377/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 3410, \"height\": 1855}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1377/fig-002.webp\", \"caption\": \"\", \"page\": 5, \"index\": 2, \"width\": 1648, \"height\": 792}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1377/fig-003.webp\", \"caption\": \"\", \"page\": 24, \"index\": 3, \"width\": 1170, \"height\": 1369}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1377/fig-004.webp\", \"caption\": \"\", \"page\": 24, \"index\": 4, \"width\": 1600, \"height\": 729}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1377/fig-005.webp\", \"caption\": \"\", \"page\": 25, \"index\": 5, \"width\": 2018, \"height\": 754}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1377/fig-006.webp\", \"caption\": \"\", \"page\": 25, \"index\": 6, \"width\": 1338, \"height\": 2047}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1377/fig-007.webp\", \"caption\": \"\", \"page\": 29, \"index\": 7, \"width\": 962, \"height\": 521}]"
motivation: 印尼语言研究多基于罗马化文本，原文字符因缺乏资源而难以进行自然语言处理。
method: 由专家构建涵盖8种文字7种语言的多模态基准，设置分割、OCR、转写、翻译等任务并评测大模型。
result: 基准覆盖多种任务与低资源文字，并对大模型与视觉语言模型给出系统评测结果。
conclusion: 该基准为低资源原文字符的图像识别、转写与语言保护提供了公开评测平台。
---

## 摘要
印度尼西亚拥有丰富的语言和文字。然而，大多数自然语言处理（NLP）进展是基于罗马化文本取得的。本文提出 NusaAksara，这是一个新颖的公开基准，面向印度尼西亚语言并包含其原始文字。我们的基准涵盖文本和图像两种模态，并包含图像分割、OCR、音译、翻译和语言识别等多种任务。我们的数据由人类专家经过严格步骤构建。NusaAksara 涵盖 7 种语言中的 8 种文字，包括 NLP 基准中不常见的低资源语言。尽管 Unicode 尚未支持，Lampung 文字也被纳入该数据集。我们在多个模型上对我们的数据进行了基准测试，从 GPT-4o、Llama 3.2 和 Aya 23 等 LLM 与 VLM，到 PP-OCR 和 LangID 等任务特定系统，并表明大多数 NLP 技术无法处理印度尼西亚的本地文字，许多模型的性能接近零。

## Abstract
Indonesia is rich in languages and scripts. However, most NLP progress has been made using romanized text. In this paper, we present NusaAksara, a novel public benchmark for Indonesian languages that includes their original scripts. Our benchmark covers both text and image modalities and encompasses diverse tasks such as image segmentation, OCR, transliteration, translation, and language identification. Our data is constructed by human experts through rigorous steps. NusaAksara covers 8 scripts across 7 languages, including low-resource languages not commonly seen in NLP benchmarks. Although unsupported by Unicode, the Lampung script is included in this dataset. We benchmark our data across several models, from LLMs and VLMs such as GPT-4o, Llama 3.2, and Aya 23 to task-specific systems such as PP-OCR and LangID, and show that most NLP technologies cannot handle Indonesia’s local scripts, with many achieving near-zero performance.