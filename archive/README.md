# 历史资料

现行入口为[仓库首页](../README.md)和[学习总纲](../ROADMAP.md)。以下为合并前的记录，旧目录、时间安排和自动提交流程已经停用。

| 想查的内容 | 入口 |
|---|---|
| 原 Self Learning 计划、GenRecon 的预研设想 | [旧总纲](ROADMAP.md) · [旧执行计划](EXECUTION.md) |
| 原 World Model Learning 六阶段清单 | [原始清单](world-model-learning.md) |
| 练习与记录 | [四份讲义](units/s0/) · [Notebook](../playground/notebooks/) · [日志](../logs/) |
| 论文、笔记与课程的当前位置 | [研究索引](../research/README.md) · [知识索引](../knowledge/README.md) · [课程索引](../resources/README.md) |

<details>
<summary>原 Self Learning 首页与当时的目录约定</summary>

# AI 自学
**日拱一卒，功不唐捐**

以复现经典论文和优秀项目为主线，在复现中学习人工智能、深度学习、算法和计算机基础。
学习目标、复现阶梯和进度见 [ROADMAP.md](ROADMAP.md)，每个阶段具体怎么做见 [EXECUTION.md](EXECUTION.md)。

## 一、结构

```text
self-learning/
├── README.md              本文件：结构、规则、提交流程
├── ROADMAP.md             学习总纲：目标、复现阶梯、各阶段主资源、进度与调整记录
├── EXECUTION.md           计划执行文档：每个阶段按单元写明学什么、看什么资源、做什么实践
├── units/                 单元文档：每个单元的完整讲解、步骤和记录区，按阶段分文件夹
├── CLAUDE.md              给 Claude 的工作约定（Claude Code 启动时自动读取）
├── logs/                  每日学习日志，按月分文件夹，一天一个文件
├── inbox/                 零散问题、链接、截图，每周清理一次
├── _templates/            模板：概念笔记、代码笔记、每日日志、复现记录
├── project-learning/      论文 + 官方代码（自上而下）
├── theory-learning/       理论知识（数学、网络结构、生成模型、3D 视觉）
├── code-learning/         代码知识（Python、PyTorch、算法、工具、C++、CUDA）+ playground 动手实验
├── basics-learning/       计算机基础（组成原理、操作系统、并行与 GPU、编译链接、网络）
├── infra-learning/        AI 系统与工程（环境、训练工程、性能、部署、集群）
└── my-projects/           自己的完整项目（启动时再建子目录）
```

各大类下的待学清单见各自的 README.md。

## 二、五条规则

1. **复现是主线。** 每个阶段先自己重写经典论文，再跑通并追踪一篇目标工作。复现分 A（跑通）、B（重写）、C（对齐论文指标）三档，定义见 ROADMAP.md。
2. **基础知识先用公开资源。** 每个阶段和每个大类都指定了主资源（见 ROADMAP.md 和各大类 README.md），先学它，不自己从头写教材式笔记。
3. **一个概念只写一处，笔记只写三样。** 复现时卡住才建笔记（模板见 `_templates/concept-note.md`），只写：卡住的地方、自己的数值例子、它在所复现论文里的作用。论文笔记只写"这篇论文怎么用它"，并指向那篇概念笔记。
4. **每个概念配一次动手。** 在 `code-learning/playground/notebooks/` 里做一个最小实验，并在笔记里写上 notebook 的文件名。
5. **每次学习结束都写日志、提交并推送。** 日志模板见 `_templates/daily-log.md`，提交流程见第五节。

## 三、产出放哪，以后怎么查

| 产出 | 位置 | 进 Git |
|---|---|---|
| 概念笔记 | `theory-learning/<分类>/`、`basics-learning/<分类>/`、`infra-learning/<分类>/` | 是 |
| 代码类笔记 | `code-learning/<分类>/` | 是 |
| 论文精读笔记、复现记录 | `project-learning/<论文名>/notes/` | 是 |
| 实验和复现的 notebook | `code-learning/playground/notebooks/` | 是 |
| 自己实现的可复用代码 | `code-learning/playground/src/<项目名>/`，通用部分放 `src/common/` | 是 |
| 图、训练曲线、结果数字 | `code-learning/playground/outputs/<notebook 名>/` | 是 |
| 模型权重、数据集 | 同上的 `outputs/` 和 `playground/data/` | 否 |
| 每日日志 | `logs/YYYY-MM/YYYY-MM-DD.md` | 是 |
| 单元文档（讲解、步骤、自己的预测和结果记录） | `units/<阶段>/<单元号>-<主题>.md` | 是 |

查阅入口：

- 某一天做了什么：`logs/`。
- 某个单元当时怎么学的、自己预测了什么：`units/`。
- 某篇论文读得怎样、复现得怎样：`project-learning/<论文名>/`，其中的复现记录链接到对应的 notebook、代码和产出。
- 某个概念：四个学习大类，各自的 `README.md` 是清单。
- 整体进度：`EXECUTION.md` 的勾选框，`ROADMAP.md` 的当前进度和 C 档对齐记录。

## 四、单次学习闭环

```text
读要复现的论文 → 在 notebook 里动手重写（playground）
      → 卡在某个概念 → 学对应的主资源 → 写下卡点和数值例子（theory-learning 等）
      → 回到 notebook 继续，直到跑出结果
      → 不看代码讲一遍每一步（验收）
      → 勾掉待学清单里的对应项 → 写当天的日志 → 提交并推送
```

## 五、日常提交流程

```
cd ~/self-learning
git pull                                  # 开工前先拉
# ... 写笔记 / 改代码 ...
git status                                # 看看改了啥
git add -A
git commit -m "add: 手撕 multi-head attention"
git push
```

## 六、哪些内容不进 Git

- **论文 PDF 和官方代码仓库**：体积大，也不是自己的内容。每个论文文件夹里的 `source.md` 记录了论文链接、官方仓库地址和提交号，换设备后按它重新下载。
- **实验数据和模型权重**：`code-learning/playground/data/` 和 `.pt`、`.pth`、`.ckpt`、`.safetensors` 文件。
- **环境和缓存**：`.venv`、`__pycache__`、`.DS_Store`。

规则写在 `.gitignore` 里。

## 七、旧资料的位置

2026-11-27 重组前的课程资料作为参考保留，不算已完成的进度：

| 资料 | 位置 |
|---|---|
| Python 深度学习系列课程第 1–4 章（Python、NumPy、Pandas、Matplotlib） | `code-learning/00-python/python-dl-course/` |
| 同一课程第 5–6 章（DNN、CNN） | `code-learning/01-pytorch/python-dl-course/` |
| PyTorch 练习 notebook | `code-learning/01-pytorch/pytorch-practice/` |
| 鱼书代码 | `code-learning/playground/fish-book/` |
| 算法课笔记 | `code-learning/02-algorithms/zuo-algorithm/` |

</details>
