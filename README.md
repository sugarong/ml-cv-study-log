# CS231n · 深度学习与计算机视觉

点讲名看 2025 年 B 站中文配音重制版，点题号看本地任务、代码和自测方法。按讲次往下学，遇到具体问题再补公式。

**从这里开始**　[作业一 · 任务和代码](assignment1/README.md)　[第一题 · knn.ipynb][knn]　[距离函数 · k_nearest_neighbor.py](assignment1/cs231n/classifiers/k_nearest_neighbor.py)

**学习问答**　[数据工程](notes/数据工程.md)　[数据标注与学习方式](notes/数据标注与学习方式.md)　[溢锅检测与下游决策](notes/溢锅检测与下游决策.md)

| 视频 | 资料 | 学完做什么 |
| --- | --- | --- |
| [01 导论][v1] | [文字稿][t1] · [上][s1a] [下][s1b] | 无独立题。先看 [CIFAR-10 样图][knn]，挑两张容易混淆的图。 [ImageNet 评测问答](notes/CS231n-导论.md) |
| [02 图像分类与线性分类器][v2] | [文字稿][t2] · [课件][s2] | [A1 Q1][11] 写 kNN，再做 [Q2][12] 的分类打分与损失。 [手工特征问答](notes/CS231n-图像分类.md) |
| [03 正则化与优化][v3] | [文字稿][t3] · [课件][s3] | 接 [A1 Q2][12] 写 SGD、调学习率和正则强度。看训练与验证误差怎么分开。 |
| [04 神经网络与反向传播][v4] | [文字稿][t4] · [课件][s4] | [A1 Q3][13] 手写反传 → [Q4][14] 换图像特征 → [Q5][15] 加深网络。 |
| [05 卷积神经网络][v5] | [文字稿][t5] · [课件][s5] | [作业二原题][a2] · 卷积 |
| [06 经典 CNN 架构][v6] | [文字稿][t6] · [课件][s6] | — |
| [07 循环神经网络][v7] | [文字稿][t7] · [课件][s7] | [作业二原题][a2] · RNN |
| [08 注意力与 Transformer][v8] | [文字稿][t8] · [课件][s8] | [作业三原题][a3] · Transformer |
| [09 检测、分割与可视化][v9] | [文字稿][t9] · [课件][s9] | — |
| [10 视频理解][v10] | [文字稿][t10] · [课件][s10] | — |
| [11 大规模分布式训练][v11] | [文字稿][t11] · [课件][s11] | — |
| [12 自监督学习][v12] | [文字稿][t12] · [课件][s12] | [作业三原题][a3] · 自监督 |
| [13 生成模型 I][v13] | [文字稿][t13] · [课件][s13] | — |
| [14 生成模型 II][v14] | [文字稿][t14]（源稿较短） · [课件][s14] | [作业三原题][a3] · DDPM |
| [15 三维视觉][v15] | [文字稿][t15] · [课件][s15] | — |
| [16 视觉与语言][v16] | [文字稿][t16] · [课件][s16] | [作业三原题][a3] · CLIP 与 DINO |
| [17 机器人学习][v17] | [文字稿][t17] · [25 课件][s17] | — |
| [18 以人为本的 AI][v18] | [文字稿][t18] | — |

