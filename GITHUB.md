# 用 GitHub 保存笔记和找回旧版

[返回主题与笔记总表](README.md)

## 网页上直接写

1. 在首页选一个主题，打开实验。可以用文件右上角的铅笔按钮 **Edit this file** 编辑 Markdown。
2. 把做完的项从 `- [ ]` 改成 `- [x]`。在主题对应的笔记里留下理解、实验结果与待查问题。自己的文档也可以直接链接到首页。网页的 **Preview** 可检查排版。
3. 点 **Commit changes**，用实验主题或结果写提交说明，比如 `记录线性回归的梯度验算`。也可以回到首页更新主题状态。

GitHub 支持 Markdown、公式、代码块和相对链接。 [GitHub Markdown 指南](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) · [编辑文件说明](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)

## 在 VS Code 或 MarkText 写

`days/` 是旧任务链接使用的目录，当前文档按实验主题打开。`notes/` 放笔记，`practice/` 放练习 Notebook 和自己的实现。GitHub 网页的 **Code** 按钮可复制仓库地址，在 VS Code 用 **Git: Clone** 把远端克隆到一个新文件夹。课件、外部仓库、依赖和数据使用本地课程工作区。若网页也有更新，本地编辑前先 Pull，提交后再 Push。

## 找旧版与回滚

- **找回一句公式或一段总结。** 打开该笔记，在文件工具栏点 **History**，打开对应的提交版本。把需要的段落复制回当前文件，再做一次新提交。
- **撤销一次提交。** 如果本地已经克隆，先查看 `git log --oneline`，然后对要撤销的提交执行 `git revert <commit>`。处理可能的冲突后再 Push。这样日后仍能看到原修改和撤销记录。
- **每个实验一条版本线索。** 用一次提交保存同一主题的笔记与代码。 [Git revert 文档](https://git-scm.com/docs/git-revert)

课程原始数据集、虚拟环境、模型权重和工作资料保留在已有课程目录。上传自己的笔记、复盘和小型练习代码即可。
