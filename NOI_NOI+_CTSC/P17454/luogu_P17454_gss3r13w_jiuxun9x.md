任意函数都可以看成一张函数图：每个点出度恰为 $1$，因此每个弱连通块由一个有向环和若干棵指向环的树组成。

若 $x$ 不在环上，则不断迭代 $f$ 后不可能回到自身；若 $x$ 位于长度为 $d$ 的环上，则 $f^k(x)=x\iff d\mid k$。因此，$k$ 阶迭代不动点恰为所有长度整除 $k$ 的环上的点。

设这些点的集合为 $P$，$|P|=p$。先从 $n$ 个点中选出 $P$。由于 $P$ 中所有点都在合法环上，$f$ 在 $P$ 上的限制是一个所有循环长度均整除 $k$ 的置换。

定义

$$
A(x)=\exp\left(\sum_{d\mid k}\frac{x^d}{d}\right)=\sum_{i\ge 0}a_i x^i.
$$

则 $i!a_i$ 等于 $i$ 个有标号元素上，所有循环长度均整除 $k$ 的置换数。

对 $A(x)$ 求导：

$$
A'(x)=A(x)\sum_{d\mid k}x^{d-1}.
$$

比较 $x^{i-1}$ 的系数，得到

$$
a_0=1,\qquad
a_i=\frac{1}{i}\sum_{\substack{d\mid k\\d\le i}}a_{i-d}.
$$

令 $m=n-p$。固定 $P$ 后，剩余点的像仍可任取 $1,2,\dots,n$；唯一禁止的是这些点内部出现长度整除 $k$ 的环，否则会产生新的 $k$ 阶迭代不动点。

对这些坏环做容斥。若钦定若干互不相交的坏环，共占用 $r$ 个点，则其余 $m-r$ 个点仍各有 $n$ 种像。长度为 $d$ 的有向环在指数生成函数中的贡献为 $x^d/d$。

故

$$
B(x)
=\exp(nx)\exp\left(-\sum_{d\mid k}\frac{x^d}{d}\right)
=\exp\left(nx-\sum_{d\mid k}\frac{x^d}{d}\right)
=\sum_{i\ge 0}b_i x^i.
$$

于是 $i!b_i$ 即为指定的 $i$ 个剩余点中，不出现长度整除 $k$ 的内部环的方案数。

对 $B(x)$ 求导：

$$
B'(x)
=B(x)\left(n-\sum_{d\mid k}x^{d-1}\right).
$$

比较 $x^{i-1}$ 的系数，得到

$$
b_0=1,\qquad
b_i=\frac{1}{i}\left(nb_{i-1}-\sum_{\substack{d\mid k\\d\le i}}b_{i-d}\right).
$$

因此答案为

$$
\binom{n}{p}p!a_p(n-p)!b_{n-p}
=n!a_pb_{n-p}.
$$

设 $\tau(k)$ 为 $k$ 的约数个数。枚举 $k$ 的所有约数后，两组递推总时间复杂度为 $O(n\tau(k))$，空间复杂度为 $O(n)$。
