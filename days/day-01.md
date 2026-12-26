# Day 01 · 线性回归

[排期首页](../README.md) · [Day 02 →](day-02.md)

计划日期 **2026-12-27**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **看课｜60 分钟**　第 2 章《Statistical Learning》概览，随后看第 3 章《Linear Regression》的一元线性回归和残差。先看理论选段，再看 3.Py 实验演示中拟合与画图的部分。 [B 站中英字幕入口](https://www.bilibili.com/list/ml2870685595?bvid=BV1u4421A7ZU&oid=1750146816)。
- [ ] **推导｜30 分钟**　关掉视频，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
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
