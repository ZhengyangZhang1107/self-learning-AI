# infra-learning AI 系统与工程

这一类是阶段 6 的内容，长期学习。之前只在读论文遇到时记下问题，不系统展开。
每一项后面是论文或仓库里的触发点。
主资源在阶段 6 开始时再选定，届时检索当时质量最好的公开课程。

## 00-environments 环境
- [ ] conda 与 venv 的环境隔离
- [ ] 显卡驱动、CUDA Toolkit、PyTorch 三者的版本对应（TRELLIS 的 README 写明在 CUDA 11.8 和 12.2 上测试过）
- [ ] Docker 基本概念与使用
- [ ] 在 Linux 服务器上工作：tmux、后台任务、磁盘与显卡状态查看

## 01-training-engineering 训练工程
- [ ] 数据加载管线与瓶颈
- [ ] 混合精度训练（Foundation4D 用 BF16）
- [ ] 多卡与分布式训练（Foundation4D 用 64 张 H100；TRELLIS 的 train.py 有多节点参数）
- [ ] 断点续训与检查点管理
- [ ] 实验记录与配置管理（TRELLIS 的 configs 目录）

## 02-performance 性能
- [ ] 运行时间与显存的测量方法（Foundation4D 表 17 的做法）
- [ ] 注意力的加速实现（FlashAttention、xformers）
- [ ] 稀疏计算库（spconv、torchsparse）
- [ ] 自定义算子与编译优化

## 03-inference-deployment 推理与部署
- [ ] 模型导出（ONNX）
- [ ] 量化与半精度推理
- [ ] 推理引擎（TensorRT）
- [ ] 把模型包成服务

## 04-cluster 集群
- [ ] 作业调度系统（Slurm）
- [ ] 容器编排的基本概念（Kubernetes）
- [ ] 资源申请、排队与配额
