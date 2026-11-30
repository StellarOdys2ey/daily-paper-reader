---
title: "Time Travel: A Comprehensive Benchmark to Evaluate LMMs on Historical and Cultural Artifacts"
title_zh: Time Travel：评估大型多模态模型在历史文化文物上的综合基准
authors: "Sara Ghaboura, Ketan Pravin More, Ritesh Thawkar, Wafa Al Ghallabi, Omkar Thawakar, Fahad Shahbaz Khan, Hisham Cholakkal, Salman Khan, Rao Muhammad Anwer"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.findings-acl.1211.pdf"
tags: ["query:oracle-bones"]
score: 6.0
evidence: 评估大模型理解手稿、艺术品与铭文的基准
tldr: 针对历史文化文物的理解高度依赖专家知识、过程复杂耗时，且缺乏标准化基准来评估大型多模态模型的问题，作者构建了TimeTravel基准。该基准包含10250条专家核验样本，覆盖266种文化、10大历史区域，涵盖手稿、艺术品、铭文与考古发现，并设计了分类、解读与历史理解等评测任务。实验系统评估了现有大模型的能力与短板，为AI辅助铭文解读等历史文化研究提供标准化评测平台。
source: ACL-2025-Findings
selection_source: topic_research
id: anthology-2025.findings-acl.1211
canonical_id: "work:332840e238eef8c043e570c0"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl1211/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1062, \"height\": 1062}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl1211/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 2274, \"height\": 544}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl1211/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 8236, \"height\": 2869}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl1211/fig-004.webp\", \"caption\": \"\", \"page\": 9, \"index\": 4, \"width\": 453, \"height\": 453}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl1211/fig-005.webp\", \"caption\": \"\", \"page\": 13, \"index\": 5, \"width\": 918, \"height\": 450}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl1211/fig-006.webp\", \"caption\": \"\", \"page\": 13, \"index\": 6, \"width\": 597, \"height\": 450}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl1211/fig-007.webp\", \"caption\": \"\", \"page\": 14, \"index\": 7, \"width\": 4051, \"height\": 4817}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl1211/fig-008.webp\", \"caption\": \"\", \"page\": 15, \"index\": 8, \"width\": 3364, \"height\": 4386}]"
motivation: 历史文化文物的理解依赖专家知识与计算技术，成本高昂，且缺乏标准化基准来评估大型多模态模型。
method: 构建TimeTravel基准，含10250条专家核验样本，覆盖266种文化、10大历史区域，涵盖手稿、艺术品与铭文。
result: 该基准系统评测了模型在分类、解读与历史理解等任务上的能力，揭示了现有模型的短板。
conclusion: TimeTravel为AI辅助历史文化研究与铭文解读提供了标准化评测平台。
---

## 摘要
理解历史文化文物需要人类专业知识和先进计算技术，但这一过程仍然复杂且耗时。尽管大型多模态模型提供了有前景的支持，但其评估和改进需要标准化基准。为此，我们推出 TimeTravel，一个包含 10,250 个专家验证样本的基准，涵盖 10 个主要历史区域的 266 种不同文化。TimeTravel 面向手稿、艺术品、铭文和考古发现的 AI 驱动分析，提供结构化数据集和稳健评估框架，以评估 AI 模型在分类、解释和历史理解方面的能力。通过将 AI 与历史研究相结合，TimeTravel 促进面向历史学家、考古学家、研究人员和文化游客的 AI 驱动工具，以提取有价值的洞见，同时确保技术对有意义的历 史发现和文化遗产保护作出贡献。我们在 TimeTravel 上评估当代 AI 模型，突出其优势并识别改进领域。我们的目标是使 AI 成为保护文化遗产的可靠伙伴，确保技术进步对有意义的历 史发现作出贡献。我们将 TimeTravel 数据集和评估套件作为开源资源发布，用于具有文化和历史依据的研究。

## Abstract
Understanding historical and cultural artifacts demands human expertise and advanced computational techniques, yet the process remains complex and time-intensive. While large multimodal models offer promising support, their evaluation and improvement require a standardized benchmark. To address this, we introduce TimeTravel, a benchmark of 10,250 expert-verified samples spanning 266 distinct cultures across 10 major historical regions. Designed for AI-driven analysis of manuscripts, artworks, inscriptions, and archaeological discoveries, TimeTravel provides a structured dataset and robust evaluation framework to assess AI models’ capabilities in classification, interpretation, and historical comprehension. By integrating AI with historical research, TimeTravel fosters AI-powered tools for historians, archaeologists, researchers, and cultural tourists to extract valuable insights while ensuring technology contributes meaningfully to historical discovery and cultural heritage preservation. We evaluate contemporary AI models on TimeTravel, highlighting their strengths and identifying areas for improvement. Our goal is to establish AI as a reliable partner in preserving cultural heritage, ensuring that technological advancements contribute meaningfully to historical discovery. We release the TimeTravel dataset and evaluation suite as open-source resources for culturally and historically informed research.