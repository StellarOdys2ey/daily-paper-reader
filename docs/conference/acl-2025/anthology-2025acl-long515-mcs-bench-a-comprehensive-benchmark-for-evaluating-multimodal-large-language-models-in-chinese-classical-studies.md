---
title: "MCS-Bench: A Comprehensive Benchmark for Evaluating Multimodal Large Language Models in Chinese Classical Studies"
title_zh: MCS-Bench：面向中国古典学的多模态大语言模型评估综合基准
authors: "Yang Liu, Jiahuan Cao, Hiuyi Cheng, Yongxin Shi, Kai Ding, Lianwen Jin"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.acl-long.515.pdf"
tags: ["query:oracle-bones"]
score: 9.0
evidence: 评测多模态大模型在甲骨文与中国古典研究中的基准
tldr: 多模态大模型在中国古典研究中的能力因缺乏专门基准而未被系统评估。作者构建MCS-Bench，覆盖古籍文本、书法、绘画、甲骨文、印章、文物与插图七个子域共45项任务，并评测37个代表性模型。结果显示即使最强模型表现也有限，说明甲骨文等古文字理解仍是明显短板，为后续多模态古文字研究提供了统一评测基础。
source: ACL-2025-Long
selection_source: topic_research
id: anthology-2025.acl-long.515
canonical_id: "work:a89a53bf8630157bbb21497a"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 875, \"height\": 875}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 5062, \"height\": 4718}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 1700, \"height\": 690}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 360, \"height\": 360}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-005.webp\", \"caption\": \"\", \"page\": 2, \"index\": 5, \"width\": 924, \"height\": 803}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-006.webp\", \"caption\": \"\", \"page\": 2, \"index\": 6, \"width\": 675, \"height\": 656}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-007.webp\", \"caption\": \"\", \"page\": 2, \"index\": 7, \"width\": 992, \"height\": 633}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-008.webp\", \"caption\": \"\", \"page\": 2, \"index\": 8, \"width\": 657, \"height\": 625}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-009.webp\", \"caption\": \"\", \"page\": 2, \"index\": 9, \"width\": 527, \"height\": 693}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-010.webp\", \"caption\": \"\", \"page\": 2, \"index\": 10, \"width\": 826, \"height\": 328}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-011.webp\", \"caption\": \"\", \"page\": 2, \"index\": 11, \"width\": 5062, \"height\": 4718}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-012.webp\", \"caption\": \"\", \"page\": 14, \"index\": 12, \"width\": 1347, \"height\": 1123}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-013.webp\", \"caption\": \"\", \"page\": 14, \"index\": 13, \"width\": 821, \"height\": 829}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-014.webp\", \"caption\": \"\", \"page\": 14, \"index\": 14, \"width\": 1123, \"height\": 893}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-015.webp\", \"caption\": \"\", \"page\": 14, \"index\": 15, \"width\": 462, \"height\": 462}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-016.webp\", \"caption\": \"\", \"page\": 14, \"index\": 16, \"width\": 987, \"height\": 1016}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-017.webp\", \"caption\": \"\", \"page\": 14, \"index\": 17, \"width\": 1428, \"height\": 702}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-018.webp\", \"caption\": \"\", \"page\": 14, \"index\": 18, \"width\": 779, \"height\": 649}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-019.webp\", \"caption\": \"\", \"page\": 16, \"index\": 19, \"width\": 997, \"height\": 599}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-020.webp\", \"caption\": \"\", \"page\": 16, \"index\": 20, \"width\": 403, \"height\": 541}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-021.webp\", \"caption\": \"\", \"page\": 16, \"index\": 21, \"width\": 641, \"height\": 705}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-022.webp\", \"caption\": \"\", \"page\": 16, \"index\": 22, \"width\": 823, \"height\": 465}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-023.webp\", \"caption\": \"\", \"page\": 16, \"index\": 23, \"width\": 385, \"height\": 513}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-024.webp\", \"caption\": \"\", \"page\": 16, \"index\": 24, \"width\": 769, \"height\": 571}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-025.webp\", \"caption\": \"\", \"page\": 16, \"index\": 25, \"width\": 711, \"height\": 695}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-026.webp\", \"caption\": \"\", \"page\": 16, \"index\": 26, \"width\": 1015, \"height\": 707}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-027.webp\", \"caption\": \"\", \"page\": 16, \"index\": 27, \"width\": 335, \"height\": 713}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-028.webp\", \"caption\": \"\", \"page\": 16, \"index\": 28, \"width\": 419, \"height\": 631}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-029.webp\", \"caption\": \"\", \"page\": 16, \"index\": 29, \"width\": 1747, \"height\": 283}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-030.webp\", \"caption\": \"\", \"page\": 16, \"index\": 30, \"width\": 1749, \"height\": 501}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-031.webp\", \"caption\": \"\", \"page\": 17, \"index\": 31, \"width\": 467, \"height\": 701}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-032.webp\", \"caption\": \"\", \"page\": 17, \"index\": 32, \"width\": 443, \"height\": 703}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-033.webp\", \"caption\": \"\", \"page\": 17, \"index\": 33, \"width\": 1747, \"height\": 491}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-034.webp\", \"caption\": \"\", \"page\": 17, \"index\": 34, \"width\": 241, \"height\": 713}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-035.webp\", \"caption\": \"\", \"page\": 17, \"index\": 35, \"width\": 485, \"height\": 701}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-036.webp\", \"caption\": \"\", \"page\": 17, \"index\": 36, \"width\": 405, \"height\": 713}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-037.webp\", \"caption\": \"\", \"page\": 17, \"index\": 37, \"width\": 493, \"height\": 561}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-038.webp\", \"caption\": \"\", \"page\": 17, \"index\": 38, \"width\": 467, \"height\": 541}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-039.webp\", \"caption\": \"\", \"page\": 17, \"index\": 39, \"width\": 507, \"height\": 513}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-040.webp\", \"caption\": \"\", \"page\": 17, \"index\": 40, \"width\": 325, \"height\": 379}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-041.webp\", \"caption\": \"\", \"page\": 17, \"index\": 41, \"width\": 325, \"height\": 441}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-042.webp\", \"caption\": \"\", \"page\": 17, \"index\": 42, \"width\": 369, \"height\": 551}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-043.webp\", \"caption\": \"\", \"page\": 17, \"index\": 43, \"width\": 379, \"height\": 573}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-044.webp\", \"caption\": \"\", \"page\": 17, \"index\": 44, \"width\": 355, \"height\": 529}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-045.webp\", \"caption\": \"\", \"page\": 17, \"index\": 45, \"width\": 367, \"height\": 367}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-046.webp\", \"caption\": \"\", \"page\": 17, \"index\": 46, \"width\": 419, \"height\": 425}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-047.webp\", \"caption\": \"\", \"page\": 17, \"index\": 47, \"width\": 453, \"height\": 451}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-048.webp\", \"caption\": \"\", \"page\": 17, \"index\": 48, \"width\": 297, \"height\": 469}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-049.webp\", \"caption\": \"\", \"page\": 17, \"index\": 49, \"width\": 387, \"height\": 377}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-050.webp\", \"caption\": \"\", \"page\": 17, \"index\": 50, \"width\": 623, \"height\": 509}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-051.webp\", \"caption\": \"\", \"page\": 17, \"index\": 51, \"width\": 445, \"height\": 479}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-052.webp\", \"caption\": \"\", \"page\": 17, \"index\": 52, \"width\": 1131, \"height\": 325}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-053.webp\", \"caption\": \"\", \"page\": 17, \"index\": 53, \"width\": 423, \"height\": 637}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-054.webp\", \"caption\": \"\", \"page\": 17, \"index\": 54, \"width\": 253, \"height\": 655}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-055.webp\", \"caption\": \"\", \"page\": 18, \"index\": 55, \"width\": 491, \"height\": 659}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-056.webp\", \"caption\": \"\", \"page\": 18, \"index\": 56, \"width\": 1649, \"height\": 651}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-057.webp\", \"caption\": \"\", \"page\": 18, \"index\": 57, \"width\": 457, \"height\": 705}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-058.webp\", \"caption\": \"\", \"page\": 18, \"index\": 58, \"width\": 767, \"height\": 605}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-059.webp\", \"caption\": \"\", \"page\": 18, \"index\": 59, \"width\": 269, \"height\": 597}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-060.webp\", \"caption\": \"\", \"page\": 18, \"index\": 60, \"width\": 487, \"height\": 693}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-061.webp\", \"caption\": \"\", \"page\": 18, \"index\": 61, \"width\": 499, \"height\": 677}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-062.webp\", \"caption\": \"\", \"page\": 19, \"index\": 62, \"width\": 677, \"height\": 717}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-063.webp\", \"caption\": \"\", \"page\": 19, \"index\": 63, \"width\": 771, \"height\": 571}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-064.webp\", \"caption\": \"\", \"page\": 19, \"index\": 64, \"width\": 943, \"height\": 515}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-065.webp\", \"caption\": \"\", \"page\": 19, \"index\": 65, \"width\": 813, \"height\": 601}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-066.webp\", \"caption\": \"\", \"page\": 20, \"index\": 66, \"width\": 993, \"height\": 997}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-067.webp\", \"caption\": \"\", \"page\": 20, \"index\": 67, \"width\": 967, \"height\": 751}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-068.webp\", \"caption\": \"\", \"page\": 32, \"index\": 68, \"width\": 1029, \"height\": 807}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-069.webp\", \"caption\": \"\", \"page\": 32, \"index\": 69, \"width\": 921, \"height\": 1017}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-070.webp\", \"caption\": \"\", \"page\": 32, \"index\": 70, \"width\": 1071, \"height\": 751}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-071.webp\", \"caption\": \"\", \"page\": 32, \"index\": 71, \"width\": 721, \"height\": 963}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-072.webp\", \"caption\": \"\", \"page\": 32, \"index\": 72, \"width\": 1147, \"height\": 1077}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-073.webp\", \"caption\": \"\", \"page\": 33, \"index\": 73, \"width\": 1313, \"height\": 867}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-074.webp\", \"caption\": \"\", \"page\": 33, \"index\": 74, \"width\": 739, \"height\": 981}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-075.webp\", \"caption\": \"\", \"page\": 33, \"index\": 75, \"width\": 513, \"height\": 1231}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-076.webp\", \"caption\": \"\", \"page\": 33, \"index\": 76, \"width\": 1395, \"height\": 1241}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-077.webp\", \"caption\": \"\", \"page\": 33, \"index\": 77, \"width\": 1245, \"height\": 1133}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-078.webp\", \"caption\": \"\", \"page\": 34, \"index\": 78, \"width\": 1095, \"height\": 1083}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-079.webp\", \"caption\": \"\", \"page\": 34, \"index\": 79, \"width\": 1073, \"height\": 743}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-080.webp\", \"caption\": \"\", \"page\": 34, \"index\": 80, \"width\": 809, \"height\": 1199}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-081.webp\", \"caption\": \"\", \"page\": 34, \"index\": 81, \"width\": 757, \"height\": 1101}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-082.webp\", \"caption\": \"\", \"page\": 34, \"index\": 82, \"width\": 991, \"height\": 915}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-083.webp\", \"caption\": \"\", \"page\": 35, \"index\": 83, \"width\": 1743, \"height\": 781}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-084.webp\", \"caption\": \"\", \"page\": 35, \"index\": 84, \"width\": 1749, \"height\": 973}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-085.webp\", \"caption\": \"\", \"page\": 35, \"index\": 85, \"width\": 1483, \"height\": 1233}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-086.webp\", \"caption\": \"\", \"page\": 35, \"index\": 86, \"width\": 713, \"height\": 1197}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-087.webp\", \"caption\": \"\", \"page\": 35, \"index\": 87, \"width\": 1579, \"height\": 357}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-088.webp\", \"caption\": \"\", \"page\": 36, \"index\": 88, \"width\": 1223, \"height\": 1237}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-089.webp\", \"caption\": \"\", \"page\": 36, \"index\": 89, \"width\": 741, \"height\": 1233}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-090.webp\", \"caption\": \"\", \"page\": 36, \"index\": 90, \"width\": 1277, \"height\": 825}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-091.webp\", \"caption\": \"\", \"page\": 36, \"index\": 91, \"width\": 907, \"height\": 1133}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-092.webp\", \"caption\": \"\", \"page\": 36, \"index\": 92, \"width\": 1305, \"height\": 1233}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-093.webp\", \"caption\": \"\", \"page\": 37, \"index\": 93, \"width\": 839, \"height\": 1235}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-094.webp\", \"caption\": \"\", \"page\": 37, \"index\": 94, \"width\": 1367, \"height\": 1221}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-095.webp\", \"caption\": \"\", \"page\": 37, \"index\": 95, \"width\": 641, \"height\": 755}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-096.webp\", \"caption\": \"\", \"page\": 38, \"index\": 96, \"width\": 693, \"height\": 683}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-097.webp\", \"caption\": \"\", \"page\": 38, \"index\": 97, \"width\": 717, \"height\": 721}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-098.webp\", \"caption\": \"\", \"page\": 38, \"index\": 98, \"width\": 517, \"height\": 631}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-099.webp\", \"caption\": \"\", \"page\": 38, \"index\": 99, \"width\": 729, \"height\": 879}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-100.webp\", \"caption\": \"\", \"page\": 38, \"index\": 100, \"width\": 755, \"height\": 1065}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-101.webp\", \"caption\": \"\", \"page\": 39, \"index\": 101, \"width\": 733, \"height\": 533}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-102.webp\", \"caption\": \"\", \"page\": 39, \"index\": 102, \"width\": 337, \"height\": 707}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-103.webp\", \"caption\": \"\", \"page\": 39, \"index\": 103, \"width\": 817, \"height\": 1221}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-104.webp\", \"caption\": \"\", \"page\": 39, \"index\": 104, \"width\": 805, \"height\": 1237}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-105.webp\", \"caption\": \"\", \"page\": 39, \"index\": 105, \"width\": 813, \"height\": 1199}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-106.webp\", \"caption\": \"\", \"page\": 40, \"index\": 106, \"width\": 837, \"height\": 1231}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-107.webp\", \"caption\": \"\", \"page\": 40, \"index\": 107, \"width\": 691, \"height\": 1017}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-108.webp\", \"caption\": \"\", \"page\": 40, \"index\": 108, \"width\": 711, \"height\": 1031}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-109.webp\", \"caption\": \"\", \"page\": 40, \"index\": 109, \"width\": 1655, \"height\": 655}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-110.webp\", \"caption\": \"\", \"page\": 40, \"index\": 110, \"width\": 797, \"height\": 1229}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-111.webp\", \"caption\": \"\", \"page\": 53, \"index\": 111, \"width\": 993, \"height\": 583}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-112.webp\", \"caption\": \"\", \"page\": 53, \"index\": 112, \"width\": 679, \"height\": 487}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-113.webp\", \"caption\": \"\", \"page\": 54, \"index\": 113, \"width\": 1031, \"height\": 783}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-114.webp\", \"caption\": \"\", \"page\": 54, \"index\": 114, \"width\": 1035, \"height\": 1235}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-115.webp\", \"caption\": \"\", \"page\": 54, \"index\": 115, \"width\": 617, \"height\": 1231}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-116.webp\", \"caption\": \"\", \"page\": 55, \"index\": 116, \"width\": 477, \"height\": 1235}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-117.webp\", \"caption\": \"\", \"page\": 56, \"index\": 117, \"width\": 543, \"height\": 563}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-118.webp\", \"caption\": \"\", \"page\": 57, \"index\": 118, \"width\": 459, \"height\": 1071}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-119.webp\", \"caption\": \"\", \"page\": 58, \"index\": 119, \"width\": 479, \"height\": 529}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long515/fig-120.webp\", \"caption\": \"\", \"page\": 58, \"index\": 120, \"width\": 755, \"height\": 1141}]"
motivation: 多模态大模型在中国古典研究中的潜力缺乏专门基准评估，甲骨文等子域的能力边界尚不清楚。
method: 构建首个中国古典研究多模态基准MCS-Bench，涵盖七个子域共45项任务，并系统评测37个代表性多模态大模型。
result: 评测显示即使表现最好的模型在甲骨文等任务上仍明显不足，暴露了古文字理解方面的能力短板。
conclusion: 该基准为多模态模型在甲骨文与中国古典文献理解上的后续研究提供了统一评测平台与改进方向。
---

