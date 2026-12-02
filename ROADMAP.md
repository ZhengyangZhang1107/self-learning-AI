# 学习总纲

以大疆两份岗位 JD 强调的 3D/4D 场景重建、生成与仿真为主线，拓展具身智能、WAM、VLA、VLN 与 MLLM，逐步建立独立研究、算法实现和工程交付能力。

最后更新：2026-12-02

## 目标与能力主线

- **数学与算法基础**：线性代数、微积分、概率统计、优化、数据结构与算法。
- **编程与计算机基础**：Python、C++、深度学习框架、计算机系统与开发工具。
- **硬件与传感器基础**：CPU/GPU、内存与性能，相机/IMU、标定与时空对齐。
- **JD 核心能力**：多视图几何、3D/4D 重建、场景表示与渲染、生成模型、可控场景生成与仿真评测。
- **具身与多模态能力**：环境理解、动作条件预测、决策规划、策略学习、导航与反馈控制。
- **研究与工程能力**：论文精读、源码追踪、复现验证、改进实验、评测、优化与部署。

以长期覆盖领域知识体系为目标。按三种深度推进：核心方向深入实现，关联方向完成代表性实验，拓展方向建立概念与论文地图；随基础、项目需求与算力条件调整深度。

## 学习方式：以复现为主线

以工程和项目为导向。每个阶段围绕"复现经典论文和优秀项目"展开，数学、理论、算法、计算机基础和工程能力都在复现用到时才学。

- **每个阶段两部分**：先自己从空文件重写经典论文（小规模），再把学到的东西用到一篇目标方向的大工作上（跑通并追踪代码）。
- **基础知识先找公开资源**：每个阶段指定主资源，不自己从头写教材式笔记。英文原版优先，搭配中文翻译。资源名称见各阶段和各大类 `README.md`，由使用者自己查找下载。
- **笔记只写三样**：卡住的地方、自己的数值例子、这个概念在所复现论文里的作用。
- **从阶段 1 起每个阶段都读论文**，读的就是当前要复现的那篇。

### 复现分三档

| 档 | 名称 | 含义 |
|---|---|---|
| A | 跑通 | 用官方代码和权重得到结果，并追踪代码路径 |
| B | 重写 | 不照抄官方代码，自己从空文件实现，在小数据上训练出合理结果 |
| C | 对齐 | 自己的实现达到论文报告的指标 |

规则：

- 先完成 A 档或 B 档并通过验收，再做 C 档。
- 每个 C 档限时一周。到期没对齐，把差距和猜测的原因记下来，继续往下走。
- C 档没对齐不影响进入下一阶段。结果记在本文件的"C 档对齐记录"表里，以后有算力再补。

### 验收

每个阶段的验收标准：**能不看代码，讲清这次复现的每一步**（输入输出的张量形状、每个模块在做什么、损失怎么来的）。各阶段另有具体的验收项。验收不过，不进入下一阶段。

## 阶段框架

每个阶段具体按什么顺序做、每个单元学什么和交出什么，见 [EXECUTION.md](EXECUTION.md)。本节只给大纲。

起点：从零开始，从阶段 0 学起。仓库里的旧课程资料只作参考，不算已完成的进度。

不规定每周小时数，按计划持续推进。下表的周数是粗略估计，只用来判断进度是否明显偏离。

| 阶段 | 参考周数 | 自己重写（B 档） | C 档候选 | 目标工作（A 档，当前候选） | 算力 |
| --- | --- | --- | --- | --- | --- |
| 0 | 2 | NumPy 线性回归；micrograd | 无 | 无 | 本机 |
| 1 | 3–4 | LeNet-5；ResNet | ResNet-20，CIFAR-10 | 无 | 本机 |
| 2 | 4–5 | Transformer 小型版；ViT | 无 | 综述 Feed-Forward 3D Scene Modeling；VGGT | 本机 |
| 3 | 5–6 | VAE；DDPM；Flow Matching；无分类器引导；小型 DiT | DDPM，CIFAR-10 | TRELLIS；TRELLIS.2（只读论文和追踪代码） | 本机，C 档需云端 |
| 4 | 5 | NeRF；2D 高斯拟合图片与简化的可微光栅化 | NeRF，lego 场景 | 3DGS 官方代码；云端跑通 TRELLIS 推理 | 云端 |
| 5 | 5 | CUDA 核函数；带反向传播的自定义 PyTorch 算子 | 算子通过梯度检查 | 3DGS 光栅化器源码；TRELLIS.2 的 o-voxel | 云端 |
| 6 | 长期 | 自己的主项目 | 按项目定 | Scaffold-GS、Foundation4D 等 | 云端 |

