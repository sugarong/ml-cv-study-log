# CS231n · 深度学习与计算机视觉

点讲名看 2025 年 B 站录像，点题号看本地任务、代码和自测方法。按讲次往下学，遇到具体问题再补公式。

**从这里开始**　[作业一 · 任务和代码](assignment1/README.md)　[第一题 · knn.ipynb][knn]　[距离函数 · k_nearest_neighbor.py](assignment1/cs231n/classifiers/k_nearest_neighbor.py)

**学习问答**　[数据工程](notes/数据工程.md)　[数据标注与学习方式](notes/数据标注与学习方式.md)　[溢锅检测与下游决策](notes/溢锅检测与下游决策.md)

| 视频 | 资料 | 学完做什么 |
| --- | --- | --- |
| [01 导论][v1] | [本地稿][t1] · [上][s1a] [下][s1b] | 无独立题。先看 [CIFAR-10 样图][knn]，挑两张容易混淆的图。 [ImageNet 评测问答](notes/CS231n-导论.md) |
| [02 图像分类与线性分类器][v2] | [本地稿][t2] · [课件][s2] | [A1 Q1][11] 写 kNN，再做 [Q2][12] 的分类打分与损失。 [手工特征问答](notes/CS231n-图像分类.md) |
| [03 正则化与优化][v3] | [本地稿][t3] · [课件][s3] | 接 [A1 Q2][12] 写 SGD、调学习率和正则强度。看训练与验证误差怎么分开。 |
| [04 神经网络与反向传播][v4] | [本地稿][t4] · [课件][s4] | [A1 Q3][13] 手写反传 → [Q4][14] 换图像特征 → [Q5][15] 加深网络。 |
| [05 卷积神经网络][v5] | [本地稿][t5] · [课件][s5] | [作业二原题][a2] · 卷积 |
| [06 经典 CNN 架构][v6] | [本地稿][t6] · [课件][s6] | — |
| [07 循环神经网络][v7] | [本地稿][t7] · [课件][s7] | [作业二原题][a2] · RNN |
| [08 注意力与 Transformer][v8] | [本地稿][t8] · [课件][s8] | [作业三原题][a3] · Transformer |
| [09 检测、分割与可视化][v9] | [本地稿][t9] · [课件][s9] | — |
| [10 视频理解][v10] | [本地稿][t10] · [课件][s10] | — |
| [11 大规模分布式训练][v11] | [本地稿][t11] · [课件][s11] | — |
| [12 自监督学习][v12] | [本地稿][t12] · [课件][s12] | [作业三原题][a3] · 自监督 |
| [13 生成模型 I][v13] | [本地稿][t13] · [课件][s13] | — |
| [14 生成模型 II][v14] | [本地稿][t14]（源稿较短） · [课件][s14] | [作业三原题][a3] · DDPM |
| [15 三维视觉][v15] | [本地稿][t15] · [课件][s15] | — |
| [16 视觉与语言][v16] | [本地稿][t16] · [课件][s16] | [作业三原题][a3] · CLIP 与 DINO |
| [17 机器人学习][v17] | [本地稿][t17] · [25 课件][s17] | — |
| [18 以人为本的 AI][v18] | [本地稿][t18] | — |

