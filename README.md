# CS231n · 深度学习与计算机视觉

点讲名看 2025 年 B 站录像，点题号看本地任务、代码和自测方法。按讲次往下学，遇到具体问题再补公式。

**从这里开始**　[作业一 · 任务和代码](assignment1/README.md)　[第一题 · knn.ipynb][knn]　[距离函数 · k_nearest_neighbor.py](assignment1/cs231n/classifiers/k_nearest_neighbor.py)

**学习问答**　[数据工程](notes/数据工程.md)　[数据标注与学习方式](notes/数据标注与学习方式.md)　[溢锅检测与下游决策](notes/溢锅检测与下游决策.md)

| 视频 | 资料 | 学完做什么 |
| --- | --- | --- |
| [01 导论][v1] | [稿][t1] · [上][s1a] [下][s1b] | 无独立题。先看 [CIFAR-10 样图][knn]，挑两张容易混淆的图。 [ImageNet 评测问答](notes/CS231n-导论.md) |
| [02 图像分类与线性分类器][v2] | [稿][t2] · [课件][s2] | [A1 Q1][11] 写 kNN，再做 [Q2][12] 的分类打分与损失。 [手工特征问答](notes/CS231n-图像分类.md) |
| [03 正则化与优化][v3] | [稿][t3] · [课件][s3] | 接 [A1 Q2][12] 写 SGD、调学习率和正则强度。看训练与验证误差怎么分开。 |
| [04 神经网络与反向传播][v4] | [稿][t4] · [课件][s4] | [A1 Q3][13] 手写反传 → [Q4][14] 换图像特征 → [Q5][15] 加深网络。 |
| [05 卷积神经网络][v5] | [稿][t5] · [课件][s5] | [作业二原题][a2] · 卷积 |
| [06 经典 CNN 架构][v6] | [稿][t6] · [课件][s6] | — |
| [07 循环神经网络][v7] | [稿][t7] · [课件][s7] | [作业二原题][a2] · RNN |
| [08 注意力与 Transformer][v8] | [稿][t8] · [课件][s8] | [作业三原题][a3] · Transformer |
| [09 检测、分割与可视化][v9] | [稿][t9] · [课件][s9] | — |
| [10 视频理解][v10] | [稿][t10] · [课件][s10] | — |
| [11 大规模分布式训练][v11] | [稿][t11] · [课件][s11] | — |
| [12 自监督学习][v12] | [稿][t12] · [课件][s12] | [作业三原题][a3] · 自监督 |
| [13 生成模型 I][v13] | [稿][t13] · [课件][s13] | — |
| [14 生成模型 II][v14] | [稿][t14] · [课件][s14] | [作业三原题][a3] · DDPM |
| [15 三维视觉][v15] | [稿][t15] · [课件][s15] | — |
| [16 视觉与语言][v16] | [稿][t16] · [课件][s16] | [作业三原题][a3] · CLIP 与 DINO |
| [17 机器人学习][v17] | [稿][t17] · [25 课件][s17] | — |
| [18 以人为本的 AI][v18] | [稿][t18] | — |