## 摘要
随着多模态大语言模型（MLLMs）的快速发展，其在中国古典学（CCS）——该领域在保存和弘扬中国丰富文化遗产方面发挥着至关重要的作用——中的潜力仍因缺乏专门基准而尚未得到充分探索。为填补这一空白，我们提出 MCS-Bench，这是首个专门面向 CCS 多个子领域的多模态基准。MCS-Bench 涵盖七个核心子领域（古籍文本、书法、绘画、甲骨文、印章、文物和插图），共包含 45 项精心设计的任务。通过对 37 个代表性 MLLM 的广泛评估，我们观察到即使表现最佳的模型（InternVL2.5-78B）平均得分也低于 50，表明仍有很大的提升空间。我们的分析揭示了不同任务之间的显著性能差异，并识别出光学字符识别（OCR）和文化语境解读等领域的关键挑战。MCS-Bench 不仅为面向 CCS 的 MLLM 研究建立了标准化基线，也为在通用人工智能（AGI）时代推进文化遗产保护与创新提供了有价值的见解。数据和代码将公开可用。

## Abstract
With the rapid development of Multimodal Large Language Models (MLLMs), their potential in Chinese Classical Studies (CCS), a field which plays a vital role in preserving and promoting China’s rich cultural heritage, remains largely unexplored due to the absence of specialized benchmarks. To bridge this gap, we propose MCS-Bench, the first-of-its-kind multimodal benchmark specifically designed for CCS across multiple subdomains. MCS-Bench spans seven core subdomains (Ancient Chinese Text, Calligraphy, Painting, Oracle Bone Script, Seal, Cultural Relic, and Illustration), with a total of 45 meticulously designed tasks. Through extensive evaluation of 37 representative MLLMs, we observe that even the top-performing model (InternVL2.5-78B) achieves an average score below 50, indicating substantial room for improvement. Our analysis reveals significant performance variations across different tasks and identifies critical challenges in areas such as Optical Character Recognition (OCR) and cultural context interpretation. MCS-Bench not only establishes a standardized baseline for CCS-focused MLLM research but also provides valuable insights for advancing cultural heritage preservation and innovation in the Artificial General Intelligence (AGI) era. Data and code will be publicly available.

