:::epigraph[——蒋校长(jkx)]
我不明白为什么这么多人都觉得这题是 ad-hoc
:::

提供一个非常好写，不用换根的做法。

开题，一眼一个点分治 $O(n\log^2 n)$ 做法，极其难写不说，$n=10^6$ 没有任何通过的可能，于是来考虑推一下式子。

先将不等式两边同乘 $2n$ 得到 $2\sum_{i=1}^n f(i,u,v) \ge n\times dis(u,v)+2nk$

钦定以 $1$ 为根，设 $w_x$ 为 $(x,fa)$ 这条边的边权，我们先来用 $w_x$ 表示一下 $\sum_{i=1}^n f(i,u,v)$：

$$
\begin{aligned}
\sum_{i=1}^n f(i,u,v)
&=
\sum_{i\in path[u,\operatorname{lca(u,v)})} w_i \times siz_i+
\sum_{i\in path(\operatorname{lca(u,v)},v]} w_i \times (n-siz_i)
\end{aligned}
$$

注意路径用的是一边开的区间，表示这两段路径都是不含 $\operatorname{lca(u,v)}$ 的，我们相当于是对于每一条路径上的边都计算了他的贡献，这是比较套路的**拆贡献**。

同时不难发现 $dist(u,v)=\sum_{i\in path[u,v]} w_i$，代入原式可得：

$$
2\sum_{i=1}^n f(i,u,v) \ge n\times dis(u,v)+2nk \\
2\sum_{i\in path[u,\operatorname{lca(u,v)})} w_i \times siz_i+
2\sum_{i\in path(\operatorname{lca(u,v)},v]} w_i \times (n-siz_i) \ge n \sum_{i\in path[u,v]} w_i+2nk \\
\sum_{i\in path[u,\operatorname{lca(u,v)})} w_i \times (2siz_i-n)+
\sum_{i\in path(\operatorname{lca(u,v)},v]} w_i \times (n-2siz_i) \ge 2nk \\
$$

这个时候我们就觉得有点意思了，上升段和下降段符号是完全相反的。

设 $f_i=\sum_{j\in path[i,1)} w_j\times (2siz_j-n)$，其实我们上面的式子等价于：

$$
f_u-f_v \ge 2nk
$$

因为 $path[\operatorname{lca(u,v)},1]$ 这一段上边全的贡献全部正负抵消掉了。

于是直接求出 $f$，然后排序计算答案即可，瓶颈完全在于排序。
