## 1. Gradient-based approach

### 1.1 Newton's method（牛顿法）

### 1.2 Quasi-Newton method（拟牛顿法）

### 1.3 BFGS

### 1.4 L-BFGS

### 1.5 L-BFGS-B

### 1.6 Nesterov
Many machine learning algorithms have the objective function in this form:
$$
\min_{\mathbf{w}}\; J(\mathbf{w}) = L_{emp}(\mathbf{w}) + \lambda \Omega(\mathbf{w})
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
## 2. Direct method

### 2.1 Nelder-Mead

### 2.2 