# Day 05 · SVM、间隔与 hinge loss

[← Day 04](day-04.md) · [排期首页](../README.md) · [Day 06 →](day-06.md)

计划日期 **2026-12-31**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　读[南大第 6 讲](https://www.lamda.nju.edu.cn/yehj/ml2026/slides/06-support-vector-machines.pdf)的最大间隔与软间隔，对照《西瓜书》§6.1、§6.4。英文选读 [CS229 §6.1–6.3](https://cs229.stanford.edu/main_notes.pdf#page=61)。先画两个点和一条分界线，猜各点是否违反间隔。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　用 NumPy 写单样本和一批样本的 hinge loss。用同一二维数据画线性核和 RBF 的边界，固定随机种子和数据。
- [ ] **验收｜30 分钟**　当 y·score 分别是 2、1、0、−1 时，先手算再核对。能用自己的话描述正负点落在 margin 内外时的差别。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-05.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **support vector, margin, hinge loss, kernel**。

## 实验材料

[SVM Lab](https://github.com/intro-stat-learning/ISLP_labs/blob/main/Ch09-svm-lab.ipynb)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `islp/Ch09-svm-lab.ipynb`

如需同步自己的练习，可以放到 `practice/day-05/hinge_loss.py`，并在[当天笔记](../notes/day-05.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-05.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 从西瓜书里选一道 SVM 公式题，独立讲清每个变量。
