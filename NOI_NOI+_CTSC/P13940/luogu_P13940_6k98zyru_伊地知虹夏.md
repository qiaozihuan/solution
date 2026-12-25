定义多元生成函数 $F(x_1,x_2,\cdots)$，对于一个 $n = \prod\limits_{i=1} p_i^{k_i}$，其在 $F$ 上的系数定义为 $\left[\prod\limits_{i=1} x_i^{k_i}\right]F(x_1,x_2,\cdots)$。容易发现 $FG$ 就是 $F$ 和 $G$ 的 dirichlet 卷积。

我们要求 $F^k=G$ 的 $F$，对于这种问题，我们常见的做法是求导。而对于多元生成函数，我们有类似的导函数 Euler 算子，即 $\Theta F = \sum\limits_{i} x_i\frac{\partial}{\partial x_i}F$。我们定义的 Euler 和普通一元函数求导法则是差不多的。

有 $\Theta G=kF^{k-1}\Theta F$，两边同乘一个 $F$ 得：$F\Theta G=kG\Theta F$。展开对比系数得：

$$f_n=\dfrac{\sum_{d>1,d\mid n} \left(\mathrm c(d) - k\mathrm c(\frac{n}{d})\right)g_df_{\frac{n}{d}}}{k\mathrm c(n)}$$

其中 $\mathrm c(n)$ 表示 $n$ 的多元生成函数上的指数和，直接递推即可做到 $\mathcal O(n\log n)$。
