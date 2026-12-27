# Ames 房价实验 A · 数据质量与特征

[打开实验 Notebook](../practice/ames-housing.ipynb) · [下载 Ames CSV](https://d2l-data.s3-accelerate.amazonaws.com/kaggle_house_pred_train.csv) · [本章问答](../notes/day-08.md)

**本地 CPU。** 本地阅读资料的 `02-工程` 已有 Notebook 和 CSV。打开后选 **Course Python 3.12 (CPU)**。

看完 2.1–2.4，独立做一个判断：**成交之前预测售价，哪些特征在那个时点真的能拿到？**

1. 跑准备单元，得到固定的训练、验证、测试集。用训练集检查房型或街区样本数、`LotFrontage` 的缺失和 `GarageType` 的缺失含义。
2. 写下要保留的数值列与类别列。用 `SalePrice / GrLivArea` 看单位面积成交价即可。这个比值含待预测的成交价，在特征清单里明确排除它。
3. 留一张小表，列出字段、是否可用、处理决定。检查样本数为 876 / 292 / 292，三份 `Id` 两两无交集。

数据部分做到这里。看完模型评估与验证后，回到同一个 Notebook 做 [B · 用验证集比较基线和特征](day-09.md)。
