首先断环为链，那么我们需要对 $n$ 个序列 dp。

考虑设 $f_{i,k}$ 表示到第 $i$ 个位置，建了 $k$ 个谷仓的最小移动距离，那么有转移：

$$f_{i,k} = \min \{ f_{j,k-1} + w(l,r)\}$$

其中 $w(l,r) = \sum \limits_{i=l}^r a_i(i-l)$，$w(l,r)$ 容易通过预处理前缀和 $O(1)$ 计算，那么上述 dp 就是 $O(n^3k)$ 的，无法通过，考虑优化。

我们猜测 $w(l,r)$ 满足四边形不等式，考虑证明，即 $w(l,r)$ 需满足：

$$w(l,r+1) + w(l-1,r) \le w(l-1,r+1) + w(l,r)$$

$$\sum \limits_{i=l}^{r+1} a_i(i-l) + \sum \limits_{i=l-1}^r a_i(i-l+1) - \sum \limits_{i=l-1}^{r+1} a_i(i-l+1) - \sum \limits_{i=l}^r a_i(i-l) \le 0$$

化简可得：

$$a_{r+1}(r+1-l) - a_{r+1}(r+1-l+1) = -a_{r+1} \le 0$$

因此原式满足四边形不等式，所以转移具有决策单调性，决策单调性分治即可，复杂度 $O(n^2k\log n)$。

[Submission](https://www.luogu.com.cn/record/241202468)
