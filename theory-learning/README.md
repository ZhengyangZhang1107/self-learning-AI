# theory-learning 理论知识

规则：一个概念一篇笔记，用 `_templates/concept-note.md`。复现时卡住才建笔记，建好后在下面打勾。
括号里是"哪篇论文会用到"，用来决定先学什么。
每类先学主资源，笔记只写卡住的地方、自己的数值例子、它在论文里的作用。资源只列名称，自己查找；英文原版优先，搭配中文翻译。

## 00-math 数学基础
主资源：3Blue1Brown《Essence of Linear Algebra》《Essence of Calculus》；MIT 18.06《Linear Algebra》
- [ ] 向量、矩阵乘法、转置与逆（所有论文）
- [ ] 特征值与奇异值分解（3DGS 的协方差）
- [ ] 导数、偏导数、链式法则、梯度（反向传播）
- [ ] 概率分布、期望、方差、高斯分布（VAE、扩散）
- [ ] KL 散度、最大似然（VAE）
- [ ] 梯度下降与优化的基本概念

## 01-nn-basics 神经网络基础
主资源：Karpathy《Neural Networks: Zero to Hero》；Stanford CS231n；《Dive into Deep Learning》（中文版《动手学深度学习》）
- [ ] 感知机与 MLP
- [ ] 激活函数
- [ ] 损失函数：均方误差、交叉熵
- [ ] 反向传播
- [ ] 优化器：SGD、Adam、学习率调度
- [ ] 过拟合、正则化、Dropout
- [ ] 归一化：BatchNorm、LayerNorm

## 02-architectures 网络结构
主资源：Stanford CS231n；《Zero to Hero》后半部分；《The Annotated Transformer》
- [ ] 卷积、池化、CNN
- [ ] 残差连接（ResNet）
- [ ] 注意力与自注意力（VGGT、TRELLIS）
- [ ] 位置编码（VGGT、TRELLIS）
- [ ] Transformer 块
- [ ] ViT 与 patch token（VGGT）
- [ ] 自监督预训练与 DINOv2（VGGT、TRELLIS 的图像特征）
- [ ] DETR 式 query 检测（Foundation4D）

## 03-generative-models 生成模型
主资源：MIT 6.S184《Generative AI with Stochastic Differential Equations》；Lilian Weng 博客《What are Diffusion Models?》；Hugging Face《Diffusion Models Course》
- [ ] 自编码器
- [ ] VAE：ELBO、重参数化、KL 项（TRELLIS、TRELLIS.2）
- [ ] 扩散模型 DDPM
- [ ] flow matching 与 rectified flow（TRELLIS、TRELLIS.2）
- [ ] 无分类器引导 CFG
- [ ] 潜空间扩散与 DiT（TRELLIS、TRELLIS.2）

## 04-3d-vision 3D 视觉
主资源：GAMES101《现代计算机图形学入门》；CMU 16-825《Learning for 3D Vision》；《Multiple View Geometry in Computer Vision》的相机模型章节
- [ ] 针孔相机模型、内参与外参（VGGT、Foundation4D）
- [ ] 坐标系与刚体变换 SE(3)（VGGT、Foundation4D）
- [ ] 深度图、点图、反投影（VGGT、Foundation4D）
- [ ] 3D 表示：点云、体素、网格、SDF（TRELLIS）
- [ ] NeRF 与体渲染
- [ ] 3D Gaussian Splatting（Scaffold-GS、TRELLIS、Foundation4D）
- [ ] 稀疏体素与稀疏卷积（TRELLIS、TRELLIS.2）
