不熟悉 Burnside 引理、莫比乌斯函数、数论分块、常系数齐次线性递推的话建议先学习

先计算本质不同珠子的数量 $R$（使用 Burnside 引理、莫比乌斯反演）：
$$\begin{aligned}R&={1\over 6}(1+1+3\sum_{i=1}^a\sum_{j=1}^a[\gcd(i,j)=1]+\sum_{i=1}^a\sum_{j=1}^a\sum_{k=1}^a[\gcd(i,j,k)=1])\\&={1\over 6}(1+1+3\sum_{i=1}^a\sum_{j=1}^a\sum_{d|i,d|j}\mu(d)+\sum_{i=1}^a\sum_{j=1}^a\sum_{k=1}^a\sum_{ d|i,d|j,d|k}\mu(d))\\&={1\over 6}(1+1+\sum_{d=1}^n({\lfloor{n\over d}\rfloor}^3+{3\lfloor{n\over d}\rfloor}^2)\end{aligned}$$

可以使用数论分块在 $O(\sqrt a)$ 算出 $R$。

在不考虑旋转同构的情况下，把项链改为序列的答案：

$$g(n)=R(R-1)^{n-1}$$

在不考虑旋转同构的情况下的答案为：

$$\begin{aligned}f(n)&=(R-2)f(n-1)+(g(n-1)-f(n-1))(R-1)\\&=g(n)-f(n-1)\\&=R(R-1)^{n-1}-f(n-1)\\&=R(R-1)^{n-1}-(R-1)f(n-1)+(R-2)f(n-1)\\&=R(R-1)^{n-1}-R(R-1)^{n-1}+(R-1)f(n-2)+(R-2)f(n-1)\\&=(R-1)f(n-2)+(R-2)f(n-1)\end{aligned}$$

列出特征方程：

$$x^2-(R-2)x-(R-1)=0$$

解得：

$$x=-1\text{ 或 }R-1$$

因此：

$$\begin{aligned}f(n)&=a(-1)^n+b(R-1)^n\\&=(R-1)(-1)^n+(R-1)^n\end{aligned}$$

$f$ 可使用 $O(\sqrt n)$ 预处理，$O(1)$ 查询得到。

最后再套一次 Burnside 引理，答案就是：

$$\begin{aligned}ans&={1\over n}\sum_{i=0}^{n-1}f(\gcd(n,i))\\&={1\over n}\sum_{d|n}f(d)\varphi({n\over d})\end{aligned}$$

注意到要求的 $\varphi$ 全部是 $n$ 的因数，好求。

总时间复杂度 $O(\sqrt a+\sqrt n)$。
