# Day 10 · 特征匹配与 RANSAC

[← Day 09](day-09.md) · [排期首页](../README.md) · [Day 11 →](day-11.md)

计划日期 **2027-01-05**。实际日期 ____，学习时长 ____ 小时。

## 今天的打卡清单

- [ ] **精读｜60 分钟**　先读 [HW2 全景作业](https://github.com/pjreddie/vision-hw2)的流程，再查[华盛顿大学第 6–7 讲课件](https://pjreddie.com/courses/computer-vision/)里匹配和 RANSAC 的图例。选一个错误匹配，标出怎样判定内点。
- [ ] **推导｜30 分钟**　合上资料，用自己的话写出输入、输出和关键公式。提前列出一个边界情况。
- [ ] **手敲｜135 分钟**　先画 Harris → 描述子 → 匹配 → RANSAC → 单应矩阵 → 拼接。只选一个核心函数动手，写描述子最近匹配，或写候选变换的内点计数。
- [ ] **验收｜30 分钟**　若写匹配，用三组特征向量构造一个有歧义的候选。若写内点计数，用已知平移加离群点，核对重投影误差和阈值前后的内点数。
- [ ] **复盘｜15 分钟**　在[当天笔记](../notes/day-10.md)留下三行理解、一条测试、一个卡点。用英文复述 2–3 分钟，可用 **keypoint, descriptor, homography, inlier, reprojection error**。

## 实验材料

[HW2 全景拼接](https://github.com/pjreddie/vision-hw2)

之前已布置的本地工作区中，以下路径从 `courses/` 起算。

- `uw-cse455/hw2/src/harris_image.c`
- `uw-cse455/hw2/src/panorama_image.c`

如需同步自己的练习，可以放到 `practice/day-10/panorama-check.md`，并在[当天笔记](../notes/day-10.md)填上链接。请在自己的工作副本里动手。

## 收尾

- [ ] 在[当天笔记](../notes/day-10.md)写复盘，可以和自己的代码一起提交。
- [ ] 在首页更新当天状态。有遗漏的内容留给机动时间。

**加练。** 如果局部函数已验收，继续接完整拼接。其余依赖可以放到之后。
