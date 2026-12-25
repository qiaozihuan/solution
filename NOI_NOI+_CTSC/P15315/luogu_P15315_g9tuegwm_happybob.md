对于类似这种一个区间合法任意子区间也合法的最小划分结构，容易知道最优策略是每次取一个最长的可行前缀删掉。现在考虑怎么维护在末尾加入，判定合法性。

误差不超过 $\varepsilon$ 看作 $f(x_i)\in[i-\varepsilon,i+\varepsilon]$。记 $l_i=i-\varepsilon,r_i=i+\varepsilon$，设一次函数 $y=kx+b$，那么有 $kx_i+b \geq l_i$ 以及 $kx_i+b \leq r_i$，只要符合所有限制即合法。看成 $b$ 的式子我们有 $b \geq l_i-kx_i$ 以及 $b \leq r_i-kx_i$。确定 $k$ 后要求 $(l_i-kx_i)_{\max} \leq (r_i-kx_i)_{\min}$。也就是对于任意 $i \neq j$ 总有 $l_i-kx_i \leq r_j - kx_j$，那么有 $k(x_i-x_j) \geq l_i-r_j$，如果 $i>j$ 那么我们有 $k \geq \dfrac{l_i-r_j}{x_i-x_j}$，否则我们有 $k \leq \dfrac{l_i-r_j}{x_i-x_j}$。也就是我们要求出满足 $i>j$ 的最大的 $\dfrac{l_i-r_j}{x_i-x_j}$ 以及 $i>j$ 的最小的 $\dfrac{r_i-l_j}{x_i-x_j}$。

末尾加入时新的 $i$ 只有可能为这个位置，要求所有 $j < i$ 的上述式子的最小最大值，分别看作 $(x_j,r_j)$ 和 $(x_j,l_j)$，相当于询问到 $(x_i,l_i)$ 或 $(x_i,r_i)$ 的斜率的最大和最小值，这样的最优点都在凸包上，查询在凸包上二分即可。复杂度 $O(n \log n)$。
