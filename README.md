# 机器学习与计算机视觉

**正在学 · 数据工程**　[2.2 数据清理](https://www.bilibili.com/video/BV1kQ4y1Q7mx/) · [Ames 实验与代码](labs/ml/ames.ipynb) · [问答笔记](notes/数据工程.md)

本地用 [打开学习仓库.code-workspace](打开学习仓库.code-workspace) 进入 VS Code。运行 Python Notebook 时选 **Course Python 3.12 (CPU)**。Ames 的 CSV 和 Notebook 在同一目录。

## 学习顺序

用 **CS231n 串起模型和视觉**，用 **李沐《实用机器学习》解释真实数据与评估**。西瓜书和南瓜书按下表补缺。CS231n 的讲次按 2026 春季课表，B 站视频是 2025 春季版，按标题对照。 [CS231n 官方课表](https://cs231n.stanford.edu/2026/schedule.html) · [B 站中英字幕](https://www.bilibili.com/video/BV1FqazzVE6w/) · [Stanford 英文录像](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) · [李沐中文原版](https://www.bilibili.com/video/BV13U4y1N7Uo/) · [CS329P 官方课表](https://c.d2l.ai/stanford-cs329p/#lectures)

| 顺序 | 课程与章节 | 本地实验和代码 |
| --- | --- | --- |
| 1. 经典监督学习 | [李沐 3.3 线性模型](https://www.bilibili.com/video/BV1eh411b7ZW/) → CS231n 第 2–3 讲。从线性回归、逻辑回归接到 Softmax、交叉熵、SGD 和正则化。 | [线性回归与逻辑回归手写](labs/ml/formulas.ipynb) · CPU |
| 2. 数据、泛化与验证 | 李沐第 1–2、4 章。[探索性分析](https://www.bilibili.com/video/BV1Xh411p7M9/) → [清理](https://www.bilibili.com/video/BV1kQ4y1Q7mx/) → [变换](https://www.bilibili.com/video/BV1pQ4y167ej/) → [特征工程](https://www.bilibili.com/video/BV1t44y1x7Hw/) → [模型评估](https://www.bilibili.com/video/BV1tQ4y1S7Ty/)与[模型验证](https://www.bilibili.com/video/BV1Dh411x7hZ/)。顺着当前进度做完数据检查即可。 | [Ames A/B 数据与建模对照](labs/ml/ames.ipynb) · [K 折与 Ridge](labs/ml/classics.ipynb) · CPU |
| 3. 传统视觉 | [UW CSE 455](https://pjreddie.com/courses/computer-vision/)。从像素、插值和滤波到局部特征、匹配、几何与光流。理解如何用手工特征加分类器搭一个视觉系统。 | [HW1 插值与滤波](labs/uw-cse455/hw1) → [HW2 特征匹配](labs/uw-cse455/hw2) → [HW3 光流](labs/uw-cse455/hw3) · CPU |
| 4. 深度学习到视觉任务 | CS231n 第 4–10 讲。反传 → CNN／ResNet → RNN 作为序列建模过渡 → Attention／ViT → 检测、分割和视频理解。用 DETR 把注意力、匹配和你熟悉的检测训练连起来。 | [反向传播](labs/ml/formulas.ipynb) · [卷积](labs/cs231n/assignment2/ConvolutionalNetworks.ipynb) · [BatchNorm](labs/cs231n/assignment2/BatchNormalization.ipynb) · [Transformer](labs/cs231n/assignment3/Transformer_Captioning.ipynb) |
| 5. 从识别到生成 | CS231n 第 12–16 讲按兴趣选。用自监督和视觉语言了解表征学习。生成先掌握图像扩散的加噪、去噪与采样，再接视频生成。第 15 讲作为三维视觉入口。 | [DDPM 作业](labs/cs231n/assignment3/DDPM.ipynb)。核心函数和小样本可先在本机检查，完整视觉模型训练用云端 GPU。 |

决策树、集成、调参集中看李沐的 [3.2 决策树](https://www.bilibili.com/video/BV17u411f7dt/)、[5.3 Boosting](https://www.bilibili.com/video/BV1aM4y1P7z9/) 和 [9.2 超参数优化](https://www.bilibili.com/video/BV1FM4y1c7yG/)，在 [Gini 与集成实验](labs/ml/classics.ipynb)里练一次。

## 两门课之后，哪些理论值得补

两门课已经覆盖线性模型、树与集成、评估、正则化、优化和反传。CS231n 的配套笔记也讲到 SVM 的 hinge loss 和 PCA 白化，下面选的是值得单独补透的部分。 [CS329P 教学大纲](https://c.d2l.ai/stanford-cs329p/syllabus.html) · [CS231n 线性分类](https://cs231n.github.io/linear-classify/) · [CS231n 数据预处理](https://cs231n.github.io/neural-networks-2/)

| 什么时候补 | 西瓜书与南瓜书 | 读到什么程度 |
| --- | --- | --- |
| 学逻辑回归与交叉熵时 | [第 3 章 §3.3 对数几率回归](https://datawhalechina.github.io/pumpkin-book/chapter3/chapter3.html) · [第 7 章 §7.1–7.2 贝叶斯决策与极大似然](https://datawhalechina.github.io/pumpkin-book/chapter7/chapter7.html) | 理解先验和后验，能从伯努利似然推到二分类交叉熵。朴素贝叶斯可以用小例子读懂条件独立假设。 |
| 做传统视觉、看线性分类边界时 | [第 6 章 §6.1、§6.4 SVM](https://datawhalechina.github.io/pumpkin-book/chapter6/chapter6.html) | 理解几何间隔、hinge loss 和软间隔。对偶、SMO 需要时再读。 |
| 分析视觉特征、读自监督或几何时 | [第 9 章 §9.4.1 K-means](https://datawhalechina.github.io/pumpkin-book/chapter9/chapter9.html) · [第 10 章 §10.3 PCA](https://datawhalechina.github.io/pumpkin-book/chapter10/chapter10.html) | K-means 看如何给视觉特征分组。PCA 看中心化、协方差、主方向和投影，理解降维后丢掉了什么。 |
| 对评估、损失或反传有具体疑问时 | [第 2 章 模型评估](https://datawhalechina.github.io/pumpkin-book/chapter2/chapter2.html) · [第 5 章 神经网络](https://datawhalechina.github.io/pumpkin-book/chapter5/chapter5.html) | 按公式查，和课程、实验里的同一个量对上。 |

[第 11 章特征选择与稀疏学习](https://datawhalechina.github.io/pumpkin-book/chapter11/chapter11.html)、[第 12 章计算学习理论](https://datawhalechina.github.io/pumpkin-book/chapter12/chapter12.html)可以留到有复试或研究需求时。想读混合模型，再补第 7 章的 EM。

工程里优先吃透两件事。**正则化**用 Ridge 对照，在相同折上只调正则强度，一起看训练误差、验证误差与系数范数。**归一化**先分清输入标准化和网络层的 BatchNorm／LayerNorm。用 Ames 看训练集拟合的尺度怎么用在验证与推理，再用 BatchNorm Notebook 看训练和推理时取的统计量。

## 以后往哪里接

- **视频生成。** 先学图像扩散，在本地 DDPM 作业里跟一遍训练和采样，再接时序条件和跨帧一致性。学到这里可以回到你收藏的 [B 站扩散与流匹配入口](https://www.bilibili.com/video/BV1yDn368EXG/) 和 [CMU 10-799 课表](https://kellyyutonghe.github.io/10799S26/schedule/)。 [Video Diffusion Models](https://arxiv.org/abs/2204.03458)
- **3D／4D 视觉。** 先过相机投影、坐标系、位姿和多视图几何，再比较 NeRF 和 3DGS 如何表示静态场景，最后看 4DGS 如何加入时间维。视频生成偏向按条件合成时序内容，这条线从可控视角的场景重建切入。 [NeRF](https://arxiv.org/abs/2003.08934) · [3DGS](https://arxiv.org/abs/2308.04079) · [4DGS](https://arxiv.org/abs/2310.08528)

## 讲义

- [西瓜书出版社页面](https://www.tup.com.cn/booksCenter/book_06402703.html) · [南瓜书在线版](https://datawhalechina.github.io/pumpkin-book/) · [公式推导视频](https://www.bilibili.com/video/BV1Mh411e7VU/) · [本地南瓜书 PDF](讲义/Datawhale-南瓜书.pdf)
- [西瓜书代码实战教程](https://github.com/datawhalechina/machine-learning-toy-code) · [D2L 中文在线版](https://zh-v2.d2l.ai/) · [本地 D2L PDF](讲义/动手学深度学习-v2-中文版.pdf)
- [CS329P 官方 HW1 题目和数据](https://c.d2l.ai/stanford-cs329p/assignments.html#assignment-1) · [本地原题 Notebook](labs/ml/CS329P-HW1.ipynb)。原题有独立数据与环境，Ames 正课练习可直接用现成 CPU 环境。

课堂演示看懂即可。做传统视觉时，在 VS Code 的 **任务 → 运行任务** 中选择对应的 CSE 455 编译或测试任务。

CS231n A1 可以从本地 [kNN Notebook](labs/cs231n/assignment1/knn.ipynb) 和 [分类器源码](labs/cs231n/assignment1/cs231n/classifiers/k_nearest_neighbor.py)开始。使用本地内核时跳过 Google Drive 挂载单元。完整图像实验需要把 [CIFAR-10 Python 版](https://www.cs.toronto.edu/~kriz/cifar.html)解压成 `labs/cs231n/assignment1/cs231n/datasets/cifar-10-batches-py`，在作业目录启动 Notebook。 [官方作业说明](https://cs231n.github.io/assignments2026/assignment1/)