前 4 讲按知识依赖对应 [Stanford 作业](https://cs231n.github.io/)。后续只列课程和部分原题入口，详细任务学到再整理。

**版本选择**　[2025 课表](https://cs231n.stanford.edu/2025/schedule.html)与 [2026 春季课表](https://cs231n.stanford.edu/2026/schedule.html)的主要变化在第 17 讲，2026 改讲世界建模。表中第 1–16 讲配 2026 课件，第 17 讲跟录像，第 18 讲官网未列课件。

**文字稿**　点击表中各讲的「文字稿」直接阅读原始 TXT。Chrome 和 Edge 会按窗口宽度折行，复制时可直接选中所需片段。打开后可用 `Ctrl+F` 查找术语。[上游文字稿目录](https://github.com/LINJIANG12/video2book-courses/tree/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles)由该课程的中文配音版转写，术语和公式以课件为准。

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

[v1]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=1
[t1]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P01_%E7%AC%AC1%E8%AE%B2%EF%BC%9A%E8%AF%BE%E7%A8%8B%E5%AF%BC%E8%AE%BA_clean.txt
[s1a]: https://cs231n.stanford.edu/slides/2026/lecture_1_part_1.pdf
[s1b]: https://cs231n.stanford.edu/slides/2026/lecture_1_part_2.pdf
[v2]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=2
[t2]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P02_%E7%AC%AC2%E8%AE%B2%EF%BC%9A%E5%9B%BE%E5%83%8F%E5%88%86%E7%B1%BB%E4%B8%8E%E7%BA%BF%E6%80%A7%E5%88%86%E7%B1%BB%E5%99%A8_clean.txt
[s2]: https://cs231n.stanford.edu/slides/2026/lecture_2.pdf
[v3]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=3
[t3]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P03_%E7%AC%AC3%E8%AE%B2%EF%BC%9A%E6%AD%A3%E5%88%99%E5%8C%96%E4%B8%8E%E4%BC%98%E5%8C%96_clean.txt
[s3]: https://cs231n.stanford.edu/slides/2026/lecture_3.pdf
[v4]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=4
[t4]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P04_%E7%AC%AC4%E8%AE%B2%EF%BC%9A%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%E4%B8%8E%E5%8F%8D%E5%90%91%E4%BC%A0%E6%92%AD_clean.txt
[s4]: https://cs231n.stanford.edu/slides/2026/lecture_4.pdf
[v5]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=5
[t5]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P05_%E7%AC%AC5%E8%AE%B2%EF%BC%9A%E5%8D%B7%E7%A7%AF%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%E5%9B%BE%E5%83%8F%E5%88%86%E7%B1%BB_clean.txt
[s5]: https://cs231n.stanford.edu/slides/2026/lecture_5.pdf
[v6]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=6
[t6]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P06_%E7%AC%AC6%E8%AE%B2%EF%BC%9ACNN%20%E7%BB%8F%E5%85%B8%E6%9E%B6%E6%9E%84_clean.txt
[s6]: https://cs231n.stanford.edu/slides/2026/lecture_6.pdf
[v7]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=7
[t7]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P07_%E7%AC%AC7%E8%AE%B2%EF%BC%9A%E5%BE%AA%E7%8E%AF%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C%20RNN_clean.txt
[s7]: https://cs231n.stanford.edu/slides/2026/lecture_7.pdf
[v8]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=8
[t8]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P08_%E7%AC%AC8%E8%AE%B2%EF%BC%9A%E6%B3%A8%E6%84%8F%E5%8A%9B%E6%9C%BA%E5%88%B6%E4%B8%8E%20Transformer_clean.txt
[s8]: https://cs231n.stanford.edu/slides/2026/lecture_8.pdf
[v9]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=9
[t9]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P09_%E7%AC%AC9%E8%AE%B2%EF%BC%9A%E7%9B%AE%E6%A0%87%E6%A3%80%E6%B5%8B%E3%80%81%E5%9B%BE%E5%83%8F%E5%88%86%E5%89%B2%E4%B8%8E%E5%8F%AF%E8%A7%86%E5%8C%96_clean.txt
[s9]: https://cs231n.stanford.edu/slides/2026/lecture_9.pdf
[v10]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=10
[t10]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P10_%E7%AC%AC10%E8%AE%B2%EF%BC%9A%E8%A7%86%E9%A2%91%E7%90%86%E8%A7%A3_clean.txt
[s10]: https://cs231n.stanford.edu/slides/2026/lecture_10.pdf
[v11]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=11
[t11]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P11_%E7%AC%AC11%E8%AE%B2%EF%BC%9A%E5%A4%A7%E8%A7%84%E6%A8%A1%E5%88%86%E5%B8%83%E5%BC%8F%E8%AE%AD%E7%BB%83_clean.txt
[s11]: https://cs231n.stanford.edu/slides/2026/lecture_11.pdf
[v12]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=12
[t12]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P12_%E7%AC%AC12%E8%AE%B2%EF%BC%9A%E8%87%AA%E7%9B%91%E7%9D%A3%E5%AD%A6%E4%B9%A0_clean.txt
[s12]: https://cs231n.stanford.edu/slides/2026/lecture_12.pdf
[v13]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=13
[t13]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P13_%E7%AC%AC13%E8%AE%B2%EF%BC%9A%E7%94%9F%E6%88%90%E6%A8%A1%E5%9E%8B%EF%BC%88%E4%B8%8A%EF%BC%89_clean.txt
[s13]: https://cs231n.stanford.edu/slides/2026/lecture_13.pdf
[v14]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=14
[t14]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P14_%E7%AC%AC14%E8%AE%B2%EF%BC%9A%E7%94%9F%E6%88%90%E6%A8%A1%E5%9E%8B%EF%BC%88%E4%B8%8B%EF%BC%89_clean.txt
[s14]: https://cs231n.stanford.edu/slides/2026/lecture_14.pdf
[v15]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=15
[t15]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P15_%E7%AC%AC15%E8%AE%B2%EF%BC%9A%E4%B8%89%E7%BB%B4%E8%A7%86%E8%A7%89_clean.txt
[s15]: https://cs231n.stanford.edu/slides/2026/lecture_15.pdf
[v16]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=16
[t16]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P16_%E7%AC%AC16%E8%AE%B2%EF%BC%9A%E8%A7%86%E8%A7%89%E4%B8%8E%E8%AF%AD%E8%A8%80_clean.txt
[s16]: https://cs231n.stanford.edu/slides/2026/lecture_16.pdf
[v17]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=17
[t17]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P17_%E7%AC%AC17%E8%AE%B2%EF%BC%9A%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%AD%A6%E4%B9%A0_clean.txt
[s17]: https://cs231n.stanford.edu/slides/2025/lecture_17.pdf
[v18]: https://www.bilibili.com/video/BV1W1Jc6FErS/?p=18
[t18]: https://raw.githubusercontent.com/LINJIANG12/video2book-courses/af6976a410c40766657a4b76685840a8dd295ab9/%E8%AE%A1%E7%AE%97%E6%9C%BA/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/Stanford-CS231N-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89/subtitles/P18_%E7%AC%AC18%E8%AE%B2%EF%BC%9A%E4%BB%A5%E4%BA%BA%E4%B8%BA%E6%9C%AC%E7%9A%84%20AI_clean.txt
