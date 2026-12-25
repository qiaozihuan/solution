一种比较简略的做法。

第一问比较显然，可以 $O(nm)$ 枚举。

第二问可以先考虑 “$n,m\le 100$，所有网络架设点的 $y$ 坐标都大于 $R$”，这里可以注意到，将圆心排序后，存在一种最优策略使得把点按 x 排序后每个圆覆盖的点是一段区间。

证明可以参考[这篇题解](https://www.luogu.com.cn/article/6h3ym32p)。

考虑设计 $f_{i,j,k}$ 表示到第 $i$ 个景点（排序后），最后一个满足 $y > r$ 的网络架设地点的编号为 $j$，最后一个满足 $y < 0$ 的网络架设地点的编号为 $k$。

现在转移就比较显然了，考虑枚举所有可行的 $j,k,j',k'$
$$
f(i, j, k) = \begin{cases}
  \min f(i - 1, j', k') + c_{j} \times [j \neq j'] & y_j > r \land k = k' \\
  \min f(i - 1, j', k') + c_{k} \times [k \neq k'] & y_j < 0 \land j = j' \\
  \min f(i - 1, j', k') & j = j' \land k = k'
\end{cases}
$$
