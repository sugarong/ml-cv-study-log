# Day 03 · 交叉验证与正则化

[← Day 02](day-02.md) · [排期首页](../README.md) · [Day 04 →](day-04.md)

计划日期 **2026-12-29**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　读[南大第 2 讲](https://www.lamda.nju.edu.cn/yehj/ml2026/slides/02-model-evaluation.pdf)的留出法与交叉验证，对照《西瓜书》§2.2。再读 [ISLP 教材](https://www.statlearning.com/) 第 6 章 Ridge Regression，只追问惩罚项怎样影响系数。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　写出 K 折索引切分器，支持固定随机种子和样本数不能整除 K。用现成 Ridge 比较两三个正则化强度。
- [ ] **验收｜30 分钟**　先用 11 条样本、3 折。检查每条样本恰好进一次验证集、每折训练和验证无交集。把标准化放在每折训练数据内拟合。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-03.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **cross-validation, validation fold, data leakage, regularization**。

## 实验材料

[重采样 Lab](https://github.com/intro-stat-learning/ISLP_labs/blob/main/Ch05-resample-lab.ipynb) · [正则化 Lab](https://github.com/intro-stat-learning/ISLP_labs/blob/main/Ch06-varselect-lab.ipynb)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `islp/Ch05-resample-lab.ipynb`
- `islp/Ch06-varselect-lab.ipynb`

如需同步自己的练习，可以放到 `practice/day-03/kfold_split.py`，并在[当天笔记](../notes/day-03.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-03.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 对比 Ridge 和 Lasso 系数的变化。
