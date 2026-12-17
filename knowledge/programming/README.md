# 编程、算法与工具

[知识索引](../README.md) · [代码笔记模板](../../_templates/code-note.md) · [已有练习](../../resources/README.md)

在项目里学习调试、Git、Python 和 C++。项目实现与测试留在对应工作区，通用验证实验放进 [playground](../../playground/README.md)。

## [Python](python/)

主资源：Python 官方 Tutorial；NumPy 官方文档的《NumPy: the absolute basics for beginners》
- [ ] 变量、数据类型、控制流、函数
- [ ] 列表、字典、集合、推导式
- [ ] 类与对象
- [ ] 模块与包、import 机制
- [ ] NumPy：数组、形状、广播、索引
- [ ] Matplotlib 画图

## [PyTorch](pytorch/)

主资源：PyTorch 官方 Tutorials；《Dive into Deep Learning》的 PyTorch 版代码
- [ ] 张量与形状操作（reshape、permute、广播）
- [ ] 自动求导
- [ ] nn.Module 与参数
- [ ] Dataset 与 DataLoader
- [ ] 训练循环：前向、损失、反向、更新
- [ ] 保存与加载模型、设备（CPU、GPU）
- [ ] einsum 与 einops（读论文代码时常见）

## [数据结构与算法](../algorithms/)

主资源：《Hello 算法》（中英双语）
- [ ] 时间与空间复杂度
- [ ] 数组、链表、栈、队列、哈希表
- [ ] 排序与二分查找
- [ ] 树与图、深度优先与广度优先搜索
- [ ] 动态规划入门
- [ ] 匈牙利算法（Foundation4D 的检测匹配与跟踪）

## [开发工具](tools/)

主资源：MIT《The Missing Semester of Your CS Education》
- [ ] 命令行基本操作
- [ ] Git：clone、commit、branch、log
- [ ] Python 环境管理（venv 或 conda）
- [ ] Jupyter 的使用
- [ ] 读一个陌生仓库的方法：README → 入口脚本 → 配置 → 模型

## [C++](cpp/)

主资源：learncpp.com
- [ ] 基本语法、类型、函数、类
- [ ] 指针、引用、内存管理（栈与堆）
- [ ] 头文件与源文件、编译和链接的流程
- [ ] 模板与标准库容器（vector、map）
- [ ] CMake 基本用法
- [ ] 和 Python 的绑定（pybind11、PyTorch C++ 扩展）
- 触发点：TRELLIS.2 的 `o-voxel/src`，3DGS 的光栅化器源码

## [CUDA](cuda/)

主资源：Stanford CS149《Parallel Computing》；NVIDIA 官方 CUDA 入门教程
- [ ] GPU 编程模型：线程、块、网格
- [ ] 写第一个核函数（kernel）：向量加法
- [ ] 主机内存与显存之间的数据传输
- [ ] 并行模式：逐元素映射、归约、前缀和
- [ ] 给 PyTorch 写自定义 CUDA 算子（前向与反向）
- [ ] 读懂 3DGS 的可微光栅化器
- 触发点：Foundation4D 第 4.3 节的自定义 CUDA 核函数，TRELLIS 安装时编译的扩展
- 概念部分（GPU 为什么快、并行思想）写在 [计算机系统](../computer-systems/README.md)
