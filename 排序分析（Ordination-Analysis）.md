
## 1. 什么是排序分析（ordination analysis）

所谓排序分析（ordination analysis），最早是生态学（ecology）中研究群落（communities）的一大类多元分析手段，将某个地区调查的不同环境（site）以及所对应的物种组成（species），按照相似度（similarity）或距离（distance）对site进行排序，从而分析各个site或species与环境因子之间的关系。其目的是把多维空间压缩到低维空间（如二维），并且保证因维数降低而导致的信息量损失尽量少，实体（site或species）按其相似关系重新排列，提高其可理解性（interpretability）；同时，通过统计手段检验排序轴（ordination axis）是否能真正代表环境因子的梯度（gradient）。

如今，排序分析也被广泛应用到微生物组（microbiome）的分析中。

## 2. 排序分析的分类

1. 间接排序法（indirect ordination analysis）：在特定的梯度（环境轴）上探讨物种的变化情况。
- 主成份分析（principal component analysis, PCA）
- 对应分析（correspondence analysis, CA）
- 去趋势对应分析（detrended correspondence analysis, DCA）：`vegan::decorana()`
- 非度量多维缩放分析（nonmetric multidimensional scaling analysis, NMDS）

2. 直接排序法（direct ordination analysis）：寻求潜在的（latent）或间接的环境因子来探讨物种数据的变化。
- 冗余分析（redundancy analysis, RDA）
- 典型对应分析（canonical correspondence analysis, CCA）
- 去趋势典型对应分析（detrended canonical correspondence analysis, DCCA）
- 协惯量分析（co-inertia analysis, CoIA）

其中PCA和RDA是基于线性模型（linear model）的，而CA、DCA、CCA、DCCA是基于单峰（unimodal）模型。

#### 如何选择用单峰模型还是线性模型？

##### (1) 用DCA（`vegan::decorana()`）先对数据（`site-species`）进行分析；
##### (2) 查看结果中的“Axis lengths”的第一轴`DCA1`的值，根据该值判断该采用线性模型还是单峰模型：
  * 如果大于4.0，就应该选单峰模型；
  * 如果3.0-4.0之间，选线性模型或者单峰模型均可；
  * 如果小于3.0, 线性模型的结果要好于单峰模型


3. 