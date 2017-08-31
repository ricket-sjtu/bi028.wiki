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