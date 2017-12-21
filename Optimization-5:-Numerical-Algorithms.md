## 1. Gradient-based approach

### Gradient method

### 1.1 Newton's method（牛顿法）

### 1.2 Quasi-Newton method（拟牛顿法）

### 1.3 BFGS

### 1.4 L-BFGS

### 1.5 L-BFGS-B

### 1.6 Nesterov
Many machine learning algorithms have the objective function in this form:
$$
\min_{\mathbf{w}} J(\mathbf{w}) = L_{emp}(\mathbf{w}) + \lambda \Omega(\mathbf{w})
$$
where 
- $L_{emp}$ is the convex and non-negative **empirical loss function**
$$
L_{emp}(\mathbf{w}) := \frac{1}{n} \sum_{i=1}^n \ell(\mathbf{x}_i, \mathbf{y}_i; \mathbf{w}) 
$$
  * can be **non-smooth**, possibly **non-convex**
- $\mathbf{w}$: the parameters to be learn;
- $\{\mathbf{x}_i, \mathbf{y}_i\}$: the training data;
- $\Omega(\mathbf{w})$: convex and non-negative **regularization term**;
- $\lambda$: tuning parameter

#### (1) Examples

| Model | Cost function |
| --- | --- |
| Linear SVM | $\frac{1}{n}\sum_{i=1}^n \max(0, 1-y_i\langle \mathbf{x}_i, \mathbf{w}\rangle) + \frac{\lambda}{2}\lVert \mathbf{w}\rVert_2^2$ |
| $\ell_1$-regularized logistic regression | $\frac{1}{n}\sum_{i=1}^n \log(1 + \exp(-y_i\langle \mathbf{x}_i, \mathbf{w}\rangle)) + \lambda \lVert \mathbf{w}\rVert_1$ |
| $\epsilon$-insensitive classifier | $\frac{1}{n}\sum_{i=1}^n \max(0, \| y_i - \langle \mathbf{x}_i, \mathbf{w}\rangle \| - \epsilon) + \frac{\lambda}{2}\lVert \mathbf{w}\rVert_2^2$ |
| LASSO | $\langle \mathbf{Xw - y} \rangle_2^2 + \lambda \lVert \mathbf{w} \rVert_1$ |
| 
## 2. Direct method

### 2.1 Nelder-Mead

### 2.2 


1. Equality-constraint （等式约束） can easily be relaxed using the Lagrangian multipler methods (拉格朗日乘子法)；
2. Inequality-constrained (不等式约束)
3. Alternating direction multiplier method (ADMM，交替方向乘子法) can be used to $L_1$-regularized optimization problem, $\min_w \sum f_i(w) + \langle w \rangle_1$. For ADMM, the loss function does not need to be differentiable. The advantage for ADMM is that it is easy to implement and parallelized. However, ADMM has a very low convergence rate.
> We emphasize that for any particular problem, it is likely that another method will perform better than ADMM, or that some variation on ADMM will substantially improve performance.