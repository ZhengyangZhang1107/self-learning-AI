# Playground · 小型验证实验

用一个小型 Notebook 验证独立问题，例如广播、梯度或坐标变换。项目专用的实现、训练与评测直接放在 [projects/](../projects/) 对应项目中。

- [notebooks/](notebooks/) 保留历史 s0 练习。运行时从 Notebook 所在目录解析相对路径。
- [outputs/](outputs/) 保留图表和实验数据，例如 [NumPy 图与数据](outputs/s0-03-numpy-shapes/)。
- [src/](src/) 收纳复用代码。`data/` 留作本地数据目录。
- [基础讲义](../archive/units/s0/) 和 [鱼书代码](../resources/books/fish-book/) 供按需复查。

## Cursor 与 Jupyter

现有 Mac 在 Cursor 的 Select Kernel 中选 `self-learning (.venv)`。当前解释器为 `playground/.venv/bin/python`。本机保留旧路径 `code-learning/playground` 的兼容链接，供已登记内核与环境脚本使用。新项目按它自己的依赖选环境。

在新设备从仓库根目录重建独立练习环境时可参考以下命令。

```bash
cd playground
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab ipykernel numpy matplotlib torch torchvision
python -m ipykernel install --user --name self-learning --display-name "self-learning (.venv)"
```

实验结束时重启内核并完整运行，记录预期、实际结果与原因。原始数据、权重和缓存留在本机。
