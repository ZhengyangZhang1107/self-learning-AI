# Knowledge · 按项目问题查基础

[返回总纲](../ROADMAP.md#foundations) · [代码与工具](programming/README.md) · [计算机系统](computer-systems/README.md) · [AI 工程](ai-infra/README.md) · [课程资料](../resources/README.md)

遇到问题时选一条，写下预测，做最小实验，回到原项目确认修正有效。下列清单供查询，不影响项目启动。能跨项目复用时再写[概念笔记](../_templates/concept-note.md)或[代码笔记](../_templates/code-note.md)。

| 触发问题 | 学习重点与保存位置 |
|---|---|
| 数据加载、索引、调试、编译或自定义算子 | [programming/](programming/) · Python、PyTorch、工具、C++ 与 CUDA |
| 特征检索慢、误匹配多、配准不稳 | [algorithms/](algorithms/) · 复杂度、近邻搜索、鲁棒估计、图算法 |
| 投影错位、焦距或畸变异常 | `computer-vision/` · 相机模型、标定和特征匹配 |
| 渲染与几何结果矛盾 | [3d-vision/](3d-vision/) 与 `graphics/` · 体渲染、光栅化、坐标系、曲面 |
| 运动时漂移、重影 | `sensors-and-robotics/` · IMU、时间同步、标定、状态估计 |
| 动作预测偏离、规划失败 | `world-models/`、`embodied-ai/` · 动力学、闭环评测、控制与导航 |

已有目录可直接进入，其他主题在首次记笔记时创建。

## [数学基础](mathematics/)

主资源：3Blue1Brown《Essence of Linear Algebra》《Essence of Calculus》；MIT 18.06《Linear Algebra》
- [ ] 向量、矩阵乘法、转置与逆（所有论文）
- [ ] 特征值与奇异值分解（3DGS 的协方差）
- [ ] 导数、偏导数、链式法则、梯度（反向传播）
- [ ] 概率分布、期望、方差、高斯分布（VAE、扩散）
- [ ] KL 散度、最大似然（VAE）
- [ ] 梯度下降与优化的基本概念

## [神经网络基础](deep-learning/nn-basics/)

主资源：Karpathy《Neural Networks: Zero to Hero》；Stanford CS231n；《Dive into Deep Learning》（中文版《动手学深度学习》）
- [ ] 感知机与 MLP
- [ ] 激活函数
- [ ] 损失函数：均方误差、交叉熵
- [ ] 反向传播
- [ ] 优化器：SGD、Adam、学习率调度
- [ ] 过拟合、正则化、Dropout
- [ ] 归一化：BatchNorm、LayerNorm

## [网络结构](deep-learning/architectures/)

主资源：Stanford CS231n；《Zero to Hero》后半部分；《The Annotated Transformer》
- [ ] 卷积、池化、CNN
- [ ] 残差连接（ResNet）
- [ ] 注意力与自注意力（VGGT、TRELLIS）
- [ ] 位置编码（VGGT、TRELLIS）
- [ ] Transformer 块
- [ ] ViT 与 patch token（VGGT）
- [ ] 自监督预训练与 DINOv2（VGGT、TRELLIS 的图像特征）
- [ ] DETR 式 query 检测（Foundation4D）

## [生成模型](generative-ai/)

主资源：MIT 6.S184《Generative AI with Stochastic Differential Equations》；Lilian Weng 博客《What are Diffusion Models?》；Hugging Face《Diffusion Models Course》
- [ ] 自编码器
- [ ] VAE：ELBO、重参数化、KL 项（TRELLIS、TRELLIS.2）
- [ ] 扩散模型 DDPM
- [ ] flow matching 与 rectified flow（TRELLIS、TRELLIS.2）
- [ ] 无分类器引导 CFG
- [ ] 潜空间扩散与 DiT（TRELLIS、TRELLIS.2）

## [3D 视觉](3d-vision/)

主资源：GAMES101《现代计算机图形学入门》；CMU 16-825《Learning for 3D Vision》；《Multiple View Geometry in Computer Vision》的相机模型章节
- [ ] 针孔相机模型、内参与外参（VGGT、Foundation4D）
- [ ] 坐标系与刚体变换 SE(3)（VGGT、Foundation4D）
- [ ] 深度图、点图、反投影（VGGT、Foundation4D）
- [ ] 3D 表示：点云、体素、网格、SDF（TRELLIS）
- [ ] NeRF 与体渲染
- [ ] 3D Gaussian Splatting（Scaffold-GS、TRELLIS、Foundation4D）
- [ ] 稀疏体素与稀疏卷积（TRELLIS、TRELLIS.2）
