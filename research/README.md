# Research · 论文与开源项目索引

[学习总纲](../ROADMAP.md) · [本地资料](#local) · [经典精读](#r01) · [优秀工程](#r02) · [前沿追踪](#r03) · [方法迁移](#r04) · [待读队列](#queue)

先写下正在解决的问题，再选一篇能影响下一次实验的论文。编号 01–34、论文链接和项目目标统一见[综合项目表](../ROADMAP.md#p01)。本页记录本地材料、精读状态和后续选择。

<a id="local"></a>
## 本地资料

| 工作与来源 | 关联项目 | 已有资料与下一步 |
|---|---|---|
| [VGGT](papers/VGGT/source.md) | P03 · 12 | PDF 与源码已存。比较相机估计与 BA 前后的差异 |
| [TRELLIS](papers/TRELLIS/source.md) | P06 · 27 | PDF 与源码已存。对照两代三维表示 |
| [TRELLIS.2](papers/TRELLIS.2/source.md) | P06 · 27 | PDF 与源码已存。复现实验前区分上游版本与本地修改 |
| [GenRecon](papers/GenRecon/source.md) | P03 / P05 / P06 | 保留原研究目标、代码版本及依赖记录。先读多视图聚合，权重和数据另按需准备 |
| [Foundation4D](papers/Foundation4D/source.md) | P04 / P06 · 29 | PDF 已存。旧记录注明已精读、报告待归档，代码可用性按来源记录日期理解 |

在 `papers/<论文名>/` 保存 `source.md`，记论文版本、作者仓库、提交和数据入口。PDF 与外部源码保留在本机，精读笔记按需放 `notes/`。自己的修改、复现与评测归项目，链接回来源。下载状态与复现进度分别记录。

<a id="r01"></a>
## R01 · 经典论文精读与复现

从当前模块回溯代表工作。先看问题、总览图和关键公式，再把论文主张对应到代码和实验表，写出一个可能使它失效的例子。

| 关联 | 原有经典论文清单 | 可选实践 | 原记录 |
|---|---|---|---|
| P01 | LeNet-5：Gradient-Based Learning Applied to Document Recognition（1998） | 重写 | 未开始 |
| P01 | ResNet：Deep Residual Learning for Image Recognition（2015） | 重写，再核对指标 | 未开始 |
| P01 / P03 | Transformer：Attention Is All You Need（2017） | 重写 | 未开始 |
| P01 / P03 | ViT：An Image is Worth 16x16 Words（2020） | 重写 | 未开始 |
| P06 | VAE：Auto-Encoding Variational Bayes（2013） | 重写 | 未开始 |
| P06 | DDPM：Denoising Diffusion Probabilistic Models（2020） | 重写，指标对齐可选 | 未开始 |
| P06 | Flow Matching for Generative Modeling（2022） | 重写 | 未开始 |
| P06 | Classifier-Free Diffusion Guidance（2022） | 重写 | 未开始 |
| P06 | DiT：Scalable Diffusion Models with Transformers（2023） | 重写 | 未开始 |
| P02 | NeRF：Representing Scenes as Neural Radiance Fields for View Synthesis（2020） | 重写，再核对指标 | 未开始 |
| P02 | 3DGS：3D Gaussian Splatting for Real-Time Radiance Field Rendering（2023） | 运行与追踪 | 未开始 |

可按问题扩展阅读，无课程先后要求。

| 研究问题 | 关联经典工作 |
|---|---|
| 特征如何学习、匹配和验证 | AlexNet、VGG、DenseNet、Swin、MAE、DINOv2、SIFT、RANSAC、SuperPoint、SuperGlue、LoFTR |
| 相机与地图怎样联合优化 | Bundle Adjustment、PTAM、ORB-SLAM、DSO、VINS-Mono、FAST-LIO |
| 点云、隐式表面和神经场怎么表示 | PointNet、PointNet++、Point Transformer、TSDF、DeepSDF、NeuS、Neuralangelo、Mip-NeRF、Instant-NGP |
| 如何从图像恢复几何 | DUSt3R、MASt3R、VGGT |
| 视觉语言模型和生成模型如何建模 | GAN、DDIM、LDM、BERT、GPT、GPT-3、LLaMA、CLIP、BLIP、LLaVA、Qwen-VL |
| 如何从预测走向动作 | World Models、PlaNet、Dreamer、DreamerV3、JEPA、RT-1、RT-2、OpenVLA、π0、π0.5 |

<a id="r02"></a>
## R02 · 精品论文与优秀工程

选择一个模块，跟踪“调用者 → 接口 → 核心实现 → 输出”，记录作者为什么这样设计，以及在自己项目中何时值得复用。

| 项目 | 推荐阅读入口 |
|---|---|
| P01 / P03 | [PyTorch](https://github.com/pytorch/pytorch) 的梯度与算子、[COLMAP](https://github.com/colmap/colmap) 的增量注册、[Ceres](https://github.com/ceres-solver/ceres-solver) 的残差构造、[VGGT](https://github.com/facebookresearch/vggt) 的相机输出 |
| P02 / P05 | [Nerfstudio](https://github.com/nerfstudio-project/nerfstudio) 的训练接口、[gsplat](https://github.com/nerfstudio-project/gsplat) 的光栅化、[Open3D](https://github.com/isl-org/Open3D) 的几何数据结构 |
| P04 | [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) 的跟踪、建图和回环协作 |
| P06 | [Transformers](https://github.com/huggingface/transformers) 的模型接口、[Diffusers](https://github.com/huggingface/diffusers) 的采样流程、[TRELLIS.2](papers/TRELLIS.2/source.md) 的三维生成、[OpenPI](https://github.com/Physical-Intelligence/openpi) 的策略调用 |

<a id="r03"></a>
## R03 · 前沿追踪

当项目遇到瓶颈、重要会议公开论文或上游发布新实现时，按问题检索。优先查作者原文、项目页、开源状态和评测协议。

- **论文与评审**　[arXiv](https://arxiv.org/)、[OpenReview](https://openreview.net/)、[CVF](https://openaccess.thecvf.com/)、[Hugging Face Papers](https://huggingface.co/papers)。
- **会议与期刊**　CVPR、ICCV、ECCV、NeurIPS、ICML、ICLR、SIGGRAPH、SIGGRAPH Asia、ICRA、IROS、RSS、CoRL，以及 TPAMI、IJCV、TOG、T-RO、RA-L。
- **工程与技术文章**　[GitHub Trending](https://github.com/trending)、作者仓库的发布说明、研究团队技术博客。区分预印本、正式发表、已有代码、已有权重和已实际验证。

值得保留的新工作用一行记录“日期 · 关联项目和问题 · 原文及代码 · 相对基线的变化 · 数据与算力条件 · 下一步”。出现成批线索再按专题放入 `radar/`。对比多个方法时在 `surveys/` 写一篇可更新的综述，优先考虑几何精度、生成式重建、多传感器融合或动作预测。

<a id="r04"></a>
## R04 · 从论文到自己的实现

1. 在项目里保留一个失败样本，写出假设、对照方法和否定假设的条件。尚未安排实验的想法可放 `ideas/`。
2. 从候选方法中选出最小可替换部分，记录来源、输入假设和实现差异。固定数据、预算和评测方式，先对比一个变量。
3. 把实际得到的结果、未改善的案例和采用决定写入项目的[实验记录](../_templates/repro-record.md)。可复用的解释链接到[知识库](../knowledge/README.md)。

**P01 示例**　置信度过滤后点云看起来更干净，可能只是有效点减少。固定相机和预测深度，改变置信度阈值，同时报告保留率、同一参考区域的误差及缺失比例，再决定默认阈值。

<a id="queue"></a>
## 待读队列

以下为合并时 `papers/` 根目录的 46 篇本地 PDF。按题名初分，尚未逐篇核验内容。开始精读后移入独立论文目录，在本页增加来源链接并从队列移出。

### 重建、表示与渲染 · P01–P03

- 3D Coding- Foundations, Representations, Methods, Benchmarks, and Applications
- ArtiFixer- Enhancing and Extending 3D Reconstruction with Auto-Regressive Diffusion Models
- DIFIX3D+- Improving 3D Reconstructions with Single-Step Diffusion Models
- FAITHFUL CONTOURING- NEAR-LOSSLESS 3D VOXEL REPRESENTATION FREE FROM ISO-SURFACE
- Feed-Forward 3D Scene Modeling- A Problem-Driven Perspective
- FixAnything- 3D-Consistent Rendering Refinement via Video Generative Priors
- Gen3R- 3D Scene Generation Meets Feed-Forward Reconstruction
- Heat Kernel Textures the Geodesic Gaussians That Do Not Splat
- InfiniSplat- Implicit Gaussian Decoding for Large-Baseline Monocular View Synthesis
- SURFSPLAT- CONQUERING FEEDFORWARD 2D GAUSSIAN SPLATTING WITH SURFACE CONTINUITY PRIORS
- Scaffold-GS- Structured 3D Gaussians for View-Adaptive Rendering
- Sharp Monocular View Synthesis in Less Than a Second

### 动态场景、定位与视角生成 · P04 / P06

- ArgsWorld- Unifying 3DGS Scene Reconstruction, Generation and Extrapolation with Autoregressive Diffusion Transformer
- Atlas- Autoregressive View Synthesis from Reconstruction to Generation
- Bernini- Latent Semantic Planning for Video Diffusion
- GGD-SLAM- Monocular 3DGS SLAM Powered by Generalizable Motion Model for Dynamic Environments
- Kiwi-Edit- Versatile Video Editing via Instruction and Reference Guidance
- NavCrafter- Exploring 3D Scenes from a Single Image
- One Video, One World- Turning Monocular Video into Physical 4D Scenes
- Unified Camera Positional Encoding for Controlled Video Generation

### 三维理解、占用与部件分割 · P03 / P05

- GaussianFormer- Scene as Gaussians for Vision-Based 3D Semantic Occupancy Prediction
- GaussianFormer-2- Probabilistic Gaussian Superposition for Efficient 3D Occupancy Prediction
- GeoSAM2- Unleashing the Power of SAM2 for 3D Part Segmentation
- HoloPart- Generative 3D Part Amodal Segmentation
- LEGO- Leveled Language Gaussian Splatting
- P3-SAM- Native 3D Part Segmentation
- PARTFIELD- Learning 3D Feature Fields for Part Segmentation and Beyond
- PartGS- Learning Part-aware 3D Representations by Fusing 2D Gaussians and Superquadrics
- S 2AM3D- Scale-controllable Part Segmentation of 3D Point Clouds
- VCAR- Training-Free 3DGS Segmentation via View Completeness and Axis-Aware Boundary Refinement
- X -Part- high fidelity and structure coherent shape decomposition

### 三维生成、编辑与关联工作 · P06

- A Unified Framework for Image-to-3D Part Generation via Variable Granularity
- ARTICUTABLE- GENERATING INSTANCE-LEVEL INTERACTIVE RIGID-ARTICULATED 3D TABLETOP SCENES FROM A SINGLE IMAGE
- FULLPART- GENERATING EACH 3D PART AT FULL RESOLUTION
- GS-Voxel- Fitting-Free Structured Latents for Large-Scale 3DGS Generation
- Generative 3D Gaussians with Learned Density Control
- Hunyuan3D-Buffalo 1.0 A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing
- MegaParts- Scaling Part-Aware 3D Object Generation to 300 Parts via Token-Efficient Autoregressive Modeling
- NANO3D- A TRAINING-FREE APPROACH FOR EFFICIENT 3D EDITING WITHOUT MASKS
- Nexus- Native Mesh Generation with Diffusion
- OmniLatent- Unified Latent for 3D Part Modeling
- OmniPart- Part-Aware 3D Generation with Semantic Decoupling and Structural Cohesion
- PLSR- Progressive and Localized Super-Resolution of 3D Objects via Localized Latent Voxel Diffusion
- Points-to-3D- Structure-Aware 3D Generation with Point Cloud Priors
- VICT- Verifier-Instrumented Credit Tracing for Long-Horizon LLM Agent Reinforcement Learning
- VoxHammer- Training-Free Precise and Coherent 3D Editing in Native 3D Space
