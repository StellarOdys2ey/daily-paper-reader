---
title: An Exemplar-based Framework for Chinese Text Recognition
title_zh: 一种基于示例的中文文本识别框架
authors: "Zhao Zhou, Xiangcheng Du, Yingbin Zheng, Xingjiao Wu, Cheng Jin"
date: 2025-04-11
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/33184/35339"
tags: ["query:oracle-bones"]
score: 7.0
evidence: 面向文档与场景图像的中文字符识别
tldr: 自然场景与文档图像中的中文识别受制于字符类别繁多与形近字混淆。本文提出深度范例式识别框架，在仅用文本行级标注的弱监督下同时识别文本并定位单字，再通过范例检索模块找回最相似字形并传播标签。实验显示该机制能有效纠正误识别字符并提升场景文本识别性能。其贡献在于为基于字形检索的中文识别提供了新范式，对古文字字形匹配亦具借鉴意义。
source: AAAI-2025-Accepted
selection_source: topic_research
id: aaai-2025-33184
canonical_id: "work:37203b065777b49805970007"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
motivation: 中文类别繁多、形近字多，现有场景与文档文本识别易产生字符误识别。
method: 提出范例式框架，用弱监督发现网络定位单字范例，再经检索模块匹配最相似范例并传播标签。
result: 该检索式纠错机制有效修正误识别字符，提升了场景中文文本识别性能。
conclusion: 范例检索式识别为大规模中文字符识别及形近字形匹配提供了新思路。
---

## 摘要
本文提出了一种新颖的基于示例的框架，用于阅读自然场景或文档图像中的中文文本。我们提出了深度基于示例的中文文本识别器（Deep Exemplar-based Chinese Text Recognizer），其结构首先从每个文本行中识别候选字符作为示例，随后通过从数据库中检索相似的示例来识别它们。借助文本行级标注，我们设计了示例发现网络，以弱监督方式同时识别文本并捕获单个字符位置。然后构建示例检索模块，以识别最相似的示例并传播相应的字符标签。这使我们能够有效纠正误识别字符并提升场景文本识别性能。在四种中文文本场景上的实验证明了所提框架的有效性。

## Abstract
This paper introduces a novel exemplar-based framework for reading Chinese texts in natural scene or document images. We present the Deep Exemplar-based Chinese Text Recognizer, which is structured to first identify candidate characters as exemplars from each text-line, and subsequently recognize them by retrieving analogous exemplars from a database. With text-line level annotations, we design the exemplar discovery network to simultaneously recognize texts and capture individual character positions in a weak-supervision manner. The exemplar retrieval module is then crafted to identify the most similar exemplar and propagate the corresponding character label. This enables us to effectively rectify the misrecognized characters and boost the performance of scene text recognition. Experiments on four scenarios of Chinese texts demonstrate the effectiveness of our proposed framework.