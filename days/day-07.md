# 多层感知机与反向传播 · 实验

[课程与讲义](../RESOURCES.md#李沐主线与房价实验) · [实验笔记](../notes/day-07.md) · [主题总表](../README.md)

[打开 PyTorch 基础 Notebook](../practice/pytorch-basics.ipynb)。

## 动手与验收

- [ ] 画出 `z=wx+b → h=tanh(z) → y_hat=vh → L=(y_hat-y)²/2` 的计算图，标出局部导数。
- [ ] 在 `x=2, y=1, w=0.4, b=0.1, v=0.8` 上写 PyTorch 标量前向函数，先手算并手写三个参数的梯度。随后用中心差分和 autograd 核对。
- [ ] 记录三种梯度的误差。用该梯度更新一步，比较前后损失。想扩展时把标量改成批量 affine + ReLU，再检查张量形状。

把预期结果、程序输出和遇到的问题写进[实验笔记](../notes/day-07.md)。
