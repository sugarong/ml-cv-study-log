# 机器学习工程 · 建模与验证

[主题总表](../README.md) · [实验笔记](../notes/day-09.md)

[房价练习 Notebook](../practice/ames-housing.ipynb) · [课程与讲义](../RESOURCES.md#李沐主线与房价实验)

[房价练习 Notebook](../practice/ames-housing.ipynb) · [课程与讲义](../RESOURCES.md#李沐主线与房价实验)

## 动手与验收

- [ ] **看中文视频**　看李沐中文版 [4.1 模型评估](https://www.bilibili.com/video/BV1tQ4y1S7Ty/) 和 [4.3 模型验证](https://www.bilibili.com/video/BV1Dh411x7hZ/)。带着数据练习里的切分，想清楚基线、验证集和测试集分别回答什么问题。
- [ ] **推导与准备**　沿用数据练习里的切分，预先定 MAE 与误差切片方式。记下验证集负责比较方案，最后的测试集负责一次独立验收。
- [ ] **手敲**　在 CPU 上用 `DummyRegressor(strategy="median")` 做基线，再用 `ColumnTransformer` + `Pipeline` 串起数值填补与缩放、类别填补与独热编码、Ridge。所有变换只在训练集上拟合。用验证集比较基线和 Ridge，选定后再在测试集记录一次结果。
- [ ] **验收**　在同一张表记下两个模型的验证 MAE、所选模型的测试 MAE，并挑一个样本充足的房屋类型看误差。用验证集里的新类别或缺失值检查流水线。固定数据与随机种子，确认重跑可重复。
- [ ] **复盘**　写一段数据、基线、结果和一个上线后应监测的问题。用一句话解释真实业务预测未来成交价时为什么应按时间切分。

可把自己的实现存到 `practice/day-09/house_price_baseline.ipynb`。[实验笔记](../notes/day-09.md)里可以放实现链接和结果。

## 收尾

- [ ] 保存[实验笔记](../notes/day-09.md)。
- [ ] 在[主题总表](../README.md)更新本主题状态。
