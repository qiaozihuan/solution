我们考虑如何计算 $\sum_{i=1}^n \gcd(i,k)$，一个巧妙的东西是把 $a$ 全赋值为 $1$，然后做一遍 Dirichlet 后缀和，然后 $a_i$ 变为 $a_i\times \varphi(i)$，然后 Dirichlet 前缀和。

你考虑初始 $a_i$ 对最终 $a_j$ 贡献系数是啥，就是考虑 $a_i$ 贡献给 $a_d$，$a_d$ 给回 $a_j$，满足 $d\mid\gcd(i,j)$，于是贡献就是 $\sum_{d\mid\gcd(i,j)}\varphi(d)=\gcd(i,j)$。

这个题同理，但是前一步几乎完全无法完成，因为初始 $a_i$ 系数是多少 $d\le n$，满足 $d\mid i$，此处 $i$ 取值是 $1\sim n^2$。

于是考虑做完这一步本质得到的 $a_i$ 就是 $\sum_{x=1}^n \sum_{y=1}^n [i\mid xy]$。

这咋算啊。

我们考虑判定 $x,y$ 是否是 $i$ 倍数的时候，先用 $x$ 把 $i$ 尽量消除，然后剩下再用 $y$ 弥补。 

枚举 $d\mid i$，强制要求消完恰好 $d$，于是要求 $d\mid x$，而且 $\gcd(\frac{i}{d},\frac{x}{d})=1$，$\frac{i}{d}\mid y$。

此时 $y$ 方案数是 $\lfloor\frac{n}{\frac{i}{d}}\rfloor$。

$x$ 方案数看上去不是特别好算，我们要计算形如 $\sum_{i=1}^n [\gcd(i,j)=1]$。

$\sum_{i=1}^n [\gcd(i,j)=1]=\sum_{i=1}^n\sum_{d\mid i,d\mid j}\mu(d)=\sum_{d\mid j}\mu(d)\lfloor\frac{n}{d}\rfloor$。

于是计算 $\sum_{d\mid i}\lfloor\frac{n}{\frac{i}{d}}\rfloor\sum_{g\mid\frac{j}{d}}\mu(g)\lfloor\frac{\lfloor\frac{n}{d}\rfloor}{g}\rfloor=\sum_{gd\mid i}\lfloor\frac{n}{\frac{i}{d}}\rfloor\mu(g)\lfloor\frac{n}{gd}\rfloor$。

暴力枚举，复杂度 $O(n\log^2 n)$。

事实上你可以先枚举 $d$，然后剩下的瓶颈就是 Dirichlet 前缀和，做到 $O(n\log n\log\log n)$。
