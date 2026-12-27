# Day 15 · 前向、反向和梯度检查

[← Day 14](day-14.md) · [排期首页](../README.md) · [Day 16 →](day-16.md)

计划日期 **2027-01-10**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　读 [CS231n 网页讲义 Backpropagation](https://cs231n.github.io/optimization-2/)的计算图和链式法则，跟着一个多步算式手算梯度。卷积的输入输出形状可查[课程网页笔记](https://cs231n.github.io/convolutional-networks/)。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　手写 affine 与 ReLU 的前向和反向。先标出 X、W、b、dout 的形状，用固定的上游梯度写出对输入、权重和偏置的梯度。
- [ ] **验收｜30 分钟**　对一个小张量的单个权重元素做中心差分。选择远离 ReLU 不可导点的输入，记录解析梯度和数值梯度。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-15.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **forward pass, upstream gradient, chain rule, finite difference**。

## 实验材料

[2025 课表与讲义](https://cs231n.stanford.edu/2025/schedule.html) · [2026 Assignment 1](https://cs231n.github.io/assignments2026/assignment1/) · [2026 Assignment 2](https://cs231n.github.io/assignments2026/assignment2/)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `cs231n/assignment1/two_layer_net.ipynb`
- `cs231n/assignment2/ConvolutionalNetworks.ipynb`

如需同步自己的练习，可以放到 `practice/day-15/affine_relu.py`，并在[当天笔记](../notes/day-15.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-15.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 有余力再对卷积输出的 H、W 形状做几题，完整训练留到云端。
