# 机器学习工程 · 数据与特征

[主题总表](../README.md) · [实验笔记](../notes/day-08.md)

[房价练习 Notebook](../practice/ames-housing.ipynb) · [课程与讲义](../RESOURCES.md#李沐主线与房价实验)

[房价练习 Notebook](../practice/ames-housing.ipynb) · [课程与讲义](../RESOURCES.md#李沐主线与房价实验)

## 动手与验收

- [ ] **看中文视频**　看李沐中文版 [2.1 探索性数据分析](https://www.bilibili.com/video/BV1Xh411p7M9/)、[2.2 数据清理](https://www.bilibili.com/video/BV1kQ4y1Q7mx/)或 [2.4 特征工程](https://www.bilibili.com/video/BV1t44y1x7Hw/)。结合房价字段看数据类型、缺失值和可用于预测的特征。
- [ ] **推导与准备**　用一句话写清任务：在成交前，根据当时可用的房屋信息预测成交价。画出从原始 CSV 到训练、验证和测试集的流程，标记清洗规则与模型各在哪一段拟合。
- [ ] **手敲**　读入 [Ames 房价训练表](https://d2l-data.s3-accelerate.amazonaws.com/kaggle_house_pred_train.csv)，核对行数、列名与唯一 `Id`。用固定随机种子划出 60/20/20 的训练、验证和测试。只在训练集查看 `SalePrice` 分布、特征类型与缺失比例。保留 `Id` 供核验，模型输入排除 `Id` 和 `SalePrice`。选几列数值与类别特征，写一份字段清单。
- [ ] **验收**　记录三份数据的样本数并核对 `Id` 无交集。写下一列缺失值的处理设想和一个会泄漏的信息。后续基于数据估计的填补、缩放和编码交给[建模与验证](day-09.md)的训练流水线。
- [ ] **复盘**　保存数据检查记录和可重现的切分，记下一个会改变模型输入的数据清理决定。

可把自己的实现存到 `practice/day-08/data_audit.ipynb`。[实验笔记](../notes/day-08.md)里可以放实现链接和结果。

## 收尾

- [ ] 保存[实验笔记](../notes/day-08.md)。
- [ ] 在[主题总表](../README.md)更新本主题状态。
