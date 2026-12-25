由“数三角形”一题的结论可得，答案为 $m\times C_n^3+n\times C_m^3+2\displaystyle \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)(\gcd(i,j)-1)$。考虑快速计算 $\displaystyle \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)(\gcd(i,j)-1)$。

最大公因数减一比较难搞，先拆开！

$\displaystyle \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)(\gcd(i,j)-1)$

$=\displaystyle \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\gcd(i,j)-\displaystyle \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)$。

计算被减数：

$\displaystyle \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)$

$=\displaystyle \sum_{i=0}^{n-1}\sum_{j=1}^{m-1}ij$

$=\displaystyle \frac{nm(n-1)(m-1)}{4}$。

前面这个式子有单独的 $\gcd$，可以考虑欧拉反演：

$\displaystyle \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\gcd(i,j)$

$=\displaystyle \sum_{i=1}^n\sum_{j=1}^m(n-i)(m-j)\sum_{d|(i,j)}\phi(d)$

$=\displaystyle \sum_{d=1}^{\min(n,m)}\phi(d)\sum_{i=1}^{\lfloor\frac{n}{d}\rfloor}\sum_{j=1}^{\lfloor\frac{m}{d}\rfloor}(n-id)(m-jd)$

$=\displaystyle \sum_{d=1}^{\min(n,m)}\phi(d)\sum_{i=1}^{\lfloor\frac{n}{d}\rfloor}(n-id)\sum_{j=1}^{\lfloor\frac{m}{d}\rfloor}(m-jd)$

$=\displaystyle \sum_{d=1}^{\min(n,m)}\phi(d)\frac{\lfloor\frac{n}{d}\rfloor\lfloor\frac{m}{d}\rfloor(2n-d-d\lfloor\frac{n}{d}\rfloor)(2n-d-d\lfloor\frac{m}{d}\rfloor)}{4}$。

然后线性预处理一下 $\phi$ 函数就做完了。
