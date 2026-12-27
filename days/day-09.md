# Ames 房价实验 B · 基线与特征对照

[打开实验 Notebook](../practice/ames-housing.ipynb) · [数据检查 A](day-08.md)

**本地 CPU。** 沿用 A 的固定切分。在同一验证集上回答 **加入房型、街区等类别特征后，预测误差有没有变小？**

1. 用训练集的成交价中位数做常数基线。
2. 用 Ridge 做两组对照。先只用数值，再加上类别。用 `Pipeline` 让缺失处理、标准化和编码从训练集学习参数。两组 Ridge 使用相同的正则化强度。
3. 记下三个验证 MAE。按验证结果选定一个方案后，在测试集上评估一次。补一句正式预测未来成交价时为什么要考虑按成交时间切分。

[CS329P Assignment 1 官方原题](https://c.d2l.ai/stanford-cs329p/assignments.html#assignment-1)可在此后选做。原题使用课程自己的数据、时间切分和 RMSLE。
