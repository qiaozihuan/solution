## [P17818 gcd sum?](https://www.luogu.com.cn/problem/P17818)

数据结构和数论的杂交题，还是有点厉害的。

首先可以简单差分成求 $4$ 个 $\sum_{i=1}^{n}\sum_{j=1}^{m}\gcd(i,j)$，然后就是如下式子：

$$\sum_{i=1}^{n}\sum_{j=1}^{m}\gcd(i,j)=\sum_{d=1}^{\min(n,m)}\sum_{k\mid d}\frac{\mu(k)d}{k}\left\lfloor\frac{n}{d}\right\rfloor\left\lfloor\frac{m}{d}\right\rfloor$$

如果不会推建议先自行学习莫比乌斯反演。

**下文中的 $q$ 都代表着原题中 $q$ 的四倍。由于本题对代码常数十分苛刻，所以我们视作 $n$ 和 $q$ 不同阶。**

设 $f(d)=\sum_{k\mid d}\frac{\mu(k)d}{k}$，我们实际上要求的是：

$$\sum_{d=1}^{\min(n,m)}f(d)\left\lfloor\frac{n}{d}\right\rfloor\left\lfloor\frac{m}{d}\right\rfloor$$

这个式子有个非常经典的整除分块做法，但出题人把这个拥有巨大常数 $\operatorname{O}(q\sqrt{n})$ 做法卡掉了，考虑优化。

先推式子，将 $\left\lfloor\frac{n}{d}\right\rfloor$ 拆贡献，有原式等于：

$$\sum_{i=1}^{n}\sum_{d\mid i}f(d)\left\lfloor\frac{m}{d}\right\rfloor$$

整除分块已经告诉了我们这个题应该是要带根号的，所以考虑根号分治一下。设阀值为 $B$，对于 $i\le B$ 直接暴力即可，而 $i>B$ 的部分需要重点考虑。 

令 $a_i=\sum_{d\mid i}f(d)\left\lfloor\frac{m}{d}\right\rfloor$，将询问离线，按照 $n$ 从小到大排序，于是我们的求和等价于对所有 $n$ 动态维护 $a$ 前 $m$ 个位置的和。

我们考虑让 $n\rightarrow n+1$ 的时候有那些位置的贡献产生了变化。对于 $n+1$ 的因数 $d$ 而言，$\left\lfloor\frac{n}{d}\right\rfloor$ 与 $\left\lfloor\frac{n+1}{d}\right\rfloor$ 不相等，所以会产生额外贡献，需要修改。因此枚举 $n+1$ 的因数 $d$，然后对于 $a$ 中 $d$ 的所有倍数（即 $d,2d,3d$ 等）位置进行修改即可动态维护出 $a$ 每个位置的值。

先考虑计算一下复杂度，修改次数为 $\sum_{i=B+1}^{n}\left\lfloor\frac{m}{i}\right\rfloor^2$，而这个东西大概是 $\operatorname{O}(\frac{n^2}{B})$ 的。

::::info[询问了 ```gpt``` 大人后得到的证明]

**下令 $n=m$。**

因为：

$$\left\lfloor\frac{m}{i}\right\rfloor^2=\frac{m^2}{i^2}+\operatorname{O}(\frac{m}{i})$$

于是有：

$$ \begin{aligned} S &=m^2\sum_{i=B+1}^{N}\frac1{i^2} +O\left(m\sum_{i=B+1}^{N}\frac1i\right)\\\ &=m^2\int_B^N\frac1{x^2}\ dx +O\left(\frac{m^2}{B^2}+m\ln\frac NB\right). \end{aligned} $$

计算积分：

$$\int_B^N\frac1{x^2}\ dx =\frac1B-\frac1N. $$

所以得到

$$\boxed{ S=\frac{m^2}{B}-\frac{m^2}{N} +O\left(\frac{m^2}{B^2}+m\ln\frac NB\right) } $$

::::

那么我们现在就是需要对 $a$ 数组做 $\frac{n^2}{B}$ 次单点修改和 $q$ 次查询前缀和。直接对 $a$ 分块可以做到 $\operatorname{O}(1)$ 修改 $\operatorname{O}(\frac{n}{B}+B)$ 查询，但这还是太慢了，还需要优化。

不难发现其实对 $a$ 分块后我们可以很方便的维护出前若干个块的值之和。具体方法是每次 $n\rightarrow n+1$ 后先在分块上修改 $a$ 的值，然后遍历一遍所有块，累加求出**前若干个整块的和**是多少。统计出了前若干块的前缀和之后就只需要处理散块和了，可以做到单次询问 $\operatorname{O}(B)$。这样的总复杂度会多加上一个 $\frac{n^2}{B}$，但由于 $n<q$，所以更快。

因此整个题的复杂度就是 $\operatorname{O}(qB+\frac{n^2}{B})$，取 $B=\sqrt{\frac{n^2}{q}}$ 可以得到总时间复杂度为 $\operatorname{O}(n\sqrt q)$。

代码就不放了，本人人傻常数大卡了半天也要在本地跑 2s，最后还是交的 ```gpt``` 帮忙卡常的代码才过的。

其实这个思路应该还可以拓展到更多更厉害的 $\gcd$ 相关求和问题的，比如套个输入的函数之类的。单纯的只是为了卡常还是有点屈才了。。。
