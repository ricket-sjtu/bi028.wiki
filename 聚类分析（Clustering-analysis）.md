## 1. 常用的聚类方法

### 1.1 基于距离的聚类（Distance-based clustering）


#### 层次聚类（Hierarchical clustering）
- 基于分裂的层次聚类（Divisive hierarchical clustering）：`cluster::diana()`
- 基于凝聚的层次聚类（Agglomerative hierarchical clustering）：`cluster::agnes()`
- 二元变量数据的分裂式聚类（Divisive hierarchical clustering of binary dataset）：`cluster::mona()`


#### 划分的方法（Partitioning-based clustering）
- K-均值聚类（K-Means clustering）：`stats::kmeans()`
- 自组织映射（Self-organized mapping, SOM）：
- PAM（Partitioning Around Medoids）：`cluster::pam()`
- Clustering of large data set（clara）：`cluster::clara()`
- 模糊聚类（fuzzy clusteirng）：`cluster::fanny()`

### 1.2 基于模型的聚类（Model-based clustering）
- `mclust::Mclust()`

## 2. 聚类结果的评价

### 2.1 内部评价标准
- Silhouette指数（Silhouette width）
- Dunn指数（Dunn's index）
- FOM测量（）

### 2.2 外部评价标准

### 2.3 基于领域知识的评价标准