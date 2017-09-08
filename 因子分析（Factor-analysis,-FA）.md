## 1. 什么是因子分析（Factor analysis）？
> 因子分析（FA）就是用少量的不可观测的潜在“因子”，对观察变量及其协方差结构进行建模的一种方法。

### 1.1 FA与PCA
乍看之下，FA与PCA颇为相似。然而，实际上两者是相反的：
- PCA的PC是观察变量的线性函数；
- FA的观察变量是Factor的线性组合

### 1.2 问题
1. 什么是因子载荷（factor loading）？特异性方差（specific variances）？共同度（communalities）？
2. 如何应用主成份和最大似然估计方法估计因子模型的参数？
3. 因子旋转（factor rotation）？旋转后因子载荷（rotated factor loading）？

## 2. 模型

### 2.1 回归模型（一般要求$m << p$）：
$$
\begin{array}{llc}
X_1 & = & \mu_1 + l_{11}f_1 + l_{12}f_2 + \dots + l_{1m}f_m + \epsilon_1\\
X_2 & = & \mu_2 + l_{21}f_1 + l_{22}f_2 + \dots + l_{2m}f_m + \epsilon_2 \\
& & \vdots \\
X_p & = & \mu_p + l_{p1}f_1 + l_{p2}f_2 + \dots + l_{pm}f_m + \epsilon_p
\end{array}
$$

### 2.2 因子载荷：
$$
\mathbf{L} = \left(\begin{array}{cccc}
l_{11}& l_{12}& \dots & l_{1m}\\
l_{21} & l_{22} & \dots & l_{2m}\\
\vdots & \vdots & & \vdots \\
l_{p1} & l_{p2} & \dots & l_{pm}
\end{array}\right) = \text{matrix of factor loadings}
$$

### 2.3 特异性因子：
$$
\mathbf{\epsilon} = \left(\begin{array}{c}
\epsilon_1\\
\epsilon_2\\
\vdots\\
\epsilon_p
\end{array}\right) = \text{vector of specific factors}
$$

### 2.4 表达式的矩阵形式：
$$
\textbf{X} = \mu + \textbf{Lf}+\mathbf{\epsilon}
$$

## 3. 模型有哪些假设？

### 3.1 针对均值的假设
1. 特异性因子的均值为0：$E(\epsilon_i) = 0$
2. 共同因子的均值也为0：$E(f_i) = 0$

### 3.2 针对方差的假设
1. 共同因子的方差为1：$\text{var}(f_i) = 1$
2. 特异性因子的方差：$\text{var}(\epsilon_i) = \psi_i$，其中$\psi_i$称为特异性方差（specific variance）

### 3.3 针对相关性的假设
1. 共同因子相互不相关：$\text{cov}(f_i, f_j) = 0$
2. 不同特异性因子互不相关：$\text{cov}(\epsilon_i, \epsilon_j) = 0$
3. 特异性因子和共同因子互不相关：$\text{cov}(f_i, \epsilon_j) = 0$

由此，我们可以得到
- 第$i$个特征（观察变量）的方差为：$\sigma^2_i = \text{var}(X_i) = \sum_{j=1}^{m}l^2_{ij}+\psi_i$；
- 其中$\sum_{j=1}^{m}l^2_{ij}$称为第$i$个特征的共性系数（communality）；
- 第$i$个和第$j$个特征的协方差为：$\sigma_{ij}= \text{cov}(X_i, X_j) = \sum_{k=1}^{m}l_{ik}l_{jk}$；
- 特征$i$和因子$j$的协方差为：$\text{cov}(X_i, f_j) = l_{ij}$；
- 模型的方差-协方差矩阵为：$\Sigma = \mathbf{LL'} + \Psi$，其中
$$
\mathbf{\Psi} = \left(\begin{array}{cccc}
\psi_1 & 0 & \dots & 0 \\
0 & \psi_2 & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots\\
0 & 0 & \dots & \psi_p
\end{array}\right)
$$

## 4. 因子分析方法

### 4.1 主成份法（principal component method）



### 4.2 最大似然估计法（maximum likelihood estimation method）
