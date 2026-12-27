# Day 09 · 机器学习工程 · 建模与验证

[← Day 08](day-08.md) · [排期首页](../README.md) · [Day 10 →](day-10.md)

计划日期 **2027-01-04**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　读 [CS329P 模型验证课件](https://c.d2l.ai/stanford-cs329p/_static/pdfs/cs329p_slides_6_3.pdf)的留出评估和时间切分，对照 [scikit-learn 流水线示例](https://scikit-learn.org/stable/auto_examples/compose/plot_column_transformer_mixed_types.html)，跟清楚预处理与模型何时拟合。
- [ ] **推导与准备｜30 分钟**　沿用昨天的切分，预先定 MAE 与误差切片方式。记下验证集负责比较方案，最后的测试集负责一次独立验收。
- [ ] **手敲｜135 分钟**　在 CPU 上用 `DummyRegressor(strategy="median")` 做基线，再用 `ColumnTransformer` + `Pipeline` 串起数值填补与缩放、类别填补与独热编码、Ridge。所有变换只在训练集上拟合。用验证集比较基线和 Ridge，选定后再在测试集记录一次结果。
- [ ] **验收｜30 分钟**　在同一张表记下两个模型的验证 MAE、所选模型的测试 MAE，并挑一个样本充足的房屋类型看误差。用验证集里的新类别或缺失值检查流水线。固定数据与随机种子，确认重跑可重复。
- [ ] **复盘｜15 分钟**　写一段数据、基线、结果和一个上线后应监测的问题。用一句话解释真实业务预测未来成交价时为什么应按时间切分。可选看李沐中文版[模型验证](https://www.bilibili.com/video/BV1Dh411x7hZ/)。

可把自己的实现存到 `practice/day-09/house_price_baseline.ipynb`。[当天笔记](../notes/day-09.md)里可以放实现链接和结果。

## 收尾

- [ ] 保存[当天笔记](../notes/day-09.md)。
- [ ] 在[排期首页](../README.md)更新当天状态。
