## ANOVA分析

当进行ANOVA分析时，必然存在一个应变量（response/dependent variable）和1+个自变量（independent/explanatory variables），其中一般应变量是连续的（continuous）；而自变量是离散的（discrete/categorical），对应在R里面就是因子变量（factor）。

## 模型的形式
| 模型 | 意义 |
| --- | --- |
| `y ~ x1` | One-Way ANOVA: y is explained by x1 only |
| `y ~ x1 + x2` | Two-Way ANOVA: y is explained by x1 and x2 |
| `y ~ x1 + x2 + x3` | Three-Way ANOVA: y is explained by x1, x2 and x3 |
| `y ~ x1*x2` | y is explained by x1, x2 and also their interaction |