---

## 论文详细总结（自动生成）

# MCS-Bench 论文中文结构化总结

## 1. 核心问题与整体含义

- **研究动机**：多模态大语言模型（MLLMs）在通用视觉-语言任务上快速发展，但其在**中国古典学（Chinese Classical Studies, CCS）**中的能力缺乏系统评估。
- **领域重要性**：CCS 涵盖古籍文本、书法、绘画、甲骨文、印章、文物、插图等文化资产，对保存和传播中国文化遗产至关重要；2024 年世界古典学大会也反映出该领域关注度上升。
- **关键空白**：现有 CCS 基准多为**纯文本**，规模有限；现有多模态文化基准又多面向现代文化或单一子领域，缺少面向 CCS 的多模态综合基准。
- **整体含义**：论文提出 **MCS-Bench**，声称是首个面向 CCS 多子领域的多模态基准，旨在为 MLLMs 在古典学场景中的识别、理解、知识应用建立标准化评测基线，并为 AGI 时代的文化遗产保护与创新提供参考。

## 2. 方法论

- **核心思想**：构建一个覆盖 CCS 七个核心子领域、包含 45 项细粒度任务的多模态基准，系统评估 MLLMs 在古典学场景中的综合能力。
- **七个核心子领域**：
  - 古籍文本（Ancient Chinese Text）
  - 书法（Calligraphy）
  - 绘画（Painting）
  - 甲骨文（Oracle Bone Script）
  - 印章（Seal）
  - 文物（Cultural Relic）
  - 插图（Illustration）
