# 计算机系统与硬件基础

从 [P01 数据加载、P02 渲染或 P05 性能问题](../../ROADMAP.md#engineering) 回查对应主题。

主资源：CMU 15-213，教材《Computer Systems: A Programmer's Perspective》（中文版《深入理解计算机系统》），按下面的问题挑章节读；工具和网络部分看 MIT《The Missing Semester》。找替代资源时查《CS 自学指南》。

## 00-computer-architecture 计算机组成
- [ ] 二进制与浮点数（为什么训练会出现 NaN，半精度与单精度的区别）
- [ ] CPU、内存、硬盘各自做什么
- [ ] GPU 为什么适合深度学习
- [ ] 显存是什么，为什么会"爆显存"

## 01-operating-systems 操作系统
- [ ] 进程与线程（DataLoader 的多进程加载）
- [ ] 文件系统与路径
- [ ] 环境变量（CUDA_HOME、PATH 这类设置在做什么）
- [ ] 内存管理的基本概念

## 02-parallel-and-gpu 并行与 GPU
- [ ] 并行计算的基本思想
- [ ] CUDA 是什么，PyTorch 怎样调用它
- [ ] 混合精度训练
- [ ] 多卡训练的基本概念（论文里"64 张 GPU"意味着什么）

## 03-compilation-and-linking 编译与链接
- [ ] 解释型语言和编译型语言的区别
- [ ] 从源码到可执行文件：预处理、编译、汇编、链接
- [ ] 静态库与动态库，"找不到 .so" 是什么意思
- [ ] Python 包里的二进制扩展是怎么来的（pip 安装时为什么会编译）
- 触发点：TRELLIS 的 `setup.sh` 编译扩展失败时

## 04-networking 计算机网络
- [ ] IP 地址、端口、域名
- [ ] SSH：登录远程服务器、密钥、端口转发
- [ ] HTTP 与下载（模型权重、数据集是怎么拉下来的）
- [ ] 代理与镜像源
- 触发点：第一次租用云端 GPU 时
