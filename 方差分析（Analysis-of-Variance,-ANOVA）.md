## ANOVA分析

当进行ANOVA分析时，必然存在一个应变量（response/dependent variable）和1+个自变量（independent/explanatory variables），其中一般应变量是连续的（continuous）；而自变量是离散的（discrete/categorical），对应在R里面就是因子变量（factor）。

## 模型的形式
| 模型 | 意义 |
| --- | --- |
| `y ~ x1` | One-Way ANOVA: y is explained by x1 only |
| `y ~ x1 + x2` | Two-Way ANOVA: y is explained by x1 and x2 |
| `y ~ x1 + x2 + x3` | Three-Way ANOVA: y is explained by x1, x2 and x3 |
| `y ~ x1*x2` | y is explained by x1, x2 and also their interaction |

## ANOVA分类
- 单因素组间方差分析
- 单因素组内方差分析
- 双因素方差分析
- 混合模型方差分析（同时存在组内和组间因子）
- 多元方差分析（当应变量为多个时）：outcome是多元的
- 协方差分析（存在除了因子之外的混淆变量，也成为协变量）：同时存在分类变量和连续变量

一般方差分析采用`stats`包中的`aov()`函数，在表达式中左端为应变量，而右端为因子和协变量。当
- 存在多个因子，且为非平衡试验设计；
- 存在协变量；
的时候，表达式右端的顺序会影响分析的结果。

### 一般的顺序
1. 协变量
2. 因素，越基础的效应放在越前面
3. 双因素的交互项
4. 多因素的交互项

`aov(){stats}`与`Anova(){car}`两个函数分别进行的式I类和II类、III类方差分析。

## 单因素方差分析
单因素方差分析的条件有两个：
1. 应变量符合正态分布：正态性检验可通过QQ-plot进行，`qqnorm(){stats}`，`qqline(){stats}`；
2. 各组方差相同：方差齐性检验
  - Bartlett检验：`bartlett.test(){stats}`
  - Fligner-Killeen检验：`fligner.test(){stats}`
  - Brown-Forsythe检验：`hov(){HH}`
3. 无离群点（离群点影响方差齐性检验的准确性）：`outlierTest(){car}`