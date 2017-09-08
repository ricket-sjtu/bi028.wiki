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


## PCA Demo
- R中作为主成分分析最主要的函数是princomp()函数
  * `princomp()`可以从相关阵或者从协方差阵做主成分分析
  * `summary()`提取主成分信息 
  * `loadings()`显示主成分分析或因子分析中载荷的内容
  * `predict()`预测主成分的值 
  * `screeplot()`画出主成分的碎石图 
  * `biplot()`画出数据关于主成分的散点图和原坐标在主成分下的方向
- 案例
```
test<-data.frame(
  X1=c(148, 139, 160, 149, 159, 142, 153, 150, 151, 139,
           140, 161, 158, 140, 137, 152, 149, 145, 160, 156,
           151, 147, 157, 147, 157, 151, 144, 141, 139, 148),
  X2=c(41, 34, 49, 36, 45, 31, 43, 43, 42, 31,
           29, 47, 49, 33, 31, 35, 47, 35, 47, 44,
           42, 38, 39, 30, 48, 36, 36, 30, 32, 38),
  X3=c(72, 71, 77, 67, 80, 66, 76, 77, 77, 68,
          64, 78, 78, 67, 66, 73, 82, 70, 74, 78,
          73, 73, 68, 65, 80, 74, 68, 67, 68, 70),
  X4=c(78, 76, 86, 79, 86, 76, 83, 79, 80, 74,
           74, 84, 83, 77, 73, 79, 79, 77, 87, 85,
           82, 78, 80, 75, 88, 80, 76, 76, 73, 78)
  )
#cor是逻辑变量 当cor=TRUE表示用样本的相关矩阵R做主成分分析
#当cor=FALSE表示用样本的协方差阵S做主成分分析
test.pr<-princomp(test,cor=TRUE)
#loading是逻辑变量 当loading=TRUE时表示显示loading 的内容
#loadings的输出结果为载荷 是主成分对应于原始变量的系数即Q矩阵
summary(test.pr,loadings=TRUE)
```
结果显示为：
```
Importance of components:
                          Comp.1     Comp.2     Comp.3     Comp.4
Standard deviation     1.8817805 0.55980636 0.28179594 0.25711844
Proportion of Variance 0.8852745 0.07834579 0.01985224 0.01652747
Cumulative Proportion  0.8852745 0.96362029 0.98347253 1.00000000

Loadings:
   Comp.1 Comp.2 Comp.3 Comp.4
X1 -0.497  0.543 -0.450  0.506
X2 -0.515 -0.210 -0.462 -0.691
X3 -0.481 -0.725  0.175  0.461
X4 -0.507  0.368  0.744 -0.232
```