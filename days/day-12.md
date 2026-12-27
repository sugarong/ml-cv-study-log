# 卷积核与边界处理

[主题总表](../README.md) · [实验笔记](../notes/day-12.md)

## 动手与验收

- [ ] **精读**　读[华盛顿大学第 4 讲课件](https://pjreddie.com/courses/computer-vision/)的离散滤波、平滑和卷积，对照 [HW1](https://github.com/pjreddie/vision-hw1)。找一处边缘像素，标出卷积核要访问哪些坐标。
- [ ] **推导**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲**　写归一化盒式滤波核和一次二维滑窗乘加，沿用作业对边界和通道的规定。开始前说明核有没有翻转。
- [ ] **验收**　用带单个非零像素的小图和一个非对称核检查方向。再用常量图检查平滑的边界行为。如果和 OpenCV 不一致，先核对 kernel 方向与 border mode。
- [ ] **复盘**　在[实验笔记](../notes/day-12.md)留下三行理解、一条测试、一个卡点。用自己的话说清一次失败的输入和改动。

## 实验材料

[HW1 卷积与滤波](https://github.com/pjreddie/vision-hw1) · [第 4 讲英文](https://www.youtube.com/watch?v=5xdbJ7z4Nrc)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `uw-cse455/hw1/src/filter_image.c`

如需同步自己的练习，可以放到 `practice/day-12/filter-check.md`，并在[实验笔记](../notes/day-12.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[实验笔记](../notes/day-12.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新本主题状态。有遗漏的内容留给机动时间。

**加练。** 有时间再写 Gaussian 核或比较不同核大小的输出。
