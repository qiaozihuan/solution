树剖练习题。

---

#### 1

给你一颗边权树。树上两点距离定义为简单路径边权和。

点 $i$ 有点权 $a_i$。初始均为 $0$。

每次操作是二元组 $(x,y)$。表示 $\forall i \in \operatorname{subtree(x)},a_i \gets a_i+\operatorname{dis}(i,y)$。

每次查询 $\sum_{i \in \operatorname{subtree(x)}}a_i$。

$1 \le n,q \le 5 \times 10^5$。

#### 2

考虑修改。

如果 $y$ 等于 $x$ 或者在 $x$ 子树外。则 $a_i \gets a_i+dep_i-dep_x+\operatorname{dis}(x,y)$。拆一下式子。前者是区间带权加。后者是区间加。

否则 $y$ 在 $x$ 子树内。枚举 $\operatorname{lca}$。如果 $\operatorname{lca}$ 为 $y$ 和第一种情况没有本质区别；否则跳 $y$ 的父亲直到 $x$，有 $a_i \gets a_i+dep_i-2dep_{\operatorname{lca}}+dep_y$。对 $i$ 的限制形如在 $\operatorname{lca}$ 的子树但不在跳上来的 $\operatorname{lca}$ 的儿子的子树里。

这里不妨预处理并特殊维护跳上来的点为重儿子的情况。发现是两个带权链加。跳上来的点为非重儿子的情况只有 $O(\log n)$ 次。

考虑查询。

子树内的预处理直接求和。子树外的预处理直接暴力跳，只有 $O(\log n)$ 次被贡献到的。

时间复杂度 $O(n \log^2 n)$。

如果用树状数组替代线段树维护带权区间加会快很多。

[submission](https://www.luogu.com.cn/record/list?pid=P14588&user=1678847)。