**"自己重写"一栏是固定的经典论文。"目标工作"一栏只是当前候选**：`project-learning/` 下的待读队列会不断更新，每个阶段开始时从当时的队列里重新选，不受上表限制。选的标准是经典、有影响力、和本阶段重写的内容直接相关。

### 目标项目：GenRecon

2026-12-02 定下的主线终点：复现 GenRecon（Schmid 等，2026，《GenRecon: Bridging Generative Priors for Multi-View 3D Scene Reconstruction》，arXiv:2605.23888）。它把 TRELLIS.2 的物体级生成模型推广到场景级，从多张带位姿的图片重建室内场景的 PBR 网格。来源记录见 `project-learning/GenRecon/source.md`。

它在 TRELLIS.2 之上新增四个模块，各阶段末尾各重写一个小规模版本：

| 模块 | 做什么 | 论文位置 | 小规模重写放在 |
| --- | --- | --- | --- |
| 多视图特征聚合 | 用均值、方差和两个小 MLP 合并多张图的特征，不依赖图的顺序 | 公式 1、2 | 阶段 2 末尾 |
| LoRA 与零初始化注入 | 冻结原模型，只训练低秩适配器；新条件经零初始化层加入 | 3.1 节、附录 A | 阶段 2 末尾 |
| 分块联合生成 | 每一步去噪后在块的重叠区取平均（MultiDiffusion 式） | 公式 3 | 阶段 3 末尾，先做二维图像版 |
| 投影式特征提升 | 把体素投影到各张图上取回图像特征 | 3.1 节 | 阶段 4 |

档位安排：

- **通读**：现在做一次，用 `research-learning-loop` 出报告，目的是得到"不懂的概念对应哪个单元"的地图，不要求读懂。
- **A 档**（阶段 4）：先精读并跑通 TRELLIS.2，再用官方权重跑通 GenRecon 推理，对象是一个 ScanNet++ 场景或自己拍的房间。需要云端 NVIDIA 显卡；论文和仓库 README 都没写显存要求，到时实测。自己拍的数据要先用 COLMAP 算相机位姿。
- **B 档**（阶段 4）：四个模块对照官方代码各重写一遍，并追踪 `reconstruct_scene.py` 的完整路径。
- **C 档**（待定）：用官方权重复算评测指标，例如论文表 2 的 ScanNet++ Chamfer 0.0688、F-score@10cm 0.7771。仓库里没有看到评测脚本和 25 个场景的名单，A、B 档完成后再决定做不做。从头训练不做：论文用 5000 个房间、全局批大小 32，配置里三个模型的步数是 10 万到 100 万。

### 阶段 0 起步
- 重写：用 NumPy 实现线性回归和梯度下降，画出 loss 曲线；micrograd（约 100 行的自动求导引擎）
- 用到的基础：Python 语法、NumPy、Matplotlib、Jupyter、Git；向量与矩阵运算、导数与链式法则；浮点数表示
- 主资源：Karpathy《Neural Networks: Zero to Hero》第 1 讲；3Blue1Brown《Essence of Linear Algebra》《Essence of Calculus》
- 补充：MIT《The Missing Semester of Your CS Education》
- 验收：能手推线性回归的梯度；能讲清 micrograd 里一次反向传播经过了哪些节点；notebook 能从头到尾一次跑通

