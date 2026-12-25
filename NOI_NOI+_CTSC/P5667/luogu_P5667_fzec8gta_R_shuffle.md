首先需要知道多项式。可以通过拉格朗日插值法得到：
$$
f(x)=\sum\limits_{i=0}^nf(i)\prod\limits_{j\neq i}\frac{x-j}{i-j}
$$
然后考虑 $f(m+x)$（$x\in[0,n]$），可以得到
$$
f(m+x)=\sum\limits_{i=0}^nf(i)\prod_{j\neq  i}\frac{m+x-j}{i-j}
$$
然后由于值域是连续的，后面的式子可以用阶乘的形式表示：
$$
f(m+x)=\sum\limits_{i=0}^n\frac{(m+x)!}{(m+x-n-1)!}\frac{1}{(-1)^{n-i}(m+x-i)i!(n-i)!}
$$
然后考虑两个多项式 $u,v$，其中 $u(x)=\sum\limits_{i=0}^n\frac{f(i)}{(-1)^{n-i}i!(n-i)!}x^i$，$v(x)=\sum\limits_{i=0}^n\frac1{(m+n-i)}x^i$。

则有 $(u\ast v)(x)=\sum\limits_{i=0}^n\frac{f(i)}{(-1)^{n-i}i!(n-i)!(m-n+x-i)}$。

然后就可以得到 $f(m+x)=(u\ast v)(n+x)\prod\limits_{i=m+x-n}^{m+x}i$

然后就可以 NTT 计算了。

时间复杂度显然是单 $\log$ 的。
