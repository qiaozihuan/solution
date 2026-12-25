分两种情况 $a=1$ 和 $a \ne1$，前者就是 [The Sum of the k-th Powers](https://www.luogu.com.cn/problem/CF622F)。

好的我们来看后半段，考虑我们用扰动法太简单了，来整点不简单的，考虑有限微积分，定义 $u(x)=\frac{a^x}{(a-1)}$，$v(x)=x^k$，那么我们发现 $\Delta u(x)=a^x$，然后分部求和就行了。

$$\sum a^xx^k\delta x=\frac{1}{a-1}a^xx^k-\sum(\frac{1}{a-1}a^{x+1})((x+1)^k-x^k)\delta x$$

然后二项式定理展开：

$$\frac{1}{a-1}a^xx^k-\frac{a}{a-1}\sum(a^{x})(\sum_{i=0}^{k-1}\binom kix^i)\delta x$$

$$\frac{1}{a-1}a^xx^k-\frac{a}{a-1}\sum_{i=0}^{k-1}\binom ki\sum(a^{x})x^i\delta x$$

然后把上下界加上：

$$\sum^{n+1}_1 a^xx^k\delta x=\frac{1}{a-1}a^xx^k-\frac{a}{a-1}\sum_{i=0}^{k-1}\binom ki\sum^{n+1}_1(a^{x})x^i\delta x$$

然后我们得到：

$$S_k=\frac{1}{a-1}a^xx^k-\frac{a}{a-1}\sum_{i=0}^{k-1}\binom kiS_i$$

然后递推就行了。
