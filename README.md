# 机器学习与计算机视觉 · 学习与实验记录

**主线用李沐《实用机器学习》中文版。** 资料表把每个主题的视频、电子讲义和实验放在同一行。先把一个公式写成代码，用能手算的小样例验一下，再把差异和修正记进笔记。

[课程、讲义与实验总索引](RESOURCES.md) · [PyTorch 基础 Notebook](practice/pytorch-basics.ipynb) · [房价工程 Notebook](practice/ames-housing.ipynb) · [用 GitHub 保存与回滚](GITHUB.md)

## 学习路线

- **李沐主线。** 从数据和模型入手，练习手写更新、决策树分裂与反向传播，再把数据检查、模型基线和验证接到同一个房价实验。
- **按缺口补理论。** SVM、朴素贝叶斯、K-means 和 PCA 均有中文课、推导和可验算的小实验。反向传播配《动手学深度学习》中文讲义和 PyTorch。
- **进入计算机视觉。** 从华盛顿大学传统视觉的缩放、滤波和特征匹配，进入 CS231n 的分类、梯度与注意力。

## 按主题记录进度

从任一主题打开实验。完成一次可复现的验收就可以改状态。笔记页可以换成自己的 Markdown 或 Notebook 链接。

| 阶段 | 主题 | 动手任务 | 笔记 | 状态 |
| --- | --- | --- | --- | --- |
| 李沐主线 | 数据质量、清理和特征 | [实验](days/day-08.md) | [笔记](notes/day-08.md) | ⬜ |
| 李沐主线 | 决策树与集成 | [实验](days/day-04.md) | [笔记](notes/day-04.md) | ⬜ |
| 李沐主线 | 线性回归与 SGD | [实验](days/day-01.md) | [笔记](notes/day-01.md) | ⬜ |
| 李沐主线 | 逻辑回归与交叉熵 | [实验](days/day-02.md) | [笔记](notes/day-02.md) | ⬜ |
| 李沐主线 | 多层感知机与反向传播 | [实验](days/day-07.md) | [笔记](notes/day-07.md) | ⬜ |
| 李沐主线 | 交叉验证与正则化 | [实验](days/day-03.md) | [笔记](notes/day-03.md) | ⬜ |
| 李沐主线 | 房价基线、验证与误差分析 | [实验](days/day-09.md) | [笔记](notes/day-09.md) | ⬜ |
| 经典算法补充 | 支持向量机与间隔 | [实验](days/day-05.md) | [笔记](notes/day-05.md) | ⬜ |
| 经典算法补充 | 朴素贝叶斯 | [实验](practice/naive-bayes.md) | [笔记](notes/naive-bayes.md) | ⬜ |
| 经典算法补充 | K-means 与 PCA | [实验](days/day-06.md) | [笔记](notes/day-06.md) | ⬜ |
| 传统视觉 | 像素坐标与图像读写 | [实验](days/day-10.md) | [笔记](notes/day-10.md) | ⬜ |
| 传统视觉 | 最近邻与双线性插值 | [实验](days/day-11.md) | [笔记](notes/day-11.md) | ⬜ |
| 传统视觉 | 卷积核与边界 | [实验](days/day-12.md) | [笔记](notes/day-12.md) | ⬜ |
| 传统视觉 | 特征匹配与 RANSAC | [实验](days/day-13.md) | [笔记](notes/day-13.md) | ⬜ |
| CS231n | kNN 距离与向量化 | [实验](days/day-14.md) | [笔记](notes/day-14.md) | ⬜ |
| CS231n | 批量前向、反向与梯度检查 | [实验](days/day-15.md) | [笔记](notes/day-15.md) | ⬜ |
| CS231n | 单头注意力 | [实验](days/day-16.md) | [笔记](notes/day-16.md) | ⬜ |
| 复练 | 模拟手撕与本轮复盘 | [实验](days/day-17.md) | [笔记](notes/day-17.md) | ⬜ |
