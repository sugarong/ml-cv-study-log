# Day 13 · 手写单头注意力

[← Day 12](day-12.md) · [排期首页](../README.md) · [Day 14 →](day-14.md)

计划日期 **2027-01-08**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　读 [CS231n 2026 第 8 讲 PDF](https://cs231n.stanford.edu/slides/2026/lecture_8.pdf)的 Q、K、V 和缩放点积。把 2 个 query 与 3 个 key 的分数矩阵画出来，标出 softmax 所在的轴。需要图解时读[课程推荐阅读](https://lilianweng.github.io/posts/2018-06-24-attention/)。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　用 NumPy 写单头缩放点积注意力。先写分数矩阵，再在 key 维做稳定 softmax，最后与 V 相乘。
- [ ] **验收｜30 分钟**　自己造 2 个查询、3 个键，记录每一步 shape。确认每个 query 的权重之和为 1。把所有 key 设成相同，核对输出是不是 value 的均值。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-13.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **query, key, value, attention weights, masking**。

## 实验材料

[第 8 讲英文](https://www.youtube.com/watch?v=RQowiOF_FvQ) · [2026 Assignment 3](https://cs231n.github.io/assignments2026/assignment3/)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `cs231n/assignment3/Transformer_Captioning.ipynb`

如需同步自己的练习，可以放到 `practice/day-13/scaled_dot_attention.py`，并在[当天笔记](../notes/day-13.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-13.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 加一个明确的 mask，检查被屏蔽位置的权重。
