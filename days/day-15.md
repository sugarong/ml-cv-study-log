# 前向、反向和梯度检查

[主题总表](../README.md) · [实验笔记](../notes/day-15.md)

## 动手与验收

- [ ] **精读**　读 [CS231n 网页讲义 Backpropagation](https://cs231n.github.io/optimization-2/)的计算图和链式法则，跟着一个多步算式手算梯度。卷积的输入输出形状可查[课程网页笔记](https://cs231n.github.io/convolutional-networks/)。
- [ ] **推导**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲**　手写 affine 与 ReLU 的前向和反向。先标出 X、W、b、dout 的形状，用固定的上游梯度写出对输入、权重和偏置的梯度。
- [ ] **验收**　对一个小张量的单个权重元素做中心差分。选择远离 ReLU 不可导点的输入，记录解析梯度和数值梯度。
- [ ] **复盘**　在[实验笔记](../notes/day-15.md)留下三行理解、一条测试、一个卡点。用自己的话说清一次失败的输入和改动。

## 实验材料

[2025 课表与讲义](https://cs231n.stanford.edu/2025/schedule.html) · [2026 Assignment 1](https://cs231n.github.io/assignments2026/assignment1/) · [2026 Assignment 2](https://cs231n.github.io/assignments2026/assignment2/)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `cs231n/assignment1/two_layer_net.ipynb`
- `cs231n/assignment2/ConvolutionalNetworks.ipynb`

如需同步自己的练习，可以放到 `practice/day-15/affine_relu.py`，并在[实验笔记](../notes/day-15.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[实验笔记](../notes/day-15.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新本主题状态。有遗漏的内容留给机动时间。

**加练。** 有余力再对卷积输出的 H、W 形状做几题，完整训练留到云端。
