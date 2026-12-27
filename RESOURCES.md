# 课程和作业

[返回学习顺序](README.md)

## 李沐主线与房价实验

Stanford CS329P 把数据放在模型回顾之前，预备知识包括 Python、机器学习和基础统计。当前路线在前面接了一小段理论与手撕。 [原课顺序](https://c.d2l.ai/stanford-cs329p/#lectures) · [李沐中文原版合集](https://www.bilibili.com/video/BV13U4y1N7Uo/)

| 中文课顺序 | 视频 | 作业与设备 |
| --- | --- | --- |
| 1 · 课程介绍与数据获取 | [1.1 课程介绍](https://www.bilibili.com/video/BV13U4y1N7Uo/) · [1.2 数据获取](https://www.bilibili.com/video/BV1Lf4y1n7LN/) · [1.4 数据标注](https://www.bilibili.com/video/BV1HL41147aL/) | 随课理解数据来源与标签。 |
| 2 · 数据质量、清理和特征 | [2.1 EDA](https://www.bilibili.com/video/BV1Xh411p7M9/) · [2.2 清理](https://www.bilibili.com/video/BV1kQ4y1Q7mx/) · [2.3 变换](https://www.bilibili.com/video/BV1pQ4y167ej/) · [2.4 特征工程](https://www.bilibili.com/video/BV1t44y1x7Hw/) | [Ames A · 数据检查与预测时点](days/day-08.md) · 本地 CPU |
| 3 · 模型回顾 | [3.1 概览](https://www.bilibili.com/video/BV1Nv411u7bW/) · [3.2 决策树](https://www.bilibili.com/video/BV17u411f7dt/) · [3.3 线性模型](https://www.bilibili.com/video/BV1eh411b7ZW/) · [3.4 SGD](https://www.bilibili.com/video/BV1234y1m75j/) · [3.5 MLP](https://www.bilibili.com/video/BV1ST4y1R7uC/) | [Gini 分裂](days/day-04.md) · [线性回归、逻辑回归和反向传播](practice/pytorch-basics.ipynb) · 本地 CPU |
| 4 · 评估与验证 | [4.1 评估](https://www.bilibili.com/video/BV1tQ4y1S7Ty/) · [4.2 过拟合与欠拟合](https://www.bilibili.com/video/BV1ah411t7Pp/) · [4.3 验证](https://www.bilibili.com/video/BV1Dh411x7hZ/) | [Ames B · 基线、Ridge 和特征对照](days/day-09.md) · 本地 CPU |
| 5 · 模型组合 | [5.1 偏差与方差](https://www.bilibili.com/video/BV1H44y1v7Kf/) · [5.3 Boosting](https://www.bilibili.com/video/BV1aM4y1P7z9/) · [5.4 Stacking](https://www.bilibili.com/video/BV1PZ4y197CX/) | [单树与集成对照](days/day-04.md) · 本地 CPU |
| 9 · 调参 | [9.2 超参数优化](https://www.bilibili.com/video/BV1FM4y1c7yG/) | [K 折与 Ridge 调参](days/day-03.md) · 本地 CPU |
| 10 · 深度网络架构 | [10.1 深度神经网络架构](https://www.youtube.com/watch?v=Y0bSuOKlq5c) | 网络结构与完整训练留到视觉阶段。 |
| 11 · 迁移学习 | [11.1 迁移学习](https://www.youtube.com/watch?v=IOck_skOSV0) · [11.2 NLP 微调](https://www.bilibili.com/video/BV1bq4y1y7tg/) | 先看迁移的思路。视觉阶段正式微调用云端 GPU。 |

中文合集包含 1.3 网页数据抓取、2.5 数据科学家的日常、3.6 CNN、3.7 RNN、5.2 Bagging，以及第 9–11 章的其余小节。英文原课的分布偏移等专题可按 [官方课程表](https://c.d2l.ai/stanford-cs329p/#lectures) 查找。

**官方作业。** [Assignment 1](https://c.d2l.ai/stanford-cs329p/assignments.html#assignment-1) 是覆盖数据处理和建模的综合房价作业，课程提供原 Notebook、成交数据和 AutoGluon 基线。第 4 章后可选做原题，按原题指定的时间切分和指标。Ames 是本仓库配套的 CPU 练习，附 [Notebook](practice/ames-housing.ipynb) 和 [CSV 下载](https://d2l-data.s3-accelerate.amazonaws.com/kaggle_house_pred_train.csv)。

## 南瓜书和手撕

以《西瓜书》的章节和记号为索引，卡公式时查 [南瓜书在线讲义](https://datawhalechina.github.io/pumpkin-book/) / [南瓜书 PDF](https://github.com/datawhalechina/pumpkin-book/releases/download/v2.0.0/pumpkin_book.pdf)，写完核心代码后对照 [Datawhale 西瓜书代码实战](https://github.com/datawhalechina/machine-learning-toy-code)。

| 顺序 | 公式视频和讲义 | 练习 · 本地 CPU |
| --- | --- | --- |
| 先把评估和线性模型接上 | [南瓜书第 2 章](https://datawhalechina.github.io/pumpkin-book/chapter2/chapter2.html) · [第 3 章](https://datawhalechina.github.io/pumpkin-book/chapter3/chapter3.html) · [吃瓜教程，第 3 章公式推导](https://www.bilibili.com/video/BV1Mh411e7VU/) · [D2L 线性回归从零实现](https://zh-v2.d2l.ai/chapter_linear-networks/linear-regression-scratch.html) | [线性回归](days/day-01.md) → [逻辑回归](days/day-02.md) |
| 结合李沐第 3–5 章加深 | [南瓜书第 4 章决策树](https://datawhalechina.github.io/pumpkin-book/chapter4/chapter4.html) · [第 5 章神经网络](https://datawhalechina.github.io/pumpkin-book/chapter5/chapter5.html) · [D2L 反向传播](https://zh.d2l.ai/chapter_multilayer-perceptrons/backprop.html) · [南瓜书第 8 章集成](https://datawhalechina.github.io/pumpkin-book/chapter8/chapter8.html) | [Gini、树与集成](days/day-04.md) · [反向传播](days/day-07.md) · [K 折验证与正则化](days/day-03.md) |
| 按需补经典算法 | [Datawhale 公式视频总入口](https://www.bilibili.com/video/BV1Mh411e7VU/) · [SVM 讲义](https://datawhalechina.github.io/pumpkin-book/chapter6/chapter6.html) · [朴素贝叶斯讲义](https://datawhalechina.github.io/pumpkin-book/chapter7/chapter7.html) · [聚类讲义](https://datawhalechina.github.io/pumpkin-book/chapter9/chapter9.html) · [PCA 讲义](https://datawhalechina.github.io/pumpkin-book/chapter10/chapter10.html) | [SVM](days/day-05.md) · [朴素贝叶斯](practice/naive-bayes.md) · [K-means、PCA](days/day-06.md) |

## 计算机视觉

| 顺序 | 视频与作业 | 设备 |
| --- | --- | --- |
| 华盛顿大学传统视觉 | [逐讲录像与讲义](https://pjreddie.com/courses/computer-vision/) · [像素](days/day-10.md) → [插值](days/day-11.md) → [滤波](days/day-12.md) → [特征匹配与 RANSAC](days/day-13.md) | 本地 CPU |
| CS231n 基础 | [英文课、课表与作业入口](https://cs231n.stanford.edu/2026/schedule.html) · [kNN](days/day-14.md) → [前后向与梯度检查](days/day-15.md) → [单头注意力](days/day-16.md) | 小样本实现和验算用 CPU。 |
| CS231n 模型训练 | [A1](https://cs231n.github.io/assignments2026/assignment1/) · [A2](https://cs231n.github.io/assignments2026/assignment2/) · [A3](https://cs231n.github.io/assignments2026/assignment3/) · [作业环境](https://cs231n.github.io/setup-instructions/) | CNN、Transformer 和生成模型的正式训练用云端 GPU，小样本前向与测试可先在本机做。 |

<details>
<summary>视觉作业的本地位置和扩散课程</summary>

华盛顿大学作业在 `courses/uw-cse455/hw0` 至 `hw5`，CS231n 在 `courses/cs231n/assignment1` 至 `assignment3`。上云时带上对应作业完整目录。环境就绪后先用小批量验证数据、模型和训练循环，再跑正式训练。 [2025 Stanford 官方英文录像](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) · [CMU 扩散与流匹配](https://kellyyutonghe.github.io/10799S26/schedule/)

</details>
