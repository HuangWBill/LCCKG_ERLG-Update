<div align="center">

<h1>Land Cover Concept Knowledge Graph and Efficient Relationship Learning with Graph Reasoning for Incremental Knowledge Graph Updating</h1>

<div>
    <h3><strong>LCCKG & ERLG-Update</strong></h3>
</div>

<div>
    <strong>Wubiao Huang</strong>, Huchen Li, Haibing Liu, Zizhen Chen, Fei Deng*
</div>

<div>
    <h4 align="center">
        This repository is an official implementation of  <a href="https://doi.org/10.1080/15481603.2026.2773290" target='_blank'>[Paper]</a> <a href="https://github.com/HuangWBill/LCCKG_ERLG-Update/blob/master/paper.pdf" target='_blank'>[PDF]</a>
    </h4>
</div>

</div>

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE.Apache-2.0)

___________

<<<<<<< HEAD
> ⭐ **The complete training and inference code will be made publicly available between June and August 2027. This repository will be updated accordingly.**
=======
> The paper is currently under review. The source code, pretrained resources, and documentation will be released immediately after paper acceptance.
>>>>>>> 7a7127729ce62c26a2545636e05c9063b1a9d438

___________

## Table of Contents
* [News](#news)
* [Overview](#overview)
* [Framework](#framework)
* [LCCKG](#lcckg)
* [ERLG-Update](#erlg-update)
* [Supported LLMs](#supported-llms)
* [Benchmark Results](#benchmark-results)
* [Downstream Applications](#downstream-applications)
* [Citation](#citation)
* [Acknowledgement](#acknowledgements)
* [Contact](#contact)

___________
## News

- [2026-11-30] The **paper** has been accepted by ***GIScience & Remote Sensing***.
- [2025-4-25] The work was completed.

___________
# Overview

This repository presents **LCCKG**, the comprehensive **Land Cover Concept Knowledge Graph** for Earth observation, together with **ERLG-Update**, an efficient framework for incremental knowledge graph updating using Large Language Models (LLMs) and graph reasoning.

Unlike conventional knowledge graph completion methods that require model retraining or exhaustive pairwise prediction, ERLG-Update performs incremental graph expansion through three coordinated stages:

- **Entity Linking**
- **Relationship Generation**
- **Graph Reasoning**

The proposed framework achieves state-of-the-art accuracy while reducing LLM calls by over **99%** and completing graph updates within **824 seconds**, instead of several hours.

---

# Framework

<p align="center">
<img src="figures/01.jpg" width="95%">
</p>

The proposed ERLG-Update consists of three major stages:

---

# Land Cover Concept Knowledge Graph (LCCKG)

Download Link：LCCKG

The proposed knowledge graph contains

| Item |                                       Statistics |
|------|-------------------------------------------------:|
| Land-cover concepts |                                          **383** |
| Knowledge triples |                                      **146,306** |
| Relation types | synonym / contain / subclass / different classes |
| Source papers |                                        **2,499** |
| Public datasets analyzed |                                          **127** |

The knowledge graph is constructed from large-scale remote sensing literature and publicly available benchmark datasets, providing standardized semantic relationships for land-cover concepts.
<p align="center">
<img src="figures/03.png" width="95%">
</p>

---

# ERLG-Update

Instead of predicting relationships between every pair of entities, ERLG-Update performs:

1. Candidate entity retrieval using semantic embeddings.
2. LLM-based relationship prediction.
3. Graph reasoning for automatic triple completion.

This significantly improves both efficiency and consistency during incremental graph updating.
<p align="center">
<img src="figures/02.jpg" width="95%">
</p>

---

# Supported LLMs

The framework has been evaluated using various large language models, including:

- DeepSeek-V3
- DeepSeek-R1
- GPT-4o
- Gemini 2.0
- Qwen2.5
- LLaMA3.3
- Gemma2
- Yi
- Vicuna
- LLaVA

Users can easily integrate other instruction-following LLMs.

---

# Benchmark Results

Compared with existing knowledge graph completion methods, ERLG-Update achieves:

- Higher prediction accuracy
- Fewer LLM calls
- Faster updating speed
- Better logical consistency

It completes the update of **75 unseen concepts** in only **824 seconds**, while requiring just **226 LLM calls**, substantially outperforming previous approaches.

<table>
<tr>
<th colspan=2>Method</th><th>OA (%)</th><th>mF1 (%)</th>
</tr>
<tr>
<td align="center" rowspan=3>Embedding-based methods</td><td align="center">DistMult</td><td align="center">92.90</td><td align="center">55.02</td>
</tr>
<tr>
<td align="center">ComplEx</td><td align="center">94.48</td><td align="center">66.55</td>
</tr>
<tr>
<td align="center">ConvE</td><td align="center">93.52</td><td align="center">55.34</td>
</tr>
<tr>
<td align="center" rowspan=2>Text-based methods</td><td align="center">KG-BERT-a</td><td align="center">95.74</td><td align="center">75.38</td>
</tr>
<tr>
<td align="center">KG-BERT-b</td><td align="center">95.81</td><td align="center">78.45</td>
</tr>
<tr>
<td align="center" rowspan=3>Text-based methods</td><td align="center">KG-LLM</td><td align="center">91.00</td><td align="center">49.70</td>
</tr>
<tr>
<td align="center">CP-KGC</td><td align="center">96.02</td><td align="center">77.95</td>
</tr>
<tr>
<td align="center">ERLG-Update(DeepSeek-V3)</td><td align="center">96.03</td><td align="center">81.25</td>
</tr>
</table>

<p align="center">
<img src="figures/04.jpg" width="95%">
</p>

---

# Downstream Applications

LCCKG can be directly applied to remote sensing Open-Vocabulary Semantic Segmentation (OVSS).

Replacing manually designed class prompts with LCCKG-generated semantic expansions consistently improves segmentation accuracy across multiple benchmark datasets, with average gains of approximately:

| Dataset | Average mIoU Improvement |
|----------|-------------------------:|
| Potsdam | +7.66% |
| FLAIR #1 | +6.23% |
| BLU | +8.12% |

---

# Citation

```bibtex
@article{Huang31122026,
author = {Huang, Wubiao and Li, Huchen and Liu, Haibing and Chen, Zizhen and Deng, Fei},
title = {A graph reasoning-based framework for incremental updating of an open-world land cover concept knowledge graph},
journal = {GIScience \& Remote Sensing},
volume = {63},
number = {1},
pages = {2773290},
year = {2026},
publisher = {Taylor \& Francis},
doi = {10.1080/15481603.2026.2773290},
URL = {https://doi.org/10.1080/15481603.2026.2773290},
}
```

---
## Acknowledgements

This project benefits from several excellent open-source projects and models, including:

- Neo4j
- Sentence-Transformers
- Ollama
- LLM

We sincerely thank the authors and developers for their outstanding contributions to the open-source community.

---
## Contact

<<<<<<< HEAD
If you have any questions or suggestions, feel free to contact [Wubiao Huang](huangwubiao@whu.edu.cn).
=======
For academic inquiries, please contact:

Wubiao Huang

E-mail: huangwubiao@whu.edu.cn

---

⭐ **This repository will be continuously updated throughout the review process and after publication.**
>>>>>>> 7a7127729ce62c26a2545636e05c9063b1a9d438
