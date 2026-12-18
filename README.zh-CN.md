[English](README.md) | **简体中文**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25366040.svg)](https://doi.org/10.5281/zenodo.25366040)

# 情感智能：定义、澄清、判据与边界

**余玉桂**（余玉桂战略研究室）

[AGI 人本拟合论](https://github.com/yuyuguilab/practice-fitting-theory)系列论文第十篇。大模型的情感智能分数指向相反的结论：有的基准说情感智能与通用智能几乎重合，有的说模型远不及人类。本文把该理论的概念工具延伸到这一术语上，追问判据放在哪里：

- **定义**——“情感智能”这个名字底下有两个测量对象，即两个构念；只有能力型称得上能力概念，它在心理测量上是一个与一般智力相关的群因子。情感智能作为能力、功能性情绪状态与感受是三个对象，本文考察的基准只测第一个。
- **澄清**——能力型测验的计分依据取自常模、专家与理论三种来源，构成常模共识、专家共识、真实计分与专家评判四种计分依据，全部在人类一侧。能力测验的题型带着从样本导出的计分依据，跨在能力概念与样本概念之间；对一个拟合了该常模所来源人群语料的系统，与常模一致正是拟合的直接产物。大模型基准的计分依据同样没有离开人类判断，EQ-Bench 一路的参照标准从作者答案移到模型评审。“超过人类”与“不及人类”两类结论随计分依据、题目与人类样本翻转；开放式评估中可规模化的偏好信号偏向认可。
- **判据**——本文据此提出一个待检验的读法：对拟合了与计分依据同来源人群语料的大模型，情感智能基准上的高分首先是相对于该人群的拟合读数，不能独立地证明能力；能力的证据须来自计分依据之外的迁移（人群轴、专业度轴、最坏情形、改写）。三条预测可以被检验。
- **区别与位置**——情感智能与社会智能有包含关系而判据结构不同，与感受互不蕴含；三份常被引用的 AGI 能力框架（CHC 定义、AGI 分级、认知分类法）都没有以独立命名的构念容纳情感智能，只把它拆散、改名或附带提到。文末给出八条证伪条款、面向新基准的三问与三项开放实证问题。

## 编译

```bash
tectonic paper_zh.tex   # 中文版（首次编译联网拉取 Fandol 字体）
tectonic paper.tex      # 英文版
```

依赖 [tectonic](https://tectonic-typesetting.dev/)；首次编译从网络下载 CTAN 资源包，之后可用 `tectonic --only-cached` 离线编译。

## 文件

- `paper_zh.tex` / `paper_zh.pdf`——中文版
- `paper.tex` / `paper.pdf`——英文版
- `references.bib`——共享文献表（104 条，两版按首现序统一编号）

## 引用

余玉桂. *Emotional Intelligence: Definition, Clarification, Criteria, and Boundaries*. Zenodo, v1.0.0. doi:[10.5281/zenodo.25366040](https://doi.org/10.5281/zenodo.25366040)（concept DOI，解析到最新版本）

```bibtex
@article{yu2026emotional,
  author  = {Yugui Yu},
  title   = {Emotional Intelligence: Definition, Clarification, Criteria, and Boundaries},
  journal = {Zenodo},
  year    = {2026},
  version = {v1.0.0},
  doi     = {10.5281/zenodo.25366040},
  url     = {https://doi.org/10.5281/zenodo.25366040}
}
```

## 许可

论文（两版正文与文献表）采用 CC BY 4.0，仓库文件采用 MIT。作者：余玉桂（余玉桂战略研究室）。
