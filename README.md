<p align="center">
  <img src="./assets/rei-lemon.png" width="230" alt="凌波丽吃柠檬">
</p>

<p align="center">
  <a href="https://no4z.cn/"><strong>个人博客</strong></a>　·　
  <a href="https://no4z.cn/about/">关于我</a>　·　
  <a href="https://no4z.cn/archives/">技术笔记</a>
</p>

我是**陈昆**，西南石油大学计算机科学与技术专业本科生，也是学院超算与并行计算团队的一员。

我做科学计算和 AI 推理优化。平时用 C/C++ 和 Fortran 写程序，用 OpenMP、MPI 做并行计算，也用 CUDA 和 ROCm 优化算子。我喜欢把性能瓶颈和调试过程记在[博客](https://no4z.cn/)里。

## <img src="./assets/trophy.svg" width="30" align="absmiddle" alt=""> 代表经历

<img src="./assets/tensor.svg" width="22" align="absmiddle" alt=""> **PAC 2026 · 张量缩并与 Indexer**<br>我担任梦溪湖三队队长，带队获得[优化赛道全国总决赛三等奖](https://www.swpu.edu.cn/scs/content.jsp?urltype=news.NewsContentUrl&wbtreeid=1045&wbnewsid=13682)。我们调整三张量缩并顺序，减少跨进程复制，还用 Arm SME 加速 BF16 Indexer，两组用例分别达到 **14.46 和 14.42 TFLOPS**。[实测记录](https://github.com/WilliamChen5109/PAC26/tree/main/final/evidence)

<img src="./assets/orbit.svg" width="22" align="absmiddle" alt=""> **ASC 2026 · 黑洞演化模拟**<br>我担任 ASC1675 队长，带队获得[初赛国际二等奖](https://www.asc-events.net/StudentChallenge/ASC26/final-competition.php)。我将 AMSS-NCKU 的数值演化和数据分析拆到不同进程中并行执行，结合 Intel oneAPI 编译调优，把总耗时降到原版的 **1/5 左右**。

<img src="./assets/chip.svg" width="22" align="absmiddle" alt=""> **先导杯 2025 · GMRES 求解器**<br>我用 ROCm 将 GMRES 求解器中的稀疏矩阵向量乘法和逐元素运算移植到国产 DCU。80 个用例均收敛并满足残差要求，完整求解相对 CPU 原版平均加速 **20 倍**，最高 **51 倍**。

## <img src="./assets/book.svg" width="30" align="absmiddle" alt=""> 博客选读

- [双调排序与并行比较](https://no4z.cn/2026/12/26/双调排序/)
- [初识 Transformer](https://no4z.cn/2026/06/10/初识Transformer/)
- [CS229 监督学习与线性回归](https://no4z.cn/2026/09/01/CS229-lec02/)
