# Day 10 · 像素坐标与第一轮复写

[← Day 09](day-09.md) · [排期首页](../README.md) · [Day 11 →](day-11.md)

计划日期 **2027-01-05**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　打开[华盛顿大学课件](https://pjreddie.com/courses/computer-vision/)第 3 讲 Image Coordinates, Resizing，读坐标、通道与像素访问。对照 [HW0 说明](https://github.com/pjreddie/vision-hw0)，在纸上标一张 2×2 图的坐标与通道。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　在 HW0 的 get_pixel 和 set_pixel 里实现像素读写。按原题区分读越界与写越界。随后关掉 Day 02 源码，复写逻辑回归的预测和更新。
- [ ] **验收｜30 分钟**　在纸上标出一张 2×2、多通道的图像。检查每个角和一处越界坐标对应的行为，分别写下 expected 和 actual。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-10.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **pixel coordinate, channel, boundary, index**。

## 实验材料

[HW0 像素和颜色](https://github.com/pjreddie/vision-hw0) · [第 3 讲及资料](https://pjreddie.com/courses/computer-vision/#lecture-3-image-coordinates-resizing)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `uw-cse455/hw0/src/process_image.c`

如需同步自己的练习，可以放到 `practice/day-10/pixel-check.md`，并在[当天笔记](../notes/day-10.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-10.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 完成 HW0 里后续题需要的图像拷贝或颜色函数，再把自己的 process_image.c 带到 HW1。
