# Day 06 · K-means 与 PCA

[← Day 05](day-05.md) · [排期首页](../README.md) · [Day 07 →](day-07.md)

计划日期 **2027-01-01**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　读[南大第 10 讲](https://www.lamda.nju.edu.cn/yehj/ml2026/slides/10-clustering.pdf)的 k 均值，对照《西瓜书》§9.3.1，手算一次分配和更新。再读[第 11 讲 PCA](https://www.lamda.nju.edu.cn/yehj/ml2026/slides/11-pca.pdf)的投影直觉，对照 §10.3。也可按相同顺序读 [CS229 第 10 章](https://cs229.stanford.edu/main_notes.pdf#page=148)与[第 12 章](https://cs229.stanford.edu/main_notes.pdf#page=168)。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　从给定初始中心开始，写最近中心分配、簇均值更新、收敛条件。明确空簇策略，例如保留该簇上一次中心。
- [ ] **验收｜30 分钟**　用两簇二维点和固定初始中心核对簇标签与中心。记录每轮簇内平方和。PCA 部分用 Lab 做一次二维投影并用话解释。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-06.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **centroid, within-cluster sum of squares, principal component**。

## 实验材料

[非监督学习 Lab](https://github.com/intro-stat-learning/ISLP_labs/blob/main/Ch12-unsup-lab.ipynb)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `islp/Ch12-unsup-lab.ipynb`

如需同步自己的练习，可以放到 `practice/day-06/kmeans.py`，并在[当天笔记](../notes/day-06.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-06.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 换两组初始化，对比是否收敛到不同结果。
