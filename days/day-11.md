# Day 11 · kNN 距离与向量化

[← Day 10](day-10.md) · [排期首页](../README.md) · [Day 12 →](day-12.md)

计划日期 **2027-01-06**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **看课｜60 分钟**　2025 第 2 讲《Image Classification with Linear Classifiers》，先看 kNN、距离和向量化。一段视频足够。 [B 站中英字幕入口](https://www.bilibili.com/video/BV1FqazzVE6w/)。
- [ ] **推导｜30 分钟**　关掉视频，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　写两个实现计算同一个距离矩阵。先用双循环，再展开平方项做 NumPy 向量化。记录 N_test×N_train 的输出形状。
- [ ] **验收｜30 分钟**　用少量二维点核对距离。检查两版结果一致，并处理浮点误差导致的微小负数。可以直接用自造点。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-11.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **vectorization, broadcasting, distance matrix, majority vote**。

## 实验材料

[第 2 讲英文](https://www.youtube.com/watch?v=pdqofxJeBN8) · [2026 Assignment 1](https://cs231n.github.io/assignments2026/assignment1/)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `cs231n/assignment1/knn.ipynb`
- `cs231n/assignment1/cs231n/classifiers/k_nearest_neighbor.py`

如需同步自己的练习，可以放到 `practice/day-11/knn_distance.py`，并在[当天笔记](../notes/day-11.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-11.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 若已准备好 CIFAR-10，再打开 features.ipynb 看 HOG 与原始像素的对照。
