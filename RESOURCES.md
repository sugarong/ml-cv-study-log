# 课程资料与实验入口

[返回任务和笔记总表](README.md)

## 理论用这两本

- **西瓜书。** 周志华《机器学习》，清华大学出版社，ISBN `9787302423287`。纸书或电子版都按同一章号读。如果学校图书馆还可登录，可用 ISBN 查电子借阅或纸本。 [文泉电子书](https://wqbook.wqxuetang.com/book/3217762) · [馆藏查询入口](https://hotbook.nbt.edu.cn/nbt/?id=15305&what=detail)
- **南瓜书。** Datawhale 的公式详解。看到值得弄懂的公式时，先把符号和形状标出来，自己推到卡住的地方，再按《西瓜书》的编号查。 [南瓜书在线版](https://datawhalechina.github.io/pumpkin-book/) · [开源 PDF](https://github.com/datawhalechina/pumpkin-book/releases/download/v2.0.0/pumpkin_book.pdf)

## 按书走的阅读顺序

按实际章节记进度。状态好就接着读，想深究时选一道公式手推，再做一张对应的练习卡。实验做完以后可以查[西瓜书代码实战](https://github.com/datawhalechina/machine-learning-toy-code)对照实现。

| 《西瓜书》章节 | 第一遍读到什么程度 | 手推与手敲入口 |
| --- | --- | --- |
| 1–2 绪论、模型评估 | 熟悉的概念快速扫过。能说明训练、验证、测试的作用。 | [交叉验证](days/day-03.md) |
| 3 线性模型 | 精读 §3.2 与 §3.3。对照最小二乘和对数几率的目标，挑一条梯度推到能写出来。 | [南瓜书第 3 章](https://datawhalechina.github.io/pumpkin-book/chapter3/chapter3.html) · [线性回归](days/day-01.md) · [逻辑回归](days/day-02.md) |
| 4 决策树 | 读 §4.2，任选一个很小的例子比较两种切分。 | [决策树分裂](days/day-04.md) |
| 5 神经网络 | 精读 §5.3，沿计算图把损失的梯度传回各参数。 | [南瓜书第 5 章](https://datawhalechina.github.io/pumpkin-book/chapter5/chapter5.html) · [反向传播](days/day-07.md) |
| 6 支持向量机 | 先看 §6.1 和 §6.4，能说清间隔与惩罚项。 | [间隔与 hinge loss](days/day-05.md) |
| 7–8 贝叶斯分类器、集成学习 | 粗读朴素贝叶斯、Bagging、Boosting 分别怎样产生预测。 | 记一个自己以前用过的模型，回看它实际依赖的假设。 |
| 9–10 聚类、降维 | 读 §9.3.1 的 K-means 与 §10.3 的 PCA，先手算一次分配、更新或投影。 | [K-means 与 PCA](days/day-06.md) |
| 11–16 进阶主题 | 浏览各章开头或自己感兴趣的小节，记下解决的问题。 | 选一个以后会用到的主题记上章节号。 |

## 工程看李沐中文版

先看数据，再看模型怎么验。从下面两组挑视频，每组对应同一个房价练习的一个部分。

| 做什么 | 看什么 | 动手 |
| --- | --- | --- |
| 数据检查、清洗、特征 | [2.1 探索性数据分析](https://www.bilibili.com/video/BV1Xh411p7M9/) · [2.2 数据清理](https://www.bilibili.com/video/BV1kQ4y1Q7mx/) · [2.4 特征工程](https://www.bilibili.com/video/BV1t44y1x7Hw/) | [检查 Ames 房价表并做切分](days/day-08.md) |
| 基线、模型评估与验证 | [4.1 模型评估](https://www.bilibili.com/video/BV1tQ4y1S7Ty/) · [4.3 模型验证](https://www.bilibili.com/video/BV1Dh411x7hZ/) | [训练中位数基线与 Ridge，评估误差](days/day-09.md) |

房价练习采用《动手学深度学习》里的 Ames 数据，可在 VS Code 用已有的 **Course Python 3.12 (CPU)** 完成。CS329P 原课的 Assignment 1 在另一个房价任务上练习数据收集、清理和建模。 [Ames CSV](https://d2l-data.s3-accelerate.amazonaws.com/kaggle_house_pred_train.csv) · [中文实验说明](https://zh.d2l.ai/chapter_multilayer-perceptrons/kaggle-house-price.html) · [CS329P 原作业 Notebook 与数据](https://c.d2l.ai/stanford-cs329p/assignments.html#assignment-1)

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