- **任务设计**：
  - 共 **45 项任务**，包括 **23 项多项选择题（MCQ）** 和 **22 项开放式问答（QA）**。
  - 任务覆盖 OCR、文白翻译、句读、命名实体识别、字词解释、阅读理解、出处判断、作者/朝代/标题/字体/流派识别、作品鉴赏、材质识别、画面问答、文物介绍与分类、图像-诗句匹配、图像-人物匹配、情节介绍等。
  - 数据规模为 **6,500 个图文对**；古籍文本占比最高（27.88%），甲骨文最低（3.32%）。
- **数据构建流程**：
  - **数据来源**：互联网资源（书法网站、书格、百度百科、云资源、网络图片）、开源数据集（HisDoc1B、M5HisDoc、EVOBC、HUST-OBC 等）以及 LLM 辅助生成。
  - **生成方式**：
    1. **人工创建**：人工设计 MCQ、图像问答、插图 OCR 等；
    2. **模型生成**：使用 TongGu、ERNIE-4 等生成翻译、句读、命名实体识别、字词解释、阅读理解答案；
    3. **网页抓取与模型总结**：抓取鉴赏/介绍类内容，用 Qwen2.5-32B 整合关键信息；
    4. **数据集转换**：将现有开源数据转换为统一问答格式。
  - **后处理**：
    - 图像去重：CLIP 特征余弦相似度阈值 0.95；
    - 文本去重：MinHash 估计 Jaccard 相似度，阈值 0.95；
    - 过滤损坏、模糊、无关图像及错误/不安全问答；
    - 图像统一为 JPG，像素尺寸控制在 1,365,984 以内并保持宽高比；
    - 提供简体和繁体中文版本；
    - 添加任务 ID、领域、任务名等元数据；
    - 进行图文匹配检查。