### 阶段 1 卷积网络
- 重写：LeNet-5（LeCun 等，1998，《Gradient-Based Learning Applied to Document Recognition》）；ResNet（He 等，2015，《Deep Residual Learning for Image Recognition》）
- C 档：ResNet-20 在 CIFAR-10 上的测试错误率，论文表 6 为 8.75%（即准确率 91.25%）
- 用到的基础：MLP、反向传播、损失函数、SGD 与 Adam、过拟合与正则化、BatchNorm、卷积与残差连接；PyTorch 张量、自动求导、nn.Module、训练循环、DataLoader
- 主资源：Stanford CS231n；《Dive into Deep Learning》（中文版即李沐《动手学深度学习》）
- 补充：3Blue1Brown《Neural Networks》系列；PyTorch 官方 Tutorials
- 验收：能说出反向传播每一步的张量形状；LeNet-5 在 MNIST 上测试准确率 98% 以上；能解释残差连接为什么让深层网络更容易训练

### 阶段 2 Transformer 与前馈式 3D 重建
- 重写：Transformer（Vaswani 等，2017，《Attention Is All You Need》），做成字符级小语言模型；ViT（Dosovitskiy 等，2020，《An Image is Worth 16x16 Words》），在 CIFAR-10 上训练
- 小实验：用 DINOv2 的预训练权重提取图像特征并可视化（VGGT 和 TRELLIS 都用它做图像编码器）；用内参把一张深度图反投影成点云
- 目标工作（当前候选）：综述 Feed-Forward 3D Scene Modeling（建领域地图）；VGGT（论文、代码追踪，本机尝试推理）
- 用到的基础：注意力、多头注意力、位置编码、LayerNorm、自监督预训练；针孔相机、内外参、坐标系变换、深度图与点图
- 主资源：《Zero to Hero》后半部分（makemore 到 GPT）；《The Annotated Transformer》
- 补充：CMU 16-825《Learning for 3D Vision》前几讲；《Multiple View Geometry in Computer Vision》的相机模型章节
- GenRecon 模块：多视图特征聚合（论文公式 1、2）；在自己写的小 Transformer 上实现 LoRA 和零初始化的条件注入
- 验收：能不看代码写出缩放点积注意力；能画出 VGGT 的信息流；能说清图内注意力和全局注意力的区别

### 阶段 3 生成模型
- 重写：VAE（Kingma 与 Welling，2013，《Auto-Encoding Variational Bayes》），MNIST；DDPM（Ho 等，2020，《Denoising Diffusion Probabilistic Models》），MNIST；Flow Matching（Lipman 等，2022），先二维点集再 MNIST；无分类器引导（Ho 与 Salimans，2022）；小型 DiT（Peebles 与 Xie，2023，《Scalable Diffusion Models with Transformers》）
- C 档：DDPM 在 CIFAR-10 上的 FID，论文表 1 为 3.17；论文附录 B 写明训练 80 万步，需要云端显卡，可选
- 目标工作（当前候选）：TRELLIS，再到 TRELLIS.2。这一阶段只读论文和追踪代码，推理放到阶段 4
- GenRecon 模块：在自己训练的二维流匹配模型上实现分块联合生成（论文公式 3，重叠区取平均）
- 用到的基础：概率分布、期望、KL 散度、最大似然、ELBO、重参数化、潜空间扩散
- 主资源：MIT 6.S184《Generative AI with Stochastic Differential Equations》；Lilian Weng 博客《What are Diffusion Models?》
- 补充：Hugging Face《Diffusion Models Course》
- 验收：能推导 ELBO；能讲清 DDPM 训练时一个样本从取数据到算出损失的每一步；能说清 TRELLIS 两个生成阶段分别生成什么
- **云端 GPU 提醒点**：本阶段过半时，Claude 给出阶段 4 需要的显存和预计用时，使用者开始准备

