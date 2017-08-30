## CCA的定义

虽然缩写都是CCA，但典型相关分析（canonical correlation analysis）与典型对应分析（canonical correspondence analysis）不同，前者的**目的是识别并量化两个数据集之间的相关关系**，关注的是**两数据集各自的线性组合的相关关系（the correlation between the linear combination of the variables in one set and the linear combination of the variables in another set）**。

典型相关分析测定的是两个数据集（多个列向量）之间的相关程度，整个过程中试图**把两高维数据的相关关系压缩到少数几个典型变量对之间（concentrate the relationship between two sets of variables into a few pairs of canonical variables）**。

## CCA的基本思想

1. 首先确定线性关系最强的“线性组合对”；
2. 确定所有“线性组合对”中线性关系最强的，且与最初选出的“线性组合对”不相关的线性组合对

## 概念

- 成对的线性组合称为典型变量（canonical variables）
- 线性组合之间的相关性称为典型相关（canonical correlation）

假设第一组变量包含$p$个变量为随机向量$X^{(1)} \in \mathbb{R}^p \sim N(\mu^{(1)}, sigma_{11})$，第二组变量包含$q$个变量为随机向量$X^{(2)} \in \mathbb{R}^q \sim N(\mu^{(2)}, \sigma_{22})$，且有$p<q$，同时两者之间的协方差为$Cov(X^{(1)}, X^{(2)})=\sigma_{12} = \sigma_{21}$。

我们可以将两组变量写到一起，也就是：
$$
X = \begin{pmatrix}
X^{(1)}\\
X^{(2)}
\end{pmatrix}
$$
其期望值为：
$$
\mu = \begin{pmatrix}
E(X^{(1)})\\
E(X^{(2)})
\end{pmatrix} = \begin{pmatrix}
\mu^{(1)}\\
\mu^{(2)}
\end{pmatrix}
$$
以及协方差矩阵：
$$
Cov(X) = \begin{pmatrix}
\sigma_{11} & \sigma_{12}\\
\sigma_{21} & \sigma_{22}
\end{pmatrix}
$$

分别构造$X^{(1)}$和$X^{(2)}$的线性组合，也就是
$$
\begin{array}{l}
U = a^T X^{(1)}\\
V = b^T X^{(2)}\\
Var(U) = a^T Cov(X^{(1)}) a = a^T \sigma_{11} a\\
Var(V) = b^T Cov(X^{(2)}) b = b^T \sigma_{22} b\\
Cov(U, V) = a^T Cov(X^{(1)}, X^{(2)}) b = a^T \sigma_{12} b
\end{array}
$$

CCA的目的就是确定向量$a$, $b$，使得相关性系数最大化：
$$
Corr(U, V) = \frac{a^T \sigma_{12} b}{\sqrt{a^T \sigma_{11} a} \sqrt{b^T \sigma_{22} b}}
$$

第一组典型变量对，也就是具有单位方差的线性组合$U, V$，且$Corr(U, V)$
