# 二分类逻辑回归与交叉熵 · 实验

[课程与讲义](../RESOURCES.md#李沐主线与房价实验) · [实验笔记](../notes/day-02.md) · [主题总表](../README.md)

[打开 PyTorch 基础 Notebook](../practice/pytorch-basics.ipynb)。

## 动手与验收

- [ ] 用两列输入写出 logit，区分 sigmoid 概率、训练损失和输出标签的阈值。手算一个样本的 BCE 和梯度。
- [ ] 用 PyTorch 写一批样本的 logits、稳定 BCE 和手动梯度。先求对 logit 的梯度，再把它传到权重和截距。用 `BCEWithLogitsLoss` 与 autograd 对照。
- [ ] 先用含 `-1000` 和 `1000` 的 logits 检查损失没有 `NaN`，再比较固定样本训练前后的损失。只调整预测阈值，核对概率没有跟着改变。

把预期结果、程序输出和遇到的问题写进[实验笔记](../notes/day-02.md)。
