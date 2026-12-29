# 作业一 · 图像分类与反向传播

[回到课程](../README.md) · [官方题面](https://cs231n.github.io/assignments2026/assignment1/) · [原始代码包](https://cs231n.github.io/assignments/2026/assignment1.zip) · [本地 CIFAR-10](cs231n/datasets/cifar-10-batches-py/)

本地 CPU 即可。第 1 讲先在 [knn.ipynb](knn.ipynb) 看样图。第 2 讲开始写代码，先做 Q1–Q3，再接 Q4、Q5。Notebook 里跑测试，点下方源码链接写函数。

## Q1

**第 2 讲 · kNN**　[knn.ipynb](knn.ipynb) · [k_nearest_neighbor.py](cs231n/classifiers/k_nearest_neighbor.py)

1. 先用双循环算每张测试图到每张训练图的距离。再写单循环、无循环版，不调用 `np.linalg.norm`。
2. 写 `predict_labels`，邻居投票平局时取较小的类别编号。用训练集内部的交叉验证选 k。
3. 自测三种距离矩阵均为 `500 × 5000`，数值在浮点误差内一致。再比较耗时。

想一想，同一口锅向右平移几像素，像素距离为什么可能比换一口锅还大？

## Q2

**第 2–3 讲 · Softmax 和优化**　[softmax.ipynb](softmax.ipynb) · [softmax.py](cs231n/classifiers/softmax.py) · [linear_classifier.py](cs231n/classifiers/linear_classifier.py)

1. 补循环版梯度，再写向量化损失和梯度。检查两版一致，并做数值梯度检查。
2. 写 `train` 和 `predict`，用小批量 SGD 训练。固定学习率，单独改变正则强度，看训练与验证准确率的差距。
3. 自测十类得分相同、关闭正则时，单样本损失应接近 `ln(10) ≈ 2.303`。为什么每行减去最大分数不改变概率？

## Q3

**第 4 讲 · 手写反向传播**　[two_layer_net.ipynb](two_layer_net.ipynb) · [layers.py](cs231n/layers.py) · [fc_net.py](cs231n/classifiers/fc_net.py) · [反传讲义](https://cs231n.stanford.edu/slides/2026/section_2_backprop.pdf)

1. 先画出全连接 → ReLU → 全连接 → Softmax 损失，标明每一步的张量形状和反向时需要缓存的量。
2. 在 `layers.py` 写 `affine_forward/backward`、`relu_forward/backward` 和 `softmax_loss`。核对 `dx、dw、db` 分别与输入、权重、偏置同形。
3. 在 `TwoLayerNet.loss` 串起各层。推理返回类别分数，训练返回损失和参数梯度。留意本题 L2 项的 0.5 系数。
4. 逐层跑数值梯度检查，再在正则系数为零和非零时分别检查整网。误差过大就从第一层失败的测试查起。

先想清楚，为什么一个偏置只存一份，反传却要汇总一批图片的贡献？如果训练损失能降，能否证明每层梯度都对？

## Q4

**第 4 讲后 · 换特征**　[features.ipynb](features.ipynb) · [features.py](cs231n/features.py)

在 Notebook 里用 HOG 和颜色直方图训练 Softmax 与两层网络。固定分类器，比较原始像素和手工特征的验证表现。哪些错分靠轮廓就能纠正？

## Q5

**第 4 讲后 · 加深网络**　[FullyConnectedNets.ipynb](FullyConnectedNets.ipynb) · [fc_net.py](cs231n/classifiers/fc_net.py) · [optim.py](cs231n/optim.py)

实现任意深度的全连接网络，再写 Momentum、RMSProp 和 Adam。先让三层和五层网络分别拟合 50 张图，再训练完整数据。小样本都拟合不了时，先检查梯度、初始化和学习率。
