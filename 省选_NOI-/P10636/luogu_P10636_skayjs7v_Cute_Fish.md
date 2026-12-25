首先原问题还是太难了，所以我们考虑加强一下问题，我们对 $k$ 点共线计数。

我们不妨设 $x/y$ 表示 $x$ 整除 $y$ 的结果。

结合 P1447 的话我们可以得到答案的一个形式：

$Ans = n \operatorname{C}_{m}^{k} + m \operatorname{C}_{n}^{k} + \sum_{i=1}^n \sum_{j=1}^m (n-i)(m-i)\operatorname{C}_{\gcd(i,j)-1}^{k-2}$

那我们只需要考虑这个式子：

$\sum_{i=1}^n \sum_{j=1}^m (n-i)(m-j)\operatorname{C}_{\gcd(i,j)-1}^{k-2}$

化简过程也很简单，直接用莫反套路即可：

$\sum_{d=1}^{\min(n,m)} C_{d-1}^{k-2} \sum_{i=1}^{n/d} \sum_{j=1}^{m/d} [\gcd(i,j)=1] (n-di)(m-dj)$

这里设后面一坨为 $S(d,n,m)$ 后继续化简：

$S(d,n,m)=\sum_{i=1}^{n} \sum_{j=1}^{m} \sum_{t|i,t|j} \mu (t) (n-di)(m-dj)$

$S(d,n,m)=\sum_{t=1}^{\min(n,m)} \mu(t) \sum_{i=1}^{n/td} (n-dti) \sum_{j=1}^{m/td} (m-dtj)$

化简完后直接带回原式，令 $T=dt$。

$\sum_{T=1}^{\min(n,m)} \sum_{d|T} C_{d-1}^{k-2} \mu(T/d) \sum_{i=1}^{n/T} (n-Ti) \sum_{j=1}^{m/T} (m-Tj)$

然后就可以 $O(n\log n+\sqrt n)$ 做了。代码写的丑不放了。
