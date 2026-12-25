哦你没有卡 $\mathcal{O}(n\log n)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/va0lnxzs.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

首先我们求出原树中 $b_i$ 子树中最深的节点的深度 $d_{b_i}$，那么容易发现 $S_i=\{x\in \mathbb{Z}|dep_{b_i}\le x\le d_{b_i}\}$。

那么发现 $\bigcap_{i=2}^{k+1} S_i=\{x\in\mathbb{Z}|\max_{i=2}^k dep_{b_i}\le x\le \min_{i=2}^{k+1}d_{b_i}\}＝S_1=\{x\in\mathbb{Z}|dep_{b_1}\le x\le d_{b_1}\}$。

又因为 $dep_b$ 数组是不降的，所以我们有 $dep_{b_1}=dep_{b_2}=\cdots=dep_{b_k}$。

那么直接去枚举 $b_1$，那么我们能选择的点就是 $dep_j=dep_{b_1}$ 的所有 $j$。

考虑所有的 $j$ 中什么点可能被选为 $b_x$，显然需要满足 $d_j\ge d_{b_1}$。

那么所有 $d_j<d_{b_1}$ 的 $j$ 都不能选，设这样的数量为 $cnt$，我们发现总共不能选的数的个数是 $num-k$，其中 $num$ 是 $dep_j=dep_{b_1}$ 的 $j$ 的个数，还剩下 $num-k-cnt$ 的不选的数没有决定，所以有一个组合式子是 $num-cnt-1\choose num-k-cnt$，上面减了一个 $1$ 是要去掉我们钦定的 $b_1$。

但是存在不合法的情况，思考一下发现不合法只能是 $\forall i\in[2,k+1],d_{b_i}$ 全都大于 $d_{b_1}$，这要求我们所有的 $d_j$ 等于 $d_{b_1}$ 的数都不能被选，且没被选的还有其他 $d$ 更大的数。

那我们直接再钦定所有的 $d_j=d_{b_1}$ 的 $j$ 都不选，设这样的 $j$ 的数量是 $y$，那么答案要减去 $num-cnt-y-1\choose num-k-cnt-y$。

然后不选的数的集合和选的数的集合是双射，所以其实我们所有选 $b$ 的方案数就是 ${num-cnt-1\choose num-k-cnt}-{num-cnt-y-1\choose num-k-cnt-y}$。

但是 $b$ 数组是有顺序的，所以应该再乘一个 $(k-1)!$。
