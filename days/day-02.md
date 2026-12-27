# Day 02 · 逻辑回归

[← Day 01](day-01.md) · [排期首页](../README.md) · [Day 03 →](day-03.md)

计划日期 **2026-12-28**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　读 [CS229 讲义 §2.1](https://cs229.stanford.edu/main_notes.pdf#page=22)的概率模型与对数似然，或用[南大第 3 讲](https://www.lamda.nju.edu.cn/yehj/ml2026/slides/03-linear-models.pdf)对照《西瓜书》§3.3。先用一个极端 logit 预判概率和损失，再看教材怎样解释。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　用 NumPy 写 sigmoid、二分类交叉熵和梯度更新。把输出概率转成标签的阈值单独传入函数。
- [ ] **验收｜30 分钟**　在一份固定二分类数据上比较初始与最终损失。用两个极大和极小的 logit 检查是否出现 NaN。需要对照 scikit-learn 时，先对齐截距和正则化。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-02.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **log-odds, decision boundary, binary cross-entropy**。

## 实验材料

[分类 Lab](https://github.com/intro-stat-learning/ISLP_labs/blob/main/Ch04-classification-lab.ipynb)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `islp/Ch04-classification-lab.ipynb`

如需同步自己的练习，可以放到 `practice/day-02/logistic_regression.py`，并在[当天笔记](../notes/day-02.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-02.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 调低阈值，画出或记录精确率和召回率的变化。
