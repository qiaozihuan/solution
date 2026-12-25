# [洛谷P8314 [COCI 2021/2022 #4] Parkovi](https://www.luogu.com.cn/problem/P8314)

考虑二分答案 $\operatorname{dis}$。需要限制社区到最近公园的距离 $\leq\operatorname{dis}$，求最少要放多少公园。单调性是显然的，不妨设两个距离 $x_1<x_2$，若 $x_1$ 可以成功，$x_2$ 直接沿用 $x_1$ 的方案，必然可以成功。

贪心的策略是：对于一个节点 $u$，如果在 $u$ 放可以覆盖子树，且在 $\operatorname{fa}_u$ 放也可以覆盖 $u$ 的子树，那么一定会在 $\operatorname{fa}_u$ 或者深度更浅的祖先放。局部最优的正确性是显然的，因为在祖先放可以覆盖的节点一定不会少于在 $u$ 放的。

贪心考虑的过程是：自叶子向根，能不放就不放。检查在父亲放是否能覆盖子树，如果不能就在自己放。因此从根开始 $\operatorname{DFS}$，合并所有子树。合并时，子树之前也可以互相贡献。因此我们对于每个节点 $u$ 维护两个值：$\operatorname{low}_u$ 表示 $u$ 子树内最近的公园到 $u$ 的距离（若没有，则设为 $+\infty$）；$\operatorname{deep}_u$ 表示 $u$ 子树内未被覆盖的点到 $u$ 的最大距离（初始为 $0$，因为 $u$ 本身就没有被覆盖）。

那么，$\operatorname{deep}_u$ 对应点一定可以被 $\operatorname{low}_u$ 对应点或 $u$ 及其祖先覆盖。如果 $\operatorname{deep}_u+\operatorname{low}_u>\operatorname{dis}$，则必须由 $u$ 及其祖先覆盖。令 $\operatorname{tofa}_u$ 表示 $u$ 到 $\operatorname{fa}_u$ 的边的长度，则当 $\operatorname{tofa}_u+\operatorname{deep}_u>\operatorname{dis}$ 时，必须在 $u$ 放一个公园。

接下来是转移细节。后序遍历整棵树，合并时更新 $\operatorname{low}_u$ 和 $\operatorname{deep}_u$。对于每个儿子 $v$ 和对应边权 $w$，转移式如下：

$$
\operatorname{low}_u\xleftarrow{\min}\operatorname{low}_v+w
$$

$$
\operatorname{deep}_u\xleftarrow{\max}\operatorname{deep}_v+w
$$

合并完所有儿子后，计算子树之间的覆盖情况。若 $\operatorname{low}_u+\operatorname{deep}_u\leq\operatorname{dis}$，则整棵子树的所有节点均已被覆盖，需要更新 $\operatorname{deep}_u\leftarrow-\infty$。

最后决定是否在 $\operatorname{u}$ 建公园，即

$$
\operatorname{tofa}_u+\operatorname{deep}_u>\operatorname{dis}
$$

是否成立。需要注意的是，在 $\operatorname{u}$ 建公园后需要更新，即 $\operatorname{low}_u\leftarrow 0$，$\operatorname{deep}_u\leftarrow-\infty$。

最终，对于根节点 $\operatorname{root}$ 需要特殊处理。因为它没有父亲，所以当 $\operatorname{deep}_{\operatorname{root}}\neq-\infty$ 时，必须在根建公园。

在计算公园个数时，顺便记录在哪里建了公园。最终答案中，如果建的公园数量小于 $k$，任意选择没有建公园的节点即可。
