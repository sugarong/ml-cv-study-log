# 课程、电子讲义与实验

[返回主题与笔记总表](README.md)

机器学习主线用李沐的《实用机器学习》中文版。按视频进度挑对应的实验，读到公式或实现细节时打开旁边的材料。 [B 站原作者合集入口](https://www.bilibili.com/video/BV13U4y1N7Uo/) · [CS329P 作业页](https://c.d2l.ai/stanford-cs329p/assignments.html)

## 李沐主线与房价实验

| 学习主题 | 中文课程 | 中文电子讲义 | 动手练习 |
| --- | --- | --- | --- |
| 数据质量、清理和特征 | [2.1 探索性分析](https://www.bilibili.com/video/BV1Xh411p7M9/) · [2.2 数据清理](https://www.bilibili.com/video/BV1kQ4y1Q7mx/) · [2.4 特征工程](https://www.bilibili.com/video/BV1t44y1x7Hw/) | [D2L 房价案例的数据与预处理](https://zh.d2l.ai/chapter_multilayer-perceptrons/kaggle-house-price.html) | [检查房价数据并划分数据集](days/day-08.md) |
| 决策树与集成 | [3.2 决策树](https://www.bilibili.com/video/BV17u411f7dt/) · [5.3 Boosting](https://www.bilibili.com/video/BV1aM4y1P7z9/) | [南瓜书·决策树](https://datawhalechina.github.io/pumpkin-book/chapter4/chapter4.html) · [集成学习](https://datawhalechina.github.io/pumpkin-book/chapter8/chapter8.html) | [手写 Gini 分裂，对照集成模型](days/day-04.md) |
| 线性回归与 SGD | [3.3 线性模型](https://www.bilibili.com/video/BV1eh411b7ZW/) · [3.4 随机梯度下降](https://www.bilibili.com/video/BV1234y1m75j/) | [D2L·线性回归从零实现](https://zh-v2.d2l.ai/chapter_linear-networks/linear-regression-scratch.html) · [南瓜书·最小二乘](https://datawhalechina.github.io/pumpkin-book/chapter3/chapter3.html) | [手写梯度，拿 PyTorch 核对](days/day-01.md) |
| 交叉熵与二分类逻辑回归 | [3.3 线性模型的 Softmax 部分](https://www.bilibili.com/video/BV1eh411b7ZW/) · [Datawhale 对数几率回归](https://www.bilibili.com/video/BV1Mh411e7VU?p=5) | [南瓜书·对数几率回归](https://datawhalechina.github.io/pumpkin-book/chapter3/chapter3.html) · [D2L·Softmax 的 PyTorch 实现](https://zh-v2.d2l.ai/chapter_linear-networks/softmax-regression-scratch.html) | [实现 sigmoid、二分类交叉熵及梯度](days/day-02.md) |
| 多层感知机与反向传播 | [3.5 多层感知机](https://www.bilibili.com/video/BV1ST4y1R7uC/) · [D2L 自动求导](https://www.bilibili.com/video/BV1KA411N7Px/) | [D2L·前向传播、反向传播和计算图](https://zh-v2.d2l.ai/chapter_multilayer-perceptrons/backprop.html) · [南瓜书·误差逆传播](https://datawhalechina.github.io/pumpkin-book/chapter5/chapter5.html) | [对照手写梯度、有限差分与 autograd](days/day-07.md) |
| 过拟合、交叉验证与正则化 | [4.2 过拟合和欠拟合](https://www.bilibili.com/video/BV1ah411t7Pp) · [4.3 模型验证](https://www.bilibili.com/video/BV1Dh411x7hZ/) | [南瓜书·模型评估](https://datawhalechina.github.io/pumpkin-book/chapter2/chapter2.html) · [D2L·权重衰减](https://zh-v2.d2l.ai/chapter_multilayer-perceptrons/weight-decay.html) | [手写 K 折索引，对照 Ridge](days/day-03.md) |
| 基线、指标与误差分析 | [4.1 模型评估](https://www.bilibili.com/video/BV1tQ4y1S7Ty/) · [4.3 模型验证](https://www.bilibili.com/video/BV1Dh411x7hZ/) | [D2L 房价案例的验证与基线](https://zh.d2l.ai/chapter_multilayer-perceptrons/kaggle-house-price.html) | [沿用房价切分，比较中位数基线和 Ridge](days/day-09.md) |

**电子版下载。** [《动手学深度学习》中文版 v2 PDF](https://zh-v2.d2l.ai/d2l-zh.pdf) 对应上面的 v2 网页章节。 [南瓜书开源 PDF](https://github.com/datawhalechina/pumpkin-book/releases/download/v2.0.0/pumpkin_book.pdf) 适合按章或公式编号查。

**工程数据。** 房价实操用《动手学深度学习》的 Ames 表，按数据检查和建模两部分完成。 [练习 Notebook](practice/ames-housing.ipynb) · [Ames CSV](https://d2l-data.s3-accelerate.amazonaws.com/kaggle_house_pred_train.csv)。CS329P 的 Assignment 1 使用自己的房价数据，官方页面提供其 Notebook 和数据链接。 [原课作业](https://c.d2l.ai/stanford-cs329p/assignments.html#assignment-1)

## 经典算法补充

遇到复试或手撕需要时，按缺的主题点开。讲解用中文，先做小输入的手算，再写代码。

| 补哪个主题 | 中文课程 | 中文电子讲义 | 动手练习 |
| --- | --- | --- | --- |
| SVM、软间隔与核 | [Datawhale 支持向量机](https://www.bilibili.com/video/BV1Mh411e7VU?p=9) · [软间隔](https://www.bilibili.com/video/BV1Mh411e7VU?p=10) | [南瓜书第 6 章](https://datawhalechina.github.io/pumpkin-book/chapter6/chapter6.html) | [手写 hinge loss，比较线性核与 RBF](days/day-05.md) |
| 朴素贝叶斯 | [Datawhale 贝叶斯分类器](https://www.bilibili.com/video/BV1Mh411e7VU?p=11) | [南瓜书第 7 章](https://datawhalechina.github.io/pumpkin-book/chapter7/chapter7.html) | [手写带拉普拉斯平滑的分类器](practice/naive-bayes.md) |
| K-means 与 PCA | [Datawhale 聚类](https://www.bilibili.com/video/BV1Mh411e7VU?p=14) · [降维](https://www.bilibili.com/video/BV1Mh411e7VU?p=15) | [南瓜书·聚类](https://datawhalechina.github.io/pumpkin-book/chapter9/chapter9.html) · [降维与度量学习](https://datawhalechina.github.io/pumpkin-book/chapter10/chapter10.html) | [手写 K-means 更新和 PCA 投影](days/day-06.md) |

## 在 VS Code 动手

打开 [PyTorch 基础 Notebook](practice/pytorch-basics.ipynb) 后选 **Course Python 3.12 (CPU)**。三个基础实验使用 PyTorch 张量，先写自己的公式，再用 autograd 或损失函数对照。房价工程用 pandas 和 scikit-learn。D2L 的在线示范如有后端选项，切到 PyTorch。部分原版 Notebook 使用 D2L 自带辅助包，可使用网页的在线运行入口；仓库里的两个实验 Notebook 用现有依赖即可打开练习。

## 华盛顿大学传统计算机视觉

- [课程主页与逐讲 Slides](https://pjreddie.com/courses/computer-vision/) · [选看 B 站前七讲，中文或英文 CC](https://www.bilibili.com/video/BV15J411A7R7/) · [完整英文录像](https://www.youtube.com/playlist?list=PLjMXczUzEYcHvw5YYSU92WrY8IwhTuq7p)
- [HW0 像素和颜色](https://github.com/pjreddie/vision-hw0) · [HW1 缩放与滤波](https://github.com/pjreddie/vision-hw1) · [HW2 全景拼接](https://github.com/pjreddie/vision-hw2)
- [HW3 光流](https://github.com/pjreddie/vision-hw3) · [HW4 C 神经网络](https://github.com/pjreddie/vision-hw4) · [HW5 PyTorch 分类](https://github.com/ehsanik/vision-hw5)

本地在 `courses/uw-cse455/hw0` 至 `hw5`。按当天任务打开源文件，使用 VS Code 的 **任务 → 运行任务 → CSE 455 HW1 · 编译**，或选相应作业的测试任务。工具链已配置 GCC/G++、GNU Make 和 GDB。前一份作业写好后，把自己的实现带到下一份。传统视觉在本地完成。HW4 和 HW5 涉及训练，留到云端。

## Stanford CS231n

| 用途 | 资料 |
| --- | --- |
| 2025 英文课 | [B 站中英字幕](https://www.bilibili.com/video/BV1FqazzVE6w/) · [Stanford Online 官方英文录像](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) |
| 讲义和课表 | [2025 课表](https://cs231n.stanford.edu/2025/schedule.html) · [2026 春季讲义](https://cs231n.stanford.edu/2026/schedule.html) · [课程笔记](https://cs231n.github.io/) |
| 2026 官方作业 | [A1 NumPy 与图像分类](https://cs231n.github.io/assignments2026/assignment1/) · [A2 CNN、RNN 等](https://cs231n.github.io/assignments2026/assignment2/) · [A3 Transformer、自监督和扩散](https://cs231n.github.io/assignments2026/assignment3/) |
| 数据和云端 | [CIFAR-10 Python 版](https://www.cs.toronto.edu/~kriz/cifar.html) · [Stanford 作业环境说明](https://cs231n.github.io/setup-instructions/) · [Colab GPU 说明](https://research.google.com/colaboratory/faq.html) |

本地在 `courses/cs231n/assignment1` 至 `assignment3`，原 ZIP 在 `courses/cs231n/archives/`。A1 的距离、梯度和矩阵运算可以先用自造小数组。需要加载 CIFAR-10 时，把解压后的 `cifar-10-batches-py` 放到 A1 的 `cs231n/datasets/`。本地运行时跳过挂载 Google Drive 的单元，从作业目录内导入包。

需要训练时把当前作业的整个解压目录传到自己的云端工作区，选择 GPU，按作业说明设置数据路径。作业的代码目录和 Notebook 需要放在一起。这轮先把基础函数写出来。CNN、RNN、Transformer、自监督和 DDPM 的正式训练用云端 GPU。

## 后续收藏

第一次做到 DDPM 或想把扩散和流匹配学透时，再回到 [CMU 10-799 课表和录像](https://kellyyutonghe.github.io/10799S26/schedule/) 或 [B 站收藏入口](https://www.bilibili.com/video/BV1yDn368EXG/)。
