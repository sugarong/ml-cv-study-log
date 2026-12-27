# Day 04 · 决策树分裂

[← Day 03](day-03.md) · [排期首页](../README.md) · [Day 05 →](day-05.md)

计划日期 **2026-12-30**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　读[南大第 4 讲](https://www.lamda.nju.edu.cn/yehj/ml2026/slides/04-decision-trees.pdf)的划分选择，对照《西瓜书》§4.2.3。挑一个二分类例子，在纸上比较两个分裂候选的加权 Gini。读完可补剪枝的直觉。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　写 Gini 不纯度与加权分裂分数。枚举相邻不同特征值的中点，找一层二分类树的最佳阈值。
- [ ] **验收｜30 分钟**　先用 x=[1,2,3,4]、y=[0,0,1,1] 检查纯分裂，再加重复值和同类节点检查空分支。记录选中的阈值和两侧样本。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-04.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **node impurity, split, bootstrap, weak learner**。

## 实验材料

[树模型 Lab](https://github.com/intro-stat-learning/ISLP_labs/blob/main/Ch08-baggboost-lab.ipynb)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `islp/Ch08-baggboost-lab.ipynb`

如需同步自己的练习，可以放到 `practice/day-04/tree_split.py`，并在[当天笔记](../notes/day-04.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-04.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 与 max_depth=1 的 scikit-learn 决策树对照阈值。
