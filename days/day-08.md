# Day 08 · 机器学习工程 · 数据与特征

[← Day 07](day-07.md) · [排期首页](../README.md) · [Day 09 →](day-09.md)

计划日期 **2027-01-03**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　选读 [CS329P 工作流程](https://c.d2l.ai/stanford-cs329p/_static/pdfs/cs329p_slides_1_2.pdf#page=5)、[数据清洗课件](https://c.d2l.ai/stanford-cs329p/_static/pdfs/cs329p_slides_3_1.pdf)和[EDA 网页示例](https://c.d2l.ai/stanford-cs329p/_static/notebooks/cs329p_notebook_eda.slides.html)。只追踪原始字段、缺失与异常、可用于预测的特征。
- [ ] **推导与准备｜30 分钟**　用一句话写清任务：在成交前，根据当时可用的房屋信息预测成交价。画出从原始 CSV 到训练、验证和测试集的流程，标记清洗规则与模型各在哪一段拟合。
- [ ] **手敲｜135 分钟**　读入 [Ames 房价训练表](https://d2l-data.s3-accelerate.amazonaws.com/kaggle_house_pred_train.csv)，核对行数、列名与唯一 `Id`。用固定随机种子划出 60/20/20 的训练、验证和测试。只在训练集查看 `SalePrice` 分布、特征类型与缺失比例。保留 `Id` 供核验，模型输入排除 `Id` 和 `SalePrice`。选几列数值与类别特征，写一份字段清单。
- [ ] **验收｜30 分钟**　记录三份数据的样本数并核对 `Id` 无交集。写下一列缺失值的处理设想和一个会泄漏的信息。后续基于数据估计的填补、缩放和编码交给 Day 09 的训练流水线。
- [ ] **复盘｜15 分钟**　交付一份数据检查记录和可重现的切分。可选看李沐中文版[特征工程](https://www.bilibili.com/video/BV1t44y1x7Hw/)。

可把自己的实现存到 `practice/day-08/data_audit.ipynb`。[当天笔记](../notes/day-08.md)里可以放实现链接和结果。

## 收尾

- [ ] 保存[当天笔记](../notes/day-08.md)。
- [ ] 在[排期首页](../README.md)更新当天状态。