- **评测指标**：
  - MCQ 和图像问答：Accuracy；
  - 句读、命名实体识别、OCR：F1-Score；
  - 翻译：BLEU，并补充 ROUGE；
  - 开放式问答：BERTScore 与 ANLS 的平均值；
  - OCR：CR，另报告 AR、Edit Distance、Precision、Recall 等；
  - CR 可理解为基于删除、替换错误计算的字符识别正确率；AR 进一步计入插入错误；F1 为精确率与召回率的调和平均；BLEU 基于 n-gram 精度和 brevity penalty。
- **评测设置标准化**：
  - 使用 bf16 半精度推理；
  - 最大序列长度 2,048；
  - 温度 0.8，Top-p 0.95，Top-k 50；
  - 禁止模型使用外部搜索引擎；
  - MCQ 要求只输出选项字母，并进行统一人工检查。

## 3. 实验设计

- **基准场景**：以 MCS-Bench 本身作为评测基准，覆盖 7 个子领域、45 项任务、6,500 个图文对。
- **评测模型**：
  - **37 个代表性 MLLMs**，包括：
    - 闭源模型：GPT-4o、Claude-3.5-Sonnet、Gemini-1.5-Pro、Gemini-2.0-Flash；
    - 开源模型：InternVL2/InternVL2.5 系列、Qwen-VL/Qwen2-VL 系列、LLaVA 系列、MiniCPM 系列、DeepSeek-VL2 系列、GLM-4V、Ovis、Molmo、QVQ-72B-Preview 等。
  - 额外评测 **3 个专用 OCR 模型**：GOT、PaddleOCR、KanDianGuJi。
