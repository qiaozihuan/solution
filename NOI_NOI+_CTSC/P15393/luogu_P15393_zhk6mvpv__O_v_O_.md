笑点解析：这是 NOIP 模拟赛 T3。

你要先会 FWT，假如你打个 FWT 板子上去次数是 $n\times 2^n$，这个时候所有的刚好都是原来的 $2^n$ 倍。因此直接找到第一个非 $\boldsymbol{0}$ 即可。

回归 FWT 本质，$\operatorname{FWT}([A_0,A_1])=[\operatorname{FWT}(A_0)+\operatorname{FWT}(A_1),\operatorname{FWT}(A_0)-\operatorname{FWT}(A_1)]$，所以我们能够建立出一棵类似线段树的结构，只需要用 $2n$ 次即可求出一个点的 FWT 值。

考虑拓展，很显然我们可以在这棵线段树上递归。假如到了区间 $[l,r]$：

- 搞出左右儿子的区间，即令 $mid=\frac{l+r}2$，$[l,mid],[mid+1,r]$。
- 若 $p\le mid$，那么花费 $\frac{l+r}2$ 的代价算出左儿子区间的 FWT 值，往左边递归。
- 否则，只算出右儿子的 FWT 值，先看右边有没有，假如有就成了。否则先看左儿子的 FWT 值是否是全 $\boldsymbol{0}$，这个可以通过判断 $\operatorname{FWT}(A_0)_{l+i}\neq \operatorname{FWT}(A_1)_{mid+i}$ 来解决而不消耗加法。假如不是全 $0$ 那么往左儿子递归。

证明一下正确性，最坏情况下显然 $p=2^n-1$ 且最左边只有一个 $\boldsymbol{0}$，那么每次：

- 往右边，此时次数为 $\sum_{i=0}^{n-1} 2^i=2^n-1$。
- 往左边，那么次数会递归下去，总次数就是 $\sum_{i=0}^n 2^i=2^n+1$，因此没有超限。
