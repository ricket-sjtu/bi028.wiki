## 判别分析
判别分析是判别个体所属群体的一种统计学方法，常用的判别分析方法主要包括：
- 基于距离的判别分析方法
- 基于贝叶斯的判别分析方法
- Fisher判别分析方法（Fisher's discriminant analysis, FDA）

## 贝叶斯判别分析
- 先验概率：对分析对象的先验知识
- 通过样本分析得到后验概率分布
- 通过后验概率分布进行统计推断
实际上就是使得平均误判损失（误判概率与误判损失的加权和）ECM达到最小的过程。

### 两个总体的贝叶斯判别分析方法
```
discriminant.bayes <- function(TrnX1, TrnX2, rate=1, TstX=NULL, var.equal=FALSE) {
  #@TrnX1, TrnX2: data.frame, training set for class 1 and class 2, respectively
  #@rate = p1/p2
  #@TstX: data.frame, test set
  #@var.equal: TRUE/FALSE, the two class has equal variance
  if (is.null(TstX)) TstX <- rbind(TrnX1, TrnX2)
  if (is.vector(TstX)) TstX <- t(as.matrix(TstX))
  if (!is.matrix(TstX)) TstX <- as.matrix(TstX)
  if (!is.matrix(TrnX1)) TrnX1 <- as.matrix(TrnX1)
  if (!is.matrix(TrnX2)) TrnX2 <- as.matrix(TrnX2)
  nx <- nrow(TstX)
  blong <- matrix(rep(0, nx), nrow=1, byrow=TRUE, 
                  dimnames=list("blong", 1:nx))
  mu1 <- colMeans(TrnX1)
  mu2 <- colMeans(TrnX2)
  if (var.equal) {
    S <- var(rbind(TrnX1, TrnX2))
    beta <- 2*log(rate)
    w <- mahalanobis(TstX, mu2, S) - mahalanobis(TstX, mu1, S)
  } else {
    S1 <- var(TrnX1)
    S2 <- var(TrnX2)
    beta <- 2*log(rate) + log(det(S1)/det(S2))
    w <- mahalanobis(TstX, mu2, S2) - mahalanobis(TstX, mu1, S1)
  }
  blong <- (w <= beta) + 1
  blong
}

TrnX1<-matrix(c(24.8, 24.1, 26.6, 23.5, 25.5, 27.4, 
                -2.0, -2.4, -3.0, -1.9, -2.1, -3.1),
              ncol=2)
TrnX2<-matrix(c(22.1, 21.6, 22.0, 22.8, 22.7, 21.5, 22.1, 21.4,
               -0.7, -1.4, -0.8, -1.6, -1.5, -1.0, -1.2, -1.3),
             ncol=2)
p <- nrow(TrnX1)
q <- nrow(TrnX2)
discriminant.bayes(TrnX1, TrnX2, rate=q/p,var.equal=TRUE)
discriminant.bayes(TrnX1, TrnX2, rate=q/p)
```

### 多总体贝叶斯判别分析
```
multiclass.discriminant.bayes <- function(TrnX, TrnG, p=rep(1, length(levels(TrnG))), TstX=NULL, var.equal=FALSE) {
  if (!is.factor(TrnG)) {
    mx <- nrow(TrnX); mg <- nrow(TrnG)
    TrnX <- rbind(TrnX, TrnG)
    TrnG <- factor(rep(1:2, c(mx, mg)))
  }
  if (is.null(TstX)) TstX <- TrnX
  if (is.vector(TstX)) TstX <- as.matrix(TstX)
  else if (!is.matrix(TstX)) TstX <- as.matrix(TstX)
  if (!is.matrix(TrnX)) TrnX <- as.matrix(TrnX)

  nx <- nrow(TstX)
  blong <- matrix(rep(0, nx), nrow=1, dimnames=list("blong", 1:nx))

  g <- length(levels(TrnG))
  mu <- matrix(0, nrow=g, ncol=ncol(TrnX))
  for (i in 1:g) {
    mu[i, ] <- colMeans(TrnX[TrnG==i, ])
  }
  D <- matrix(0, nrow=g, ncol=nx)
  if (var.equal) {
    for (i in 1:g) {
      d2 <- mahalanobis(TstX, mu[i, ], var(TrnX))
      D[i,] <- d2 - 2*log(p[i])
    }
  } else {
    for (i in 1:g) {
      S <- var(TrnX[TrnG==i,])
      d2 <- mahalanobis(TstX, mu[i, ], S)
      D[i,] <- d2 - 2*log(p[i]) - log(det(S)) 
    }
  }
  for (j in 1:nx) blong[j] <- which.min(D[,j])

  blong
}

data(iris)
X<-iris[,1:4]
G<-gl(3,50)
multiclass.discriminant.bayes(X, G, var.equal=T)
multiclass.discriminant.bayes(X, G)
```