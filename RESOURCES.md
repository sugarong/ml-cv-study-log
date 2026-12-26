# 课程资料与实验入口

[返回两周排期](README.md)

以下资源包含课程讲义、教材章节、实验和编程作业。课程本身有讲义或 Notebook 里的讲解，`days/` 是每日任务清单，`notes/` 记录当天的理解与实验。B 站字幕按投稿说明和分集信息选取，各集可切换的字幕以播放器为准。

## Statistical Learning with Python

| 用途 | 资料 |
| --- | --- |
| 英文原声与中英字幕 | [B 站 ISLP Python 版合集](https://www.bilibili.com/list/ml2870685595?bvid=BV1u4421A7ZU&oid=1750146816)，标题里的 `Py` 表示 Python Lab 演示。 |
| 教材与笔记来源 | [作者主页与 Python 教材](https://www.statlearning.com/) · [讲义和数据](https://www.statlearning.com/resources-python) · [官方课程与英文视频](https://www.statlearning.com/online-courses) |
| 官方实验 | [ISLP Labs](https://github.com/intro-stat-learning/ISLP_labs) · 本地 `courses/islp/` 有第 2–13 章的 Lab。 |
| 复试对照 | 周志华《机器学习》 · [Datawhale 南瓜书](https://github.com/datawhalechina/pumpkin-book) · [西瓜书代码实战](https://github.com/datawhalechina/machine-learning-toy-code) |

在 VS Code 打开 `.ipynb`，右上角选 **Course Python 3.12 (CPU)**，或选择 `courses/.venv/Scripts/python.exe`。用 Shift+Enter 从上往下运行。Lab 的示范看过以后，再单独写自己的实现并做对照。表格数据和经典算法用本地 CPU。第 10 章训练神经网络时可单独上云。

## 华盛顿大学传统计算机视觉

- [B 站英文原声，前七讲，可选中文或英文 CC](https://www.bilibili.com/video/BV15J411A7R7/) · [完整英文录像](https://www.youtube.com/playlist?list=PLjMXczUzEYcHvw5YYSU92WrY8IwhTuq7p) · [课程主页与讲义](https://pjreddie.com/courses/computer-vision/)
- [HW0 像素和颜色](https://github.com/pjreddie/vision-hw0) · [HW1 缩放与滤波](https://github.com/pjreddie/vision-hw1) · [HW2 全景拼接](https://github.com/pjreddie/vision-hw2)
- [HW3 光流](https://github.com/pjreddie/vision-hw3) · [HW4 C 神经网络](https://github.com/pjreddie/vision-hw4) · [HW5 PyTorch 分类](https://github.com/ehsanik/vision-hw5)

本地在 `courses/uw-cse455/hw0` 至 `hw5`。按当天任务打开源文件，使用 VS Code 的 **任务 → 运行任务 → CSE 455 HW1 · 编译**，或选相应作业的测试任务。工具链已配置 GCC/G++、GNU Make 和 GDB。前一份作业写好后，把自己的实现带到下一份。传统视觉在本地完成。HW4 和 HW5 涉及训练，留到云端。

## Stanford CS231n

| 用途 | 资料 |
| --- | --- |
| 2025 英文课 | [B 站中英字幕](https://www.bilibili.com/video/BV1FqazzVE6w/) · [Stanford Online 官方英文录像](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) |
| 讲义和课表 | [2025 课表](https://cs231n.stanford.edu/2025/schedule.html) · [2026 春季讲义](https://cs231n.stanford.edu/2026/schedule.html) · [课程笔记](https://cs231n.github.io/) |
| 2026 官方作业 | [A1 NumPy 与图像分类](https://cs231n.github.io/assignments2026/assignment1/) · [A2 CNN、RNN 等](https://cs231n.github.io/assignments2026/assignment2/) · [A3 Transformer、自监督和扩散](https://cs231n.github.io/assignments2026/assignment3/) |
| 数据和云端 | [CIFAR-10 Python 版](https://www.cs.toronto.edu/~kriz/cifar.html) · [Stanford 作业环境说明](https://cs231n.github.io/setup-instructions/) · [Colab GPU 说明](https://research.google.com/colaboratory/faq.html) |

本地在 `courses/cs231n/assignment1` 至 `assignment3`，原 ZIP 在 `courses/cs231n/archives/`。A1 的距离、梯度和矩阵运算可以先用自造小数组。需要加载 CIFAR-10 时，把解压后的 `cifar-10-batches-py` 放到 A1 的 `cs231n/datasets/`。本地运行时跳过挂载 Google Drive 的单元，从作业目录内导入包。

需要训练时把当前作业的整个解压目录传到自己的云端工作区，选择 GPU，按作业说明设置数据路径。作业的代码目录和 Notebook 需要放在一起。这轮先把基础函数写出来。CNN、RNN、Transformer、自监督和 DDPM 的正式训练用云端 GPU。

## 后续收藏

第一次做到 DDPM 或想把扩散和流匹配学透时，再回到 [CMU 10-799 课表和录像](https://kellyyutonghe.github.io/10799S26/schedule/) 或 [B 站收藏入口](https://www.bilibili.com/video/BV1yDn368EXG/)。
