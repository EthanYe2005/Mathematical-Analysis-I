# 数学分析 I 复习大纲与计算专项 (Math Analysis I Review & Computation)

![LaTeX](https://img.shields.io/badge/LaTeX-Compiled-008080?logo=latex)
![Course](https://img.shields.io/badge/Course-Mathematical_Analysis-blue)
![University](https://img.shields.io/badge/University-RUC-red)

## 📝 简介 (Introduction in Chinese)

本仓库包含《数学分析 I》课程的完整 LaTeX 复习资料。内容紧密围绕国内顶尖高校的经典教材体系，主要参考了中科大常庚哲/史济怀《数学分析教程》、谢惠民《数学分析习题课讲义》以及北大伍胜健《数学分析（第一册）》。

为了兼顾“严谨证明”与“应试计算”，本笔记在结构上创新性地拆分为两个独立模块：
1. **复习大纲 (Review Outline)：** 聚焦于概念辨析、重要不等式（如 Bernoulli 不等式）与微分中值定理的核心证明题型。
2. **计算专项 (Computational Playbook)：** 专门针对期末考试中“高数套路性较强”的硬核计算题（复杂数列极限、花式不定积分换元、函数作图等）进行了归纳与总结，助你拿下计算满分。

## 📖 About This Repository (Introduction in English)

This repository provides comprehensive LaTeX review materials for the **Mathematical Analysis I** course. Built upon classic rigorous textbooks by Shi Jihuai, Xie Huimin, and Wu Shengjian, the repository is uniquely structured into two main parts to balance theoretical proofs and practical calculations:

1. **Theoretical Review Outline:** Focuses on the rigorous foundations of calculus, including $\epsilon-N$ and $\epsilon-\delta$ definitions, continuity, differentiability, and the applications of Mean Value Theorems.
2. **Computational Playbook:** A dedicated guide for mastering tricky calculations often found in exams. It features advanced techniques for evaluating sequence limits, a vast array of indefinite integral substitutions, and systematic approaches to function graphing.

## 📚 核心内容结构 (Table of Contents)

### Part I: 数学分析 I 复习大纲 (Theoretical Review)
* **预备知识与不等式：** Bernoulli 不等式等基础放缩技巧
* **极限与连续：** 极限的严格定义与经典命题证明
* **导数与微分：** 导数运算法则与几何/物理意义
* **微分中值定理：** Rolle, Lagrange, Cauchy 中值定理及 Taylor 公式的经典证明题套路（如构造辅助函数法）

### Part II: 计算专项与满分攻略 (Computational Guide)
* **数列极限的计算：** * 夹逼定理 (Squeeze Theorem) 的放缩技巧
  * 单调有界收敛定理的应用（递推数列求极限）
* **不定积分 (Indefinite Integrals)：** * 凑微分与第一/第二换元法（如三角代换、倒代换）
  * 分部积分法
  * 特殊技巧：Poisson 积分、有理函数积分等
* **函数作图题指南**

## 🛠️ 如何编译 (How to Compile)

本笔记使用 LaTeX 编写，分为大纲和计算两份独立的 `.tex` 源码文件。推荐使用 **XeLaTeX** 进行编译，以确保中文字体与复杂数学公式的正常渲染：

1. 克隆本仓库到本地：
   `git clone https://github.com/YourUsername/YourMathAnalysis1Repo.git`

2. 使用你偏好的 LaTeX 编辑器（如 TeXstudio, VS Code + LaTeX Workshop, 或 Overleaf）。

3. 选取对应的 `.tex` 主文件执行编译即可获得高清 PDF。

## 🤝 贡献与致谢 (Feedback & Acknowledgements)

* 计算专项中的部分精选题型参考了小红书博主（ID:一顿能炫三碗饭）的无私分享。
* 数学分析的证明与积分技巧浩如烟海，如果你在阅读笔记的过程中发现了任何笔误，或者对某道积分题有更“秒”的解法，非常欢迎提交 **Issue** 讨论，或者直接发起 **Pull Request**！