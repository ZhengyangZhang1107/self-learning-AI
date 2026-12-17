# P01 · 多视图三维重建

[总纲](../../ROADMAP.md#p01) · [研发任务与进度](TASKS.md) · [科研索引](../../research/README.md)

**第一项交付**　选一个公开场景，在同一视图中对照 RGB、预测深度和有效区域。保留原始深度值，解释一个像素的深度从哪里来。先接手已有实现，再逐步替换成自己的模块。

## 从哪里读代码

- [MVSNet 论文](https://arxiv.org/abs/1804.02505) 与 [作者实现](https://github.com/YoYo000/MVSNet) 用于确认方法和实验条件。[第三方 PyTorch 实现](https://github.com/xy-guo/MVSNet_pytorch) 用于练习源码追踪，记录实际使用的仓库、版本和权重。
- 先看测试入口和一组样本如何组成批次。进入 [网络前向](https://github.com/xy-guo/MVSNet_pytorch/blob/master/models/mvsnet.py)，追踪参考特征和源特征经过 [投影与深度回归](https://github.com/xy-guo/MVSNet_pytorch/blob/master/models/module.py) 的过程。区分网络预测、深度融合与点云评测。
- 第三方实现的深度采样数和融合实现与原论文有差异。参照结果时分开写明代码版本、视图数、分辨率、深度范围和评测方式。

## 独立实现时再拆模块

使用 [DTU](https://roboimagedata.compute.dtu.dk/?page_id=36) 的一组已标定图像，一张参考图配两张源图。从小分辨率做前向、反向与模块检查，改变尺寸或裁剪时同步修正内参。

| 模块 | 观察和验证 | 卡住时再查 |
|---|---|---|
| 数据读取与相机参数 | 将已知三维点投回图像，检查像素、坐标约定和深度单位 | [Dataset 与 DataLoader](../../resources/pytorch/pytorch-practice/Dataset_and_DataLoader.ipynb) |
| 共享 2D CNN | 比对每层张量形状与特征图分辨率 | [CNN 练习](../../resources/pytorch/pytorch-practice/basic_CNN.ipynb) |
| 可微特征投影 | 同图同位姿时，有效区域的特征应近似保持不变 | [相机模型](https://visionbook.mit.edu/imaging_geometry.html) |
| 方差代价体、3D CNN 与深度回归 | 相同特征的方差接近零。沿深度维检查概率之和，画一个像素的概率曲线 | [数组与广播练习](../../playground/notebooks/s0-03-numpy-shapes.ipynb) |
| 训练与反投影 | 先过拟合一个样本，再评估留出数据的有效像素误差，并导出点云 | [反向传播](../../resources/pytorch/pytorch-practice/Backpropagation.ipynb) |

## 工作区约定

在 Cursor 中用项目的 `notebooks/` 做模块实验，稳定的代码移入 `src/`。有具体需求再建 `configs/`、`scripts/`、`tests/`、`docs/` 和 `results/`。原始数据和权重分别放 `data/`、`checkpoints/`，论文和第三方代码统一归入 [research/papers/](../../research/papers/)。
