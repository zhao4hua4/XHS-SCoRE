> 🎉 **2026 年 10 月**　XHS-SCoRE 已发表于 EMNLP 2026 主会论文集。[ACL Anthology 正式论文](https://aclanthology.org/2026.emnlp-main.379/)

# 心理效应可见，计算识别困难：大语言模型能生成诱发社会比较的帖子，却难以在自然帖子中识别这种比较

**Hua Zhao · Jiapei Gu · Michelle Mingyue Gu**

[English](README.md) · 简体中文

[![EMNLP 2026 主会](https://img.shields.io/badge/EMNLP%202026-Main%20Conference-1f6feb)](https://2026.emnlp.org/)
[![ACL Anthology 正式论文](https://img.shields.io/badge/ACL%20Anthology-EMNLP%202026-1f6feb)](https://aclanthology.org/2026.emnlp-main.379/)
[![arXiv](https://img.shields.io/badge/arXiv-2605.01017-b31b1b.svg)](https://arxiv.org/abs/2605.01017)
[![中文论文导读](https://img.shields.io/badge/Interactive%20Paper-PAPER.zh--CN.md-6f42c1)](PAPER.zh-CN.md)
[![版本](https://img.shields.io/badge/version-v1.0.0-2ea44f)](VERSION)
[![许可证](https://img.shields.io/badge/license-CC%20BY--NC%204.0-lightgrey)](LICENSE)

> 🤖 [交互式论文导读（简体中文）](PAPER.zh-CN.md)包含方法、实验结果和完整提示词，可供读者和 AI 智能体查阅。[智能体入口](AGENTS.md)指向[英文原版](PAPER.md)。

## 如何交互式阅读论文

可以将下面这段话发给能够访问网络的 AI 智能体。

```text
请读取下列地址的最新版 XHS-SCoRE 中文论文导读。
https://raw.githubusercontent.com/zhao4hua4/XHS-SCoRE/main/PAPER.zh-CN.md
若无法访问 GitHub，请使用这个镜像。
https://cdn.jsdelivr.net/gh/zhao4hua4/XHS-SCoRE@main/PAPER.zh-CN.md
请以刚读取的导读为依据，回答时注明相关节标题，区分论文报告的证据、作者的解释和后续研究方向。
```

[正式论文](https://aclanthology.org/2026.emnlp-main.379/) · [在 GitHub 阅读中文导读](PAPER.zh-CN.md) · [原始 Markdown](https://raw.githubusercontent.com/zhao4hua4/XHS-SCoRE/main/PAPER.zh-CN.md) · [jsDelivr 镜像](https://cdn.jsdelivr.net/gh/zhao4hua4/XHS-SCoRE@main/PAPER.zh-CN.md) · [arXiv](https://arxiv.org/abs/2605.01017)

## 论文研究什么问题？

读者刷到一条小红书帖子，会觉得发帖者比自己过得好、处境不如自己，还是根本没有产生明确的比较？同一段文字在不同读者那里可能有不同的答案。XHS-SCoRE 以特定群体读者当下的感受为依据，研究模型能否仅凭帖子文字识别这种比较方向。

实验区分了三种能力：**流畅地生成帖子**、**生成确实能在读者身上引发预期反应的实验材料**，以及**从自然帖子中可靠地识别读者感受到的社会比较**。读者实验表明，生成的文字会影响人们如何看待自己的相对处境。同一领域内，经过监督训练的模型能从文本中学到比较信号，大语言模型仅靠提示进行判断时则容易出错。

## 研究概览

<p align="center">
  <img src="assets/xhs-score-overview.png"
       alt="XHS-SCoRE 研究流程：生成帖子，以读者的实际反应为依据，并评测模型对自然帖子中社会比较的识别能力"
       width="100%">
</p>
<p align="center">
  <sub><em>插图由 ChatGPT 5.6 Sol 生成。</em></sub>
</p>

## 主要发现

- 读者在阅读当下记录自己的第一人称反应，共采集 **13,916 条帖子**。向上比较（UPWARD）、中性／无明确比较（NEUTRAL）和向下比较（DOWNWARD）三类的数量接近。
- 表现最好的有监督中文编码器取得 **0.680 的准确率和 0.679 的宏平均 F1**。在主要的零样本提示条件下，大语言模型的**宏平均 F1 为 0.400–0.518**。
- 模型的错误有明显规律。本来引发比较的帖子常被判为中性，也会被判成相反的比较方向。读者产生向下比较的帖子尤其容易被漏掉或误判。
- 在受控先导实验中，生成的帖子改变了读者对自身相对处境的判断和与比较有关的情绪。将这些帖子交回分类模型做闭环检验时，模型比面对自然帖子表现得更好。生成材料按预设线索编写，自然帖子则常混合多种语用线索。

> **以读者反应为依据的自然语言处理（Reader-Grounded NLP）**　读者实际经历的反应构成了预测目标。本文用 *reader-grounded* 指这类任务，用 *reader-perceived* 指读者感知的比较方向，用 *reader-relational* 指读者与发帖者的相对处境，用 *reader-group-conditioned* 说明本研究以特定读者群体为条件来定义和测量这种反应。

## 仓库内容

- 论文导读（[简体中文](PAPER.zh-CN.md) · [English](PAPER.md)）包含研究方法、实验结果、提示词、局限、常见问题及参考文献线索。
- [英文采集规程](docs/collector-protocol-en.md)根据原始采集说明整理而成。
- [数据](data/)目录提供可以按数据政策公开的生成材料。
- [脚本](scripts/)目录包含编码器配置和运行大语言模型提示分类的脚本。
- [结果](results/)目录提供已公开的预测和评测输出。
- [BibTeX](citation.bib) 和 [GitHub 引用信息](CITATION.cff)记录论文在 EMNLP 2026 主会论文集中的正式出版信息。

## 数据与可复现性

受平台政策和隐私要求限制，仓库不提供人工采集的小红书帖子原文。研究者可使用公开的任务定义、采集规程、提示词、脚本和配置、模型预测、生成示例及汇总诊断结果，**复现研究流程**。仓库材料采用 **CC BY-NC 4.0（署名—非商业性使用 4.0 国际）**许可协议。

## 引用

请引用发表于 EMNLP 2026 主会论文集的正式版本。[ACL Anthology](https://aclanthology.org/2026.emnlp-main.379/) · [DOI 10.18653/2026.emnlp-main.379](https://doi.org/10.18653/2026.emnlp-main.379) · [下载 ACL BibTeX](https://aclanthology.org/2026.emnlp-main.379.bib)

### ACL 格式（EMNLP 2026）

```text
Hua Zhao, Jiapei Gu, and Michelle Mingyue Gu. 2026. Psychologically Potent, Computationally Invisible: LLMs Generate Social-Comparison-Eliciting Posts They Fail to Detect. In Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing, pages 8659–8678, Budapest, Hungary. Association for Computational Linguistics. https://doi.org/10.18653/2026.emnlp-main.379
```

### APA 第 7 版格式（EMNLP 2026）

```text
Zhao, H., Gu, J., & Gu, M. M. (2026). Psychologically potent, computationally invisible: LLMs generate social-comparison-eliciting posts they fail to detect. In H.-Y. Lee, S. Dev, J. J. Li, & D. Elliott (Eds.), Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing (pp. 8659–8678). Association for Computational Linguistics. https://doi.org/10.18653/2026.emnlp-main.379
```

### BibTeX（ACL Anthology）

```bibtex
@inproceedings{zhao-etal-2026-psychologically,
    title = "Psychologically Potent, Computationally Invisible: {LLM}s Generate Social-Comparison-Eliciting Posts They Fail to Detect",
    author = "Zhao, Hua  and
      Gu, Jiapei  and
      Gu, Michelle Mingyue",
    editor = "Lee, Hung-Yi  and
      Dev, Sunipa  and
      Li, Junyi Jessy  and
      Elliott, Desmond",
    booktitle = "Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing",
    month = oct,
    year = "2026",
    address = "Budapest, Hungary",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2026.emnlp-main.379/",
    doi = "10.18653/2026.emnlp-main.379",
    pages = "8659--8678",
    ISBN = "979-8-89176-459-0"
}
```
