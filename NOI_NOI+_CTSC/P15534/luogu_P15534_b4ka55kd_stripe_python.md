> 给定一棵 $n$ 个节点的无根树，第 $i$ 个节点有函数
> $$
> f_i(x)=\left\{\begin{matrix}a_i &  x=b_i\\
> b_i & x=a_i\\
> x & x \ne a_i \land x\ne b_i\end{matrix}\right.
> $$
>
> 保证 $a_i \ne b_i$。进行 $q$ 次询问，给定 $u,v,x$，设 $u \to v$ 树链上的节点依次为 $i_1,i_2,\cdots,i_k$，求
> $$
> (f_{i_k}\circ \cdots \circ f_{i_2} \circ f_{i_1})(x)
> $$
> $n,q \le 10^6$，$a_i,b_i,x \le n$，5 秒，1024 MB。

先考察 $f_i$ 的性质。由于 $f$ 都是对换操作，故 $f$ 有交换律且 $f \circ f =\text{id}$。查询是离线静态树链函数复合。

考虑如何维护当前总复合 $F$。我们用两个数组记录 $F$ 和 $F^{-1}$，则 $F \gets f_i \circ F$ 只需将 $F^{-1}(a_i)$ 和 $F^{-1}(b_i)$ 交换，并更新 $f$ 的点值。对树 DFS，回溯时撤销 $f_i$ 的复合，则节点 $u$ 处的 $F_u=f_u \circ f_{\text{fa}(u)} \circ \cdots \circ f_1$ 且反函数 $F^{-1}=f_{1} \circ \cdots \circ f_{\text{fa}(u)} \circ f_{u}$。

任意定根后，设 $p=\text{lca}(u,v)$，我们将 $u \to v$ 拆成 $u \to p$ 和 $p \to v$ 部分，对这两段分别 DFS 求解。

先考虑 $u \to p$ 的询问，使用插入—标记—回收算法，在节点 $u$ 处记录 $y=F_u^{-1}(x)$，在节点 $p$ 时查询 $(f_p \circ F_p)(y)$ 即为答案。注意采用后序遍历的处理顺序。

考虑 $f_p(y)=(F_p \circ F^{-1}_u)(x)$，我们写出两个函数的来源：
$$
\begin{aligned}
F_p&=f_p \circ f_{\text{fa}(p)} \circ \cdots \circ f_{1}\\
F_u^{-1} &= f_1 \circ \cdots \circ f_{\text{fa}(p)} \circ f_p \circ \cdots \circ f_u
\end{aligned}
$$
根据 $f_i \circ f_i =\text{id}$，上下两式复合后中间部分抵消，必有
$$
f_p \circ F_p \circ F_u^{-1}=f_p \circ \cdots \circ f_{\text{fa}(u)} \circ f_u
$$
这恰为 $u \to p$ 的复合函数。

得到中间结果 $(f_p \circ F_p)(y)$ 后，我们继续完成 $p \to v$ 的求解，方法类似。注意 DFS 顺序是先序遍历，以及过程中不应复合 $f_p$。

复杂度 $O(n \log n+q)$，瓶颈在求 LCA。

```cpp line-numbers
const int N = 1e6 + 5;
int n, q, a[N], b[N], val[N], ans[N];
vector<int> e[N];

struct query {
    int u, v, p, x;
} qry[N];
vector<int> U[N], Q[N]; 

int sz[N], fa[N], dep[N], son[N], top[N];
void dfs1(int u) {
    sz[u] = 1;
    for (int v : e[u]) {
        if (v == fa[u]) continue;
        fa[v] = u, dep[v] = dep[u] + 1, dfs1(v), sz[u] += sz[v];
        if (sz[v] > sz[son[u]]) son[u] = v;
    } 
}
void dfs2(int u, int t) {
    top[u] = t;
    if (son[u]) dfs2(son[u], t);
    for (int v : e[u]) 
        if (v != fa[u] && v != son[u]) dfs2(v, v);
}
int lca(int u, int v) {
    while (top[u] != top[v]) {
        if (dep[top[u]] < dep[top[v]]) swap(u, v);
        u = fa[top[u]];
    } return dep[u] < dep[v] ? u : v;
}

int f[N], rev[N], tag[N];
void apply(int u) {
    swap(rev[a[u]], rev[b[u]]);
    f[rev[a[u]]] = a[u], f[rev[b[u]]] = b[u];
}
void dfs3(int u) {
    apply(u);
    for (int id : U[u]) tag[id] = rev[qry[id].x];
    for (int v : e[u]) if (v != fa[u]) dfs3(v);
    for (int id : Q[u]) {
        int x = f[tag[id]];
        val[id] = x == a[u] ? b[u] : x == b[u] ? a[u] : x;
    }
    apply(u);
}
void dfs4(int u) {
    apply(u);
    for (int id : U[u]) tag[id] = rev[val[id]];
    for (int id : Q[u]) ans[id] = f[tag[id]];
    for (int v : e[u]) if (v != fa[u]) dfs4(v);
    apply(u);
}

void _main() {
    cin >> n >> q;
    for (int i = 1; i <= n; i++) cin >> a[i];
    for (int i = 1; i <= n; i++) cin >> b[i];
    for (int i = 1, u, v; i < n; i++) {
        cin >> u >> v;
        e[u].emplace_back(v), e[v].emplace_back(u);
    }
    dfs1(1), dfs2(1, 1);
    for (int i = 1, u, v, x; i <= q; i++) {
        cin >> u >> v >> x; int p = lca(u, v);
        qry[i] = {u, v, p, x};
        U[u].emplace_back(i), Q[p].emplace_back(i);
    }
    iota(f + 1, f + n + 1, 1), iota(rev + 1, rev + n + 1, 1);
    dfs3(1);
    for (int i = 1; i <= n; i++) U[i].clear(), Q[i].clear();
    for (int i = 1; i <= q; i++) {
        auto [u, v, p, x] = qry[i];
        U[p].emplace_back(i), Q[v].emplace_back(i);
    }
    dfs4(1);
    for (int i = 1; i <= q; i++) cout << ans[i] << '\n';
} 
```
