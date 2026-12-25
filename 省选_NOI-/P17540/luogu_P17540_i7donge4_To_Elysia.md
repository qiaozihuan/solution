先说全排列的方案数是 $\frac{(\sum c_i)!}{\prod c_i!}$。

如果只有一种数，毫无疑问输出 $1$。

如果存在某种数只出现了 $1$ 次，那么以它为开头的重排是没有对应的合法子区间的，权值为 $0$，方案数就是枚举出现次数为 $1$ 的数作为开头剩下的数全排。

否则，存在以下构造方法：先任选一类数排开，把其它数全部塞到第一个和第二个数中间，例如 $1,2,3,4,2,1,1,1,1$，此时权值为 $1$。至于方案数就是开头两个数唯一存在的方案数。

考虑枚举前两位 $i,j$。如果 $i\ne j$，那么先把除了前两位和 $j$ 之外的 $n-1-c_j$ 个数随便排列，此时剩下 $c_j-1$ 个数不可以放在 $i$ 后面，于是把 $i$ 和后面的数合起来，如果不存在就直接删掉，剩下 $n-c_i-1$ 个位置中选择 $c_j-1$ 位放 $j$。如果 $i=j$，还是先把剩下的 $n-c_i$ 个数随便排列，因为任意两个 $i$ 不能相邻，所以在 $n-c_i$ 个缝中选 $c_i-2$ 个。再转化一下。
$$\begin{align*}
ans&=\sum_{i}\left(\sum_{i\ne j}\frac{(n-1-c_j)!\binom{n-c_i-1}{c_j-1}}{(c_i-1)!\prod_{t\ne i,t\ne j}c_t!}+\frac{(n-c_i)!\binom{n-c_i}{c_i-2}}{\prod_{t\ne i}c_t!}\right)\\
&=\frac{1}{\prod c_t!}\sum_{i}\left(\sum_{i\ne j}\frac{(n-1-c_j)!(n-c_i-1)!c_i!c_j!}{(c_i-1)!(c_j-1)!(n-c_i-c_j)!}+(n-c_i)!\binom{n-c_i}{c_i-2}c_i!\right)\\
&=\frac{1}{\prod c_t!}\sum_{i}\left(\sum_{i\ne j}\frac{(n-1-c_j)!(n-c_i-1)!c_ic_j}{(n-c_i-c_j)!}+(n-c_i)!\binom{n-c_i}{c_i-2}c_i!\right)\\
\end{align*}$$

那我们就做完了！什么你说式子是 $\mathcal O(n^2)$ 的？注意到 $n$ 是 $\sum_i c_i$，所以 $c_i$ 最多只有 $\sqrt n$ 种，否则总和一定超过 $n$。而上面的式子只和 $c_i$ 有关和 $i$ 无关，所以可以记忆化，复杂度 $\mathcal O(k\sqrt n)$。