- **对比维度**：
  - 整体得分与排名；
  - 七个子领域分别得分；
  - MCQ 与开放式 QA 分开统计；
  - 六个 OCR 相关任务单独分析；
  - 闭源 vs 开源模型；
  - 同底座不同训练策略模型对比（如 Qwen2-VL-7B 与 Molmo-7B-D-0924）；
  - 慢思考模型与基线模型对比；
  - 多语言/多文化模型与英语中心模型对比。
- **补充实验**：
  - **OCR 分步实验**：在 T2–T6 五个任务上，对 4 个代表性模型设置三种输入：
    1. 仅图像+问题；
    2. 图像+问题+模型自身 OCR 结果；
    3. 图像+问题+准确 OCR 结果。
  - **人类基线**：两名电子信息专业研究生，高考语文成绩均不低于 120 分，非古典学专家，整体得分 68.24。
  - **OCR+LLM 基线**：比较 PaddleOCR、KanDianGuJi 与 Qwen2.5-7B、InternLM3-8B、LLaMA3-Chinese-8B 组合在 T2 翻译任务上的 BLEU。
  - **慢思考模型分析**：比较 Gemini-2.0-Flash-Thinking-Exp、QVQ-72B-Preview、LLaMA-3.2V-11B-CoT 与其基线模型。
  - **多语言/多文化模型评估**：LLaVA-V1.6-34B、Pangea-7B、Maya-8B。
  - **错误分析**：对 45 项任务逐一进行定性错误分析。

