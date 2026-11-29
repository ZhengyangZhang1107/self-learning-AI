# playground 动手实验

用 Jupyter notebook 做实验和论文复现，稳定下来的代码搬进 `src/`。

```text
playground/
├── notebooks/   实验和复现的 notebook，平铺不分文件夹，靠文件名的阶段前缀排序
├── src/         从 notebook 里沉淀出来的可复用 .py 代码，按项目分子目录
│   ├── common/  训练循环、评估、画图这类通用代码
│   └── resnet/  某一个复现项目自己的代码（用到时再建）
├── outputs/     每个 notebook 的产出，子目录和 notebook 同名
└── data/        数据集，不进 Git
```

## 环境（只需做一次）

```bash
cd code-learning/playground
python3 -m venv .venv        # 需要 Python 3.10 以上，本机用的是 3.12
source .venv/bin/activate
pip install jupyterlab numpy matplotlib torch torchvision
```

## 怎么写 notebook

直接在编辑器（Cursor）里写，不用启动 JupyterLab：

1. 编辑器里装好 Python 和 Jupyter 两个扩展（只需一次）。
2. 在 `notebooks/` 下新建 `.ipynb` 文件并打开。
3. 点右上角的 Select Kernel（选择内核）→ Jupyter Kernel → `self-learning (.venv)`。这个名字是用下面的命令登记的，换电脑或重建环境后要重新运行一次：

   ```bash
   .venv/bin/python -m ipykernel install --user --name self-learning --display-name "self-learning (.venv)"
   ```
4. 保存前点工具栏的 Restart（重启内核），再点 Run All（全部运行）。

想用浏览器界面时，也可以在激活环境后运行 `jupyter lab`，两种方式写出的文件相同。

## 六条规则

1. **命名**：`阶段-序号-主题.ipynb`，例如 `s1-02-mlp-mnist.ipynb`。
2. **开头三行**：每个 notebook 第一格写清目标、对应的理论笔记、对应的论文。复现类 notebook 再加一行复现档位（A 跑通、B 重写、C 对齐，定义见根目录 `ROADMAP.md`）。
3. **保存前重启并全部运行**（Restart Kernel and Run All）。能从头跑通才算完成，否则保存下来的结果可能依赖已经删掉的代码。
4. **写过两次的代码搬进 `src/`**。例如训练循环写稳定后放到 `src/common/train.py`，之后在 notebook 里 `from src.common.train import ...`。真实项目都是 .py 文件，这一步是在练习读懂它们的组织方式。
5. **每个 notebook 结尾写三句话**：学到了什么，哪里和预期不一样，下一步想试什么。
6. **产出存进 `outputs/<notebook 名>/`**：图存成 png，最终指标、超参数和训练时长存成 `results.json`，这两类进 Git。模型权重也放这里，但不进 Git（`.pt`、`.pth`、`.ckpt`、`.safetensors` 已忽略）。例如 `outputs/s1-07-resnet-cifar10/loss-curve.png`。
