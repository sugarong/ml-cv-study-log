# 机器学习与计算机视觉

**正在学 · 数据工程**　[2.2 数据清理](https://www.bilibili.com/video/BV1kQ4y1Q7mx/) · [Ames 实验与代码](labs/ml/ames.ipynb) · [问答笔记](notes/数据工程.md)

本地用 [打开学习仓库.code-workspace](打开学习仓库.code-workspace) 进入 VS Code。运行 Python Notebook 时选 **Course Python 3.12 (CPU)**。Ames 的 CSV 和 Notebook 在同一目录。

## 顺序与实验

| 顺序 | 课程与章节 | 本地实验和代码 |
| --- | --- | --- |
| 基础理论 | 《西瓜书》第 2–3 章 · [南瓜书公式推导视频](https://www.bilibili.com/video/BV1Mh411e7VU/) | [手写线性回归、逻辑回归和反向传播](labs/ml/formulas.ipynb) · CPU |
| 数据工程 | 李沐第 1–2 章 · [数据获取](https://www.bilibili.com/video/BV1Lf4y1n7LN/) · [探索性分析](https://www.bilibili.com/video/BV1Xh411p7M9/) · [清理](https://www.bilibili.com/video/BV1kQ4y1Q7mx/) · [变换](https://www.bilibili.com/video/BV1pQ4y167ej/) · [特征工程](https://www.bilibili.com/video/BV1t44y1x7Hw/) | [Ames A：检查数据、确定可用特征](labs/ml/ames.ipynb) · CPU |
| 模型与验证 | 李沐第 3–4 章 · [决策树](https://www.bilibili.com/video/BV17u411f7dt/) · [线性模型](https://www.bilibili.com/video/BV1eh411b7ZW/) · [模型评估](https://www.bilibili.com/video/BV1tQ4y1S7Ty/) · [模型验证](https://www.bilibili.com/video/BV1Dh411x7hZ/) | [Ames B：中位数基线、Ridge 和特征对照](labs/ml/ames.ipynb) · [Gini 分裂与 K 折](labs/ml/classics.ipynb) · CPU |
| 集成与调参 | 李沐第 5、9 章 · [Boosting](https://www.bilibili.com/video/BV1aM4y1P7z9/) · [超参数优化](https://www.bilibili.com/video/BV1FM4y1c7yG/) | [单树与集成、Ridge 调参](labs/ml/classics.ipynb) · CPU |
| 传统视觉 | [UW CSE 455 逐讲视频与讲义](https://pjreddie.com/courses/computer-vision/) | [HW0 像素](labs/uw-cse455/hw0) → [HW1 插值与滤波](labs/uw-cse455/hw1) → [HW2 特征匹配](labs/uw-cse455/hw2) → [HW3 光流](labs/uw-cse455/hw3) · CPU |
| 深度视觉 | [CS231n 课表与讲义](https://cs231n.stanford.edu/2026/schedule.html) · [英文课程录像](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) | [A1 分类](labs/cs231n/assignment1) · [A2 CNN/RNN](labs/cs231n/assignment2) · [A3 Transformer/生成](labs/cs231n/assignment3)。小样本和核心函数先用 CPU，正式训练用云端 GPU。 |

李沐第 10–11 章的网络架构和迁移学习可以接到深度视觉阶段。 [李沐原版合集](https://www.bilibili.com/video/BV13U4y1N7Uo/) · [CS329P 官方课表](https://c.d2l.ai/stanford-cs329p/#lectures)

## 讲义

- [西瓜书出版社页面](https://www.tup.com.cn/booksCenter/book_06402703.html) · [南瓜书在线版](https://datawhalechina.github.io/pumpkin-book/) · [本地南瓜书 PDF](讲义/Datawhale-南瓜书.pdf)
- [西瓜书代码实战教程](https://github.com/datawhalechina/machine-learning-toy-code) · [D2L 中文在线版](https://zh-v2.d2l.ai/) · [本地 D2L PDF](讲义/动手学深度学习-v2-中文版.pdf)
- [CS329P 官方 HW1 题目和数据](https://c.d2l.ai/stanford-cs329p/assignments.html#assignment-1) · [本地原题 Notebook](labs/ml/CS329P-HW1.ipynb)。原题有独立数据与环境，Ames 正课练习可直接用现成 CPU 环境。

课堂演示看懂即可。做传统视觉时，在 VS Code 的 **任务 → 运行任务** 中选择对应的 CSE 455 编译或测试任务。

CS231n A1 可以从本地 [kNN Notebook](labs/cs231n/assignment1/knn.ipynb) 和 [分类器源码](labs/cs231n/assignment1/cs231n/classifiers/k_nearest_neighbor.py)开始。使用本地内核时跳过 Google Drive 挂载单元。完整图像实验需要把 [CIFAR-10 Python 版](https://www.cs.toronto.edu/~kriz/cifar.html)解压成 `labs/cs231n/assignment1/cs231n/datasets/cifar-10-batches-py`，在作业目录启动 Notebook。 [官方作业说明](https://cs231n.github.io/assignments2026/assignment1/)
