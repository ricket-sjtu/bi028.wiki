
对于常规的计数资料（count data），我们一般会采用泊松（Poisson）或负二项（negative binomial）分布进行拟合。但在某些特殊情境下，会出现“零”出现的概率被低估，造成泊松或者负二项分布都无法正确预测的情况。

早在1960年代，就有学者注意到了这种所谓的“零膨胀（zero-inflated）”现象（Johnson & Kotz, 1969）。然而，直到1986年，才有学者提出了解决针对经济学领域的“零膨胀”现象的模型——Hurdle模型（Murllahy, 1986）。1992年，Lambert对于零和非零计数值，提出了混合分布模型——零膨胀泊松分布模型（zero-inflated poisson, ZIP），同时纳入协变量，应用于电子制造业中的质量控制（Lambert, 1992）。在此基础上，Greene将ZIP模型的思想应用到负二项分布，提出了零膨胀负二项模型（zero-inflated negative binomial, ZINB），并用BHHH方法估计模型参数的标准误差（Greene, 1994）。近年来，这些模型被广泛应用在高通量组学数据的分析。

## 零膨胀模型的数学原理

零膨胀模型的原理是将事件发生的计数看作两个不同的过程：
1. 事件发生次数只能取零的贝努利（Bernoulli）过程；
2. 事件发生次数可能为零或者正整数的泊松（Poisson）或者负二项(Negative Binomial)过程。

也就是说，将模型泛化为一个混合模型——事件发生与否的`logit`模型以及事件发生次数的`Poisson`或`Negative-Binomial`模型。零膨胀计数模型实际上就是一种针对零较多且符合等离散（epi-dispersed）的泊松分布模型或过离散（over-dispersed）的负二项分布模型的数据进行的复合计数模型。

### 零膨胀计数模型的复合概率分布
<!--
$$
y_i \sim \begin{cases}
0 & p_i\\
g(y_i) & 1-p_i
\end{cases}
$$
-->
<a href="https://www.codecogs.com/eqnedit.php?latex=$$&space;y_i&space;\sim&space;\begin{cases}&space;0&space;&&space;p_i\\&space;g(y_i)&space;&&space;1-p_i\\&space;\end{cases}&space;$$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?$$&space;y_i&space;\sim&space;\begin{cases}&space;0&space;&&space;p_i\\&space;g(y_i)&space;&&space;1-p_i\\&space;\end{cases}&space;$$" title="$$ y_i \sim \begin{cases} 0 & p_i\\ g(y_i) & 1-p_i\\ \end{cases} $$" /></a>

其中$p_i$表示贝努利过程中事件发生的概率，也就是“过多零（extra zero）”发生的概率；而$g(y_i)$表示观察来源于第二个过程，服从泊松或者负二项分布。观察值中的零一部分来自那些始终不可能发生事件的个体，概率为$p_i$；而另一部分来自于泊松分布或者负二项分布理论的计数值0，概率为$1-p_i$。因此，$Y=y_i$的概率密度为
<!--
$$
\begin{array}{lcl}
p(y_i=0 | x_i) &=& p_i + (1-p_i)g(0)\\
p(y_i | x_i) &=& (1-p_i)g(y_i), y_i > 0
\end{array}
$$
-->
<a href="https://www.codecogs.com/eqnedit.php?latex=\begin{array}{lcl}&space;p(y_i=0&space;|&space;x_i)&space;&=&&space;p_i&space;&plus;&space;(1-p_i)g(0)\\&space;p(y_i&space;|&space;x_i)&space;&=&&space;(1-p_i)g(y_i),&space;y_i&space;>&space;0&space;\end{array}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\begin{array}{lcl}&space;p(y_i=0&space;|&space;x_i)&space;&=&&space;p_i&space;&plus;&space;(1-p_i)g(0)\\&space;p(y_i&space;|&space;x_i)&space;&=&&space;(1-p_i)g(y_i),&space;y_i&space;>&space;0&space;\end{array}" title="\begin{array}{lcl} p(y_i=0 | x_i) &=& p_i + (1-p_i)g(0)\\ p(y_i | x_i) &=& (1-p_i)g(y_i), y_i > 0 \end{array}" /></a>

