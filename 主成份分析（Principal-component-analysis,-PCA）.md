## 主成份分析的问题
- 作为一种数据降维的手段，需要用到几个主成份？
- 主成份得分的意义是什么？
- 主成份分析中，什么时候该用variance-covariance矩阵？什么时候用correlation矩阵？

### PCA工作流程
1. 计算样本方差-协方差矩阵$\textbf{S} = \frac{1}{n-1} \sum_{i=1}^{n}(\mathbf{X}_i-\bar{\textbf{x}})(\mathbf{X}_i-\bar{\textbf{x}})'$
2. 计算$\mathbf{S}$的特征值$\hat{\lambda}_1, \hat{\lambda}_2, \ldots, \hat{\lambda}_p$，以及对应的特征向量$\hat{\mathbf{e}}_1, \hat{\mathbf{e}}_2, \ldots, \hat{\mathbf{e}}_p$
3. 计算主成份：$\hat{\mathbf{Y}}_i = \hat{\mathbf{e}}_{i1}\mathbf{X}_1 + \hat{\mathbf{e}}_{i2}\mathbf{X}_2 + \ldots + \hat{\mathbf{e}}_{ip}\mathbf{X}_p$

### 主成份的选择
一般来说，我们需要前$k$个主成份：
- $k$必须足够小，以便于理解；
- $k$必须足够大，能够解释足够比例的变化（variation）：
$$
\frac{\hat{\lambda}_1 + \hat{\lambda}_2 + \dots + \hat{\lambda}_k}{\hat{\lambda}_1 + \hat{\lambda}_2 + \dots + \hat{\lambda}_p} \cong 1
$$

### 如何选择用方差-协方差矩阵还是相关矩阵

- 如果使用原始数据的方差-协方差矩阵，前几个主成份中，原始数据中方差较大的几个变量将占主导；
- 如果原始数据的不同变量具有相同的单位，则采用原始数据的vcov矩阵；
- 如果原始数据的不同变量单位不同，必须对每个变量进行标准化处理后再计算vcov矩阵，这时候计算得到的vcov矩阵相当于correlation矩阵；
- 因此，选择用原始的vcov矩阵还是correlation矩阵取决于是否给不同变量相同的权重（correlation矩阵）还是不同的权重（raw vcov矩阵）