### 阶段 4 3D 表示与渲染
- 重写：NeRF（Mildenhall 等，2020）小型版；用一组 2D 高斯拟合一张图片，再写简化的可微光栅化
- C 档：NeRF 在 lego 场景上的 PSNR，论文表 4 为 32.54（合成数据集八个场景平均 31.01）
- 目标工作（当前候选）：3DGS（Kerbl 等，2023，《3D Gaussian Splatting for Real-Time Radiance Field Rendering》）官方代码；在云端跑通 TRELLIS 推理并做机制小实验
- GenRecon：投影式特征提升模块；跑通 TRELLIS.2 后做 GenRecon 的 A 档和 B 档；学 COLMAP 的基本用法
- 用到的基础：体渲染、网格、体素与 SDF、稀疏体素；GPU 并行计算和 CUDA 的基本概念；SSH 与远程服务器
- 主资源：GAMES101《现代计算机图形学入门》（闫令琪，中文授课）；CMU 16-825《Learning for 3D Vision》
- 补充：nerfstudio 与 gsplat 的文档
- 验收：能解释一张图片是怎样由一组高斯渲染出来的；能追踪 TRELLIS 从输入图片到输出资产的代码路径

### 阶段 5 C++ 与 CUDA 算子（需要 NVIDIA 显卡）
- 重写：向量加法核函数；一个带反向传播的自定义 PyTorch CUDA 算子
- C 档：自己写的算子通过梯度检查
- 目标工作（当前候选）：3DGS 的可微光栅化器源码；TRELLIS.2 的 o-voxel
- 用到的基础：C++ 语法与内存模型、CMake、编译与链接、GPU 并行的基本思想
- 主资源：learncpp.com；Stanford CS149《Parallel Computing》
- 补充：NVIDIA 官方 CUDA 入门教程
- 验收：能解释光栅化器里一个核函数的每一步

### 阶段 6 主项目与 AI Infra（长期）
- 启动自己的主项目，放在 `my-projects/`
- 目标工作从待读队列里按项目需要选，当前候选是 Scaffold-GS 和 Foundation4D
- AI Infra 的内容见 `infra-learning/README.md`。起点任务：多卡训练一个小模型，测量每一步的时间和显存，找出瓶颈

### 贯穿线：算法与计算机基础（阶段 1 起）
- 每周几道算法题，加一两个 `basics-learning` 清单里的问题
- 主资源：《Hello 算法》（中英双语）；CMU 15-213，教材《Computer Systems: A Programmer's Perspective》（中文版《深入理解计算机系统》）
- 找替代资源时查《CS 自学指南》（中文课程索引）
- 不单独占阶段，遇到论文或仓库里的触发点时优先学对应内容

## C 档对齐记录

| 阶段 | 复现对象 | 论文指标 | 自己的结果 | 状态 | 差距原因 |
| --- | --- | --- | --- | --- | --- |
| 1 | ResNet-20，CIFAR-10 | 测试错误率 8.75% | | 未开始 | |
| 3 | DDPM，CIFAR-10 | FID 3.17 | | 未开始 | |
| 4 | NeRF，lego | PSNR 32.54 | | 未开始 | |
| 4 之后 | GenRecon，ScanNet++（官方权重复算，待定） | Chamfer 0.0688，F-score@10cm 0.7771 | | 待定 | |

论文指标于 2026-11-27 对照 arXiv 原文的 HTML 版本核实（ResNet 表 6、DDPM 表 1、NeRF 表 4）。GenRecon 的指标于 2026-12-02 对照本地 PDF（arXiv v1）的表 2 核实。

## 卡住时怎么办

- 同一个概念两次学习都没弄懂：退一步，找它依赖的更小概念，先学那个。
- 一个 notebook 调不通超过两小时：把问题缩到最小的可复现例子，再提问。
- C 档超过一周没对齐：记下差距，继续往下走。
- 想整理文件夹结构：先完成本周的 notebook 再整理。

## 具身智能与多模态扩展（阶段 6 之后的方向）

扩展主线：**观测环境 → 建立状态表示 → 根据动作预测变化 → 选择动作 → 执行并重新观测 → 评估与反馈。**

