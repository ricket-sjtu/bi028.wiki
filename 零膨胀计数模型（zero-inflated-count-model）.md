
对于常规的计数资料（count data），我们一般会采用泊松（Poisson）或负二项（negative binomial）分布进行拟合。但在某些特殊情境下，会出现“零”出现的概率被低估，造成泊松或者负二项分布都无法正确预测的情况。

早在1960年代，就有学者注意到了这种所谓的“零膨胀（zero-inflated）”现象（Johnson & Kotz, 1969）。然而，直到1986年，才有学者提出了解决针对经济学领域的“零膨胀”现象的模型——Hurdle模型（Murllahy, 1986）。1992年，Lambert对于零和非零计数值，提出了混合分布模型——零膨胀泊松分布模型（zero-inflated poisson, ZIP），同时纳入协变量，应用于电子制造业中的质量控制（Lambert, 1992）。在此基础上，Greene将ZIP模型的思想应用到负二项分布，提出了零膨胀负二项模型（zero-inflated negative binomial, ZINB），并用BHHH方法估计模型参数的标准误差（Greene, 1994）。近年来，这些模型被广泛应用在高通量组学数据的分析。

## 零膨胀模型的数学原理