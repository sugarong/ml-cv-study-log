# 像素坐标与第一轮复写

[主题总表](../README.md) · [实验笔记](../notes/day-10.md)

## 动手与验收

- [ ] **精读**　打开[华盛顿大学课件](https://pjreddie.com/courses/computer-vision/)第 3 讲 Image Coordinates, Resizing，读坐标、通道与像素访问。对照 [HW0 说明](https://github.com/pjreddie/vision-hw0)，在纸上标一张 2×2 图的坐标与通道。
- [ ] **推导**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲**　在 HW0 的 get_pixel 和 set_pixel 里实现像素读写。按原题区分读越界与写越界。有余力时闭卷复写逻辑回归的预测和更新。
- [ ] **验收**　在纸上标出一张 2×2、多通道的图像。检查每个角和一处越界坐标对应的行为，分别写下 expected 和 actual。
- [ ] **复盘**　在[实验笔记](../notes/day-10.md)留下三行理解、一条测试、一个卡点。用自己的话说清一次失败的输入和改动。

## 实验材料

[HW0 像素和颜色](https://github.com/pjreddie/vision-hw0) · [第 3 讲及资料](https://pjreddie.com/courses/computer-vision/#lecture-3-image-coordinates-resizing)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `uw-cse455/hw0/src/process_image.c`

如需同步自己的练习，可以放到 `practice/day-10/pixel-check.md`，并在[实验笔记](../notes/day-10.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[实验笔记](../notes/day-10.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新本主题状态。有遗漏的内容留给机动时间。

**加练。** 完成 HW0 里后续题需要的图像拷贝或颜色函数，再把自己的 process_image.c 带到 HW1。
