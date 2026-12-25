**[题目传送门](https://www.luogu.com.cn/problem/P6074)**

> - 给出一棵 $n$ 个点的树，点 $i$ 有点权 $a_i,b_i$，求一条边数为 $m$ 的路径 $P$，使得 $\frac{\sum_{u\in P}a_u}{\sum_{u\in P}b_u}$ 最小。
>
> - $n\le 2\times 10^5$。

看到这个形式考虑分数规划，二分检查分式的值能否 $\le mid$，不等式变形一下变成 $\sum_{u\in P}(a_u-b_u\cdot mid) \le 0$。记点权 $val_u=a_u-b_u\cdot mid$。只需要检查点权和最小的路径的点权和是否 $\le 0$ 即可。

求边数为 $m$ 且点权和最小的路径，套点分治模板即可。需要卡常，可以参考[代码](https://www.luogu.com.cn/paste/aubob6uf)。

时间复杂度为 $\mathcal{O}(n\log n\cdot \log |V|)$，空间复杂度为 $\mathcal{O}(n)$。
