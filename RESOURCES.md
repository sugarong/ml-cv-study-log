# 课程资料与实验入口

[返回 17 天排期](README.md)

每天先读任务页指定的材料，接着合上资料推导、写实现和测试。`days/` 是每日任务清单，`notes/` 记录自己的理解与实验。录像供选看。B 站字幕以各集播放器为准。

## 机器学习阅读材料

| 想解决什么 | 从哪里读 |
| --- | --- |
| 按复试教材定位基础概念 | 周志华《机器学习》及南京大学叶翰嘉老师 2026 年《机器学习导论》公开课件。南大课表标出了所对应的《西瓜书》章节。 [南大课表与中文 PDF](https://www.lamda.nju.edu.cn/yehj/ml2026/) · [作者介绍、目录和勘误](https://cs.nju.edu.cn/zhouzh/zhouzh.files/publication/MLbook2016.htm) · [出版社电子书入口](https://www.tup.com.cn/booksCenter/book_06402703.html) |
| 阅读带例子和完整推导的英文正文 | Stanford CS229 的讲义按章节自读。第一天从 §1.1 的线性回归开始，第二天看 §2.1 的逻辑回归。 [讲义 PDF](https://cs229.stanford.edu/main_notes.pdf) · [课程主页](https://cs229.stanford.edu/) |
| 卡在西瓜书某一条公式 | Datawhale 南瓜书按对应章节与公式编号补解析和推导。先在纸上推到卡住的那一步，再按编号查。 [在线版](https://datawhalechina.github.io/pumpkin-book/) · [开源 PDF](https://github.com/datawhalechina/pumpkin-book/releases/download/v2.0.0/pumpkin_book.pdf) |
| 实现和对照代码 | 先按每日实验自己写，再打开 ISLP 的 Notebook。Datawhale《西瓜书代码实战》另有 NumPy 与 scikit-learn 实现，可以按算法查。 [ISLP Labs](https://github.com/intro-stat-learning/ISLP_labs) · [西瓜书代码实战](https://github.com/datawhalechina/machine-learning-toy-code) |

周志华在作者页提供前言、目录和勘误，并注明原书 PPT 供授课教师申请。南大的公开 PDF 是可随书使用的课程课件。南瓜书和代码实战由 Datawhale 分别发布。

## Statistical Learning with Python

| 用途 | 资料 |
| --- | --- |
| 教材和课件 | [作者主页免费下载 Python 教材](https://www.statlearning.com/) · [按章课件和数据](https://www.statlearning.com/resources-python) |
| 官方实验 | [ISLP Labs](https://github.com/intro-stat-learning/ISLP_labs) · 本地 `courses/islp/` 有第 2–13 章的 Lab。 |
| 选看录像 | [B 站 ISLP Python 版合集](https://www.bilibili.com/list/ml2870685595?bvid=BV1u4421A7ZU&oid=1750146816)，标题里的 `Py` 表示 Python Lab 演示。 [官方英文课程](https://www.statlearning.com/online-courses) |

在 VS Code 打开 `.ipynb`，右上角选 **Course Python 3.12 (CPU)**，或选择 `courses/.venv/Scripts/python.exe`。用 Shift+Enter 运行选中的单元。先读 Markdown 里对输入、输出的说明，按每日任务手写核心，再跑示范单元做对照。表格数据和经典算法用本地 CPU。第 10 章训练神经网络时可单独上云。

## Stanford CS329P 实用机器学习

2021 年秋季课用来练表格建模的工程流程。第 8 天处理数据和特征，第 9 天做基线、切分验证和误差分析。两天合用一份《动手学深度学习》Ames 房价表，使用本地 VS Code 和现有 Python CPU 环境。课程原作业也提供 Notebook 与数据，可作延伸。

| 用途 | 阅读与资料 |
| --- | --- |
| 工作流程与数据 | [CS329P 课表](https://c.d2l.ai/stanford-cs329p/) · [工作流程 PDF](https://c.d2l.ai/stanford-cs329p/_static/pdfs/cs329p_slides_1_2.pdf) · [清洗 PDF](https://c.d2l.ai/stanford-cs329p/_static/pdfs/cs329p_slides_3_1.pdf) · [数据转换 PDF](https://c.d2l.ai/stanford-cs329p/_static/pdfs/cs329p_slides_3_2.pdf) · [EDA 网页 Notebook](https://c.d2l.ai/stanford-cs329p/_static/notebooks/cs329p_notebook_eda.slides.html) |
| 模型、评估与验证 | [评估 PDF](https://c.d2l.ai/stanford-cs329p/_static/pdfs/cs329p_slides_6_1.pdf) · [验证 PDF](https://c.d2l.ai/stanford-cs329p/_static/pdfs/cs329p_slides_6_3.pdf) · [scikit-learn 流水线示例](https://scikit-learn.org/stable/auto_examples/compose/plot_column_transformer_mixed_types.html) |
| 工程练习数据 | [Ames 房价训练 CSV](https://d2l-data.s3-accelerate.amazonaws.com/kaggle_house_pred_train.csv) · [中文数据与预处理说明](https://zh.d2l.ai/chapter_multilayer-perceptrons/kaggle-house-price.html) · [CS329P 原作业页](https://c.d2l.ai/stanford-cs329p/assignments.html) |
| 按需选看中文录像 | [李沐 · 特征工程](https://www.bilibili.com/video/BV1t44y1x7Hw/) · [李沐 · 模型验证](https://www.bilibili.com/video/BV1Dh411x7hZ/) |

在本地已有的 `Course Python 3.12 (CPU)` 内启用 pandas 和 scikit-learn。练习用固定切分比较中位数基线和 Ridge，MAE 以美元计。完成一次可复现的验证和误差复盘即可进入计算机视觉阶段。

## 华盛顿大学传统计算机视觉

- [课程主页与逐讲 Slides](https://pjreddie.com/courses/computer-vision/) · [选看 B 站前七讲，中文或英文 CC](https://www.bilibili.com/video/BV15J411A7R7/) · [完整英文录像](https://www.youtube.com/playlist?list=PLjMXczUzEYcHvw5YYSU92WrY8IwhTuq7p)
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
