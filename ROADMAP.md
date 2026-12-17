# Self Learning · World Model Learning 项目驱动学习总纲

[首页](README.md) · [首个任务](projects/P01-multi-view-reconstruction/TASKS.md) · [接手与开发](#engineering) · [持续科研](#research) · [按需补基础](#foundations)

**入职前目标**　拿到一份陌生的重建仓库，能独立运行、解释一条数据流、定位错误、增加功能，再用实验判断改动是否值得保留。最终交付一份别人能运行、能评测、能继续修改的小系统。

用公开数据、合成样例和开源代码训练。室内高精度量房、工程测绘与土方量计算、生产级 CAD/BIM 交付等业务研发留到入职后，按实际分工和数据条件开展。它们不计入入职前验收。

## 路线与成果

| 综合研发项目 | 选用资源 | 最小可见成果 | 能力验收 |
|---|---|---|---|
| [P01 多视图三维重建](#p01) | 01–04 | 一组 RGB、深度和点云 | 能解释并替换网络中的一个模块 |
| [P02 高精度神经表面重建](#p02) | 05–10 | 同一场景的 Mesh 与误差图 | 能分辨画质提升和几何改善 |
| [P03 视觉几何基础模型](#p03) | 11–15 | 多方法对照表与失败样例 | 能处理相机、尺度和先验差异 |
| [P04 多传感器定位与建图](#p04) | 16–20 | 轨迹、地图与误差曲线 | 能区分标定问题和算法漂移 |
| [P05 空间理解与算法工程交付](#p05) | 21–25 | 可重复运行的评测工具 | 能在精度约束下优化并交接模块 |
| [P06 三维生成、世界模型与具身智能](#p06) | 26–34 | 一个生成、预测或仿真演示 | 能说明预测与实际执行的差异 |

先从 [P01 · V0.1](projects/P01-multi-view-reconstruction/TASKS.md) 拿到第一张深度图。遇到表面噪声进入 P02，想比较重建方案进入 P03，怀疑位姿或时间同步问题进入 P04。P05 复用前面已做出的模块。P06 按兴趣和算力选择一支。

**如何取舍**　P01–P06 是综合项目，01–34 是稳定的资料编号。每次选能回答当前问题的工作，所选实验有证据后才勾选并追加结果链接。其余保留为备选，24 只作接口调研。项目进度看各自的 `TASKS.md`，不要求读完所有论文。

## 五条能力主线

| 能力 | 每次迭代留下的证据 |
|---|---|
| 算法研发 | 能解释输入、输出和假设的独立实现，配一个数值例子 |
| 大型仓库开发 | 一条真实调用路径、一次可审查的功能改动和对应测试 |
| 科研研究 | 一个可证伪的假设、基线、受控实验和局限 |
| 工程落地 | 环境、运行命令、性能与精度对比，以及复跑结果 |
| 持续学习 | 新工作与已有方法的差异，采纳、暂缓或放弃的理由 |

围绕一个需求交叉练习三种工作。**接手**时从现有推理链路切入，**构建**时独立实现一个有明确接口的模块，**研究**时在同样的输入上检验论文中的一项主张。基础知识在遇到具体问题时补充。

<a id="p01"></a>
<a id="stage-1"></a>
## P01 · 多视图三维重建系统

**研发问题**　给定多张有重叠的照片和相机参数，如何得到可信的深度、置信度与点云？

先保留一组基线预测，再增加可视化和点云过滤，最后替换核心模块并接入位姿估计。[项目工作区](projects/P01-multi-view-reconstruction/README.md) · [V0.1 至 V1.1+ 的任务](projects/P01-multi-view-reconstruction/TASKS.md)

- [ ] **01 · MVSNet**　先从已有权重得到预测深度，再用 PyTorch 实现代价体和深度回归，在留出样本上量化误差。[论文 · ECCV 2018](https://arxiv.org/abs/1804.02505) · [作者实现](https://github.com/YoYo000/MVSNet) · [第三方 PyTorch 实现](https://github.com/xy-guo/MVSNet_pytorch)
- [ ] **02 · CasMVSNet**　实现由粗到细的深度搜索。固定输入分辨率和视图数，对比单尺度与级联网络的误差、显存和推理耗时。[论文 · CVPR 2020](https://arxiv.org/abs/1912.06378) · [代码](https://github.com/alibaba/cascade-stereo)
- [ ] **03 · LightGlue**　固定 SIFT 特征，比较最近邻和 LightGlue 的匹配内点率与位姿误差，分析一组弱纹理失败案例。[论文 · ICCV 2023](https://arxiv.org/abs/2306.13643) · [代码与示例](https://github.com/cvg/LightGlue)
- [ ] **04 · COLMAP / SfM**　用公开图片恢复位姿、三角化并运行光束法平差（BA）。将相机参数接入 01，核对分辨率、坐标系和尺度。[SfM 论文](https://openaccess.thecvf.com/content_cvpr_2016/papers/Schonberger_Structure-From-Motion_Revisited_CVPR_2016_paper.pdf) · [MVS 论文](https://demuc.de/papers/schoenberger2016mvs.pdf) · [COLMAP](https://github.com/colmap/colmap) · [增量重建示例](https://github.com/colmap/colmap/blob/main/python/examples/custom_incremental_pipeline.py)

**模块练习**　从 [DTU](https://roboimagedata.compute.dtu.dk/?page_id=36) 选择一组已标定图片，对照[网络前向](https://github.com/xy-guo/MVSNet_pytorch/blob/master/models/mvsnet.py)与[投影和回归](https://github.com/xy-guo/MVSNet_pytorch/blob/master/models/module.py)。具体的数值检查与代码入口见 [P01 模块表](projects/P01-multi-view-reconstruction/README.md)。

<a id="p02"></a>
<a id="stage-2"></a>
## P02 · 高精度神经表面重建系统

**研发问题**　渲染更清晰时，表面几何是否也更准确？先从公开场景建立评测基线，再沿 Python、C++ 和 CUDA 追踪一次光栅化。选择一个几何约束做消融，展示同一视角下的 RGB、法向和误差图。

- [ ] **05 · NeRF**　手写射线采样与体渲染，用留出视角检查新视图合成。[论文 · ECCV 2020](https://www.matthewtancik.com/nerf) · [Tiny-NeRF Notebook](https://github.com/bmild/nerf/blob/master/tiny_nerf.ipynb)
- [ ] **06 · 3DGS**　从单个高斯的投影和透明度合成开始，追踪增密、剪枝和 CUDA 渲染，记录画质、速度与显存。[论文 · SIGGRAPH 2023](https://arxiv.org/abs/2308.04079) · [代码](https://github.com/graphdeco-inria/gaussian-splatting)
- [ ] **07 · 2DGS**　固定 DTU 场景和训练配置，仅切换法向一致性损失，对比提取的 Mesh、几何误差与渲染质量。[论文 · SIGGRAPH 2024](https://arxiv.org/abs/2403.17888) · [代码](https://github.com/hbb1/2d-gaussian-splatting) · [损失启用条件](https://github.com/hbb1/2d-gaussian-splatting/blob/main/train.py)
- [ ] **08 · GSPrior**　检查截断符号距离场（TSDF）如何约束高斯，比较平面偏差和漂浮点。[论文 · CVPR 2026](https://arxiv.org/abs/2603.19682) · [代码](https://github.com/takeshie/GSPrior)
- [ ] **09 · DP-GS**　固定稀疏视角与评测区域，验证深度传播对缺失表面和几何误差的影响。[论文 · ECCV 2026](https://arxiv.org/abs/2607.03765) · [代码](https://github.com/hanl2010/DP-GS)
- [ ] **10 · TopoSurfel**　追踪高斯表面元素与 Mesh 的相互约束，对比弱纹理区域的完整度和错误连接。[论文 · SIGGRAPH Asia 2026](https://arxiv.org/abs/2608.20687) · [代码](https://github.com/Fan-Treasure/TopoSurfel)

**验收**　固定相机、视图划分、裁剪和评测方式。分别记录 PSNR/SSIM、表面准确度和完整度。做 07 时检查当前版本的损失启用条件，确保两组实验覆盖损失生效的区间。保留至少一个与预期不符的例子，解释可能原因。

<a id="p03"></a>
<a id="stage-3"></a>
## P03 · AI 三维重建与视觉几何基础模型平台

**研发问题**　传统几何、学习式重建和两者结合各在什么场景下失效？复用 P01 的输入和评测，先为两个方法适配同一输出格式，再决定值得加入的新方法。

- [ ] **11 · Depth Anything V2**　比较相对深度与米制深度模型，在有参考深度的区域检查尺度和边缘误差。[论文 · NeurIPS 2024](https://arxiv.org/abs/2406.09414) · [代码](https://github.com/DepthAnything/Depth-Anything-V2)
- [ ] **12 · VGGT**　从照片预测相机和三维点，比较开启与关闭 BA 时的位姿误差和耗时。[论文 · CVPR 2025](https://arxiv.org/abs/2503.11651) · [代码](https://github.com/facebookresearch/vggt)
- [ ] **13 · Scaffold3D**　检查稀疏 SfM 对稠密点图的引导作用，对照已知尺度的公开样例分析尺度漂移。[论文 · NeurIPS 2026](https://arxiv.org/abs/2611.41905) · [代码](https://github.com/ethz-vlg/scaffold3d)
- [ ] **14 · S2S-MVS**　给定相同内外参和视图，对比局部、全局代价体和 02 的深度结果。[论文 · NeurIPS 2026](https://arxiv.org/abs/2609.24850) · [代码](https://github.com/AoxiangFan/S2S_MVS_release) · [示例 Notebook](https://github.com/AoxiangFan/S2S_MVS_release/blob/main/notebooks/demo.ipynb)
- [ ] **15 · PaGeR**　从单张全景图估计深度和法向，检查全景接缝及墙面尺度误差。[论文 · NeurIPS 2026](https://arxiv.org/abs/2605.26368) · [代码](https://github.com/prs-eth/PaGeR)

**验收**　按仅有图像、已知相机、额外尺度或深度先验分组。对照对齐前后的误差与耗时，注明坐标约定、单位和无效区域。

**跨项目课题 · GenRecon**　保留[原有来源和源码记录](research/papers/GenRecon/source.md)与[论文](https://arxiv.org/abs/2605.23888)。从多视图特征聚合、投影式特征提升、LoRA 与零初始化条件注入、分块联合生成中挑一个模块独立实现。P03 验证几何，P06 研究生成先验，P05 检查接口和性能。分别标识观测区域和生成区域。

<a id="p04"></a>
<a id="stage-4"></a>
## P04 · 多传感器融合与定位建图系统

**研发问题**　如何从一次轨迹异常追溯到时间戳、外参、运动补偿或状态估计？选用公开录制数据，一次只改变一个参数。

- [ ] **16 · ORB-SLAM3**　在 EuRoC 序列上跑通视觉定位，查看关键帧、跟踪丢失与回环前后的漂移。[论文](https://arxiv.org/abs/2007.11898) · [代码](https://github.com/UZ-SLAMLab/ORB_SLAM3)
- [ ] **17 · Kalibr**　用公开数据估计相机与 IMU 的外参和时间偏移，解释残差图。[标定论文](https://www.research-collection.ethz.ch/items/487b06bb-dcbe-411d-ab46-8580147273ac) · [标定工具](https://github.com/ethz-asl/kalibr) · [示例数据](https://github.com/ethz-asl/kalibr/wiki/Downloads)
- [ ] **18 · VINS-Mono**　跟踪 IMU 预积分与滑动窗口优化，改变时间偏移，比较轨迹误差。[论文](https://arxiv.org/abs/1708.03852) · [代码](https://github.com/HKUST-Aerial-Robotics/VINS-Mono)
- [ ] **19 · FAST-LIO2**　解析雷达点与 IMU 时间戳，检查运动补偿对墙面重影的影响。[论文](https://arxiv.org/abs/2107.06829) · [代码](https://github.com/hku-mars/FAST_LIO)
- [ ] **20 · SE(3)-LIO**　在两种方法均支持的同一序列上与 19 对比，报告快速运动段的漂移和处理耗时。[论文 · ICRA 2026](https://arxiv.org/abs/2603.16118) · [代码](https://github.com/url-kaist/se3-lio)

**验收**　使用 [evo](https://github.com/MichaelGrupp/evo) 计算绝对轨迹误差和相对位姿误差，记录时间戳关联、坐标系和尺度对齐方式。用一段轨迹和一处地图细节解释变化。

<a id="p05"></a>
<a id="stage-5"></a>
## P05 · 空间理解与算法工程交付

**研发问题**　如何让另一个开发者接手一个几何模块、复现它的结果，并判断新版本是否值得采用？

**入职前练习**　从 P01 的反投影或 P03 的点云评测函数中选一个。提供固定输入、预期输出和运行命令。用已知深度的合成平面验证正确性，再故意引入单位或相机方向错误，用测试定位它。最后用性能分析找到实际瓶颈，改动一个实现并检查回归。

- [ ] **21 · Point Transformer V3**　用带标注的公开点云计算各类别交并比，定位一种边界错误。[论文 · CVPR 2024](https://arxiv.org/abs/2312.10035) · [PTv3](https://github.com/Pointcept/PointTransformerV3) · [Pointcept](https://github.com/Pointcept/Pointcept)
- [ ] **22 · SpatialLM**　读取示例点云的结构化预测，检查类别、坐标系、遗漏和多检。[论文 · NeurIPS 2025](https://arxiv.org/abs/2506.07491) · [代码](https://github.com/manycore-research/SpatialLM)
- [ ] **23 · SceneAligner**　在作者示例上检查跨视角对应关系，用可视化定位对齐错误。[论文 · NeurIPS 2026](https://arxiv.org/abs/2605.22581) · [代码](https://github.com/Cornell-VAILab/SceneAligner)
- [ ] **24 · Scan-to-CAD / BIM（仅参考）**　作为接口阅读材料，选读点云、几何对象与文件单位的映射。业务实现留到入职后。[Cloud2BIM 论文](https://arxiv.org/abs/2503.11498) · [作者代码](https://github.com/VaclavNezerka/Cloud2BIM) · [ezdxf](https://github.com/mozman/ezdxf) · [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell)
- [ ] **25 · 重建系统优化与部署**　封装一个已有重建模块，用相同公开输入比较优化前后的耗时、峰值内存和几何误差，在干净环境复跑。[性能分析教程](https://docs.pytorch.org/tutorials/recipes/recipes/profiler_recipe.html) · [gsplat](https://github.com/nerfstudio-project/gsplat) · [FastAPI](https://fastapi.tiangolo.com/tutorial/first-steps/) · [Docker](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/) · [ONNX Runtime](https://github.com/microsoft/onnxruntime)

**验收**　给出一条复跑命令、一个能发现错误的测试，以及同硬件同输入的精度、延迟和内存对比。说明适用输入、已知局限和交接时最值得检查的代码位置。未达到预期的优化也保留结论。

<a id="p06"></a>
<a id="stage-6"></a>
## P06 · 三维生成、世界模型与具身智能

**研发问题**　如何区分生成合理的外观、恢复真实的三维结构，以及预测动作造成的变化？选择下面一条支线，完整记录输入、基线与评价条件。

### 三维生成与空间理解

- [ ] **26 · DDPM**　实现加噪、噪声预测和反向采样，可视化同一样本的去噪过程。[论文](https://arxiv.org/abs/2006.11239) · [作者代码](https://github.com/hojonathanho/diffusion) · [PyTorch 简化实现](https://github.com/cloneofsimo/minDiffusion)
- [ ] **27 · TRELLIS.2**　从单图生成三维资产，用留出照片核对背面几何和纹理，标出无观测依据的部分。[论文](https://arxiv.org/abs/2512.14692) · [代码](https://github.com/microsoft/TRELLIS.2)
- [ ] **28 · Qwen3-VL / MLLM**　用带标注的公开多视图样例做空间问答，区分方向、遮挡和相对距离判断错误。[技术报告](https://arxiv.org/abs/2511.21631) · [代码](https://github.com/QwenLM/Qwen3-VL)

### 动态重建与世界模型

- [ ] **29 · Any4D**　对动态片段做时空重建，分开观察相机运动、静态背景漂移和运动物体轨迹。[论文 · CVPR 2026](https://arxiv.org/abs/2512.10935) · [代码](https://github.com/Any-4D/Any4D)
- [ ] **30 · WorldStereo**　指定相机轨迹生成视频，用回到起点的相机路径检查空间一致性，注明实际使用的模型版本。[论文](https://arxiv.org/abs/2603.02049) · [代码与权重说明](https://github.com/FuchengSu/WorldStereo)
- [ ] **31 · LeWorldModel**　在 PushT 中改变动作序列，比较单步预测、多步误差和规划成功率。[论文](https://arxiv.org/abs/2603.19312) · [代码](https://github.com/wagmi97/LeWorldModel)

### 导航、操作与世界动作模型

- [ ] **32 · JanusVLN / 视觉语言导航**　在仿真环境中执行导航指令，记录成功率、路径效率和走错路的位置。[论文 · ICLR 2026](https://openreview.net/pdf?id=RnuB0Nlbd5) · [代码](https://github.com/MIV-XJTU/JanusVLN)
- [ ] **33 · π0.5 / 视觉语言动作模型**　用 OpenPI 在 LIBERO 任务中回放策略，改变初始布局并比较任务成功率。[论文](https://arxiv.org/abs/2504.16054) · [代码](https://github.com/Physical-Intelligence/openpi)
- [ ] **34 · DreamZero / 世界动作模型（WAM）**　追踪视频和动作联合预测的数据流。具备相应算力后，在仿真中对照预测视频与实际执行结果，记录失败原因。[论文](https://arxiv.org/abs/2602.15922) · [代码与运行要求](https://github.com/dreamzero0/dreamzero)

**验收**　生成任务看留出观测的一致性，预测任务看误差随预测步数的变化，控制任务看闭环成功率。已有 [TRELLIS](research/papers/TRELLIS/source.md) 和 [Foundation4D](research/papers/Foundation4D/source.md) 可作技术背景。

<a id="engineering"></a>
## 大型仓库接手与独立开发

从一条具体需求切入，先锁定一个样本和改动前的结果。用调用链决定读哪些代码。每次多承担一项原本依赖 AI 的判断，自己先预测、定位或写出关键实现。

| 等级 | 训练场景 | 验收动作 |
|---|---|---|
| L1 | MVSNet 环境与入口 | 从 README 找到实际执行的命令、配置覆盖关系和权重加载点 |
| L2 | CasMVSNet、LightGlue 数据流 | 追踪样本从读取到输出，在断点核对形状、单位和坐标系 |
| L3 | VGGT、Depth Anything 调试 | 最小化一个错误输入，定位根因，增加一个可切换功能和回归用例 |
| L4 | 自研重建模块 | 写清调用方、输入输出和失败条件，独立实现并替换原模块 |
| L5 | COLMAP、Open3D 混合工程 | 从 Python 调用追到 C++ 实现，编译并验证一次局部改动 |
| L6 | 3DGS、gsplat 性能 | 先测瓶颈，再优化一个算子，核对输出误差、耗时和显存 |
| L7 | ORB-SLAM3、FAST-LIO2 实时系统 | 沿帧时间戳追踪线程、队列和共享状态，解释一次延迟或丢帧 |
| L8 | P05 模块交付 | 从需求形成接口、测试、基准和运行说明，在新环境中独立复跑 |

每次交接能讲清四件事就有了可审查的成果。入口在哪里，数据怎样变化，为什么选这里修改，什么证据能证明原有行为仍然正确。

<a id="research"></a>
## R01–R04 · 持续科研学习

| 研究任务 | 从哪里开始 | 如何回到自己的项目 |
|---|---|---|
| [R01 经典论文精读与复现](research/README.md#r01) | 针对当前模块回溯一篇原始工作，读总览图、核心公式、主表及局限 | 用一个数值例子解释机制，重写关键一步并与参考实现比较 |
| [R02 精品论文与开源工程](research/README.md#r02) | 挑一个成熟项目，沿真实调用路径找设计取舍 | 提取一个接口或评测做法，移植到自己的模块后验证 |
| [R03 前沿追踪](research/README.md#r03) | 从具体失败案例检索新论文、技术文章和公开实现 | 记录证据、复现成本和适用边界，选出最值得检验的主张 |
| [R04 成果转化与创新](research/README.md#r04) | 写出假设及反例，固定数据与基线，只改一个主要变量 | 对照精度、速度和失败样例，决定合入、调整或放弃 |

**示例**　P02 的平面有噪声。先读 2DGS 的法向约束，定位损失加入反向传播的位置，再比较新工作对同类问题的处理。先验证仅改变法向损失权重的效果。若画质提升但表面误差没有改善，记录两项结果，保留原几何基线。

**研究深度**　调研、接手、独立重写、验证论文结论、改进创新五种深度按问题选择。跑通样例记录为推理结果，单模块实验记录为机制验证。只有在数据划分、模型、评测协议和容差可比时，才报告论文指标的复现程度。使用[复现记录模板](_templates/repro-record.md)保存差异与证据。

<a id="foundations"></a>
## 遇到问题时再查

先查[本地知识索引](knowledge/README.md)和[已有课程](resources/README.md)。能解释当前结果并验证一个预测后，回到正在开发的功能。

| 当前问题 | 基础知识与入口 |
|---|---|
| 看不懂数组维度、梯度或训练循环 | [NumPy](https://numpy.org/doc/stable/user/absolute_beginners.html) · [PyTorch](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) · [注意力机制逐行实现](https://nlp.seas.harvard.edu/annotated-transformer/) |
| 投影位置不对、位姿漂移、优化不收敛 | [相机成像与标定](https://visionbook.mit.edu/imaging_geometry.html) · [多视图几何](https://visionbook.mit.edu/multiview.html) · [Ceres 最小二乘](https://ceres-solver.org/nnls_tutorial.html) |
| 点云错位、融合有孔洞 | [ICP 配准](https://www.open3d.org/docs/release/tutorial/pipelines/icp_registration.html) · [RGB-D 与 TSDF 融合](https://www.open3d.org/docs/release/tutorial/pipelines/rgbd_integration.html) |
| 需要读 C++、编译或优化 CPU/GPU | [视觉 SLAM 十四讲代码](https://github.com/gaoxiang12/slambook2) · [CMake](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) · [CSAPP](https://csapp.cs.cmu.edu/3e/labs.html) · [CUDA](https://docs.nvidia.com/cuda/cuda-programming-guide/index.html) |
| 需要管理实验、调试或写测试 | [MIT Missing Semester](https://missing.csail.mit.edu/) · [pytest](https://docs.pytest.org/en/stable/how-to/assert.html) |

**算力选择**　Mac 上先用小样本验证数学、数据流和可运行的网络模块。涉及 [COLMAP 原生稠密重建](https://colmap.github.io/faq.html)、[官方 3DGS 训练](https://github.com/graphdeco-inria/gaussian-splatting) 等 CUDA 路径时，再按项目要求选择 NVIDIA 环境。

## 进度与调整

- 当前从 [P01 开始](projects/P01-multi-view-reconstruction/TASKS.md)。交付时在对应条目下追加相对链接、结果和局限。跨项目复用同一份实验记录。
- 新工作先记入[研究索引](research/README.md)，明确能解决哪个问题后再加入项目。已有编号保持稳定。
- 2026-12-17 · 合并两份学习路线。保留原 34 项资源与 GenRecon，采用六个综合项目和持续科研训练，入职前聚焦通用研发能力。[原 Self Learning 计划](archive/ROADMAP.md) · [原 World Model Learning 清单](archive/world-model-learning.md)