若$p_i$的取值受个体自身协变量的影响，也就是
$$
p_i = F(w_i^T \gamma)
$$
这里的$F(\cdot)$称为零膨胀连接函数（zero-inflated link function），可以选择用probit或者logit函数：
- `logit`连接函数：<!--$p_i = \frac{\exp(w_i^T \gamma)}{1+\exp(w_i^T \gamma)}$--> <a href="https://www.codecogs.com/eqnedit.php?latex=p_i&space;=&space;\frac{\exp(w_i^T&space;\gamma)}{1&plus;\exp(w_i^T&space;\gamma)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_i&space;=&space;\frac{\exp(w_i^T&space;\gamma)}{1&plus;\exp(w_i^T&space;\gamma)}" title="p_i = \frac{\exp(w_i^T \gamma)}{1+\exp(w_i^T \gamma)}" /></a>
- `probit`连接函数：<!--$p_i = \Phi(w_i^T \gamma) = \int_0^{w_i^T \gamma} \frac{1}{\sqrt{2 \pi}} \exp(-\mu^2/2) d \mu$--> <a href="https://www.codecogs.com/eqnedit.php?latex=p_i&space;=&space;\Phi(w_i^T&space;\gamma)&space;=&space;\int_0^{w_i^T&space;\gamma}&space;\frac{1}{\sqrt{2&space;\pi}}&space;\exp(-\mu^2/2)&space;d&space;\mu" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p_i&space;=&space;\Phi(w_i^T&space;\gamma)&space;=&space;\int_0^{w_i^T&space;\gamma}&space;\frac{1}{\sqrt{2&space;\pi}}&space;\exp(-\mu^2/2)&space;d&space;\mu" title="p_i = \Phi(w_i^T \gamma) = \int_0^{w_i^T \gamma} \frac{1}{\sqrt{2 \pi}} \exp(-\mu^2/2) d \mu" /></a>

这里$w_i \in \mathbb{R}^q$为零膨胀自变量向量，$\gamma \in \mathbb{R}^q$为零膨胀参数。

### 零膨胀泊松模型（zero-inflated Poisson model, ZIP）
零膨胀泊松模型中，<!--$g(y_i) = \frac{\exp(-\mu_i)\mu_i^{y_i}}{y_i!}$--><a href="https://www.codecogs.com/eqnedit.php?latex=g(y_i)&space;=&space;\frac{\exp(-\mu_i)\mu_i^{y_i}}{y_i!}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?g(y_i)&space;=&space;\frac{\exp(-\mu_i)\mu_i^{y_i}}{y_i!}" title="g(y_i) = \frac{\exp(-\mu_i)\mu_i^{y_i}}{y_i!}" /></a>
- <!--$p(y_i=0 | x_i, w_i) = p_i + (1-p_i)\exp(-\mu_i)$--><a href="https://www.codecogs.com/eqnedit.php?latex=p(y_i=0&space;|&space;x_i,&space;w_i)&space;=&space;p_i&space;&plus;&space;(1-p_i)\exp(-\mu_i)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(y_i=0&space;|&space;x_i,&space;w_i)&space;=&space;p_i&space;&plus;&space;(1-p_i)\exp(-\mu_i)" title="p(y_i=0 | x_i, w_i) = p_i + (1-p_i)\exp(-\mu_i)" /></a>
- <!--$p(y_i | x_i, w_i) = (1-p_i)\frac{\exp(-\mu_i)\mu_i^{y_i}}{y_i!}, y_i > 0$--><a href="https://www.codecogs.com/eqnedit.php?latex=p(y_i&space;|&space;x_i,&space;w_i)&space;=&space;(1-p_i)\frac{\exp(-\mu_i)\mu_i^{y_i}}{y_i!},&space;y_i&space;>&space;0" target="_blank"><img src="https://latex.codecogs.com/gif.latex?p(y_i&space;|&space;x_i,&space;w_i)&space;=&space;(1-p_i)\frac{\exp(-\mu_i)\mu_i^{y_i}}{y_i!},&space;y_i&space;>&space;0" title="p(y_i | x_i, w_i) = (1-p_i)\frac{\exp(-\mu_i)\mu_i^{y_i}}{y_i!}, y_i > 0" /></a>
- ZIP模型中<!--$y_i$--><a href="https://www.codecogs.com/eqnedit.php?latex=y_i" target="_blank"><img src="https://latex.codecogs.com/gif.latex?y_i" title="y_i" /></a>的期望值为<!--$E(Y) = \mu(1-p)$--><a href="https://www.codecogs.com/eqnedit.php?latex=E(Y)&space;=&space;\mu(1-p)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?E(Y)&space;=&space;\mu(1-p)" title="E(Y) = \mu(1-p)" /></a>和方差为<!--$\operatorname{Var}(Y) = \mu(1-p)(1+\mu p)$--><a href="https://www.codecogs.com/eqnedit.php?latex=\operatorname{Var}(Y)&space;=&space;\mu(1-p)(1&plus;\mu&space;p)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\operatorname{Var}(Y)&space;=&space;\mu(1-p)(1&plus;\mu&space;p)" title="\operatorname{Var}(Y) = \mu(1-p)(1+\mu p)" /></a>
- $x_i$与$w_i$可以一致，也可以不同。当$w_i$仅包含常数项时，ZIP模型比Poisson模型需要多估计一个参数；如果$w_i = x_i$，则ZIP模型相比Poisson模型需要多估计一倍的参数。

### 零膨胀负二项（zero-inflated negative binomial, ZINB）模型

