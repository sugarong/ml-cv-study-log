# Day 01 · 线性回归

[排期首页](../README.md) · [Day 02 →](day-02.md)

计划日期 **2026-12-27**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　先读 [CS229 讲义 §1.1](https://cs229.stanford.edu/main_notes.pdf#page=10)，顺着房价例子看预测、平方误差和梯度更新。也可先读[南大第 3 讲](https://www.lamda.nju.edu.cn/yehj/ml2026/slides/03-linear-models.pdf)的线性回归与最小二乘，对照《西瓜书》§3.2。选一份作为主读，在纸上预测一次参数更新方向。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。用两个数据点算一次截距、斜率的梯度。重点核对讲义里平方损失的系数和代码里使用的 MSE 是否一致。
- [ ] **手敲｜135 分钟**　分别写出 predict、MSE、梯度更新。用一元 NumPy 版本，先在纸上写出截距和斜率的梯度，再用循环更新。
- [ ] **验收｜30 分钟**　用 x=[0,1,2,3]、y=[1,3,5,7]。检查损失随学习下降，拟合值接近 2x+1。再把输入整体乘 100，记录沿用原学习率时发生什么。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-01.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **residual, slope, intercept, mean squared error**。

## 实验材料

[线性回归 Lab](https://github.com/intro-stat-learning/ISLP_labs/blob/main/Ch03-linreg-lab.ipynb)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `islp/Ch02-statlearn-lab.ipynb`
- `islp/Ch03-linreg-lab.ipynb`

如需同步自己的练习，可以放到 `practice/day-01/linear_regression.py`，并在[当天笔记](../notes/day-01.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-01.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 在 ISLP Lab 里找到多元线性回归的那一节，画一张残差图。
