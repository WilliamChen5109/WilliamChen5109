<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.png">
  <img width="100%" src="./assets/header-light.png" alt="陈昆 WilliamChan · 高性能计算、并行编程与 AI 推理优化">
</picture>

<p align="center">
  <a href="https://no4z.cn/"><strong>个人博客</strong></a>　·　
  <a href="https://no4z.cn/about/">关于我</a>　·　
  <a href="https://no4z.cn/archives/">技术笔记</a>
</p>

我是**陈昆**，西南石油大学计算机科学与技术专业本科生，也是学院超算与并行计算团队的一员。

我喜欢研究程序为什么慢。写矩阵乘法时，我会看同一块数据被读了几次。做推理优化时，我会把模型加载和文件读写也算进耗时，再对照输出检查精度。

## <img src="./assets/rei-think.png" width="32" align="absmiddle" alt=""> 地震断层分割

[先导杯校内赛](https://github.com/WilliamChen5109/PRA4SWPU26)要求从地震剖面中逐像素识别断层。我们先把 U-Net 从 PyTorch 迁到原生 HIP 推理库，再用知识蒸馏训练更小的学生模型。

在单张海光 **BW1000** 上处理同一批 **400 张地震剖面**，从进程启动到写完结果，平均耗时从 **9.46 秒**降至 **44.46 毫秒**，相对 PyTorch U-Net 基线的加速比为 **212.81×**。全批 Dice 从 **0.4534** 提升到 **0.7014**。

[![样本 1400 的地震剖面、参考标签与 FP32 预测对照](./assets/faults.png)](https://github.com/WilliamChen5109/PRA4SWPU26/blob/main/report/figures/preview.png)

<sub>右图为 FP32 验证样例，白色表示正确检出，红色表示误报或漏检。耗时取三次冷启动均值，测试使用的公开开发样本也用于选模和阈值选择。</sub>

[技术报告](https://github.com/WilliamChen5109/PRA4SWPU26/blob/main/final/optimization-report.pdf) · [复现指南](https://github.com/WilliamChen5109/PRA4SWPU26/tree/main/submission/SCRIPTS) · [项目源码](https://github.com/WilliamChen5109/PRA4SWPU26)

## <img src="./assets/eva-star.png" width="32" align="absmiddle" alt=""> 并行计算实验

| 项目 | 实验内容 |
| --- | --- |
| [PAC26](https://github.com/WilliamChen5109/PAC26) | 在鲲鹏平台上用 MPI、OpenMP 和 Arm SME 优化张量缩并与 BF16 Indexer 算子。 |
| [SGEMM](https://github.com/WilliamChen5109/SGEMM/blob/main/src/optimization.c) | 对比九版单精度矩阵乘法实现，逐步引入循环重排、分块、双缓冲与 SIMD。 |
| [bitonic_sort](https://github.com/WilliamChen5109/bitonic_sort) | 对照 C++ 递归实现与 CUDA 排序网络，用 <code>tid ^ j</code> 定位每个线程的比较伙伴。 |

### 竞赛经历

- **PAC 2026**　梦溪湖三队队长，优化赛道全国总决赛三等奖。[决赛代码与实验记录](https://github.com/WilliamChen5109/PAC26/tree/main/final)
- **ASC 2026**　ASC1675 队长，世界大学生超级计算机竞赛初赛国际二等奖。[获奖名单](https://www.asc-events.net/StudentChallenge/ASC26/final-competition.php)
- **PAC 2025**　宝宝巴士队队员，统一赛题优化赛道全国总决赛三等奖。[学院报道](https://www.swpu.edu.cn/scs/content.jsp?urltype=news.NewsContentUrl&wbtreeid=1335&wbnewsid=9072)

### 博客选读

[双调排序与并行比较](https://no4z.cn/2026/12/26/双调排序/) · [初识 Transformer](https://no4z.cn/2026/06/10/初识Transformer/) · [CS229 监督学习与线性回归](https://no4z.cn/2026/09/01/CS229-lec02/)