前 4 讲按知识依赖对应 [Stanford 作业](https://cs231n.github.io/)。后续只列课程和部分原题入口，详细任务学到再整理。

**版本选择**　[2025 课表](https://cs231n.stanford.edu/2025/schedule.html)与 [2026 春季课表](https://cs231n.stanford.edu/2026/schedule.html)的主要变化在第 17 讲，2026 改讲世界建模。表中第 1–16 讲配 2026 课件，第 17 讲跟录像，第 18 讲官网未列课件。

**文字稿**　[在线源稿](https://github.com/LINJIANG12/video2book-courses/tree/main/计算机/人工智能/计算机视觉/Stanford-CS231N-深度学习计算机视觉/subtitles)由该课程的中文配音版转写。在本地 VS Code 的课程表点击「本地稿」可打开对应讲次的 TXT。术语和公式以课件为准。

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
[t1]: 文字稿/01-课程导论.txt
[s1a]: https://cs231n.stanford.edu/slides/2026/lecture_1_part_1.pdf
[s1b]: https://cs231n.stanford.edu/slides/2026/lecture_1_part_2.pdf
[v2]: https://www.bilibili.com/video/BV1W28c6REZh/?p=2
[t2]: 文字稿/02-图像分类与线性分类器.txt
[s2]: https://cs231n.stanford.edu/slides/2026/lecture_2.pdf
[v3]: https://www.bilibili.com/video/BV1W28c6REZh/?p=3
[t3]: 文字稿/03-正则化与优化.txt
[s3]: https://cs231n.stanford.edu/slides/2026/lecture_3.pdf
[v4]: https://www.bilibili.com/video/BV1W28c6REZh/?p=4
[t4]: 文字稿/04-神经网络与反向传播.txt
[s4]: https://cs231n.stanford.edu/slides/2026/lecture_4.pdf
[v5]: https://www.bilibili.com/video/BV1W28c6REZh/?p=5
[t5]: 文字稿/05-卷积神经网络图像分类.txt
[s5]: https://cs231n.stanford.edu/slides/2026/lecture_5.pdf
[v6]: https://www.bilibili.com/video/BV1W28c6REZh/?p=6
[t6]: 文字稿/06-CNN%20经典架构.txt
[s6]: https://cs231n.stanford.edu/slides/2026/lecture_6.pdf
[v7]: https://www.bilibili.com/video/BV1W28c6REZh/?p=7
[t7]: 文字稿/07-循环神经网络%20RNN.txt
[s7]: https://cs231n.stanford.edu/slides/2026/lecture_7.pdf
[v8]: https://www.bilibili.com/video/BV1W28c6REZh/?p=8
[t8]: 文字稿/08-注意力机制与%20Transformer.txt
[s8]: https://cs231n.stanford.edu/slides/2026/lecture_8.pdf
[v9]: https://www.bilibili.com/video/BV1W28c6REZh/?p=9
[t9]: 文字稿/09-目标检测、图像分割与可视化.txt
[s9]: https://cs231n.stanford.edu/slides/2026/lecture_9.pdf
[v10]: https://www.bilibili.com/video/BV1W28c6REZh/?p=10
[t10]: 文字稿/10-视频理解.txt
[s10]: https://cs231n.stanford.edu/slides/2026/lecture_10.pdf
[v11]: https://www.bilibili.com/video/BV1W28c6REZh/?p=11
[t11]: 文字稿/11-大规模分布式训练.txt
[s11]: https://cs231n.stanford.edu/slides/2026/lecture_11.pdf
[v12]: https://www.bilibili.com/video/BV1W28c6REZh/?p=12
[t12]: 文字稿/12-自监督学习.txt
[s12]: https://cs231n.stanford.edu/slides/2026/lecture_12.pdf
[v13]: https://www.bilibili.com/video/BV1W28c6REZh/?p=13
[t13]: 文字稿/13-生成模型（上）.txt
[s13]: https://cs231n.stanford.edu/slides/2026/lecture_13.pdf
[v14]: https://www.bilibili.com/video/BV1W28c6REZh/?p=14
[t14]: 文字稿/14-生成模型（下）.txt
[s14]: https://cs231n.stanford.edu/slides/2026/lecture_14.pdf
[v15]: https://www.bilibili.com/video/BV1W28c6REZh/?p=15
[t15]: 文字稿/15-三维视觉.txt
[s15]: https://cs231n.stanford.edu/slides/2026/lecture_15.pdf
[v16]: https://www.bilibili.com/video/BV1W28c6REZh/?p=16
[t16]: 文字稿/16-视觉与语言.txt
[s16]: https://cs231n.stanford.edu/slides/2026/lecture_16.pdf
[v17]: https://www.bilibili.com/video/BV1W28c6REZh/?p=17
[t17]: 文字稿/17-机器人学习.txt
[s17]: https://cs231n.stanford.edu/slides/2025/lecture_17.pdf
[v18]: https://www.bilibili.com/video/BV1W28c6REZh/?p=18
[t18]: 文字稿/18-以人为本的%20AI.txt
