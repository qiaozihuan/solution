题目链接：<https://www.luogu.com.cn/problem/P5409>。

---

第一类斯特林数 $\displaystyle{n\brack k}$ 定义为将一个 $n$ 个不同点的图划分成 $k$ 个有向环的方案数，当 $0\le n<k$ 时，补充定义 $\displaystyle{n\brack k}=0,{n\brack 0}=[n=0]$。

例如 $\displaystyle{3\brack 2}=6$，因为三个自环算一种方案，一个孤立点，两个点一个环算三种方案（三个点都可以成为孤立点），三个点一个环算两种方案（有正向反向两种环）。

---

首先你需要知道幂级数 $\ln(1+x)=\displaystyle\sum_{k=1}^{\infty}\dfrac{(-1)^{k-1}x^k}{k}=x-\dfrac{x^2}{2}+\dfrac{x^3}{3}-\dfrac{x^4}{4}+\cdots$，那么就有 $-\ln(1-x)=\displaystyle\sum_{k=1}^{\infty}\dfrac{x^k}{k}=x+\dfrac{x^2}{2}+\dfrac{x^3}{3}+\cdots$。

接下来我们考虑同一列第一类斯特林数的指数生成函数，$F(x)=\displaystyle\sum_{n=0}^{\infty}{n\brack k}\dfrac{x^n}{n!}$，拎出其中的 $p$ 次项系数 $\dfrac{\displaystyle{p\brack k}}{p!}$，我们考虑第一类斯特林数的组合意义。

第一类斯特林数 $\displaystyle{p\brack k}$ 表示 $p$ 个点划分成 $k$ 个有向环的划分数，我们可以枚举这 $k$ 个有向环分别包含了多少个点，记为 $i_1,i_2,\cdots,i_k$。考虑其中一个有向环，它包含 $c$ 个点，容易发现这个有向环有 $(c-1)!$ 种排列方式，因为我们可以随便找一个点作起点，下一个点的方案数为 $(c-1)$，再下一个点不能经过前两个点，方案数为 $(c-2)$，以此类推，最后一个点只能回到起点方案数为 $1$，所以总方案数就是将它们乘起来为 $(c-1)!$。那我们就有了第一类斯特林数的另一种计算方式：
$$
{p\brack k}=\dfrac{1}{k!}\sum_{i_1+i_2+\cdots+i_k=p}[i_1,i_2,\cdots,i_k\ge 1]{p\choose i_1,i_2,\cdots,i_k}(i_1-1)!(i_2-1)!\cdots(i_k-1)!
$$

上面除以一个 $k!$ 是因为再求和中 $i_1,i_2,\cdots,i_k$ 的顺序有影响，会重复计算，而第一类斯特林数不会，所以要除以 $k$ 元不同排列数，即 $k!$。我们再将上式组合数展开得：
$$
\dfrac{\displaystyle{p\brack k}}{p!}=\dfrac{1}{k!}\sum_{i_1+i_2+\cdots+i_k=p}[i_1,i_2,\cdots,i_k\ge 1]\dfrac{1}{i_1i_2\cdots i_k}
$$

有没有发现这个和式很像 $(-\ln(1-x))^k$，其实将幂级数展开一下就得到了 $\displaystyle\sum_{i_1+i_2+\cdots+i_k=p}[i_1,i_2,\cdots,i_k\ge 1]\dfrac{1}{i_1i_2\cdots i_k}$。

所以我们又有了一个结论，就是：
$$
F(x)=\sum_{n=0}^{\infty}{n\brack k}\dfrac{x^n}{n!}=\dfrac{(-\ln(1-x))^k}{k!}
$$

（其实这里 $(-\ln(1-x))^k$ 已经变成一个帮助化简的记号了）

有了这个结论，我们就可以快速求出第一类斯特林数的指数生成函数。我们可以运用多项式快速幂做到 $\mathcal{O}(n\log n)$ 的时间复杂度（其实倍增写虽然时间复杂度是 $\mathcal{O}(n\log n\log k)$，但是常数可能更小更快），这样求出 $F(x)$，我们就可以对比系数求出 $\displaystyle{0\brack k},{1\brack k},\cdots,{n\brack k}$ 了。
