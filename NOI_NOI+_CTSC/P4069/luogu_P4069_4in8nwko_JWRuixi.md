### 题意

给定一颗 $n$ 个节点的树，每个节点有一个初始数字 $123456789123456789$，$m$ 次操作：

- `1 s t k b`，对每个结点 $u \in \operatorname{Path}(s, t)$，在节点 $u$ 上插入数字 $k\operatorname{dis}(u, s) + b$；
- `2 s t`，查询 $s$ 到 $t$ 的路径上数字的最小值。

$n, m \le 10^5$，提交地址：<https://www.luogu.com.cn/problem/P4069>。

### 分析

考虑看到距离先拆成深度，即变成 $k \times (dep_s + dep_u - 2 \times dep_{\operatorname{lca}(s, u)}) + b$ 的形式，不难想到将将路径拆成上下两部分：

上，式子可以化成：
$$
\begin{aligned}
&= k \times (dep_s - dep_u) + b \\
&= (-k) \times dep_u + (k \times dep_s + b)
\end{aligned}
$$
下，同理（记 $l$ 为 $\operatorname{lca}(s, t)$）：
$$
\begin{aligned}
&= k \times (dep_s + dep_u - 2 \times dep_l) + b \\
&= k \times dep_u + (k \times (dep_s - 2 \times dep_l) + b)
\end{aligned}
$$
两个都是关于 $dep$ 的一次函数，我们考虑维护路径信息，于是进行树剖，不难发现在一条重链上，$dep$ 是单增的，所以李超线段树可以直接使用，直接维护就好了。

时间复杂度 $\mathcal O(n\log^2 n)$。

### Code

提交记录：<https://www.luogu.com.cn/record/137260633>。
