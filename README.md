# Awesome Agentic Multimodal RAG
[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://GitHub.com/Naereen/StrapDown.js/graphs/commit-activity)
[![PR's Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](http://makeapullrequest.com)
[![arXiv](https://img.shields.io/badge/arXiv-coming%20soon-red.svg)](https://arxiv.org)

## :fire: News
- **[2026-08]** Refreshed publication venues and final titles for papers that have since appeared in archival conferences and journals.
- **[2026-01]** Initial release of this repository, including the first set of Agentic MM-RAG papers. Ongoing updates will be added regularly.

## :house: About
This is a curated collection of papers on **Agentic Multimodal Retrieval-Augmented Generation (Agentic MM-RAG)**, an emerging paradigm that empowers AI systems to autonomously retrieve, reason over, and generate responses using multimodal information. By integrating external knowledge retrieval with agentic decision-making capabilities, these systems can handle complex, real-world tasks that require cross-modal understanding and iterative problem-solving.

This repository organizes recent advances in agentic MM-RAG framework design, evaluation benchmarks, and domain-specific applications, providing a comprehensive view of the field’s development.

This repository is regularly updated. Contributions are welcome during and after review; the public repository link will be restored in the non-anonymous version.


## :memo: Table of Contents
- [**Framework and Core Function**](#framework-and-core-function)
- [**Evaluation and Benchmark**](#evaluation-and-benchmark)
- [**Domain-specific Application**](#applications)
  - [Science](#science)
  - [Medicine](#medicine)
  - [Education](#education)
  - [Legal Affairs](#legal-affairs)
  - [Sports and Wellness](#sports-and-wellness)

## Framework and Core Function
We summarize Agentic MM-RAG frameworks (listed in alphabetical order) and annotate their **Core Functions** during the agentic pipeline: Formulate (F), Route and Use Tools (RT), Verify and Correct (VC), and Stop and Budget (SB). **Mod.** specifies which stages involve modalities beyond text, including Query (Q), Corpus (C), Evidence (E), and Generation (G). **Learning** denotes the primary training paradigm, including In-context Learning (ICL), Supervised Fine-tuning (SFT), and Reinforcement Learning (RL). Please refer to our survey for detailed method descriptions, design rationales, and comparisons across settings.


| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/10 | [Boosting Knowledge Utilization in Multimodal Large Language Models via Adaptive Logits Fusion and Attention Reallocation](https://neurips.cc/virtual/2025/loc/san-diego/poster/115855) | NeurIPS 2025 | [github](https://github.com/Lackel/ALFAR) |
| 2023/11 | [Avis: Autonomous visual information seeking with large language model agent](https://arxiv.org/abs/2306.08129) | NeurIPS 2023 | - |
| 2025/10 | [CogPlanner: Unveiling the Potential of Agentic Multimodal Retrieval Augmented Generation with Planning](https://arxiv.org/abs/2501.15470) | SIGIR-AP 2025 | - |
| 2025/02 | [ColPali: Efficient Document Retrieval with Vision Language Models](https://arxiv.org/abs/2407.01449) | ICLR 2025 | [github](https://github.com/illuin-tech/colpali) |
| 2025/06 | [CoRe-MMRAG: Cross-Source Knowledge Reconciliation for Multimodal RAG](https://aclanthology.org/2025.acl-long.1583/) | ACL 2025 Main | [github](https://github.com/TyangJN/CoRe-MMRAG) |
| 2025/09 | [Cross-modal RAG: Sub-dimensional Text-to-Image Retrieval-Augmented Generation](https://arxiv.org/abs/2505.21956) | arXiv | [github](https://github.com/mengdanzhu/cross-modal-rag) |
| 2025/10 | [DeepMMSearch-R1: Empowering Multimodal LLMs in Multimodal Web Search](https://arxiv.org/abs/2510.12801) | arXiv | - |
| 2025/05 | [DO-RAG: A Domain-Specific QA Framework Using Knowledge Graph-Enhanced Retrieval-Augmented Generation](https://doi.org/10.1007/978-981-95-7394-3_28) | WISE 2025 WS | - |
| 2025/05 | [DocReRank: Single-Page Hard Negative Query Generation for Training Multi-Modal RAG Rerankers](https://aclanthology.org/2025.emnlp-main.436/) | EMNLP 2025 | [project](https://navvewas.github.io/DocReRank/) |
| 2025/01 | [Embodied-RAG: General Non-Parametric Embodied Memory for Retrieval and Generation](https://neurips.cc/virtual/2024/106578) | NeurIPS 2024 WS | [project](https://quanting-xie.github.io/Embodied-RAG-web/) |
| 2025/03 | [GridMind: A Multi-Agent NLP Framework for Unified, Cross-Modal NFL Data Insights](https://arxiv.org/abs/2504.08747) | arXiv | - |
| 2025/04 | [HM-RAG: Hierarchical Multi-Agent Multimodal Retrieval Augmented Generation](https://arxiv.org/abs/2504.12330) | ACM MM 2025 | [github](https://github.com/ocean-luna/HMRAG) |
| 2025/01 | [Towards Interpretable Radiology Report Generation via Concept Bottlenecks Using a Multi-Agentic RAG](https://arxiv.org/abs/2412.16086) | ECIR 2025 | [github](https://github.com/tifat58/IRR-with-CBM-RAG) |
| 2024/09 | [Training-Free Retrieval-Augmented Generation for Knowledge-Intensive Visual Question Answering](https://openreview.net/forum?id=IlleFmPNb6) | OpenReview | - |
| 2025/10 | [MA-RAG: Multi-Agent Retrieval-Augmented Generation via Collaborative Chain-of-Thought Reasoning](https://arxiv.org/abs/2505.20096) | arXiv | [github](https://github.com/thangylvp/MA-RAG) |
| 2025/03 | [MDocAgent: A Multi-Modal Multi-Agent Framework for Document Understanding](https://arxiv.org/abs/2503.13964) | arXiv | [github](https://github.com/aiming-lab/MDocAgent) |
| 2025/08 | [Architecting Clinical Collaboration: Multi-Agent Reasoning Systems for Multimodal Medical VQA](https://arxiv.org/abs/2507.05520) | arXiv | [github](https://github.com/karishmathakrar/arc-mediqa-magic-2025) |
| 2025/08 | [Multimodal Iterative RAG for Knowledge-Intensive Visual Question Answering](https://arxiv.org/abs/2509.00798) | arXiv | - |
| 2025/09 | [Mini-o3: Scaling Up Reasoning Patterns and Interaction Turns for Visual Search](https://proceedings.iclr.cc/paper_files/paper/2026/hash/7c40c5050bd029a3ea7ff8b01412f735-Abstract-Conference.html) | ICLR 2026 | [github](https://github.com/Mini-o3/Mini-o3) |
| 2025/11 | [End-to-End Optimization for Multimodal Retrieval-Augmented Generation via Reward Backpropagation](https://aclanthology.org/2025.findings-emnlp.24/) | EMNLP 2025 Findings | [github](https://github.com/toward-agi/MM-Reward-RAG) |
| 2025/06 | [MMSearch-R1: Incentivizing LMMs to Search](https://aclanthology.org/2026.acl-long.114/) | ACL 2026 Main | [github](https://github.com/EvolvingLMMs-Lab/multimodal-search-r1) |
| 2024/11 | [mR$^2$AG: Multimodal Retrieval-Reflection-Augmented Generation for Knowledge-Based VQA](https://arxiv.org/abs/2411.15041) | IEEE TMM 2026 | - |
| 2025/05 | [Benchmarking Multimodal Retrieval Augmented Generation with Dynamic VQA Dataset and Self-Adaptive Planning Agent](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ee5bb72130c332c3d4bf8d231e617506-Abstract-Conference.html) | ICLR 2025 | [github](https://github.com/Alibaba-NLP/OmniSearch) |
| 2025/05 | [Learning to Route Queries Across Knowledge Bases for Step-wise Retrieval-Augmented Reasoning](https://arxiv.org/abs/2505.22095) | arXiv | [github](https://github.com/OpenBMB/R1-Router) |
| 2025/04 | [Augmenting Multimodal LLMs with Self-Reflective Tokens for Knowledge-Based Visual Question Answering](https://arxiv.org/abs/2411.16863) | CVPR 2025 | [github](https://github.com/aimagelab/ReflectiVA) |
| 2025/05 | [A Multimodal Multi-Agent Framework for Radiology Report Generation](https://arxiv.org/abs/2505.09787) | arXiv | - |
| 2026/01 | [SenseSearch: Empowering Vision-Language Models with High-Resolution Agentic Search-Reasoning via Reinforcement Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Chng_SenseSearch_Empowering_Vision-Language_Models_with_High-Resolution_Agentic_Search-Reasoning_via_Reinforcement_CVPR_2026_paper.html) | CVPR 2026 | [github](https://github.com/OpenSenseNova/SenseNova-MARS) |
| 2025/12 | [Skywork-R1V4: Toward Agentic Multimodal Intelligence through Interleaved Thinking with Images and DeepResearch](https://arxiv.org/abs/2512.02395) | arXiv | [github](https://github.com/SkyworkAI/Skywork-R1V) |
| 2025/09 | [Agentic AI with Orchestrator-Agent Trust: A Modular Visual Classification Framework with Trust-Aware Orchestration and RAG-Based Reasoning](https://doi.org/10.1109/ACCESS.2026.3662282) | IEEE Access 2026 | [github](https://github.com/Applied-AI-Research-Lab/Orchestrator-Agent-Trust) |
| 2026/01 | [WebRAGent: Retrieval-Augmented Generation for Multimodal Web Agent Planning](https://openreview.net/forum?id=L1VPZFbAcu) | OpenReview | - |
| 2025/07 | [WebSailor: Navigating Super-human Reasoning for Web Agent](https://arxiv.org/abs/2507.02592) | arXiv | [github](https://github.com/Alibaba-NLP/DeepResearch) |
| 2025/09 | [WebWatcher: Breaking New Frontiers of Vision-Language Deep Research Agent](https://iclr.cc/virtual/2026/poster/10011178) | ICLR 2026 | [github](https://github.com/Alibaba-NLP/DeepResearch) |

## Evaluation and Benchmark
We summarize benchmarks across four evaluation dimensions: (1) **Retrieval Specification**, which assesses whether the system explicitly formulates step-level information needs; (2) **Retrieval Quality**, which evaluates whether appropriate sources and tools are selected and evidence is localized to correct citable units; (3) **Evidence Grounding**, which measures whether generated responses are properly grounded in retrieved evidence with accurate citation or alignment; and (4) **Stopping Optimality**, which evaluates whether the system terminates effectively under budget constraints by balancing marginal evidence gains against interaction cost. Please refer to our survey for detailed descriptions of these dimensions and benchmark works.


| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2026/12 | [AICC Bench: Do Full-Duplex Assistants Search When Needed and Deliver Correct Answers in Time?](https://arxiv.org/abs/2612.30293) | arXiv | [dataset](https://huggingface.co/datasets/sungguk/aicc-bench) |
| 2025/10 | [CogPlanner: Unveiling the Potential of Agentic Multimodal Retrieval Augmented Generation with Planning](https://arxiv.org/abs/2501.15470) | SIGIR-AP 2025 | - |
| 2025/11 | [MC-Search: Benchmarking Multimodal Agentic RAG with Structured Reasoning Chains](https://openreview.net/forum?id=JEGDp1E4OH) | OpenReview | [github](https://github.com/YennNing/MC-Search) |
| 2025/08 | [MM-BrowseComp: A Comprehensive Benchmark for Multimodal Browsing Agents](https://arxiv.org/abs/2508.13186) | arXiv | [github](https://github.com/MMBrowseComp/MM-BrowseComp) |
| 2025/07 | [LongDocURL: A Comprehensive Multimodal Long Document Benchmark Integrating Understanding, Reasoning, and Locating](https://arxiv.org/abs/2412.18424) | ACL 2025 Main | [github](https://github.com/dengc2023/LongDocURL) |
| 2024/11 | [mR$^2$AG: Multimodal Retrieval-Reflection-Augmented Generation for Knowledge-Based VQA](https://arxiv.org/abs/2411.15041) | IEEE TMM 2026 | - |
| 2025/10 | [MMLongBench: Benchmarking Long-Context Vision-Language Models Effectively and Thoroughly](https://arxiv.org/abs/2505.10610) | NeurIPS 2025 | [github](https://github.com/EdinburghNLP/MMLongBench) |
| 2024/10 | [UDA: A Benchmark Suite for Retrieval Augmented Generation in Real-World Document Analysis](https://papers.neurips.cc/paper_files/paper/2024/hash/7c06759d1a8567f087b02e8589454917-Abstract-Datasets_and_Benchmarks_Track.html) | NeurIPS 2024 D&B | [github](https://github.com/qinchuanhui/UDA-Benchmark) |
| 2025/04 | [VDocRAG: Retrieval-Augmented Generation over Visually-Rich Documents](https://arxiv.org/abs/2504.09795) | CVPR 2025 | [github](https://github.com/nttmdlab-nlp/VDocRAG) |
| 2025/11 | [CaptionQA: Is Your Caption as Useful as the Image Itself?](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_CaptionQA_Is_Your_Caption_as_Useful_as_the_Image_Itself_CVPR_2026_paper.html) | CVPR 2026 | [github](https://github.com/bronyayang/CaptionQA) |
| 2025/09 | [FinRAGBench-V: A Benchmark for Multimodal RAG with Visual Citation in the Financial Domain](https://arxiv.org/abs/2505.17471) | EMNLP 2025 | [github](https://github.com/zhaosuifeng/FinRAGBench-V) |
| 2025/04 | [MRAMG-Bench: A Comprehensive Benchmark for Advancing Multimodal Retrieval-Augmented Multimodal Generation](https://doi.org/10.1145/3726302.3730288) | SIGIR 2025 | [github](https://github.com/MRAMG-Bench/MRAMG) |
| 2025/10 | [RAG-IGBench: Innovative Evaluation for RAG-based Interleaved Generation in Open-domain Question Answering](https://papers.nips.cc/paper_files/paper/2025/hash/b0a4b3e384b4554e65a47ad1f6b0310a-Abstract-Datasets_and_Benchmarks_Track.html) | NeurIPS 2025 D&B | [github](https://github.com/zry13/RAG-IGBench) |
| 2025/08 | [BrowseComp-Plus: A Fair and Disentangled Evaluation Benchmark for Deep Search Agents](https://aclanthology.org/2026.acl-long.1023/) | ACL 2026 Main | [github](https://github.com/texttron/BrowseComp-Plus) |
| 2025/10 | [CRAG-MM: Multi-modal Multi-turn Comprehensive RAG Benchmark](https://arxiv.org/abs/2510.26160) | KDD 2026 D&B | [github](https://github.com/facebookresearch/CRAG-MM) |
| 2025/05 | [Benchmarking Multimodal Retrieval Augmented Generation with Dynamic VQA Dataset and Self-Adaptive Planning Agent](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ee5bb72130c332c3d4bf8d231e617506-Abstract-Conference.html) | ICLR 2025 | [github](https://github.com/Alibaba-NLP/OmniSearch) |

## Applications
### Science

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/11 | [Quest2DataAgent: Automating End-to-End Scientific Data Collection](https://aclanthology.org/2025.emnlp-demos.36/) | EMNLP 2025 | - |
| 2025/04 | [CollEX - A Multimodal Agentic RAG System Enabling Interactive Exploration of Scientific Collections](https://aclanthology.org/2025.magmar-1.2/) | MAGMaR 2025 | [github](https://github.com/uhh-lt/fundus-murag) |
| 2024/09 | [The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery](https://arxiv.org/abs/2408.06292) | arXiv | [github](https://github.com/SakanaAI/AI-Scientist) |

### Medicine

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/08 | [Patho-AgenticRAG: Towards Multimodal Agentic Retrieval-Augmented Generation for Pathology VLMs via Reinforcement Learning](https://arxiv.org/abs/2508.02258) | AAAI 2026 | [github](https://github.com/Wenchuan-Zhang/Patho-AgenticRAG) |
| 2025/05 | [MMed-RAG: Versatile Multimodal RAG System for Medical Vision Language Models](https://arxiv.org/abs/2410.13085) | ICLR 2025 | [github](https://github.com/richard-peng-xia/MMed-RAG) |
| 2025/01 | [Towards Interpretable Radiology Report Generation via Concept Bottlenecks Using a Multi-Agentic RAG](https://arxiv.org/abs/2412.16086) | ECIR 2025 | [github](https://github.com/tifat58/IRR-with-CBM-RAG) |
| 2025/05 | [A Multimodal Multi-Agent Framework for Radiology Report Generation](https://arxiv.org/abs/2505.09787) | arXiv | - |

### Education

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/11 | [KA-RAG: Integrating Knowledge Graphs and Agentic Retrieval-Augmented Generation for an Intelligent Educational Question-Answering Model](https://www.mdpi.com/2076-3417/15/23/12547) | Applied Sciences 2025 | - |
| 2025/06 | [Parrot: An Agentic Classroom AI](https://openreview.net/forum?id=qx8NYuQh4v) | ICML 2025 WS | - |
| 2025/05 | [Uni-Retrieval: A Multi-Style Retrieval Framework for STEM's Education](https://aclanthology.org/2025.acl-long.502/) | ACL 2025 Main | [github](https://github.com/CuriseJia/ACL25-Uni-Retrieval) |

### Legal Affairs

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/10 | [Agentic RAG-Based Legal Advisory Chatbot: A Knowledge-Driven Approach for Vietnamese Legal System](https://www.scitepress.org/Papers/2025/137354/137354.pdf) | IC3K 2025 | - |
| 2025/09 | [PAKTON: A Multi-Agent Framework for Question Answering in Long Legal Agreements](https://aclanthology.org/2025.emnlp-main.403/) | EMNLP 2025 | [github](https://github.com/petrosrapto/PAKTON) |

### Sports and Wellness

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2026/01 | [A Closed-Loop Multi-Agent System Driven by LLMs for Meal-Level Personalized Nutrition Management](https://www.arxiv.org/abs/2601.04491) | RAAI 2025 | - |
| 2025/12 | [COACH: Collaborative Agents for Contextual Highlighting-A Multi-Agent Framework for Sports Video Analysis](https://arxiv.org/abs/2512.01853) | AAAI 2026 WS | [project](https://aiden1020.github.io/COACH-project-page/) |
| 2025/10 | [Agentic Generative AI for Media Content Discovery at the National Football League](https://arxiv.org/abs/2510.07297) | ISACE 2026 | - |
| 2024/10 | [A Behavioral Science-Informed Agentic Workflow for Personalized Nutrition Coaching: Development and Validation Study](https://formative.jmir.org/2025/1/e75421) | JMIR Form Res 2025 | - |