## 4. 资源与算力

- 论文明确提到：所有实验在 **NVIDIA A6000 GPU** 上进行。
- 推理设置：bf16 半精度，最大序列长度 2,048，温度 0.8，Top-p 0.95，Top-k 50。
- **未明确说明**：
  - 使用了多少块 A6000 GPU；
  - 总推理时长或总 GPU 小时；
  - 训练时长、能耗等。
- 由于论文主要是**评测基准**而非模型训练工作，未报告训练算力；其算力信息主要涉及推理评测，但披露不充分。

## 5. 实验数量与充分性

- **主要实验规模**：
  - 37 个 MLLMs 在 45 项任务上的完整评测；
  - 37 个 MLLMs + 3 个 OCR 模型在 6 个 OCR 任务上的专项评测；
  - 7 个子领域的细分得分与排名；
  - 45 项任务的箱线图分布分析。
- **补充实验**：
  - OCR 分步实验：4 个模型 × 5 个任务 × 3 种设置；
  - 人类基线实验；
  - OCR+LLM 基线实验；
  - 慢思考模型对比；
  - 多语言/多文化模型对比；
  - 全任务错误分析。
- **充分性评价**：
  - **优点**：模型覆盖广、任务类型多、指标多样，既有总体排名也有子领域、OCR、开放式问答和补充基线分析，整体实验量较大。
  - **局限**：
    - 未报告多次运行的均值/方差或置信区间，稳定性证据不足；
    - 部分任务样本量较小，如 T45 仅 52 题、T21 55 题、T29 69 题；
    - 未设置基准构建消融实验，例如不同数据来源、生成方式、后处理策略对评测结果的影响；
    - 闭源模型通过 API 评测，版本更新可能影响可复现性；
    - 人工构造和模型生成答案虽经过滤，但仍可能存在标注偏差；
    - 人类基线仅两名非古典学专家学生，代表性有限。
- **公平性评价**：
  - 作者统一了推理参数、提示格式和 MCQ 输出检查，并禁止外部搜索，评测流程较规范；
  - 但不同模型对中文、古典文本、OCR 的训练数据差异很大，基准本身难以完全消除模型先验差异；
  - 开放式问答使用 BERTScore+ANLS 平均，虽补充多指标，仍不能完全等价于专家判断。

## 6. 主要结论与发现

- **整体表现仍低**：
  - 最佳模型 InternVL2.5-78B 平均得分 **49.32**，仍低于 50；
  - 37 个模型平均得分 **35.46**，约 **59%** 的模型低于 40；
  - 最低 Molmo-7B-O-0924 仅 **20.18**。
- **闭源模型整体更强**：
  - 闭源模型平均 **44.83**，平均排名 **5.75**；
  - Gemini-2.0-Flash 在闭源中表现最好，得分 **46.19**；
  - 开源中 InternVL2.5 系列领先，Qwen2-VL 次之。
- **子领域差异显著**：
  - 文物领域平均最高，**53.57**；
  - 印章最低，**18.16**；
  - 甲骨文 **23.26**，古籍文本 **27.39**；
  - 绘画与插图得分相近，可能与表现风格相关。
- **OCR 是主要瓶颈之一**：
  - 全部模型 OCR 平均 CR 仅 **21.92**；
  - 最佳 MLLM 的 CR 为 **49.54**，仍低于 50；
  - 甲骨文 OCR（T28）和印章 OCR（T30）极低，原因包括字形高度抽象、数据稀缺、缺乏专门优化；
  - 专用古籍 OCR 模型 KanDianGuJi 在古籍文本上 CR 达 **83.68**，但跨领域泛化差；
  - 最佳 MLLM OCR 表现超过 GOT、PaddleOCR、KanDianGuJi 的总体平均，显示通用 MLLM 在复杂 OCR 上有潜力，但专用模型在古籍文本上仍强。
