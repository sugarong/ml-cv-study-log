# kNN 距离与向量化

[主题总表](../README.md) · [实验笔记](../notes/day-14.md)

## 动手与验收

- [ ] **精读**　读 [CS231n 网页讲义 Image Classification](https://cs231n.github.io/classification/)的 kNN 部分，再读 2026 A1 的 kNN 题目说明。先用两个训练样本和一个查询手算距离。
- [ ] **推导**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲**　写两个实现计算同一个距离矩阵。先用双循环，再展开平方项做 NumPy 向量化。记录 N_test×N_train 的输出形状。
- [ ] **验收**　用少量二维点核对距离。检查两版结果一致，并处理浮点误差导致的微小负数。可以直接用自造点。
- [ ] **复盘**　在[实验笔记](../notes/day-14.md)留下三行理解、一条测试、一个卡点。用自己的话说清一次失败的输入和改动。

## 实验材料

[第 2 讲英文](https://www.youtube.com/watch?v=pdqofxJeBN8) · [2026 Assignment 1](https://cs231n.github.io/assignments2026/assignment1/)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `cs231n/assignment1/knn.ipynb`
- `cs231n/assignment1/cs231n/classifiers/k_nearest_neighbor.py`

如需同步自己的练习，可以放到 `practice/day-14/knn_distance.py`，并在[实验笔记](../notes/day-14.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[实验笔记](../notes/day-14.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新本主题状态。有遗漏的内容留给机动时间。

**加练。** 若已准备好 CIFAR-10，再打开 features.ipynb 看 HOG 与原始像素的对照。
