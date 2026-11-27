# AI 自学
**日拱一卒，功不唐捐**

通过精读论文和项目，系统学习人工智能、深度学习、算法和计算机基础。
学习目标、阶段计划和进度见 [ROADMAP.md](ROADMAP.md)。

## 一、结构

```text
self-learning/
├── README.md              本文件：结构、规则、提交流程
├── ROADMAP.md             学习总纲：目标、阶段计划、每周节奏、进度与调整记录
├── CLAUDE.md              给 Claude 的工作约定（Claude Code 启动时自动读取）
├── inbox/                 零散问题、链接、截图，每周清理一次
├── _templates/            笔记模板
├── project-learning/      论文 + 官方代码（自上而下）
├── theory-learning/       理论知识（数学、网络结构、生成模型、3D 视觉）
├── code-learning/         代码知识（Python、PyTorch、算法、工具、C++、CUDA）+ playground 动手实验
├── basics-learning/       计算机基础（组成原理、操作系统、并行与 GPU、编译链接、网络）
├── infra-learning/        AI 系统与工程（环境、训练工程、性能、部署、集群）
└── my-projects/           自己的完整项目（启动时再建子目录）
```

各大类下的待学清单见各自的 README.md。

## 二、四条规则

1. **一个概念只写一处。** 概念在 theory-learning 里讲清一次；论文笔记只写"这篇论文怎么用它"，并指向那篇概念笔记。
2. **笔记按需生长。** 不预先建空笔记。读论文卡住时，才为那个概念建笔记（模板见 `_templates/concept-note.md`）。精读产出的"知识桥卡片"就是笔记的初稿。
3. **每个概念配一次动手。** 理论笔记写完后，在 `code-learning/playground/notebooks/` 里做一个最小实验，并在笔记里写上 notebook 的文件名。
4. **每次学习结束都提交并推送。** 流程见第四节。

## 三、单次学习闭环

```text
读论文 → 卡在某个概念 → 写概念笔记（theory-learning）
      → 在 notebook 里做最小实现（playground）
      → 回到论文原处，用自己的话重新解释
      → 勾掉待学清单里的对应项 → 提交并推送
```

## 四、日常提交流程

```
cd ~/self-learning
git pull                                  # 开工前先拉
# ... 写笔记 / 改代码 ...
git status                                # 看看改了啥
git add -A
git commit -m "add: 手撕 multi-head attention"
git push
```

## 五、哪些内容不进 Git

- **论文 PDF 和官方代码仓库**：体积大，也不是自己的内容。每个论文文件夹里的 `source.md` 记录了论文链接、官方仓库地址和提交号，换设备后按它重新下载。
- **实验数据和模型权重**：`code-learning/playground/data/` 和 `.pt`、`.ckpt`、`.safetensors` 文件。
- **环境和缓存**：`.venv`、`__pycache__`、`.DS_Store`。

规则写在 `.gitignore` 里。

## 六、旧资料的位置

2026-11-27 重组前的课程资料作为参考保留，不算已完成的进度：

| 资料 | 位置 |
|---|---|
| Python 深度学习系列课程第 1–4 章（Python、NumPy、Pandas、Matplotlib） | `code-learning/00-python/python-dl-course/` |
| 同一课程第 5–6 章（DNN、CNN） | `code-learning/01-pytorch/python-dl-course/` |
| PyTorch 练习 notebook | `code-learning/01-pytorch/pytorch-practice/` |
| 鱼书代码 | `code-learning/playground/fish-book/` |
| 算法课笔记 | `code-learning/02-algorithms/zuo-algorithm/` |
