# playground 动手实验

用 Jupyter notebook 做实验和论文复现，稳定下来的代码搬进 `src/`。

```text
playground/
├── notebooks/   实验 notebook
├── src/         从 notebook 里沉淀出来的可复用 .py 代码
└── data/        小数据集，不放大文件
```

## 环境（只需做一次）

```bash
cd code-learning/playground
python3 -m venv .venv        # 需要 Python 3.10 以上，本机用的是 3.12
source .venv/bin/activate
pip install jupyterlab numpy matplotlib torch torchvision
jupyter lab
```

## 五条规则

1. **命名**：`阶段-序号-主题.ipynb`，例如 `s1-02-mlp-mnist.ipynb`。
2. **开头三行**：每个 notebook 第一格写清目标、对应的理论笔记、对应的论文。复现类 notebook 再加一行复现档位（A 跑通、B 重写、C 对齐，定义见根目录 `ROADMAP.md`）。
3. **保存前重启并全部运行**（Restart Kernel and Run All）。能从头跑通才算完成，否则保存下来的结果可能依赖已经删掉的代码。
4. **写过两次的代码搬进 `src/`**。例如注意力层写稳定后放到 `src/attention.py`，之后在 notebook 里 `from src.attention import ...`。真实项目都是 .py 文件，这一步是在练习读懂它们的组织方式。
5. **每个 notebook 结尾写三句话**：学到了什么，哪里和预期不一样，下一步想试什么。
