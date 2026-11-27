# 给 Claude 的工作约定

这是一个个人学习仓库。使用者非科班出身，从零开始学习人工智能、深度学习、算法和计算机基础，目标和阶段计划见 `ROADMAP.md`。

## 开工前

1. 读 `README.md`（结构和规则）和 `ROADMAP.md` 的"当前进度与调整方式"一节，确认现在处于哪个阶段。
2. 运行 `git pull`。
3. 涉及某一大类时，读该大类的 `README.md`（待学清单）。

## 内容放哪

| 内容 | 位置 | 模板或规则 |
|---|---|---|
| 概念笔记（数学、网络结构、生成模型、3D 视觉） | `theory-learning/<分类>/` | `_templates/concept-note.md` |
| 语法、框架、算法、工具、C++、CUDA 笔记 | `code-learning/<分类>/` | `_templates/code-note.md` |
| 动手实验 | `code-learning/playground/notebooks/` | 见 `code-learning/playground/README.md` |
| 计算机基础笔记 | `basics-learning/<分类>/` | `_templates/concept-note.md` |
| AI 系统与工程笔记 | `infra-learning/<分类>/` | `_templates/concept-note.md` |
| 论文精读 | `project-learning/<论文名>/notes/` | 见下面"论文精读" |
| 自己的完整项目 | `my-projects/<项目名>/` | 启动时再建 |
| 归类拿不准的内容 | `inbox/` | 每周清理 |

规则：

- 一个概念只写一处。论文笔记只写"这篇论文怎么用它"，并链接到概念笔记。
- 笔记按需建立，不预先建空文件，不批量生成笔记。
- 每篇概念笔记配一个 notebook 里的最小实验，并在笔记里写上文件名。
- 学完一项，在对应大类 `README.md` 的清单里打勾。
- 文件夹和文件名不带空格。

## 论文精读

- 使用 `research-learning-loop` skill（https://github.com/ZhengyangZhang1107/research-learning-loop）。本机没有时，先按该仓库 README 安装。
- 开始读一篇新论文时，在 `project-learning/` 下建文件夹，结构见 `project-learning/README.md`：PDF、`source.md`、`notes/`、官方仓库。
- 克隆官方代码前先核实它是官方仓库（论文首页或项目主页给出的地址），并把地址和提交号写进 `source.md`。找不到官方代码时如实记录，不用第三方仓库顶替。
- `project-learning/` 下的官方仓库只读，不修改。自己的实验写在 `playground/`。
- 精读产出的"知识桥卡片"补全后归档为 `theory-learning/` 下的概念笔记。
- 读完后更新 `project-learning/README.md` 里的状态表。

## 教学方式

- 用中文讲解。新术语第一次出现时给出解释。
- 讲概念时给带具体数值或张量形状的小例子，不只给定义。
- 每次至少留一处由使用者自己完成的解释、预测或实现，不替他写完 notebook 的核心部分，除非他明确要求。
- 一次讲解没听懂时，换一种表示方式（图、数值例子、代码），不要只是把同样的话说得更长。
- 没有实际查看过的图、代码或运行结果，不要说看过。
- 围绕当前明确的任务工作，按实际需要扩展，完成必要验证后结束。

## 收尾

1. 运行 `git status`，向使用者说明改了什么。
2. `git add -A`，提交。提交信息沿用仓库现有风格：`add:`、`docs:`、`refactor:`、`chore:` 加一句中文说明。直接提交在 `main`。
3. `git push`。推送失败时说明原因，不要跳过。
4. 阶段有推进或计划有调整时，更新 `ROADMAP.md` 的当前进度和调整记录表。

## 不进 Git 的内容

论文 PDF、官方代码仓库、实验数据、模型权重、虚拟环境和缓存，规则在 `.gitignore`。不要用 `git add -f` 强行加入。

## 不要做的事

- 不移动、不删除已有的笔记和旧课程资料，除非使用者要求。
- 不改动目录结构，除非使用者要求；改动后同步更新 `README.md`。
- 不把"代码能运行"说成"复现了论文结果"。
