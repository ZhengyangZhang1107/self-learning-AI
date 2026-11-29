# 给 Claude 的工作约定

这是一个个人学习仓库。使用者非科班出身，从零开始学习人工智能、深度学习、算法和计算机基础。学习方式是以复现经典论文和优秀项目为主线，基础知识在复现用到时才学。目标、复现阶梯和各阶段主资源见 `ROADMAP.md`。

## 开工前

1. 读 `README.md`（结构和规则）和 `ROADMAP.md` 的"当前进度与调整方式"一节，确认现在处于哪个阶段。
2. 运行 `git pull`。
3. 读 `EXECUTION.md` 里当前阶段的部分，确认做到哪个单元。进入新阶段前，先把该阶段的执行内容写进 `EXECUTION.md`。
4. 涉及某一大类时，读该大类的 `README.md`（待学清单和主资源）。
5. 开始一个新阶段时，查看 `project-learning/` 下当前实际有哪些 PDF（待读队列会不断更新），和使用者一起从中选定本阶段的目标工作，不照搬 `ROADMAP.md` 里的候选。

## 内容放哪

| 内容 | 位置 | 模板或规则 |
|---|---|---|
| 概念笔记（数学、网络结构、生成模型、3D 视觉） | `theory-learning/<分类>/` | `_templates/concept-note.md` |
| 语法、框架、算法、工具、C++、CUDA 笔记 | `code-learning/<分类>/` | `_templates/code-note.md` |
| 动手实验和复现的 notebook | `code-learning/playground/notebooks/` | 见 `code-learning/playground/README.md` |
| 自己实现的可复用代码 | `code-learning/playground/src/<项目名>/`，通用部分放 `src/common/` | 同上 |
| 图、训练曲线、结果数字、权重 | `code-learning/playground/outputs/<notebook 名>/` | 同上；权重不进 Git |
| 复现记录 | `project-learning/<论文名>/notes/` | `_templates/repro-record.md` |
| 每日日志 | `logs/YYYY-MM/YYYY-MM-DD.md` | `_templates/daily-log.md` |
| 单元文档 | `units/<阶段>/<单元号>-<主题>.md`，如 `units/s0/0.1-tools-and-env.md` | 见下面"单元文档" |
| 计算机基础笔记 | `basics-learning/<分类>/` | `_templates/concept-note.md` |
| AI 系统与工程笔记 | `infra-learning/<分类>/` | `_templates/concept-note.md` |
| 论文精读 | `project-learning/<论文名>/notes/` | 见下面"论文精读" |
| 自己的完整项目 | `my-projects/<项目名>/` | 启动时再建 |
| 归类拿不准的内容 | `inbox/` | 每周清理 |

规则：

- 一个概念只写一处。论文笔记只写"这篇论文怎么用它"，并链接到概念笔记。
- 笔记按需建立，不预先建空文件，不批量生成笔记。
- 概念笔记只写三样：卡住的地方、使用者自己的数值例子、它在所复现论文里的作用。完整讲解交给主资源，不重写教材。
- 每篇概念笔记配一个 notebook 里的最小实验，并在笔记里写上文件名。
- 学完一项，在对应大类 `README.md` 的清单里打勾；做完一个单元，在 `EXECUTION.md` 里打勾。
- 文件夹和文件名不带空格。

## 单元文档

- 每个单元开始时，把这个单元的完整内容写成一份单元文档放进 `units/<阶段>/`，不在对话里展开讲解。对话里只回答使用者学习中遇到的问题，以及讨论哪些文档和文件需要更新。
- 单元文档的固定结构：开头信息（阶段、用时、notebook、资源、状态）、这个单元结束时能做到什么、按步骤的讲解与实践（标出〔预测〕和〔你来写〕）、常见疑问、自检、记录区。写法参照 `units/s0/0.1-tools-and-env.md`。
- 使用者在对话里问到的、对这个单元有普遍意义的问题，回答后同步补进该单元文档的"常见疑问"。
- 记录区由使用者自己填，Claude 不代填。
- 写完单元文档后，在 `EXECUTION.md` 对应单元下加上链接，并在对话里只用几句话告知文档位置和需要使用者注意的事。
- 使用者正在做练习的文件（尤其是练习 Git 的单元），提交时不要用 `git add -A` 一并带走，只加 Claude 自己改的文件。

## 复现与公开资源

- 复现分 A（跑通）、B（重写）、C（对齐论文指标）三档，定义和规则见 `ROADMAP.md`。先完成 A 或 B 档并验收，再做 C 档；C 档限时一周，到期没对齐就记下差距继续走，结果填进 `ROADMAP.md` 的"C 档对齐记录"表。
- 复现的 notebook 放在 `code-learning/playground/notebooks/`；被复现的论文在 `project-learning/` 下建文件夹，规则同论文精读。
- 每篇复现在 `project-learning/<论文名>/notes/` 里写一份复现记录，链接到对应的 notebook、`src/` 代码和 `outputs/` 文件夹。结果数字只写实际跑出来的。
- 讲基础知识前，先指出对应的公开资源（英文原版优先，搭配中文翻译），只给名称或链接，由使用者自己查找下载。没有核实过的链接不要给，只给名称。
- 写进计划的论文指标要对照原文核实，并注明出自哪张表。
- 阶段 3 过半时提醒使用者准备云端 NVIDIA 显卡，给出需要的显存和预计用时。
- 阶段验收：使用者能不看代码讲清这次复现的每一步。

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
2. 写当天的日志 `logs/YYYY-MM/YYYY-MM-DD.md`（当天已有就追加）。Claude 根据实际改动起草"今天做了什么""产出的文件""明天从哪开始"；"卡在哪"和"学到什么"留给使用者自己写，不替他编。
3. `git add -A`，提交。提交信息沿用仓库现有风格：`add:`、`docs:`、`refactor:`、`chore:` 加一句中文说明。直接提交在 `main`。
4. `git push`。推送失败时说明原因，不要跳过。
5. 阶段有推进或计划有调整时，更新 `ROADMAP.md` 的当前进度和调整记录表。

## 不进 Git 的内容

论文 PDF、官方代码仓库、实验数据、模型权重、虚拟环境和缓存，规则在 `.gitignore`。不要用 `git add -f` 强行加入。

## 不要做的事

- 不移动、不删除已有的笔记和旧课程资料，除非使用者要求。
- 不改动目录结构，除非使用者要求；改动后同步更新 `README.md`。
- 不把"代码能运行"说成"复现了论文结果"。说复现结果时写明是 A、B、C 哪一档。
- 不把 `ROADMAP.md` 里的目标工作当成固定顺序。
