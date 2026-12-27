<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/lemon-dark.png">
  <img width="100%" src="./assets/lemon-light.png" alt="陈昆 WilliamChan · 高性能计算、并行编程与 AI 推理优化">
</picture>

<p align="center">
  <a href="https://no4z.cn/"><strong>个人博客</strong></a>　·　
  <a href="https://no4z.cn/about/">关于我</a>　·　
  <a href="https://no4z.cn/archives/">技术笔记</a>
</p>

我是**陈昆**，西南石油大学计算机科学与技术专业本科生，也是学院超算与并行计算团队的一员。

我做科学计算和 AI 推理优化。平时用 C/C++ 和 Fortran 写程序，用 OpenMP、MPI 做并行计算，也用 CUDA 和 ROCm 优化算子。我喜欢把性能瓶颈和调试过程记在[博客](https://no4z.cn/)里。

## 代表经历

- **PAC 2026 · 梦溪湖三队队长**　[优化赛道全国总决赛三等奖](https://www.swpu.edu.cn/scs/content.jsp?urltype=news.NewsContentUrl&wbtreeid=1045&wbnewsid=13682)<br>我们在鲲鹏平台上调整了三张量缩并的计算顺序，减少跨进程复制。另一题中，我们用 Arm SME 加速 BF16 Indexer，两组用例分别达到 **14.46 和 14.42 TFLOPS**。[实测记录](https://github.com/WilliamChen5109/PAC26/tree/main/final/evidence)

- **ASC 2026 · ASC1675 队长**　[初赛国际二等奖](https://www.asc-events.net/StudentChallenge/ASC26/final-competition.php)<br>我负责黑洞演化模拟程序 AMSS-NCKU 的优化，让数值演化和数据分析在不同进程中并行执行。结合 Intel oneAPI 编译调优，程序总耗时降到原版的 **1/5 左右**。

- **先导杯 2025 · GMRES 稀疏线性方程组求解**<br>我用 ROCm 将稀疏矩阵向量乘法和逐元素运算移植到国产 DCU。80 个用例均收敛并满足残差要求，完整求解相对 CPU 原版平均加速 **20 倍**，最高 **51 倍**。

- **PAC 2025 · 宝宝巴士队队员**　[统一赛题优化赛道全国总决赛三等奖](https://www.swpu.edu.cn/scs/content.jsp?urltype=news.NewsContentUrl&wbtreeid=1335&wbnewsid=9072)<br>我在鲲鹏平台上实现了 Strassen 矩阵乘法，用 KUPL 调度并行任务，还用 Arm SME 指令为分块矩阵乘法手写了双精度计算内核。

我还获得了第二届开放原子大赛 Tecorigin 算子开发任务挑战赛 **全国优秀奖**。

## 博客选读

- [双调排序与并行比较](https://no4z.cn/2026/12/26/双调排序/)
- [初识 Transformer](https://no4z.cn/2026/06/10/初识Transformer/)
- [CS229 监督学习与线性回归](https://no4z.cn/2026/09/01/CS229-lec02/)
