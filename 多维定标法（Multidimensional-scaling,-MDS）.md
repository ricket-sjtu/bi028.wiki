## 1. 什么是MDS？
> MDS是将多个对象之间的相似性/差异（similarity/dissimilarity）投影到低维空间（low-dimensional space）中的点，然后进行定位、分类，同时保持对象间原始关系的一种分析方法。

例如，在笛卡尔空间（cartesian space）中，可以定义任意两个点之间的广义距离，例如欧氏距离（Euclidean distance）、曼哈顿距离（Manhattan distance）等，然后我们可以用MDS将这些点在低维空间如二维、三维空间中展现（representation）出来。从某种意义来说，PCA也算是一种特殊的MDS。

### 1.1 什么是度量型的（metric）MDS？


#### R程序
- `MASS::cmdscale()`

### 1.2 什么是非度量型（nonmetric）MDS？


#### R程序
- `MASS::isoMDS()`
- `MASS::sammon()`
