# 用 GitHub 保存笔记和找回旧版

[返回排期](README.md)

## 网页上直接写

1. 打开 [Day 01 任务](days/day-01.md) 或当天任务，右上角点铅笔 **Edit this file**。
2. 把做完的项从 `- [ ]` 改成 `- [x]`，保存任务页。接着打开首页对应的[笔记](notes/day-01.md)，写下理解和实验结果。也可以更新首页的笔记链接，改为自己的文件或文档地址。网页的 **Preview** 可检查排版。
3. 点 **Commit changes**。提交信息可以写 `Day 01：记录线性回归和验算结果`。若回到首页更新状态，也可把当天的实际用时放在日记里。

GitHub 支持 Markdown、公式、代码块和相对链接。日记页可以在网站上直接编辑，点相对链接即可切换日期。 [GitHub Markdown 指南](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) · [编辑文件说明](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)

## 在 VS Code 或 MarkText 写

`days/` 放每日任务，`notes/` 放笔记，`practice/day-XX/` 可以放当天自己的代码和小输入。GitHub 网页的 **Code** 按钮可复制仓库地址，在 VS Code 用 **Git: Clone** 将远端克隆到一个新文件夹。课件、外部仓库、依赖环境和数据仍用已经配置的课程工作区。要把某个结果链接到日记，可以只复制自己撰写的练习文件，或写下它在本地课程目录的位置。若网页也有更新，本地编辑前先 Pull，提交后再 Push。

## 找旧版与回滚

- **只找回一句公式或一段总结。** 打开该日记，在文件工具栏点 **History**，打开对应的提交版本。复制需要的段落回当前文件，再做一次新提交。
- **撤销一次提交。** 如果本地已经克隆，先查看 `git log --oneline`，然后对要撤销的提交执行 `git revert <commit>`。处理可能的冲突后再 Push。这样日后仍能看到原修改和撤销记录。
- **每天一条版本线索。** 学完后可以用一次提交保存当天的笔记与代码。把提交说明写成实际做了什么，回头从提交标题就能找到实验。 [Git revert 文档](https://git-scm.com/docs/git-revert)

课程原始数据集、虚拟环境、模型权重和工作资料保留在已有课程目录。上传自己的笔记、复盘和小型练习代码即可。
