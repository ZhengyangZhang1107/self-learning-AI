# GenRecon: Bridging Generative Priors for Multi-View 3D Scene Reconstruction

- 作者：Katharina Schmid、Nicolas von Lützow、Jozef Hladký、Angela Dai、Matthias Nießner（慕尼黑工业大学；华为瑞士 Computing Systems Lab）
- 论文：arXiv:2605.23888v1（2026-05-22）— https://arxiv.org/abs/2605.23888
- 本地 PDF：`GenRecon.pdf`（不进 Git）
- 项目主页：https://kasothaphie.github.io/GenRecon/ （arXiv 页面的 Comments 栏给出）
- 讲解视频：https://www.youtube.com/watch?v=Tp-i06DPXa0 （项目主页给出）
- 官方代码：https://github.com/kasothaphie/GenRecon （项目主页链接到此地址，仓库属于第一作者的账号）
- 许可证：MIT
- 本地目录：`GenRecon/`（不进 Git）
- 当前提交：eaf1468118d20469d17079a4a19737297d2ef87b（2026-06-29，`main` 分支）
- 克隆方式：部分克隆（`--filter=blob:none`）
- 子模块：`o-voxel/third_party/eigen` 已拉取，提交 21e4582d1739107337a03460c81412981130373e（托管在 GitLab，只在编译 o-voxel 时需要；和 TRELLIS.2 用的是同一个提交）

换设备后恢复：

```bash
git clone --filter=blob:none --recurse-submodules https://github.com/kasothaphie/GenRecon
git -C GenRecon checkout eaf1468118d20469d17079a4a19737297d2ef87b
```

## 预训练权重（未下载）

三个模型的微调权重由作者托管，说明见 https://kaldir.vc.cit.tum.de/genrecon/README.md 。三个文件合计约 13.7 GB，本机没有 NVIDIA 显卡跑不了推理，等到云端再下载。

| 文件 | 对应模型 | 大小 |
|---|---|---|
| `sparse_structure.pt` | 稀疏结构生成 | 约 2.9 GB |
| `shape_slat.pt` | 形状结构化潜变量生成 | 约 5.4 GB |
| `texture_slat.pt` | 纹理结构化潜变量生成 | 约 5.4 GB |

```bash
wget https://kaldir.vc.cit.tum.de/genrecon/sparse_structure.pt
wget https://kaldir.vc.cit.tum.de/genrecon/shape_slat.pt
wget https://kaldir.vc.cit.tum.de/genrecon/texture_slat.pt
```

大小是 2026-12-02 从服务器返回的文件长度读到的。

## 数据集（未下载）

仓库 README 列出的三个数据集，各自有许可和下载流程：

| 数据集 | 来源 | 备注 |
|---|---|---|
| SAGE-10k | https://huggingface.co/datasets/nvidia/SAGE-10k | README 里的训练命令用的是它 |
| 3D-FRONT | 原始来源已下线 | README 建议用 https://huggingface.co/datasets/huanngzh/3D-Front 这类重新发布的版本 |
| ScanNet++ | https://scannetpp.mlsg.cit.tum.de/scannetpp/ | 推理示例用的是它，需要申请 |

## 运行环境（来自仓库 README）

- conda 环境，Python 3.10，PyTorch 2.6.0 加 CUDA 12.x，需要 NVIDIA 显卡。
- 安装脚本 `setup.sh` 沿用 TRELLIS.2 的做法，要编译 nvdiffrast、nvdiffrec、CuMesh、o-voxel、FlexGEMM 这些 CUDA 扩展，并安装 Flash-Attention。
- 本机（Apple Silicon）只能读代码，不能运行。

## 仓库结构速览

自己的 Python 代码约 2.7 万行（不含 eigen 子模块）。

| 路径 | 内容 |
|---|---|
| `reconstruct_scene.py` | 推理入口：从多视图图片重建一个场景 |
| `chunked_to_glb.py` | 把分块重建的结果烘焙成一个带纹理的 `scene.glb` |
| `train.py` | 训练入口，三个生成模型共用 |
| `configs/` | 三个生成模型（`gen/`）、两个 VAE（`scvae/`）和推理流程（`pipelines/`）的配置 |
| `genrecon/` | 主体代码：`models`、`modules`、`pipelines`、`trainers`、`datasets`、`representations`、`renderers`、`utils` |
| `inference/` | 推理用的辅助代码：切块、取图、坐标变换、导出 |
| `data_toolkit_scenes/` | 训练数据准备：渲染场景、切块、转成 O-Voxel、计算潜变量 |
| `o-voxel/` | O-Voxel 表示的 C++/CUDA 扩展 |

## 和其他论文的关系

GenRecon 建立在 TRELLIS.2 之上：把 TRELLIS.2 的物体级生成模型推广到场景级，用投影式的条件机制把带位姿的多视图图像特征提升到三维。读它之前需要先读懂 `../TRELLIS.2/`。