前 4 讲按知识依赖对应 [Stanford 作业](https://cs231n.github.io/)。后续只列课程和部分原题入口，详细任务学到再整理。

**版本选择**　[2025 课表](https://cs231n.stanford.edu/2025/schedule.html)与 [2026 春季课表](https://cs231n.stanford.edu/2026/schedule.html)的主要变化在第 17 讲，2026 改讲世界建模。表中第 1–16 讲配 2026 课件，第 17 讲跟录像，第 18 讲官网未列课件。[文字稿](https://github.com/LINJIANG12/video2book-courses/tree/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉)由另一版中文配音整理，按主题查阅，公式以课件为准。

**值得补看的几页**　[14 讲 · 视频生成，第 102–114 页](https://cs231n.stanford.edu/slides/2026/lecture_14.pdf#page=102) · [15 讲 · 3DGS、动态高斯与 VGGT，第 76–86 页](https://cs231n.stanford.edu/slides/2026/lecture_15.pdf#page=76) · [16 讲 · Qwen3-VL 视频时间编码，第 91–93 页](https://cs231n.stanford.edu/slides/2026/lecture_16.pdf#page=91)

**本地运行**　在 VS Code 打开工作区，选择学习环境的 Python 3.12 内核。首次打开 [knn.ipynb][knn]，运行到第一个距离函数，再打开 [k_nearest_neighbor.py](assignment1/cs231n/classifiers/k_nearest_neighbor.py)。Notebook 和源码链接供本地使用。GitHub 只同步指南与笔记，后续两套原包在本地 `assignment2/` 和 `assignment3/`。

[a2]: https://cs231n.github.io/assignments2026/assignment2/
[a3]: https://cs231n.github.io/assignments2026/assignment3/
[knn]: assignment1/knn.ipynb
[11]: assignment1/README.md#q1
[12]: assignment1/README.md#q2
[13]: assignment1/README.md#q3
[14]: assignment1/README.md#q4
[15]: assignment1/README.md#q5

[v1]: https://www.bilibili.com/video/BV1W28c6REZh/?p=1
[t1]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P01_第1讲：课程导论_clean.txt
[s1a]: https://cs231n.stanford.edu/slides/2026/lecture_1_part_1.pdf
[s1b]: https://cs231n.stanford.edu/slides/2026/lecture_1_part_2.pdf
[v2]: https://www.bilibili.com/video/BV1W28c6REZh/?p=2
[t2]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P02_第2讲：图像分类与线性分类器_clean.txt
[s2]: https://cs231n.stanford.edu/slides/2026/lecture_2.pdf
[v3]: https://www.bilibili.com/video/BV1W28c6REZh/?p=3
[t3]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P03_第3讲：正则化与优化_clean.txt
[s3]: https://cs231n.stanford.edu/slides/2026/lecture_3.pdf
[v4]: https://www.bilibili.com/video/BV1W28c6REZh/?p=4
[t4]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P04_第4讲：神经网络与反向传播_clean.txt
[s4]: https://cs231n.stanford.edu/slides/2026/lecture_4.pdf
[v5]: https://www.bilibili.com/video/BV1W28c6REZh/?p=5
[t5]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P05_第5讲：卷积神经网络图像分类_clean.txt
[s5]: https://cs231n.stanford.edu/slides/2026/lecture_5.pdf
[v6]: https://www.bilibili.com/video/BV1W28c6REZh/?p=6
[t6]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P06_第6讲：CNN%20经典架构_clean.txt
[s6]: https://cs231n.stanford.edu/slides/2026/lecture_6.pdf
[v7]: https://www.bilibili.com/video/BV1W28c6REZh/?p=7
[t7]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P07_第7讲：循环神经网络%20RNN_clean.txt
[s7]: https://cs231n.stanford.edu/slides/2026/lecture_7.pdf
[v8]: https://www.bilibili.com/video/BV1W28c6REZh/?p=8
[t8]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P08_第8讲：注意力机制与%20Transformer_clean.txt
[s8]: https://cs231n.stanford.edu/slides/2026/lecture_8.pdf
[v9]: https://www.bilibili.com/video/BV1W28c6REZh/?p=9
[t9]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P09_第9讲：目标检测、图像分割与可视化_clean.txt
[s9]: https://cs231n.stanford.edu/slides/2026/lecture_9.pdf
[v10]: https://www.bilibili.com/video/BV1W28c6REZh/?p=10
[t10]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P10_第10讲：视频理解_clean.txt
[s10]: https://cs231n.stanford.edu/slides/2026/lecture_10.pdf
[v11]: https://www.bilibili.com/video/BV1W28c6REZh/?p=11
[t11]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P11_第11讲：大规模分布式训练_clean.txt
[s11]: https://cs231n.stanford.edu/slides/2026/lecture_11.pdf
[v12]: https://www.bilibili.com/video/BV1W28c6REZh/?p=12
[t12]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P12_第12讲：自监督学习_clean.txt
[s12]: https://cs231n.stanford.edu/slides/2026/lecture_12.pdf
[v13]: https://www.bilibili.com/video/BV1W28c6REZh/?p=13
[t13]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P13_第13讲：生成模型（上）_clean.txt
[s13]: https://cs231n.stanford.edu/slides/2026/lecture_13.pdf
[v14]: https://www.bilibili.com/video/BV1W28c6REZh/?p=14
[t14]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P14_第14讲：生成模型（下）_clean.txt
[s14]: https://cs231n.stanford.edu/slides/2026/lecture_14.pdf
[v15]: https://www.bilibili.com/video/BV1W28c6REZh/?p=15
[t15]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P15_第15讲：三维视觉_clean.txt
[s15]: https://cs231n.stanford.edu/slides/2026/lecture_15.pdf
[v16]: https://www.bilibili.com/video/BV1W28c6REZh/?p=16
[t16]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P16_第16讲：视觉与语言_clean.txt
[s16]: https://cs231n.stanford.edu/slides/2026/lecture_16.pdf
[v17]: https://www.bilibili.com/video/BV1W28c6REZh/?p=17
[t17]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P17_第17讲：机器人学习_clean.txt
[s17]: https://cs231n.stanford.edu/slides/2025/lecture_17.pdf
[v18]: https://www.bilibili.com/video/BV1W28c6REZh/?p=18
[t18]: https://github.com/LINJIANG12/video2book-courses/blob/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles/P18_第18讲：以人为本的%20AI_clean.txt
