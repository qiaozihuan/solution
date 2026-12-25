这题难度真的有黑吗（

先求出一个点失败后会跳到哪里，随便求。笔者用的扫描线 + multiset。设 $x$ 失败后会从 $L(x)$ 开始学习。

设 $f(x)$ 为 $x$ 学习成功的期望，即从 $x$ 跳到 $x+1$ 的期望步数。转移为

$$
f(x)=P_x+(1-P_x)\left(1+\sum_{L(x)\leq y{\color{red}\leq} x} f(y)\right)
$$

化简后得到
$$
f(x)=\frac{1}{P_x}+\frac{1-P_x}{P_x}\sum_{L(x)\leq y {\color{red}{<}} x}f(y)
$$

直接按这个做不知道如何下手，观察一点性质：

如果将 $[L(x), x]$ 看作一段区间，那么这 $n$ 个区间要么包含，要么不交。

证明：如果存在 $L(x) < L(y) < x < y$，则 $x$ 能够取到 $L(y)$。

那么按包含关系建树，发现 $\sum f(y)$ 实际上就是不包括自身的子树和。设 $g(x)$ 为 $x$ 子树内的 $f$ 之和，转移为：

$$f(x)=\frac{1}{P_x}+\frac{1-P_x}{P_x}\sum_{y\in son(x)}g(y)$$

$$
g(x)=f(x)+\sum_{y\in son(x)}g(y)
$$

为了方便，我们建一个虚点 $n+1$，且 $P_{n+1}=1$，$L(n+1)=1$。那么答案为 $g(n+1)-1$。

这看起来就很 DDP，将 $g(x)$ 转移中的 $f(x)$ 替换掉得到：

$$
g(x)=\frac{1}{P_x}\left(1+\sum_{y\in son(x)}g(y)\right)
$$

至此就可以直接 DDP 了。复杂度 $O(n\log^2n)$，[code](https://www.luogu.com.cn/paste/qw1y3ibd)。可以用全局平衡二叉树优化到 $O(n\log n)$ 但没必要。
