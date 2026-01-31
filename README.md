# Awesome Agentic Multimodal RAG
[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://GitHub.com/Naereen/StrapDown.js/graphs/commit-activity)
[![PR's Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](http://makeapullrequest.com)
[![arXiv](https://img.shields.io/badge/arXiv-coming%20soon-red.svg)](https://arxiv.org)

## :fire: News
- **[2026-01]** Initial release of this repository, including the first set of Agentic MM-RAG papers. Ongoing updates will be added regularly.

## :house: About
This is a curated collection of papers on **Agentic Multimodal Retrieval-Augmented Generation (Agentic MM-RAG)**, an emerging paradigm that empowers AI systems to autonomously retrieve, reason over, and generate responses using multimodal information. By integrating external knowledge retrieval with agentic decision-making capabilities, these systems can handle complex, real-world tasks that require cross-modal understanding and iterative problem-solving.

This repository organizes recent advances in agentic MM-RAG framework design, evaluation benchmarks, and domain-specific applications, providing a comprehensive view of the field’s development.

This repository is regularly updated. If you find it useful, please consider starring ⭐ the repository. Contributions are welcome—feel free to open an issue or submit a pull request to add relevant work.

![Overview of the Agentic MM-RAG pipeline.](assets/main.png)

## :memo: Table of Contents
- [**Framework and Core Function**](#framework-and-core-function)

- [**Evaluation and Benchmark**](#evaluation-and-benchmark)

- [**Domain-specifc Application**](#applications)
  - [Science](#science)
  - [Medicine](#medicine)
  - [Education](#education)
  - [Legal Affairs](#legal-affairs)
  - [Sports and Wellness](#sports-and-wellness)

## Framework and Core Function
We summarize Agentic MM-RAG frameworks (listed in alphabetical order) and annotate their **Core Functions** during the agentic pipeline: Formulate (F), Route and Use Tools (RT), Verify and Correct (VC), and Stop and Budget (SB). **Mod.** specifies which stages involve modalities beyond text, including Query (Q), Corpus (C), Evidence (E), and Generation (G). **Learning** denotes the primary training paradigm, including In-context Learning (ICL), Supervised Fine-tuning (SFT), and Reinforcement Learning (RL). Please refer to our survey for detailed method descriptions, design rationales, and comparisons across settings.

<img src="assets/table_1.png" alt="Representative MM-RAG frameworks" width="100%">

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/10 | [Boosting Knowledge Utilization in Multimodal Large Language Models via Adaptive Logits Fusion and Attention Reallocation](https://neurips.cc/virtual/2025/loc/san-diego/poster/115855) | NeurIPS 2025 | [github](https://github.com/Lackel/ALFAR) |
| 2023/11 | [Avis: Autonomous visual information seeking with large language model agent](https://arxiv.org/abs/2306.08129) | NeurIPS 2023 | - |
| 2025/10 | [CogPlanner: Unveiling the Potential of Agentic Multimodal Retrieval Augmented Generation with Planning](https://arxiv.org/abs/2501.15470) | SIGIR-AP 2025 | - |
| 2025/02 | [ColPali: Efficient Document Retrieval with Vision Language Models](https://arxiv.org/abs/2407.01449) | ICLR 2025 | [github](https://github.com/illuin-tech/colpali) |
| 2025/06 | [CoRe-MMRAG: Cross-Source Knowledge Reconciliation for Multimodal RAG](https://aclanthology.org/2025.acl-long.1583/) | ACL 2025 Main | [github](https://github.com/TyangJN/CoRe-MMRAG) |
| 2025/09 | [Cross-modal RAG: Sub-dimensional Text-to-Image Retrieval-Augmented Generation](https://arxiv.org/abs/2505.21956) | arXiv | [github](https://github.com/mengdanzhu/cross-modal-rag) |
| 2025/10 | [Deepmmsearch-r1: Empowering multimodal llms in multimodal web search](https://arxiv.org/abs/2510.12801) | arXiv | - |
| 2025/05 | [DO-RAG: A Domain-Specific QA Framework Using Knowledge Graph-Enhanced Retrieval-Augmented Generation](https://arxiv.org/abs/2505.17058) | arXiv | - |
| 2025/05 | [DocReRank: Single-Page Hard Negative Query Generation for Training Multi-Modal RAG Rerankers](https://aclanthology.org/2025.emnlp-main.436/) | EMNLP 2025 | [project](https://navvewas.github.io/DocReRank/) |
| 2025/01 | [Embodied-rag: General non-parametric embodied memory for retrieval and generation](https://arxiv.org/abs/2409.18313) | arXiv | [project](https://quanting-xie.github.io/Embodied-RAG-web/) |
| 2025/03 | [GridMind: A Multi-Agent NLP Framework for Unified, Cross-Modal NFL Data Insights](https://arxiv.org/abs/2504.08747) | arXiv |
| 2025/04 | [Hm-rag: Hierarchical multi-agent multimodal retrieval augmented generation](https://arxiv.org/abs/2504.12330) | ACM MM 2025 | [github](https://github.com/ocean-luna/HMRAG) |
| 2025/01 | [Towards interpretable radiology report generation via concept bottlenecks using a multi-agentic rag](https://arxiv.org/abs/2412.16086) | ECIR 2025 | [github](https://github.com/tifat58/IRR-with-CBM-RAG) |
| 2024/09 | [Training-Free Retrieval-Augmented Generation for Knowledge-Intensive Visual Question Answering](https://openreview.net/forum?id=IlleFmPNb6) | OpenReview | - |
| 2025/10 | [MA-RAG: Multi-Agent Retrieval-Augmented Generation via Collaborative Chain-of-Thought Reasoning](https://arxiv.org/abs/2505.20096) | arXiv | [github](https://github.com/thangylvp/MA-RAG) |
| 2025/03 | [MDocAgent: A Multi-Modal Multi-Agent Framework for Document Understanding](https://arxiv.org/abs/2503.13964) | arXiv | [github](https://github.com/aiming-lab/MDocAgent) |
| 2025/08 | [Architecting Clinical Collaboration: Multi-Agent Reasoning Systems for Multimodal Medical VQA](https://arxiv.org/abs/2507.05520) | arXiv | [github](https://github.com/karishmathakrar/arc-mediqa-magic-2025) |
| 2025/08 | [Multimodal Iterative RAG for Knowledge-Intensive Visual Question Answering](https://arxiv.org/abs/2509.00798) | arXiv | - |
| 2025/09 | [Mini-o3: Scaling up reasoning patterns and interaction turns for visual search](https://arxiv.org/abs/2509.07969) | arXiv | [github](https://github.com/Mini-o3/Mini-o3) |
| 2025/11 | [End-to-End Optimization for Multimodal Retrieval-Augmented Generation via Reward Backpropagation](https://aclanthology.org/2025.findings-emnlp.24/) | EMNLP 2025 Finding | [github](https://github.com/toward-agi/MM-Reward-RAG) |
| 2025/06 | [MMSearch-R1: Incentivizing LMMs to Search](https://arxiv.org/abs/2506.20670) | arXiv | [github](https://github.com/EvolvingLMMs-Lab/multimodal-search-r1) |
| 2024/11 | [mR$^2$AG: Multimodal Retrieval-Reflection-Augmented Generation for Knowledge-Based VQA](https://arxiv.org/abs/2411.15041) | arXiv | - |
| 2025/05 | [Benchmarking multimodal retrieval augmented generation with dynamic vqa dataset and self-adaptive planning agent](https://arxiv.org/abs/2411.02937) | arXiv | [github](https://github.com/Alibaba-NLP/OmniSearch) |
| 2025/05 | [Learning to Route Queries Across Knowledge Bases for Step-wise Retrieval-Augmented Reasoning](https://arxiv.org/abs/2505.22095) | arXiv | [github](https://github.com/OpenBMB/R1-Router) |
| 2025/04 | [Augmenting multimodal llms with self-reflective tokens for knowledge-based visual question answering](https://arxiv.org/abs/2411.16863) | CVPR 2025 | [github](https://github.com/aimagelab/ReflectiVA) |
| 2025/05 | [A Multimodal Multi-Agent Framework for Radiology Report Generation](https://arxiv.org/abs/2505.09787) | arXiv | - |
| 2026/01 | [SenseNova-MARS: Empowering Multimodal Agentic Reasoning and Search via Reinforcement Learning](https://arxiv.org/abs/2512.24330) | arXiv | [github](https://github.com/OpenSenseNova/SenseNova-MARS) |
| 2025/12 | [Skywork-R1V4: Toward Agentic Multimodal Intelligence through Interleaved Thinking with Images and DeepResearch](https://arxiv.org/abs/2512.02395) | arXiv | [github](https://github.com/SkyworkAI/Skywork-R1V) |
| 2025/09 | [Agentic AI with Orchestrator-Agent Trust: A Modular Visual Classification Framework with Trust-Aware Orchestration and RAG-Based Reasoning](https://arxiv.org/abs/2507.10571) | arXiv | [github](https://github.com/Applied-AI-Research-Lab/Orchestrator-Agent-Trust) |
| 2026/01 | [WebRAGent: Retrieval-Augmented Generation for Multimodal Web Agent Planning](https://openreview.net/forum?id=L1VPZFbAcu) | OpenReview | - | Web Agent |
| 2025/07 | [WebSailor: Navigating Super-human Reasoning for Web Agent](https://arxiv.org/abs/2507.02592) | arXiv | [github](https://github.com/Alibaba-NLP/DeepResearch) | Web Agent |
| 2025/09 | [Webwatcher: Breaking new frontier of vision-language deep research agent](https://arxiv.org/abs/2508.05748) | arXiv | [github](https://github.com/Alibaba-NLP/DeepResearch) | Web Agent |


## Evaluation and Benchmark
We summarize benchmarks across four evaluation dimensions: (1) **Retrieval Specification**, which assesses whether the system explicitly formulates step-level information needs; (2) **Retrieval Quality**, which evaluates whether appropriate sources and tools are selected and evidence is localized to correct citable units; (3) **Evidence Grounding**, which measures whether generated responses are properly grounded in retrieved evidence with accurate citation or alignment; and (4) **Stopping Optimality**, which evaluates whether the system terminates effectively under budget constraints by balancing marginal evidence gains against interaction cost. Please refer to our survey for detailed descriptions of these dimensions and benchmark works.

<img src="assets/benchmark.png" alt="Representative benchmark" width="100%">

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/10 | [CogPlanner: Unveiling the Potential of Agentic Multimodal Retrieval Augmented Generation with Planning](https://arxiv.org/abs/2501.15470) | SIGIR-AP 2025 | - |
| 2025/11 | [MC-Search: Benchmarking Multimodal Agentic RAG with Structured Reasoning Chains](https://openreview.net/forum?id=JEGDp1E4OH) | OpenReview | [github](https://github.com/YennNing/MC-Search) |
| 2025/08 | [Mm-browsecomp: A comprehensive benchmark for multimodal browsing agents](https://arxiv.org/abs/2508.13186) | arXiv | [github](https://github.com/MMBrowseComp/MM-BrowseComp) |
| 2025/07 | [Longdocurl: a comprehensive multimodal long document benchmark integrating understanding, reasoning, and locating](https://arxiv.org/abs/2412.18424) | ACL 2025 Main | [github](https://github.com/dengc2023/LongDocURL) |
| 2024/11 | [mR$^2$AG: Multimodal Retrieval-Reflection-Augmented Generation for Knowledge-Based VQA](https://arxiv.org/abs/2411.15041) | arXiv | - |
| 2025/10 | [MMLongBench: Benchmarking Long-Context Vision-Language Models Effectively and Thoroughly](https://arxiv.org/abs/2505.10610) | NeurIPS 2025 | [github](https://github.com/EdinburghNLP/MMLongBench) |
| 2024/10 | [UDA: A Benchmark Suite for Retrieval Augmented Generation in Real-World Document Analysis](https://arxiv.org/abs/2406.15187) | NeurIPS 2025 | [github](https://github.com/qinchuanhui/UDA-Benchmark) |
| 2025/04 | [Vdocrag: Retrieval-augmented generation over visually-rich documents](https://arxiv.org/abs/2504.09795) | CVPR 2025 | [github](https://github.com/nttmdlab-nlp/VDocRAG) |
| 2025/11 | [CaptionQA: Is Your Caption as Useful as the Image Itself?](https://arxiv.org/abs/2511.21025) | arXiv | [github](https://github.com/bronyayang/CaptionQA) |
| 2025/09 | [FinRAGBench-V: A Benchmark for Multimodal RAG with Visual Citation in the Financial Domain](https://arxiv.org/abs/2505.17471) | EMNLP 2025 | [github](https://github.com/zhaosuifeng/FinRAGBench-V) |
| 2025/04 | [MRAMG-Bench: A BeyondText Benchmark for Multimodal Retrieval-Augmented Multimodal Generation](https://arxiv.org/abs/2502.04176) | SIGIR 2025 | [github](https://github.com/MRAMG-Bench/MRAMG) |
| 2025/10 | [RAG-IGBench: Innovative Evaluation for RAG-based Interleaved Generation in Open-domain Question Answering](https://www.arxiv.org/abs/2512.05119) | NeurIPS 2025 | [github](https://github.com/zry13/RAG-IGBench) |
| 2025/08 | [BrowseComp-Plus: A More Fair and Transparent Evaluation Benchmark of Deep-Research Agent](https://arxiv.org/abs/2508.06600) | arXiv | [github](https://github.com/texttron/BrowseComp-Plus) |
| 2025/10 | [CRAG-MM: Multi-modal Multi-turn Comprehensive RAG Benchmark](https://arxiv.org/abs/2510.26160) | arXiv | [github](https://github.com/cruiseresearchgroup/KDD-Cup-2025-Meta-CRAG-MM) |
| 2025/05 | [Benchmarking multimodal retrieval augmented generation with dynamic vqa dataset and self-adaptive planning agent](https://arxiv.org/abs/2411.02937) | arXiv | [github](https://github.com/Alibaba-NLP/OmniSearch) |



## Applications
### Science

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/11 | [Quest2DataAgent: Automating End-to-End Scientific Data Collection](https://aclanthology.org/2025.emnlp-demos.36/) | EMNLP 2025 | [github](https://github.com/Tianyu-yang-anna/Quest2DataAgent) |
| 2025/04 | [CollEX - A Multimodal Agentic RAG System Enabling Interactive Exploration of Scientific Collections](https://aclanthology.org/2025.magmar-1.2/) | MAGMaR 2025 | [github](https://github.com/uhh-lt/fundus-murag) |
| 2024/09 | [The ai scientist: Towards fully automated open-ended scientific discovery](https://arxiv.org/abs/2408.06292) | arXiv | [github](https://github.com/SakanaAI/AI-Scientist) |

### Medicine

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/08 | [Patho-agenticrag: Towards multimodal agentic retrieval-augmented generation for pathology vlms via reinforcement learning](https://arxiv.org/abs/2508.02258) | AAAI 2026 | [github](https://github.com/Wenchuan-Zhang/Patho-AgenticRAG) |
| 2025/05 | [Mmed-rag: Versatile multimodal rag system for medical vision language models](https://arxiv.org/abs/2410.13085) | ICLR 2025 | [github](https://github.com/richard-peng-xia/MMed-RAG) |
| 2025/01 | [Towards interpretable radiology report generation via concept bottlenecks using a multi-agentic rag](https://arxiv.org/abs/2412.16086) | ECIR 2025 | [github](https://github.com/tifat58/IRR-with-CBM-RAG) |
| 2025/05 | [A Multimodal Multi-Agent Framework for Radiology Report Generation](https://arxiv.org/abs/2505.09787) | arXiv | - |

### Education

| Date | Paper | Venue | Page |
| :--: | :-- | :--: | :--: |
| 2025/11 | [KA-RAG: Integrating Knowledge Graphs and Agentic Retrieval-Augmented Generation for an Intelligent Educational Question-Answering Model](https://www.mdpi.com/2076-3417/15/23/12547) | MDPI Applied Sciences | - |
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
| 2025/10 | [Agentic generative AI for media content discovery at the national football league](https://arxiv.org/abs/2510.07297) | ISACE 2026 | - |
| 2024/10 | [From barriers to tactics: A behavioral science-informed agentic workflow for personalized nutrition coaching](https://arxiv.org/abs/2410.14041) | arXiv | - |

## Acknowledgement

We thank the creators of [Awesome-LLM-3D](https://github.com/ActiveVisionLab/Awesome-LLM-3D)￼and [Awesone-AIGC-3D](https://github.com/hitcslj/Awesome-AIGC-3D) for their well-organized repositories, which inspired the structure of this GitHub template.

<!-- ## Citation

If you find this project useful in your research, please consider citing:

```BibTeX
@article{tang2025human,
  title={Human-Centric Foundation Models: Perception, Generation and Agentic Modeling},
  author={Tang, Shixiang and Wang, Yizhou and Chen, Lu and Wang, Yuan and Peng, Sida and Xu, Dan and Ouyang, Wanli},
  journal={arXiv preprint arXiv:2502.08556},
  year={2025}
}
``` -->

## Contact
Tianyu Yang: tyang4@nd.edu  
Wenliang Guo: guowenli@msu.edu

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Tianyu-yang-anna/Awesome-Agentic-Multimodal-RAG&type=Date)](https://star-history.com/#Tianyu-yang-anna/Awesome-Agentic-Multimodal-RAG&Date)