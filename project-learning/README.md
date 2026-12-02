# project-learning 论文与项目

每篇论文一个文件夹，结构固定：

```text
论文名/
├── 论文.pdf        不进 Git
├── source.md       论文链接、官方仓库地址、当前提交号（进 Git）
├── notes/          精读报告、笔记和复现记录（进 Git，开始读时再建）
└── 官方仓库/       不进 Git，按 source.md 恢复
```

根目录下的散装 PDF 是待读队列。开始读哪篇，再给它建文件夹。

复现分 A（跑通）、B（重写）、C（对齐论文指标）三档，定义见根目录 `ROADMAP.md`。自己重写的代码放在 `code-learning/playground/`，这里只放论文、来源记录和笔记。每篇复现在 `notes/` 里写一份复现记录（模板 `_templates/repro-record.md`），链接到对应的 notebook、代码和产出，这个文件夹就是这篇工作的总入口。

## 已建文件夹

| 论文 | 官方代码 | 计划档位 | 状态 |
|---|---|---|---|
| Foundation4D | 未公开 | 只精读 | 已出精读报告（2026-11-26，尚未存档到 notes/） |
| VGGT | facebookresearch/vggt | A | 未读 |
| TRELLIS | microsoft/TRELLIS | A | 未读 |
| TRELLIS.2 | microsoft/TRELLIS.2 | A | 未读 |
| GenRecon | kasothaphie/GenRecon | A，再到 B；C 待定 | 未读（2026-12-02 归档论文和代码）。目标项目，安排见 `ROADMAP.md` |

## 要自己重写的经典论文

这些是各阶段固定的复现对象，PDF 还没下载。开始复现哪篇，再下载并建文件夹。

| 阶段 | 论文 | 计划档位 | 状态 |
|---|---|---|---|
| 1 | LeNet-5：Gradient-Based Learning Applied to Document Recognition（1998） | B | 未开始 |
| 1 | ResNet：Deep Residual Learning for Image Recognition（2015） | B，再到 C | 未开始 |
| 2 | Transformer：Attention Is All You Need（2017） | B | 未开始 |
| 2 | ViT：An Image is Worth 16x16 Words（2020） | B | 未开始 |
| 3 | VAE：Auto-Encoding Variational Bayes（2013） | B | 未开始 |
| 3 | DDPM：Denoising Diffusion Probabilistic Models（2020） | B，C 可选 | 未开始 |
| 3 | Flow Matching for Generative Modeling（2022） | B | 未开始 |
| 3 | Classifier-Free Diffusion Guidance（2022） | B | 未开始 |
| 3 | DiT：Scalable Diffusion Models with Transformers（2023） | B | 未开始 |
| 4 | NeRF：Representing Scenes as Neural Radiance Fields for View Synthesis（2020） | B，再到 C | 未开始 |
| 4 | 3DGS：3D Gaussian Splatting for Real-Time Radiance Field Rendering（2023） | A | 未开始 |

## 待读队列（PDF 文件名）

队列会不断加入新论文，以本目录下实际存在的 PDF 为准。下面的列表是 2026-11-27 的记录（43 篇），因为 PDF 不进 Git，它用来在换设备时知道有哪些论文；周回顾时同步一次。每个阶段的目标工作在阶段开始时从当时的队列里选，没有固定顺序。

- A Unified Framework for Image-to-3D Part Generation via Variable Granularity
- ARTICUTABLE- GENERATING INSTANCE-LEVEL INTERACTIVE RIGID-ARTICULATED 3D TABLETOP SCENES FROM A SINGLE IMAGE
- ArgsWorld- Unifying 3DGS Scene Reconstruction, Generation and Extrapolation with Autoregressive Diffusion Transformer
- ArtiFixer- Enhancing and Extending 3D Reconstruction with Auto-Regressive Diffusion Models
- Bernini- Latent Semantic Planning for Video Diffusion
- DIFIX3D+- Improving 3D Reconstructions with Single-Step Diffusion Models
- FAITHFUL CONTOURING- NEAR-LOSSLESS 3D VOXEL REPRESENTATION FREE FROM ISO-SURFACE
- FULLPART- GENERATING EACH 3D PART AT FULL RESOLUTION
- Feed-Forward 3D Scene Modeling- A Problem-Driven Perspective
- FixAnything- 3D-Consistent Rendering Refinement via Video Generative Priors
- GGD-SLAM- Monocular 3DGS SLAM Powered by Generalizable Motion Model for Dynamic Environments
- GS-Voxel- Fitting-Free Structured Latents for Large-Scale 3DGS Generation
- GaussianFormer- Scene as Gaussians for Vision-Based 3D Semantic Occupancy Prediction
- GaussianFormer-2- Probabilistic Gaussian Superposition for Efficient 3D Occupancy Prediction
- Gen3R- 3D Scene Generation Meets Feed-Forward Reconstruction
- Generative 3D Gaussians with Learned Density Control
- GeoSAM2- Unleashing the Power of SAM2 for 3D Part Segmentation
- Heat Kernel Textures the Geodesic Gaussians That Do Not Splat
- HoloPart- Generative 3D Part Amodal Segmentation
- Hunyuan3D-Buffalo 1.0 A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing
- InfiniSplat- Implicit Gaussian Decoding for Large-Baseline Monocular View Synthesis
- Kiwi-Edit- Versatile Video Editing via Instruction and Reference Guidance
- LEGO- Leveled Language Gaussian Splatting
- MegaParts- Scaling Part-Aware 3D Object Generation to 300 Parts via Token-Efficient Autoregressive Modeling
- NANO3D- A TRAINING-FREE APPROACH FOR EFFICIENT 3D EDITING WITHOUT MASKS
- NavCrafter- Exploring 3D Scenes from a Single Image
- Nexus- Native Mesh Generation with Diffusion
- OmniLatent- Unified Latent for 3D Part Modeling
- OmniPart- Part-Aware 3D Generation with Semantic Decoupling and Structural Cohesion
- One Video, One World- Turning Monocular Video into Physical 4D Scenes
- P3-SAM- Native 3D Part Segmentation
- PARTFIELD- Learning 3D Feature Fields for Part Segmentation and Beyond
- PLSR- Progressive and Localized Super-Resolution of 3D Objects via Localized Latent Voxel Diffusion
- PartGS- Learning Part-aware 3D Representations by Fusing 2D Gaussians and Superquadrics
- Points-to-3D- Structure-Aware 3D Generation with Point Cloud Priors
- S 2AM3D- Scale-controllable Part Segmentation of 3D Point Clouds
- SURFSPLAT- CONQUERING FEEDFORWARD 2D GAUSSIAN SPLATTING WITH SURFACE CONTINUITY PRIORS
- Scaffold-GS- Structured 3D Gaussians for View-Adaptive Rendering
- Sharp Monocular View Synthesis in Less Than a Second
- VCAR- Training-Free 3DGS Segmentation via View Completeness and Axis-Aware Boundary Refinement
- VICT- Verifier-Instrumented Credit Tracing for Long-Horizon LLM Agent Reinforcement Learning
- VoxHammer- Training-Free Precise and Coherent 3D Editing in Native 3D Space
- X -Part- high fidelity and structure coherent shape decomposition
