> 历史清单 · 当前项目和入职前范围见[现行总纲](../ROADMAP.md)。

# World Model Learning · 项目驱动学习总纲

**当前项目**　01 · MVSNet（待开始）<br>
**下一步**　在 Cursor 的 Jupyter Notebook 中，用一组已标定的多视角图像搭建深度估计网络，画出参考图、特征图和预测深度。<br>
**最近整理**　2026-12-16

主线是高精度三维重建。用同一个问题串起论文、算法与工程实验——**从照片重建一间房，量出的尺寸与实测值差多少，误差来自哪里？** 在此基础上拓展到空间理解、动态场景生成、世界模型和具身智能。

## 路线导航

| 阶段 | 项目 | 可展示的成果 |
|---|---|---|
| [一 · 多视图重建](#stage-1) | 01–04 | 从多视图照片到相机位姿、深度图和点云的完整流程 |
| [二 · 神经表面重建](#stage-2) | 05–10 | 可提取 Mesh 的重建系统与几何精度消融实验 |
| [三 · 视觉几何基础模型](#stage-3) | 11–15 | 传统几何与学习式重建的对比评测工具 |
| [四 · 多传感器定位与建图](#stage-4) | 16–20 | 相机、IMU、激光雷达标定与轨迹误差分析 |
| [五 · 室内量测与工程交付](#stage-5) | 21–25 | 可复现、可部署的量房与 CAD/BIM 原型 |
| [六 · 世界模型与具身智能](#stage-6) | 26–34 | 可控场景生成、状态预测与仿真任务评测 |

先完成 01 的小规模实验，再按问题选项目。需要恢复相机位姿时接入 04，需要提高表面精度时进入阶段二。阶段三、四可以并行探索，阶段五选用前面验证过的模块。阶段六按生成、预测、导航或操作任务选学。

## 怎么用这份清单

- **学习方式**　先看论文总览图和输入输出，跑一个样例，再用 Notebook 独立重写关键模块。遇到不理解的公式、代码或硬件行为时，补到能解释并验证当前结果为止。
- **实验要求**　记录数据划分、代码版本、配置和评价方法。对照实验一次只改一个主要因素，保留失败案例。注明验证范围，如样例推理、模块验证、趋势复现或论文指标复现。
- **更新方式**　编号保持稳定。完成条目中的实验后勾选，在该条目下缩进追加一行“`[产出](相对路径)` · 关键结果 · 未解决问题”。新论文优先补到对应项目，独立项目再分配新编号。切换项目时更新页首。

<a id="stage-1"></a>
## 一 · 深度学习与多视图三维重建

**要解决的问题**　从几张有重叠的照片，怎样估计每个像素的深度，再恢复三维结构？

- [ ] **01 · MVSNet**　用 PyTorch 搭建多视图深度估计网络，在小样本上验证训练流程，再评估留出样本的深度误差。[论文 · ECCV 2018](https://arxiv.org/abs/1804.02505) · [作者实现](https://github.com/YoYo000/MVSNet) · [第三方 PyTorch 实现](https://github.com/xy-guo/MVSNet_pytorch)
- [ ] **02 · CasMVSNet**　实现由粗到细的深度搜索。固定输入分辨率和视图数，对比单尺度与级联网络的误差、显存和推理耗时。[论文 · CVPR 2020](https://arxiv.org/abs/1912.06378) · [代码](https://github.com/alibaba/cascade-stereo)
- [ ] **03 · LightGlue**　固定 SIFT 特征，比较最近邻和 LightGlue 的匹配内点率与位姿误差，分析一组弱纹理失败案例。[论文 · ICCV 2023](https://arxiv.org/abs/2306.13643) · [代码与示例](https://github.com/cvg/LightGlue)
- [ ] **04 · COLMAP / SfM**　从自采照片恢复位姿、三角化并运行光束法平差（BA）。将相机参数接入 01，核对分辨率、坐标系和尺度。[SfM 论文](https://openaccess.thecvf.com/content_cvpr_2016/papers/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.pdf) · [MVS 论文](https://demuc.de/papers/schoenberger2016mvs.pdf) · [COLMAP](https://github.com/colmap/colmap) · [增量重建示例](https://github.com/colmap/colmap/blob/main/python/examples/custom_incremental_pipeline.py)

### 01 的第一轮实验

先用 [DTU](https://roboimagedata.compute.dtu.dk/?page_id=36) 的一组已标定图像，取一张参考图和两张源图。缩小图像时同步调整内参。先做小分辨率前向与反向传播，再扩大数据量。

| 动手实现 | 遇到问题时补什么 | 如何自证 |
|---|---|---|
| 读图、相机参数与有效深度掩码 | Python、NumPy、张量维度、深度单位 | 将一个已知三维点投回图像，检查对应像素 |
| 用共享的 2D CNN 提取特征 | 卷积、步长、归一化 | 打印各层形状，核对特征图尺寸和内参缩放 |
| 按候选深度把源特征投到参考视角 | 投影、单应变换、双线性插值 | 同图、同位姿时，有效区域应近似保持不变 |
| 构建方差代价体，用 3D CNN 回归深度 | 方差、三维卷积、Softmax、期望 | 相同特征的方差应接近零，检查深度概率之和 |
| 训练、评估、反投影 | 梯度、损失函数、优化器、点云几何 | 先过拟合一个样本，再报告留出样本误差并导出点云 |

对照阅读 [网络前向传播](https://github.com/xy-guo/MVSNet_pytorch/blob/master/models/mvsnet.py) 和 [单应变换与深度回归](https://github.com/xy-guo/MVSNet_pytorch/blob/master/models/module.py)。第三方实现使用了不同的深度采样数和融合代码，比较论文结果时要记录这些差异。

<a id="stage-2"></a>
## 二 · 神经渲染与高精度表面重建

**要解决的问题**　同一场景渲染得更清晰时，几何表面和实际尺寸是否也更准确？

- [ ] **05 · NeRF**　手写射线采样与体渲染，用留出视角检查新视图合成。[论文 · ECCV 2020](https://www.matthewtancik.com/nerf) · [Tiny-NeRF Notebook](https://github.com/bmild/nerf/blob/master/tiny_nerf.ipynb)
- [ ] **06 · 3DGS**　从单个高斯的投影和透明度合成开始，追踪增密、剪枝和 CUDA 渲染，记录画质、速度与显存。[论文 · SIGGRAPH 2023](https://arxiv.org/abs/2308.04079) · [代码](https://github.com/graphdeco-inria/gaussian-splatting)
- [ ] **07 · 2DGS**　固定 DTU 场景和训练配置，仅切换法向一致性损失，对比提取的 Mesh、几何误差与渲染质量。[论文 · SIGGRAPH 2024](https://arxiv.org/abs/2403.17888) · [代码](https://github.com/hbb1/2d-gaussian-splatting) · [损失启用条件](https://github.com/hbb1/2d-gaussian-splatting/blob/main/train.py)
- [ ] **08 · GSPrior**　检查截断符号距离场（TSDF）如何约束高斯，比较平面偏差和漂浮点。[论文 · CVPR 2026](https://arxiv.org/abs/2603.19682) · [代码](https://github.com/takeshie/GSPrior)
- [ ] **09 · DP-GS**　固定稀疏视角与评测区域，验证深度传播对缺失表面和几何误差的影响。[论文 · ECCV 2026](https://arxiv.org/abs/2607.03765) · [代码](https://github.com/hanl2010/DP-GS)
- [ ] **10 · TopoSurfel**　追踪高斯表面元素与 Mesh 的相互约束，对比弱纹理区域的完整度和错误连接。[论文 · SIGGRAPH Asia 2026](https://arxiv.org/abs/2608.20687) · [代码](https://github.com/Fan-Treasure/TopoSurfel)

**评测方法**　同一场景分别报告留出视图的 PSNR/SSIM 和表面的准确度、完整度。首次做 07 时检查所用版本的损失启用条件，确认实验覆盖损失实际生效的迭代区间。

<a id="stage-3"></a>
## 三 · 视觉基础模型与 AI 三维重建

**要解决的问题**　学习式模块能改善哪些几何问题？它需要哪些额外输入？

- [ ] **11 · Depth Anything V2**　比较相对深度与米制深度模型，在有参考深度的区域检查尺度和边缘误差。[论文 · NeurIPS 2024](https://arxiv.org/abs/2406.09414) · [代码](https://github.com/DepthAnything/Depth-Anything-V2)
- [ ] **12 · VGGT**　从照片预测相机和三维点，比较开启与关闭 BA 时的位姿误差和耗时。[论文 · CVPR 2025](https://arxiv.org/abs/2503.11651) · [代码](https://github.com/facebookresearch/vggt)
- [ ] **13 · Scaffold3D**　检查稀疏 SfM 对稠密点图的引导作用，使用独立尺度参照后再量测。[论文 · NeurIPS 2026](https://arxiv.org/abs/2611.41905) · [代码](https://github.com/ethz-vlg/scaffold3d)
- [ ] **14 · S2S-MVS**　给定相同内外参和视图，对比局部、全局代价体和 02 的深度结果。[论文 · NeurIPS 2026](https://arxiv.org/abs/2609.24850) · [代码](https://github.com/AoxiangFan/S2S_MVS_release) · [示例 Notebook](https://github.com/AoxiangFan/S2S_MVS_release/blob/main/notebooks/demo.ipynb)
- [ ] **15 · PaGeR**　从单张全景图估计深度和法向，检查全景接缝及墙面尺度误差。[论文 · NeurIPS 2026](https://arxiv.org/abs/2605.26368) · [代码](https://github.com/prs-eth/PaGeR)

**评测方法**　把“仅输入照片”“已知相机参数”“额外给定尺度或深度”分组。记录对齐方法，保留尺度校正前后的结果，避免后处理掩盖尺度误差。

<a id="stage-4"></a>
## 四 · 多传感器融合与机器人感知

**要解决的问题**　标定、时间同步和运动估计的误差如何传到三维地图？

- [ ] **16 · ORB-SLAM3**　在 EuRoC 序列上跑通视觉定位，查看关键帧、跟踪丢失与回环前后的漂移。[论文](https://arxiv.org/abs/2007.11898) · [代码](https://github.com/UZ-SLAMLab/ORB_SLAM3)
- [ ] **17 · Kalibr**　用公开数据估计相机与 IMU 的外参和时间偏移，解释残差图。[标定论文](https://www.research-collection.ethz.ch/items/487b06bb-dcbe-411d-ab46-8580147273ac) · [标定工具](https://github.com/ethz-asl/kalibr) · [示例数据](https://github.com/ethz-asl/kalibr/wiki/Downloads)
- [ ] **18 · VINS-Mono**　跟踪 IMU 预积分与滑动窗口优化，改变时间偏移，比较轨迹误差。[论文](https://arxiv.org/abs/1708.03852) · [代码](https://github.com/HKUST-Aerial-Robotics/VINS-Mono)
- [ ] **19 · FAST-LIO2**　解析雷达点与 IMU 时间戳，检查运动补偿对墙面重影的影响。[论文](https://arxiv.org/abs/2107.06829) · [代码](https://github.com/hku-mars/FAST_LIO)
- [ ] **20 · SE(3)-LIO**　在两种方法均支持的同一序列上与 19 对比，报告快速运动段的漂移和处理耗时。[论文 · ICRA 2026](https://arxiv.org/abs/2603.16118) · [代码](https://github.com/url-kaist/se3-lio)

**评测方法**　使用 [evo](https://github.com/MichaelGrupp/evo) 计算绝对轨迹误差和相对位姿误差，记录时间戳关联、坐标系和尺度对齐方式。

<a id="stage-5"></a>
## 五 · 空间理解、室内量测与工程交付

**要解决的问题**　能否把点云变成客户可读的户型图，并说明每个尺寸的可信程度？

- [ ] **21 · Point Transformer V3**　分割墙、地面和家具，报告各类别交并比并检查边界错误。[论文 · CVPR 2024](https://arxiv.org/abs/2312.10035) · [PTv3](https://github.com/Pointcept/PointTransformerV3) · [Pointcept](https://github.com/Pointcept/Pointcept)
- [ ] **22 · SpatialLM**　从点云预测墙、门、窗和物体布局，与人工标注逐项核对漏检与尺寸偏差。[论文 · NeurIPS 2025](https://arxiv.org/abs/2506.07491) · [代码](https://github.com/manycore-research/SpatialLM)
- [ ] **23 · SceneAligner**　把已有平面图与照片重建结果对齐，检查相机位置和墙角对应关系。[论文 · NeurIPS 2026](https://arxiv.org/abs/2605.22581) · [代码](https://github.com/Cornell-VAILab/SceneAligner)
- [ ] **24 · Scan-to-CAD / BIM**　从单间房开始，拟合墙面、恢复墙角和门洞，输出带尺寸的 DXF 与 IFC 原型，重新打开核对单位和尺寸。[Cloud2BIM 论文](https://arxiv.org/abs/2503.11498) · [作者代码](https://github.com/VaclavNezerka/Cloud2BIM) · [ezdxf](https://github.com/mozman/ezdxf) · [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell)
- [ ] **25 · 重建系统优化与部署**　将流程封装成命令行或服务。定位一个性能瓶颈，比较优化前后的耗时、峰值内存和尺寸误差，在干净环境复跑示例。[性能分析教程](https://docs.pytorch.org/tutorials/recipes/recipes/profiler_recipe.html) · [gsplat](https://github.com/nerfstudio-project/gsplat) · [FastAPI](https://fastapi.tiangolo.com/tutorial/first-steps/) · [Docker](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/)

**量测验收**　采集时分开记录定尺度用的长度和验收用的长度。验收尺寸不参与拟合、对齐或调参。报告绝对误差、最大误差、重复采集的波动和实测工具的精度。生成或补全的区域单独标注。

<a id="stage-6"></a>
## 六 · 生成式 AI、世界模型与具身智能

**要解决的问题**　从恢复已观测的场景，逐步走向生成新视角、预测动作后果和评估任务成功率。

### 三维生成与空间理解

- [ ] **26 · DDPM**　实现加噪、噪声预测和反向采样，可视化同一样本的去噪过程。[论文](https://arxiv.org/abs/2006.11239) · [作者代码](https://github.com/hojonathanho/diffusion) · [PyTorch 简化实现](https://github.com/cloneofsimo/minDiffusion)
- [ ] **27 · TRELLIS.2**　从单图生成三维资产，用留出照片核对背面几何和纹理，标出无观测依据的部分。[论文](https://arxiv.org/abs/2512.14692) · [代码](https://github.com/microsoft/TRELLIS.2)
- [ ] **28 · Qwen3-VL / MLLM**　用同一房间的多视图图像做空间问答，以 24 的实测结果检查方向、遮挡和距离判断。[技术报告](https://arxiv.org/abs/2511.21631) · [代码](https://github.com/QwenLM/Qwen3-VL)

### 动态重建与世界模型

- [ ] **29 · Any4D**　对动态片段做时空重建，分开观察相机运动、静态背景漂移和运动物体轨迹。[论文 · CVPR 2026](https://arxiv.org/abs/2512.10935) · [代码](https://github.com/Any-4D/Any4D)
- [ ] **30 · WorldStereo**　指定相机轨迹生成视频，用回到起点的相机路径检查空间一致性，注明实际使用的模型版本。[论文](https://arxiv.org/abs/2603.02049) · [代码与权重说明](https://github.com/FuchengSu/WorldStereo)
- [ ] **31 · LeWorldModel**　在 PushT 中改变动作序列，比较单步预测、多步误差和规划成功率。[论文](https://arxiv.org/abs/2603.19312) · [代码](https://github.com/wagmi97/LeWorldModel)

### 导航、操作与世界动作模型

- [ ] **32 · JanusVLN / 视觉语言导航**　在仿真环境中执行导航指令，记录成功率、路径效率和走错路的位置。[论文 · ICLR 2026](https://openreview.net/pdf?id=RnuB0Nlbd5) · [代码](https://github.com/MIV-XJTU/JanusVLN)
- [ ] **33 · π0.5 / 视觉语言动作模型**　用 OpenPI 在 LIBERO 任务中回放策略，改变初始布局并比较任务成功率。[论文](https://arxiv.org/abs/2504.16054) · [代码](https://github.com/Physical-Intelligence/openpi)
- [ ] **34 · DreamZero / 世界动作模型（WAM）**　追踪视频和动作联合预测的数据流。具备相应算力后，在仿真中对照预测视频与实际执行结果，记录失败原因。[论文](https://arxiv.org/abs/2602.15922) · [代码与运行要求](https://github.com/dreamzero0/dreamzero)

## 遇到问题时再查

| 当前问题 | 基础知识与入口 |
|---|---|
| 看不懂数组维度、梯度或训练循环 | [NumPy](https://numpy.org/doc/stable/user/absolute_beginners.html) · [PyTorch](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) · [注意力机制逐行实现](https://nlp.seas.harvard.edu/annotated-transformer/) |
| 投影位置不对、位姿漂移、优化不收敛 | [相机成像与标定](https://visionbook.mit.edu/imaging_geometry.html) · [多视图几何](https://visionbook.mit.edu/multiview.html) · [Ceres 最小二乘](https://ceres-solver.org/nnls_tutorial.html) |
| 点云错位、融合有孔洞 | [ICP 配准](https://www.open3d.org/docs/release/tutorial/pipelines/icp_registration.html) · [RGB-D 与 TSDF 融合](https://www.open3d.org/docs/release/tutorial/pipelines/rgbd_integration.html) |
| 需要读 C++、编译或优化 CPU/GPU | [视觉 SLAM 十四讲代码](https://github.com/gaoxiang12/slambook2) · [CMake](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) · [CSAPP](https://csapp.cs.cmu.edu/3e/labs.html) · [CUDA](https://docs.nvidia.com/cuda/cuda-programming-guide/index.html) |
| 需要管理实验、调试或写测试 | [MIT Missing Semester](https://missing.csail.mit.edu/) · [pytest](https://docs.pytest.org/en/stable/how-to/assert.html) |

**算力选择**　Mac 上先用小样本验证数学、数据流和可运行的网络模块。涉及 [COLMAP 原生稠密重建](https://colmap.github.io/faq.html)、[官方 3DGS 训练](https://github.com/graphdeco-inria/gaussian-splatting) 等 CUDA 路径时，再按项目要求选择 NVIDIA 环境。