- **显式分离识别与理解可提升部分任务**：
  - 在 T2 文白翻译、T3 句读、T4 命名实体识别及 T2–T6 平均上，显式提供 OCR 结果可显著提升；
  - 提供更准确 OCR 结果进一步提升；
  - 消除 OCR 差异后，GPT-4o 在古籍理解上表现突出；
  - 但 T5 字词解释、T6 阅读理解中，提供长 OCR 文本可能分散模型对局部细节的注意力，导致性能下降。
- **慢思考模型当前不适合 CCS**：
  - QVQ-72B-Preview 不如 Qwen2-VL-72B-Instruct，且推理时间约 12 倍；
  - 弱慢思考模型存在“过度思考”、指令遵循差、答案摇摆等问题；
  - Gemini-2.0-Flash-Thinking-Exp 仅略优于 Gemini-2.0-Flash。
- **数据与训练策略影响显著**：
  - 同基于 Qwen2-7B 的 Qwen2-VL-7B 得分 40.60，远高于 Molmo-7B-D-0924 的 21.19；
  - 原因包括动态分辨率、M-RoPE、训练数据规模及领域适配差异。
- **人类基线明显领先**：
  - 人类基线 **68.24**，高于最佳模型 **18.92** 分，说明 CCS 领域仍有巨大提升空间。
- **多语言/多文化模型有优势**：
  - Pangea-7B 得分 34.18，优于 LLaVA-V1.6-34B 的 29.33 和 Maya-8B 的 27.49；
  - 多语言模型整体优于英语中心模型，但在古籍文本上优势不明显，说明古典汉语仍需专门训练。

## 7. 优点

- **首创性强**：首个面向 CCS 多子领域的多模态基准，填补了纯文本 CCS 基准与通用多模态文化基准之间的空白。
- **覆盖全面**：7 个子领域、45 项任务、6,500 个图文对，兼顾识别、理解、知识、鉴赏和多模态关联。
- **任务类型丰富**：MCQ 与开放式 QA 平衡设计，既有客观识别任务，也有鉴赏、介绍、描述等生成任务。
- **数据构建规范**：多来源采集、四种生成方式互补，并采用去重、过滤、标准化、简繁转换、元数据和图文匹配检查。
- **评测规模大**：评测 37 个 MLLM 和 3 个 OCR 模型，覆盖闭源、开源、中英文中心、多语言/多文化、慢思考模型等。
- **分析较深入**：不仅给总体排名，还提供子领域、OCR 专项、OCR 分步、慢思考、多语言模型、人类基线和逐任务错误分析。
- **评测设置较统一**：固定推理参数、禁止外部搜索、统一 MCQ 输出检查，并采用多指标评估。
- **伦理与版权意识**：声明仅用于学术研究、禁止商业用途，提醒注意历史偏差和文化误解，并遵循数据源许可。

## 8. 不足与局限

- **指标局限**：论文自述某些指标无法完全捕捉复杂古籍场景中的模型表现；开放式问答的 BERTScore/ANLS 与专家判断仍有差距。
- **数据规模与分布不均**：6,500 条数据虽具多样性，但甲骨文仅占 3.32%、216 题，印章仅 303 题；部分任务样本量较小，统计稳定性有限。
- **标注与生成偏差风险**：部分答案由 LLM 生成或网页总结，虽经人工过滤，仍可能引入错误、风格偏差或覆盖偏差；人工构造的干扰项也可能影响难度分布。
- **缺乏重复实验与方差报告**：未报告多次运行结果、置信区间或随机性影响，模型排名稳定性证据不足。
- **缺少基准构建消融**：未系统分析不同数据来源、生成方式、后处理策略对评测难度和结果的影响。
- **闭源模型可复现性问题**：API 模型版本可能变化，论文未充分讨论版本锁定和长期可复现性。
- **人类基线有限**：仅两名非古典学专家研究生参与，虽避免专家分数膨胀，但代表性有限。
- **应用限制**：基准聚焦中国古典学，文化背景强，跨文化迁移有限；数据仅限学术研究，禁止商业使用。
- **潜在文化与历史偏差**：论文伦理声明已提醒需避免强化错误或过时社会观念，但基准内容本身仍可能包含历史偏差或文化解读争议。
- **算力披露不足**：仅说明使用 A6000 GPU，未报告 GPU 数量、推理总时长和能耗，资源可复现性不完整。

（完）