| 方向 | 学习范围 | 定位 |
| --- | --- | --- |
| 世界模型与 WAM（World Action Model，世界动作模型） | 动作条件的环境预测、状态与动作联合建模、利用预测辅助决策 | 理解代表方法，完成小规模预测与行动实验 |
| VLA（Vision-Language-Action，视觉语言动作模型） | 视觉与语言到动作的映射、动作表示、模仿学习与策略评测 | 论文和源码追踪，按项目需要选择策略实验 |
| VLN（Vision-and-Language Navigation，视觉语言导航） | 指令理解、空间定位、路径决策、导航执行与评测 | 具身闭环项目的优先候选 |
| MLLM（Multimodal Large Language Model，多模态大语言模型） | 视觉编码、语言模型、多模态对齐、指令微调、空间理解与幻觉 | 理解机制，开展推理与任务评测 |
| 机器人学习与控制 | 状态估计、运动学、规划、反馈控制、模仿学习、强化学习与 Sim-to-Real | 掌握连接各模块的基础，随项目深入 |

VLN 是任务方向，MLLM、VLA、WAM 是不同侧重的模型范式；它们可以相互结合，具体系统按任务选择组成模块。

从零起步的前提下，前六个阶段以重建与生成主线为主，这部分只在遇到时建立概念和论文地图。

## 项目与成果组织

整体采用 **一个 JD 主项目 + 一个具身扩展项目**：主项目围绕场景重建、生成与仿真评测；扩展项目优先考虑语言导航，连接指令、观测、动作、执行反馈与任务评测。具体模型和平台随基础与算力条件确定。

目录按主题组织，结构和保存规则见 [README.md](README.md)。复现用的 notebook 放在 `code-learning/playground/notebooks/`，完整项目放在 [my-projects/](my-projects/)，在实际启动时创建子目录。

## 当前进度与调整方式

- **当前进度**：阶段 0，单元 0.1 到 0.3 已做，正在做单元 0.4。2026-12-02 定下 GenRecon 为目标项目，论文和官方代码已归档。
- **下一步**：继续单元 0.4；GenRecon 的通读时间由使用者定。
- **待落实条件**：阶段 4 起需要的云端 NVIDIA 显卡。Claude 在阶段 3 过半时提醒，使用者负责准备。

本文件维护当前有效的总框架。阶段推进时更新进度；遇到目标、时间、算力变化或待读队列有重要更新时，调整相关阶段的内容、顺序或长度，并在下表简记原因。

| 日期 | 调整内容 | 原因 |
| --- | --- | --- |
| 2026-11-09 | 建立六个月学习与项目总纲 | 汇总当前目标与阶段安排，作为后续更新入口 |
| 2026-11-09 | 加入具身闭环主线及 WAM、VLA、VLN、MLLM，调整阶段与项目安排 | 保持 JD 为重点，拓展领域覆盖并区分学习深度 |
| 2026-11-09 | 建立六阶段 notes/outputs 与跨阶段 projects/ 目录，补充保存规则 | 支持后续按主题积累和按日期回顾 |
| 2026-11-27 | 目录改为按主题组织（theory、code、basics、infra、project、my-projects），本文件从 `3DLearning/world model learning/README.md` 移到根目录 | 一个概念只写一处，论文笔记与概念笔记互相引用 |
| 2026-11-27 | 阶段框架改为阶段 0–6，从零起步；具身与多模态方向移到阶段 6 之后 | 先建立编程、深度学习和 3D 基础，再扩展 |
| 2026-11-27 | 改为以复现经典论文为主线：每阶段"自己重写 + 目标工作"，复现分 A/B/C 三档；基础知识先用公开资源；去掉每周小时数和按周时间表；目标工作不写死，随待读队列更新 | 以工程和项目为导向，在复现中学习；待读队列会持续增加新论文 |
| 2026-12-02 | 定下 GenRecon 为目标项目：现在通读，阶段 2、3、4 各加一个小模块重写，阶段 4 做 A 档和 B 档，C 档待定 | 使用者选定的复现对象；它建立在 TRELLIS.2 之上，现有阶梯正好是它的前置 |

## 协作与上传约定

- 每次学习结束提交并推送，流程见 README.md。
- 遵循 [stop-that-shit](https://github.com/lennney/stop-that-shit)：围绕当前明确任务开展工作，按实际需要扩展，完成必要验证后结束。
