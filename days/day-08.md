# Day 08 · 最近邻与双线性插值

[← Day 07](day-07.md) · [排期首页](../README.md) · [Day 09 →](day-09.md)

计划日期 **2027-01-03**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **看课｜60 分钟**　回看第 3 讲坐标映射，加看第 4 讲《Resizing, Filtering, and Convolutions》的缩放部分。 [B 站中英字幕入口](https://www.bilibili.com/video/BV15J411A7R7/)。
- [ ] **推导｜30 分钟**　关掉视频，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　先写最近邻采样，再写一个双线性采样点。用同一套像素中心坐标约定，从输出位置映射回输入。
- [ ] **验收｜30 分钟**　2×2 图像 A=[[0,10],[20,30]]。先验原有像素位置，然后手算中心点 (0.5,0.5) 的双线性插值 15。最后查右下边界。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-08.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **nearest neighbor, bilinear interpolation, pixel center**。

## 实验材料

[HW1 缩放与滤波](https://github.com/pjreddie/vision-hw1) · [第 4 讲英文](https://www.youtube.com/watch?v=5xdbJ7z4Nrc)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `uw-cse455/hw1/src/resize_image.c`

如需同步自己的练习，可以放到 `practice/day-08/resize-check.md`，并在[当天笔记](../notes/day-08.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-08.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 把两个采样函数接到完整图像缩放循环，并存同一局部的对照图。
