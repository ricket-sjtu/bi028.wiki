## 1. 什么是MDS？
> MDS是将多个对象之间的相似性/差异（similarity/dissimilarity）投影到低维空间（low-dimensional space）中的点，然后进行定位、分类，同时保持对象间原始关系的一种分析方法。

例如，在笛卡尔空间（cartesian space）中，可以定义任意两个点之间的广义距离，例如
- 欧氏距离（Euclidean distance）：也就是平方根距离，$d_{eu} = \sqrt{\mathbf{(x-y)^T(x-y)}}$
- 标准化欧氏距离（Standardized Euclidean distance）：对数据进行标准化处理后再计算欧氏距离。所谓标准化处理，就是减去均值，再除以标准差。
- 曼哈顿距离（Manhattan distance）：也称为city-block distance
- 切比雪夫距离（Chebyshev distance）
- 闵科夫斯基距离（Minkovski distance）：是欧氏空间距离计算的一般距离计算公式（$d = \sqrt^n{\sum_i | x_i - y_i |^n}$）
- 马氏距离（Mahalanobis distance）：`stats::mahalanobis()`
- 汉明距离（Hamming distance）
- 夹角余弦距离（Cosine distance）
- 杰卡德距离（Jaccard distance）
- 相关性距离（Correlation distance）
- 互信息（Mutual information）
- K-L散度（K-L divergence）：是针对两个不同的概率分布的距离度量，个人觉得中文这里的“散度”翻译的真是不错

等，然后我们可以用MDS将这些点在低维空间如二维、三维空间中展现（representation）出来。从某种意义来说，PCA也算是一种特殊的MDS。

### 1.1 什么是度量型的（metric）MDS？


#### R程序
- `MASS::cmdscale()`
- `vegan::monoMDS()`

### 1.2 什么是非度量型（nonmetric）MDS？


#### R程序
- `MASS::isoMDS()`
- `MASS::sammon()`
- `vegan::metaMDS()`