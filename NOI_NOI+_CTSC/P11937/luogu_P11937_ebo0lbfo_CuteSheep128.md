类 NOI2026D1T2，放在了模拟赛的 T2 的位置。

考虑策略只有两种，直接走到 $(n,m)$，或者走到一个最近的白格，不断地尝试传送，一直到某个白格点集 $S$，这些走黑格到 $(n,m)$。

考虑求出每个白格只走黑格到 $(n,m)$ 的最短距离 $f_x$，再次进行传送的最小时间 $g_x$。

记白格点集为 $U$，那么我们要合理制定 $S$，使得：

$$ans=\frac{1}{\lvert U\rvert}(\sum_{i\notin S}(g_i+ans)+\sum_{i\in S}f_i)$$

$ans$ 最小化。简单计算得到：

$$ ans=\frac{1}{\lvert S\rvert}(\sum_{i\notin S}g_i+\sum_{i\in S}f_i)$$

好的枚举 $\lvert S\rvert$ 的大小，进行一个贪心选择即可。

做完了。
